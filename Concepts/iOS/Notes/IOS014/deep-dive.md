# IOS014 — iOS Boot Process and launchd: Deep Dive

**How to read this file.** The revision notes give you the two ideas (a trust chain, and demand-based service startup). This file walks the machine **in execution order**, from the first instruction the CPU ever fetches to the moment your app's `main()` runs — because every design decision in a boot chain is a *response to what the previous stage could not do*, and that causality vanishes if you learn the stages as a list.

```
   §1  the problem         why booting a phone is not booting a PC
   §2  stage 0: Boot ROM   the root of trust, in silicon
   §3  the image format    Image4, personalisation, nonces   ← the crypto plumbing
   §4  stage 1: iBoot      the real bootloader
   §5  stage 2: XNU        kernel init, Mach then BSD, mounting a sealed root
   §6  stage 3: launchd    PID 1, domains, triggers, supervision
   §7  stage 4: userland   SpringBoard → runningboardd → your app
   §8  boot modes          normal, Recovery, DFU, restore
   §9  what boot leaves behind  BFU, keybags, and bugs you will actually meet
  §10  failure modes       panics, boot loops, and how to read them
```

Kernel internals beyond initialisation are [IOS015](../IOS015/revision.md); Mach port mechanics are [IOS016](../IOS016/revision.md); the sandbox your app lands in is [IOS017](../IOS017/revision.md). This file stops at each of those doors.

---

# 1. Why booting a phone is a different problem

Start as a beginner would: what does *any* computer do at power-on?

A CPU coming out of reset has no operating system, no file system driver, no memory map — it only knows how to fetch an instruction from a hard-wired reset address. So every boot is the same shape: **a tiny program at a fixed address loads a bigger program, which loads a bigger one, until something is big enough to be an OS.** This is called *bootstrapping*, from "pulling yourself up by your bootstraps", and it is unavoidable.

A desktop PC does this with firmware (UEFI) that is deliberately *open*: it will boot Windows, Linux, or a USB stick you found, because the owner is assumed to be in charge.

iOS inverts the assumption. Apple's threat model says: **the person holding the device may be the attacker**, and they have unlimited physical access. That single inversion produces every unusual property of iOS boot:

| Desktop assumption | iOS reality | Consequence in the boot design |
|---|---|---|
| Owner chooses the OS | Only Apple-signed code runs | Every stage verifies the next; no boot menu, no alternative OS |
| Firmware is updatable | First stage is **ROM** — not updatable, ever | The root of trust cannot be attacked *or* fixed in software |
| Any signed version is fine | Only the *current* version, for *this* device | Manifests pin per-device ID and a fresh nonce |
| Secrets live in RAM, protected by the OS | OS may be fully compromised | A separate processor (SEP) with its own boot chain holds the keys |
| Boot order is configured | Boot order emerges from demand | `launchd` instead of ordered init scripts |

Hold on to that table. Almost any boot question can be answered by naming which row it comes from.

---

# 2. Stage 0 — the Boot ROM (SecureROM)

## 2.1 What it is, physically

The Boot ROM is **mask ROM**: the bits are part of the silicon layout, fixed when the chip is fabricated. There is no flash cell to rewrite, no firmware update path, no way for software to alter a single bit of it. Apple calls it SecureROM.

It is also *small* — tens of kilobytes — which matters, because it constrains what it can do (no file system, barely any device support).

## 2.2 What it contains

1. **Reset vector code** — the first instructions the Application Processor executes.
2. **Minimal hardware init** — enough clocks and the memory controller to bring up DRAM. Before this runs, there is no usable RAM, only on-SoC SRAM.
3. **The hash of Apple's Root CA public key.** Not a signature; the *anchor*. This is the entire root of trust, and it is a few dozen bytes of immutable silicon.
4. **A minimal USB stack** — used only for **DFU mode** (§8).

## 2.3 What it does

