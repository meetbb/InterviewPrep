# IOS014 — iOS Boot Process and launchd: Advanced Reference

Where the deep dive walks the boot in execution order, this file explains the **structures and invariants** behind it: how the trust chain is expressed as data rather than code, how a signed read-only root volume is verified continuously rather than once, how `launchd`'s bootstrap namespace actually works as a capability system, and — importantly for a senior engineer — **which parts of all this are contractual and which are observed behaviour that Apple may change without notice.**

It also marks the boundaries with [IOS015](../IOS015/revision.md) (XNU internals), [IOS016](../IOS016/revision.md) (Mach/XPC) and [IOS024](../IOS024/revision.md) (Mach-O and dyld).

---

## 1. The trust chain as an architecture, not a sequence

### 1.1 The invariant

Every secure-boot design reduces to one invariant:

> **At no point does the executing code have more authority to decide what runs next than the code that verified it.**

Authority flows strictly downhill from an immutable anchor. Each stage's job is narrow: *verify*, *constrain*, *hand off*, and — crucially — *drop capabilities it no longer needs* before handing off.

```
  authority
     ▲
     │  Boot ROM      can run anything that chains to Apple Root CA
     │  iBoot         can run a kernelcache matching this ECID + nonce
     │  XNU           can exec binaries whose hash is in the trust cache
     │                 or whose signature validates (AMFI)
     │  launchd       can spawn only declared jobs, with declared entitlements
     │  app           can do only what its entitlements + sandbox permit
     ▼
```

Read bottom-up and this is the same picture as the layer stack in [IOS013](../IOS013/revision.md), but the currency is *authority* rather than *abstraction*. That re-framing is the single most useful thing in this file: **boot is the process by which an all-powerful machine becomes a tightly constrained one**, and each stage exists to perform one narrowing.

### 1.2 Where each narrowing is enforced

| Narrowing | Enforced by | Kind of enforcement |
|---|---|---|
| Only Apple code boots | ROM-anchored signature chain | Cryptographic |
| Only *this version* on *this device* | Image4 manifest: ECID + nonce | Cryptographic + per-device |
| Kernel text cannot change post-boot | KTRR/CTRR latch | **Hardware register, write-once** |
| Kernel cannot create new executable pages | PPL, later SPTM + TXM | Hardware-assisted monitor at higher privilege than the kernel |
| System files cannot be altered | Signed System Volume Merkle root in the boot manifest | Cryptographic, checked per page read |
| Processes get only declared capabilities | AMFI + entitlements + Sandbox (MACF) | Kernel policy modules |

The pattern across the last decade is worth naming explicitly as a trend, because interviewers like candidates who can see direction rather than snapshots: **Apple keeps moving enforcement downward — from the kernel, into monitors beneath the kernel, and into hardware latches.** The design assumption is that the kernel *will* be exploited, so the valuable protections are the ones a compromised kernel cannot undo.

---

## 2. The Signed System Volume: integrity as a continuous property

Older iOS verified the root filesystem by signing the boot images and trusting the filesystem thereafter. That is a **time-of-check/time-of-use** gap: verified at boot, mutable afterwards.

The SSV design closes it:

```
     ┌──── signed boot manifest contains the ROOT HASH ────┐
     │                                                      ▼
     │                                              ┌───────────────┐
     │                                              │  root hash    │
     │                                              └───────┬───────┘
     │                                          ┌───────────┴───────────┐
     │                                      ┌───┴───┐               ┌───┴───┐
     │                                      │ hash  │      …        │ hash  │   ← interior nodes
     │                                      └───┬───┘               └───┬───┘
     │                                  ┌───────┴──────┐           ┌────┴─────┐
     └───── per-page hashes ───────────▶│ page │ page  │    …      │ page │ … │
                                        └──────────────┘           └──────────┘
```

Properties that follow, and they are the answers to most "why can't I…" questions:

1. **Verification is per-page, at read time.** A tampered system file fails when its page is faulted in, not at boot. There is no window.
2. **The root volume is an APFS *snapshot*, mounted read-only.** Even as root on a jailbroken device, you are modifying a writable clone, not the sealed snapshot — which is why modern jailbreaks are "rootless" and why `/` looks immutable.
3. **Updates are atomic.** A new OS is written as a new snapshot with a new seal; boot switches to it. There is no half-updated system state, and rollback is a snapshot selection.
4. **Your writable world is the Data volume.** System and Data are separate APFS volumes in one container sharing free space — which is why "system storage" is elastic rather than a fixed partition.

Contract vs. detail: *that* the system volume is immutable and verified is contractual. The Merkle layout, snapshot names, and the firmlink layer that makes `/` look unified are implementation details.

---

## 3. launchd's bootstrap namespace, properly understood

### 3.1 It is a capability system, not a registry

The naïve model is "launchd is a name→service dictionary". The accurate model is Mach-flavoured and matters for [IOS016](../IOS016/revision.md):

- A Mach port has exactly **one receive right** (one reader) and any number of **send rights** (writers). A send right is an **unforgeable capability** — you cannot fabricate one, you can only be given one.
- Every process inherits a **bootstrap port** — a send right to launchd's own service port — at `exec`. That inherited port is the process's *only* entry into the namespace.
- `bootstrap_look_up("com.apple.foo")` asks launchd over that port and returns a **send right** to the named service's port. launchd holds the matching **receive right** until the daemon exists, at which point it transfers it.

Consequences:

| Consequence | Why it follows |
|---|---|
| You cannot reach a service you were not given access to | No bootstrap port, or a restricted subset ⇒ the name is simply not resolvable |
| The sandbox can filter per-service | `mach-lookup` is a sandbox-checked operation, so a profile can allow `com.apple.x` and deny `com.apple.y` |
| Messages sent before the daemon exists are not lost | The receive right (and its queue) predates the daemon |
| launchd is not in the data path | After look-up, client↔daemon is direct; launchd's involvement ended at the handshake |
| A per-app XPC service is naturally scoped | It is registered in the `pid/<pid>` domain, so only that app can resolve it |

This is also the mechanism behind privilege separation as a *design pattern*: put the risky parsing in an XPC service with a tighter sandbox and no entitlements, and talk to it over a port. The boot machinery and the app-level pattern are the same machinery.

### 3.2 Job state, as launchd actually models it

```
    not loaded
        │ bootstrap
        ▼
    ┌─────────┐   trigger fires    ┌──────────┐
    │ LOADED  │ ─────────────────▶ │ RUNNING  │
    │ (port   │                    │ (has PID)│
    │  held,  │ ◀───────────────── └────┬─────┘
    │  no PID)│   exit                  │
    └─────────┘   • clean  → stay loaded (idle exit; respawn on next trigger)
        │         • crash  → KeepAlive? respawn after ThrottleInterval
        │                   → else stay loaded
        │ bootout
        ▼
    not loaded
```

The state worth internalising is **LOADED-but-not-running**: the service name resolves, the port exists, nothing is executing. Most of the OS sits in this state most of the time. It is why `ps` on an iPhone shows far fewer processes than there are services, and it is the concrete payoff of the demand model.

`launchctl print system/<label>` exposes this directly — look for the state line, `last exit code`, `runs`, the trigger list, and the job's resource limits.

---

## 4. The hand-off state: device tree, boot args, trust cache

What iBoot passes to the kernel is as architecturally significant as the verification, because it determines that **the kernel does not discover hardware — it is told.**

| Artifact | Produced by | Consumed by | Role |
|---|---|---|---|
| **Device tree** (`dtre`, signed) | iBoot, from the platform's description | IOKit matching | Declares which devices exist, at which addresses, with which properties. Drives driver matching deterministically |
| **Boot args** | iBoot, from NVRAM + policy | XNU | Debug/behaviour flags. **Ignored on production devices unless demoted/dev-fused** |
| **Trust cache** | Apple at build time; a loadable form exists for signed sets | AMFI | Hashes of binaries allowed to `exec` without an individual signature check — the reason hundreds of daemons start fast |
| **Memory map / carve-outs** | iBoot | XNU VM | Reserved regions: SEP, display, coprocessors, KTRR range |
| **Boot nonce** | device, per boot/restore | the signing server, via `IM4R` | Freshness, i.e. anti-replay |

Two senior-level points:

- **Driver matching is declarative.** Bus probing is how a PC finds hardware; a phone has a fixed bill of materials, so enumeration would be wasted time and an attack surface. The signed device tree makes "what hardware exists" part of the trusted boot state. → [IOS022](../IOS022/revision.md)
- **The trust cache is a performance optimisation *inside* the security model**, not an exception to it. Hashes are in a signed structure; the saving is per-`exec` verification work, not any relaxation of who may run.

---

## 5. Version differences you should know (and how to talk about them)

| Era | Change | Why it matters |
|---|---|---|
| Classic (A4–A8) | NOR flash, separate **LLB** between ROM and iBoot | Explains the LLB stage in older literature; gone on modern SoCs |
| A7 (2013) | **Secure Enclave** introduced | Key material leaves the AP's reach for good |
| A9/A10 era | **KTRR** | Kernel text immutability enforced by hardware latch |
| iOS 10–11 | Unencrypted kernelcache | Researchers could read it; Apple's position: signing, not secrecy, is the control. Good "security by obscurity" talking point |
| A12 / iOS 12+ | **PAC** (pointer authentication); **PPL** | Hardens control-flow and page-table integrity against a compromised kernel |
| iOS 14 / macOS 11 | **Signed System Volume**, Kernel Collections | Continuous integrity; prelink work moves to install time |
| A15 / iOS 17+ | **SPTM** + **TXM** replacing PPL's role | Page tables and code-signing policy move *below* the kernel |
| Throughout | `launchctl` legacy verbs deprecated for domain-aware ones | Tooling follows the domain model |