```
power on
  ├─ init clocks, PLLs, memory controller → DRAM usable
  ├─ read next-stage image from flash (iBoot; LLB on older devices)
  ├─ parse it as Image4  (§3)
  ├─ verify: signature chains to Apple Root CA?  (key hash is in ROM)
  │           manifest matches THIS chip/board/device?
  │           nonce fresh?
  ├─ FAIL → DFU mode (the device shows nothing; host sees a DFU device)
  └─ PASS → jump to it
```

## 2.4 Why the root of trust must be immutable — and the price

The reasoning is a one-way argument: if the first stage could be rewritten, an attacker who rewrote it would control every subsequent verification, and the chain would be worthless. Verification can only ever be as trustworthy as the thing doing the verifying. So stage 0 must be unwritable, and therefore must be ROM.

The price is equally unavoidable, and this is the senior-level observation:

> **A bug in SecureROM can never be patched.**

`checkm8` (2019) is exactly that: a use-after-free in SecureROM's DFU USB handling, present on A5 through A11. Every affected device is permanently exploitable at the lowest level, on every boot, forever. Note carefully what it does *and does not* give you:

- It gives **tethered** code execution before iBoot — you must re-exploit over USB after every reboot, because nothing in flash was changed (nothing *could* be, and changing it would fail verification anyway).
- It does **not** break the SEP. User data protected by passcode-derived keys stays protected, because the SEP ran its own boot chain and the AP cannot reach into it (§2.5). This is the clearest possible demonstration of why the SEP exists.

A candidate who says "checkm8 means the device is fully compromised" has missed the architecture. The correct statement is "checkm8 defeats the AP's secure boot; it does not defeat data protection."

## 2.5 The Secure Enclave boots in parallel

The SEP is a separate core on the same die with its own:

- boot ROM (its own root of trust),
- signed OS (`sepOS`, delivered as its own Image4 image, tag `sepi`),
- memory region, encrypted and integrity-checked, inaccessible to the AP,
- mailbox interface — the *only* channel between AP and SEP.

The AP cannot read SEP memory, cannot load SEP firmware of its choosing, and cannot observe SEP key material. It can only post messages and read replies. So "the kernel is compromised" bounds the damage: the attacker can *ask* the SEP to do things (and the SEP enforces its own rate limits and passcode-attempt counters), but cannot extract keys.

---

# 3. The image format: Image4, personalisation, and nonces

This section is the plumbing that makes §2's "verify" step actually work. Interviewers who go deep on boot usually go deep here, because it separates reading from understanding.

## 3.1 Structure

Every signed boot image is an **Image4** (IMG4) file — DER-encoded ASN.1, successor to the older IMG3:

| Part | Tag | Contents |
|---|---|---|
| **Payload** | `IM4P` | The actual code/data, optionally compressed (LZSS/LZFSE), plus a four-char type tag |
| **Manifest** | `IM4M` | The signed set of constraints and digests — the certificate chain lives here |
| **Restore info** | `IM4R` | Boot nonce and restore-time parameters |

Four-character type tags you should recognise: `ibot` (iBoot), `ibss`/`ibec` (the restore-mode bootloaders), `krnl` (kernelcache), `rkrn` (restore kernelcache), `sepi` (sepOS), `rdsk` (restore ramdisk), `dtre` (device tree), `logo`/`chg0` (boot logos — yes, even the logo is signed).

## 3.2 What the manifest actually constrains

The manifest is not "a signature over the image". It is a **signed statement binding this image to this device in this moment**:

| Field | Meaning | Attack it blocks |
|---|---|---|
| `DGST` per component | Digest of each image in the set | Swapping one component |
| `CHIP` | Chip ID (e.g. A14) | Using another SoC's images |
| `BORD` | Board ID | Cross-model reuse |
| **`ECID`** | Per-device unique chip ID | Reusing another *unit's* signed blob |
| **`BNCH` / nonce** | Hash of a nonce the device generated | Replaying a blob this device itself got earlier |
| `sepi`, `snon` | SEP image + SEP nonce | Mixing SEP and AP firmware generations |

The key insight: **the signature is produced per device, at install time, by Apple's signing server**. The device sends its ECID and a freshly generated nonce; the server returns a manifest ("the APTicket") valid only for that pair. That is why:

- You cannot install an older iOS once Apple stops signing it — there is nobody to produce a manifest for your ECID and a *new* nonce. The old code is still validly Apple-signed, but the *manifest you hold* is stale.
- Saving old blobs (SHSH) only helps if you can also force the device to reuse the matching nonce, which is precisely what later hardware and iBoot changes closed off.

Say it compactly in an interview: **"Signature gives authenticity; ECID gives device binding; the nonce gives freshness. You need all three, or downgrade and replay stay open."**

---

# 4. Stage 1 — iBoot, the real bootloader

SecureROM is deliberately too small to do real work. iBoot is where the device actually becomes a computer. It lives in flash, so it *can* be updated — which is the whole reason the ROM stage exists to verify it.

## 4.1 What iBoot does, roughly in order

1. **Full hardware bring-up.** Clock trees, power management IC, DRAM training in earnest, storage controller, display, touch (enough for the "connect to iTunes" screen), USB.
2. **Read NVRAM.** Boot args, boot mode flags, `auto-boot`, nonce state. On production devices boot args are **ignored unless the device is demoted/dev-fused** — so "just set a boot arg" is not a debugging option on a retail iPhone.
3. **Locate the kernelcache** on the system volume (iBoot has just enough APFS knowledge to read it).
4. **Verify the kernelcache** as Image4, with the same three checks as §3.
5. **Build the hand-off state:** the **device tree** (a serialised description of what hardware exists and at which addresses — the kernel does not probe, it is *told*), the boot arguments structure, memory map, and the **trust cache** (a list of hashes of system binaries that are allowed to run without a per-binary signature check at exec time — this is how a few hundred daemons start fast).
6. **Lock the hardware memory protections** — **KTRR/CTRR** (Kernel Text Read-only Region). iBoot programs a hardware register saying "this physical range is now immutable until reset", and that register is *write-once*. This is the step that makes kernel code patching impossible even with a kernel-level exploit.
7. **Jump to the kernel entry point.**

## 4.2 The design point worth stating

Step 6 is the one to volunteer. Secure boot verifies code *before* execution; KTRR protects it *during* execution. They defend different phases:

| Defence | Phase | Defeated by |
|---|---|---|
| Signature chain | load time | nothing, short of a ROM bug |
| KTRR/CTRR | runtime | nothing in software — it is a latched hardware register |
| PPL / SPTM+TXM | runtime, page tables | — |

**PPL** (Page Protection Layer) and, from the A15/iOS 17 generation, **SPTM** (Secure Page Table Monitor) with **TXM** (Trusted Execution Monitor), extend the same philosophy: even the kernel cannot edit its own page tables or mark arbitrary memory executable. The direction of travel across a decade is consistent and worth naming as a *trend*: **progressively removing privileges from the kernel itself**, on the assumption the kernel will eventually be exploited.

---

# 5. Stage 2 — XNU initialisation

## 5.1 What a "kernelcache" is

Not a kernel. A **prelinked bundle**: the XNU Mach-O plus the kexts needed to boot, with symbols already resolved and relocations applied, compressed into one Image4 payload. One image means one signature verification and no link-time work at boot — a straightforward speed and security win.

Modern iOS/macOS split this into **Kernel Collections**:

| Collection | Contents | Built |
|---|---|---|
| **Boot KC** | XNU + kexts required to boot | At OS build time by Apple |
| **System KC** | Other Apple kexts | At OS install time |
| **Auxiliary KC** | Third-party kexts | On macOS only — **iOS has no third-party kexts at all** |

## 5.2 The initialisation sequence