How to use this table in an interview: don't recite it. Pick the **trend** — "enforcement keeps moving below the kernel and into hardware, because Apple assumes kernel compromise" — and cite two or three rows as evidence. That is what a staff-level answer sounds like.

---

## 6. Public contract vs. internal detail

A senior engineer must be explicit about which claims are *guaranteed* and which are *current behaviour*. Getting this boundary wrong is how teams ship code that breaks every September.

**Contractual — safe to design against:**
- Only Apple-signed, device-personalised code boots; downgrades are blocked.
- Third-party code cannot run before app launch; no third-party launchd jobs, no kexts on iOS.
- Data Protection class semantics (what is readable when) — these are documented API guarantees.
- Keychain accessibility attributes and their BFU/locked behaviour.
- XPC/`NSXPCConnection` semantics: on-demand service launch, connection interruption/invalidation.
- Entitlements are kernel-enforced, not advisory.
- Your process may be suspended or terminated at the system's discretion when backgrounded.

**Observed behaviour — do not depend on it:**
- Stage names and count (LLB's presence, kernelcache vs. KC naming).
- That `xpcproxy` appears as the spawning image, or that `launchd` is the visible parent in any particular tool.
- Specific daemon names and the order they come up.
- `ThrottleInterval`'s 10-second default, exact jetsam bands, assertion durations.
- Anything derivable only from a jailbroken device, `launchctl print` output shape, or private frameworks.
- Boot timings.

The practical rule: **diagnose with the internals, design against the contract.** Internals are for explaining a bug report; the contract is for choosing an architecture.

---

## 7. What you can and cannot observe, as a developer

| Question | How to answer it | Availability |
|---|---|---|
| What is in my process at launch? | `DYLD_PRINT_LIBRARIES`, `DYLD_PRINT_STATISTICS`, Instruments' App Launch template | Device + simulator |
| Why is my launch slow? | Instruments App Launch; `os_signpost` around pre-`main` work | Device |
| Did I fail because of BFU? | Check `errSecInteractionNotAllowed` / `EPERM` on protected paths; test by rebooting and **not** unlocking, then triggering a background launch | Device only |
| Who killed my process? | Device logs + termination reason in the crash report (jetsam vs. watchdog vs. assertion expiry) | Device |
| What launchd jobs exist? | `launchctl print system` — **macOS**; on iOS this needs elevated access you do not have | macOS |
| What did the kernel panic on? | Settings → Privacy & Security → Analytics Data → `panic-full-*` | Device |

The honest answer in an interview to "how would you inspect launchd on iOS?" is: **you largely cannot, and that is deliberate** — you reason about it through the sanctioned surfaces (crash reports, device logs, Instruments, XPC error handling) and you study the mechanism on macOS, where the same `launchd` is inspectable. Saying that plainly is stronger than pretending to tooling that does not exist.

---

## 8. One worked debugging narrative

A story this compact is worth having ready, because it demonstrates the whole concept in use rather than recited.

**Report.** "Push-triggered sync silently fails for some users. Non-reproducible in QA."

**Observation.** Server logs show the auth token missing on the failing requests. Client logs show the sync ran. Affected devices correlate with recent restarts.

**Reasoning.** A silent push can launch the app into the background without any unlock. If the token is in the Keychain with `kSecAttrAccessibleWhenUnlocked`, then **before first unlock the class key does not exist** (§9.1 of the deep dive) and the read returns `errSecInteractionNotAllowed`. The code treated a nil token as "logged out" and sent an unauthenticated request.

**Verification.** Reboot a device, do not unlock, send the push, observe the error code — deterministic repro.

**Fix, in two parts.**
1. The item's accessibility was wrong for its use: a background-reachable credential needs `kSecAttrAccessibleAfterFirstUnlock`. (Choose deliberately — this is weaker, and the justification must be explicit.)
2. More importantly, the *code* was wrong: "storage unavailable" is a normal state for background execution, not an error. Distinguish it from "not logged out", defer the work, and let the next foreground or post-unlock opportunity complete it.

Part 2 is the senior half of the answer. The protection-class change makes this bug go away; treating unavailability as a first-class state is what stops the whole family of bugs.

→ [IOS046](../IOS046/revision.md) for the Keychain details, [IOS011](../IOS011/revision.md) for background execution.