Remember XNU's shape from [IOS013](../IOS013/revision.md): Mach at the core, BSD as a personality on top, both in one address space. Boot follows that structure exactly — **Mach first, because BSD is built out of Mach primitives**:

```
 kernel entry (from iBoot)
   │
   ├─ arm_init: CPU state, exception vectors, MMU, early console
   │
   ├─ kernel_bootstrap  ───────────── MACH LAYER
   │    ├─ vm (pmap, vm_map, zone allocator)   ← memory before anything else
   │    ├─ ipc (ports, message queues)
   │    ├─ scheduler, clock, thread subsystem
   │    └─ creates the first task + thread
   │
   ├─ bsd_init  ───────────────────── BSD LAYER
   │    ├─ process 0 ("kernel_task"), proc structures
   │    ├─ VFS; mount the ROOT volume (read-only, sealed snapshot)
   │    ├─ network stack, sockets
   │    ├─ MACF policy modules: Sandbox, AMFI  ← security is in from the start
   │    └─ load remaining kexts, IOKit matching (device tree drives it)
   │
   └─ bsd_init's last act: spawn /sbin/launchd as PID 1
         └─ the kernel never creates another user process directly
```

Three things to be able to explain about this sequence:

**Why VM first.** Every other subsystem allocates. There is no ordering freedom here.

**Why the root volume is read-only and sealed.** iOS uses the **Signed System Volume**: the system volume is an APFS *snapshot* whose entire file-system tree is covered by a Merkle tree of hashes, with the root hash included in the signed boot manifest. So integrity is verified **continuously, per page read** — not once at boot. Changing a single system file off-line invalidates the root hash and the device will not boot. Your app's writable data lives on a separate **Data** volume.

**Why AMFI and Sandbox are initialised inside `bsd_init`.** They are MACF (Mandatory Access Control Framework) policy modules that hook `exec`, file access, and more. If they loaded later, there would be a window in which unsigned code could execute. "Security late" is the same bug as "verification by an untrusted verifier".

**AMFI** (AppleMobileFileIntegrity) is the kernel's gatekeeper at `exec`: it checks the binary's code signature, consults the **trust cache** for system binaries, and extracts **entitlements** from the signature into the kernel's view of the process. Entitlements are not advisory strings — they are kernel-enforced capabilities checked at the point of use. → [IOS017](../IOS017/revision.md), [IOS023](../IOS023/revision.md)

---

# 6. Stage 3 — launchd

## 6.1 Who it is

`/sbin/launchd`, **PID 1**. Introduced in Mac OS X 10.4 and carried to iOS from the start. It replaces, in one binary, what Unix traditionally did with five:

| Traditional tool | Its job | launchd's replacement |
|---|---|---|
| `init` / `SystemStarter` | Start services at boot, reap orphans | `RunAtLoad`, plus being PID 1 |
| `inetd` | Start a network service when a connection arrives | `Sockets` |
| `cron` / `at` | Run something on a schedule | `StartCalendarInterval`, `StartInterval` |
| `mach_init` | The Mach bootstrap name server | `MachServices` |
| watchdog scripts | Restart a dead daemon | `KeepAlive`, `ThrottleInterval` |

PID 1 also inherits the classic Unix duties: it is the **ancestor of every process** and the **reaper of orphans** (when a parent dies, its children re-parent to PID 1, which must `wait` on them so they don't become zombies). And on iOS it is additionally the **only** thing that spawns user processes — there is no sanctioned `fork`/`exec` from an app, so the process tree is literally a tree rooted at launchd.

## 6.2 A job, declaratively

A job is a property list. Minimum viable example (this is macOS-shaped; iOS plists live in the same places but you cannot add to them):

```xml
<!-- /Library/LaunchDaemons/com.example.indexer.plist -->
<dict>
    <key>Label</key>                 <string>com.example.indexer</string>
    <key>ProgramArguments</key>      <array><string>/usr/local/bin/indexer</string></array>

    <!-- trigger: a Mach service name, i.e. launch on first XPC message -->
    <key>MachServices</key>
    <dict><key>com.example.indexer</key><true/></dict>

    <!-- supervision -->
    <key>KeepAlive</key>
    <dict><key>Crashed</key><true/></dict>
    <key>ThrottleInterval</key>      <integer>10</integer>

    <!-- resource posture -->
    <key>ProcessType</key>           <string>Background</string>
    <key>LowPriorityIO</key>         <true/>
</dict>
```

Read that as three separate declarations, because that is how `launchd` reads it: **what to run**, **when to run it**, **how to treat it**.

### The trigger vocabulary (this *is* the API)

| Key | Fires when | Use for |
|---|---|---|
| `RunAtLoad` | Immediately at load | Last resort. Costs launch time and memory |
| `MachServices` | First XPC/Mach message to the named service | The default for anything with clients |
| `Sockets` | Connection on a socket launchd holds | Network listeners (`inetd` replacement) |
| `WatchPaths` | A path changes | Reacting to config/data changes |
| `QueueDirectories` | A directory becomes non-empty | Work-queue / spool processing |
| `StartInterval` | Every N seconds | Periodic, coalesced by the OS |
| `StartCalendarInterval` | Wall-clock schedule | `cron` replacement |

The discipline a senior engineer should articulate: **`RunAtLoad` is a smell.** Every `RunAtLoad` daemon is boot time spent and memory held whether or not anyone needs it. The architectural win of launchd only materialises if services are demand-triggered.

### The supervision vocabulary

- `KeepAlive: true` — always restart.
- `KeepAlive: {Crashed: true}` — restart only on abnormal exit (clean exits are respected — this is what enables **idle exit**).
- `KeepAlive: {PathState: …}` / `{NetworkState: …}` — alive only while a condition holds.
- `ThrottleInterval` — minimum seconds between spawns, default **10**. Without it, a daemon that crashes instantly would spin the CPU forever. If you ever see a daemon respawning at exactly 10-second intervals in a log, you are looking at this default plus a crash-on-start bug.
- `EnableTransactions` — the daemon tells launchd via `xpc_transaction_begin/end` when it is idle, so launchd can terminate it cleanly. This is how "exit when idle, respawn on demand" becomes safe rather than a race.

## 6.3 Domains and `launchctl`

Jobs are not a flat list. They live in **domains**, which define a job's security and session context:

| Domain | Scope |
|---|---|
| `system` | Root daemons, no user session |
| `user/<uid>` | A user's agents, no GUI |
| `gui/<uid>` | A user's GUI session (macOS) |
| `pid/<pid>` | Job-local — an XPC service bundled inside one app |
| `login/<asid>` | A login session |

`pid/<pid>` is the one that matters to app developers: **an XPC service inside your app bundle is a launchd job in your app's PID domain.** That is the mechanism by which `NSXPCConnection` to your own helper works — you are using exactly the same machinery the OS uses for its daemons, scoped to your process.

```bash
# Modern, domain-aware (prefer these):
launchctl print system                        # everything in the system domain
launchctl print system/com.apple.locationd    # one job: state, PID, last exit, limits
launchctl print gui/501                       # a GUI session's jobs
launchctl kickstart -k system/com.apple.foo   # restart it now (-k = kill first)
launchctl blame system/com.apple.foo          # WHY is this running? (names the trigger)
launchctl bootstrap system /Library/LaunchDaemons/x.plist   # load
launchctl bootout   system/com.example.indexer              # unload
launchctl procinfo <pid>                      # per-process detail

# Legacy, domain-blind, deprecated: launchctl load/unload/start/stop
```

`launchctl blame` is the single most instructive command here, because it makes the on-demand model visible: it answers "which trigger caused this to be alive right now?"

---

# 7. Stage 4 — userland, and how your app actually starts

## 7.1 The daemon cascade

`launchd` brings up the system daemons: `notifyd`, `configd`, `mDNSResponder`, `powerd`, `mediaserverd`, `backboardd` (display/event plumbing), `runningboardd`, and eventually **`SpringBoard`** — the home screen, which is itself just a launchd job. Most of the rest start on demand, triggered by the first thing that asks for them.

## 7.2 Tapping an icon

```
user taps icon
   │
   ├─ SpringBoard  (FrontBoard: which app, which scene, what UI transition)
   │     │
   │     ├─▶ runningboardd       "I need com.acme.app running, foreground,
   │     │                        here is an assertion justifying it"
   │     │     │
   │     │     └─▶ launchd (PID 1)    the only process allowed to spawn
   │     │           │
   │     │           └─ posix_spawn("xpcproxy")
   │     │                 │
   │     │                 ├─ set up the job context: sandbox profile, env,
   │     │                 │  Mach bootstrap port, container paths
   │     │                 └─ execve("/var/containers/.../Acme.app/Acme")
   │     │                       ↑ SAME PID, new image — xpcproxy is gone
   │     │
   │     └─ scene/lifecycle handshake with your app → UIKit lifecycle callbacks
   │
   └─ dyld in your process: map dylibs, bind, run initialisers, then main()
```

Four conclusions that make this worth memorising:

1. **Your parent is `launchd`, not `SpringBoard`.** A spindump showing `launchd → xpcproxy → YourApp` is normal, not evidence of anything odd.
2. **`xpcproxy` exists so launchd stays generic.** It performs per-job setup then `exec`s into the target, replacing itself. Because it `exec`s rather than forks, no extra process lingers.
3. **`runningboardd` (iOS 13+) owns your process's state afterwards**: suspension on background, assertion lifetimes, jetsam priority band. "Why was my app suspended / why did my task get ~30s / why was I killed first?" are all RunningBoard-and-Jetsam questions, not boot questions. → [IOS011](../IOS011/revision.md), [IOS018](../IOS018/revision.md)
4. **The lifecycle callbacks you know are the *tail* of this.** `application(_:didFinishLaunchingWithOptions:)` happens long after the interesting part. Pre-`main` time is dyld + runtime init, which is why [IOS036](../IOS036/revision.md) (launch optimisation) is mostly about dylibs, initialisers and `+load`, not about your `didFinishLaunching`.

---

# 8. Boot modes

| Mode | Code running | Can do | How you get there |
|---|---|---|---|
| **Normal** | full chain | boot iOS | power on |
| **Recovery** | **iBoot** | restore/update via a host; shows the cable screen | button sequence, or failed boot |
| **DFU** | **SecureROM** | accept and verify `iBSS`/`iBEC` from a host; restore from the lowest level | specific button timing; screen stays black |
| **Restore** | restore kernelcache + ramdisk (`rkrn`, `rdsk`) | reformat and write a fresh OS via `asr` | initiated from Recovery/DFU |

The distinction to get right in an interview: **DFU is SecureROM; Recovery is iBoot.** DFU is "lower" and therefore recovers from a corrupt or wrong-version iBoot, which Recovery cannot. Both still verify everything they load — DFU is *not* an unlocked mode, a common misconception. It accepts only Apple-signed, device-personalised images.

Restore flow, briefly: host sends `iBSS` → `iBEC` (both signed and personalised) → restore kernelcache + ramdisk → the ramdisk's `asr` writes the filesystem image → new OS personalised to this ECID with a fresh nonce → normal boot.

---

# 9. What boot leaves behind: the state your app wakes up into

This is where boot architecture stops being trivia and starts explaining bug reports.

## 9.1 Before First Unlock

Data Protection class keys are derived from a hierarchy that mixes the **hardware UID key** (fused into the SEP, never extractable) with the **user passcode**. After a cold boot, the passcode has not been supplied, so the class keys for protected data **are not present in memory**. Apple calls this state BFU — Before First Unlock.

| Class | BFU | After first unlock | After re-lock |
|---|---|---|---|
| `NSFileProtectionComplete` | ❌ | ✅ | ❌ (keys evicted) |
| `...CompleteUnlessOpen` | ❌ to open new | ✅ | already-open files keep working |
| `...CompleteUntilFirstUserAuthentication` | ❌ | ✅ | ✅ (until reboot) |
| `NSFileProtectionNone` | ✅ | ✅ | ✅ |
| Keychain `WhenUnlocked` | ❌ | ✅ | ❌ |
| Keychain `AfterFirstUnlock` (**the default**) | ❌ | ✅ | ✅ |

Concrete failures you will actually debug:

- A silent push or `BGAppRefreshTask` fires after a reboot; your code reads a Keychain token → `errSecInteractionNotAllowed`. The network call then fails with a confusing "unauthorised".
- Core Data / SQLite fails to open its store on a reboot-triggered background launch, because the file is `Complete` class.
- Crash reports cluster suspiciously on recently-restarted devices.

The fix is a design decision, not a workaround: choose the protection class deliberately per item (`AfterFirstUnlock` for things a background task needs; `WhenUnlocked` for genuinely sensitive material), and make background code tolerate "storage unavailable" as a normal state rather than an error. → [IOS046](../IOS046/revision.md)

## 9.2 Everything is already warm

Your app never experiences a cold machine. By the time it launches, the dyld shared cache is mapped, system frameworks' `__TEXT` pages are resident and shared, and the daemons you talk to are running or one message away. This is why "cold launch" in [IOS036](../IOS036/revision.md) means *your* process is cold, not the OS — and why your first launch after install is slower than any later one (page cache, dyld closure, first-run caches).

---

# 10. Failure modes and how to read them

| Symptom | Stage | What is actually happening |
|---|---|---|
| Black screen, host sees a DFU device | Boot ROM | iBoot failed verification or is corrupt |
| Cable/"Recovery" screen | iBoot | kernelcache failed verification, or boot was interrupted/aborted |
| Apple logo, then reboot, repeating | kernel | Early panic — kext matching, root-volume seal, corrupt filesystem |
| Logo with progress bar, forever | kernel/launchd | Root mounted; a critical daemon is failing or migration is running |
| Boots, UI never appears | launchd/userland | `SpringBoard` crash-looping (watch for `ThrottleInterval`'s 10s cadence) |
| "Unable to verify update" during install | signing server | Personalisation failed — no manifest for this ECID + nonce |

Two reading skills worth practising:

**Panic logs.** A kernel panic (Settings → Privacy & Security → Analytics Data → `panic-full-*`) names the panicking thread, the backtrace, and often the kext. An early-boot panic in a driver points to §5's IOKit matching; a `Sandbox`/AMFI message points at code signing.

**The 10-second heartbeat.** A daemon appearing in logs every ~10s is almost always `ThrottleInterval` plus a crash on startup. Recognising that cadence immediately localises the bug to "the daemon dies during init", which is a very different investigation from "the daemon misbehaves".

---

# Where this concept ends

- **Kernel internals past init** — Mach tasks, scheduling, VM internals → [IOS015](../IOS015/revision.md)
- **Mach ports, XPC semantics, privilege separation** → [IOS016](../IOS016/revision.md)
- **The sandbox and container your app lands in** → [IOS017](../IOS017/revision.md)
- **Jetsam, memory pressure, who gets killed** → [IOS018](../IOS018/revision.md)
- **dyld, Mach-O, the shared cache** → [IOS024](../IOS024/revision.md)
- **Launch-time optimisation from `main()` onward** → [IOS036](../IOS036/revision.md)
- **Keychain classes and secure storage** → [IOS046](../IOS046/revision.md)
- **Code signing, entitlements, provisioning** → [IOS047](../IOS047/revision.md)
