# IOS014 — iOS Boot Process and launchd

> Depth: [deep-dive.md](./deep-dive.md) · Platform internals: [advanced-reference.md](./advanced-reference.md) · Questions: [interview-questions.md](./interview-questions.md)
>
> Zooms out: the layer map → [IOS013](../IOS013/revision.md) · Zooms in: XNU and Mach → [IOS015](../IOS015/revision.md) · Mach ports and XPC → [IOS016](../IOS016/revision.md) · process lifecycle and sandbox → [IOS017](../IOS017/revision.md)

---

## Simple Definition

Booting an iPhone is **two different problems solved by two different mechanisms**, and almost every candidate blurs them together.

```
PROBLEM 1: "only Apple's code may run"        →  solved by a SIGNATURE CHAIN
┌──────────┐    ┌───────┐    ┌─────────────┐    ┌─────────┐
│ Boot ROM │───▶│ iBoot │───▶│ kernelcache │───▶│ launchd │
│ (silicon)│    │(flash)│    │   (XNU)     │    │ (PID 1) │
└──────────┘    └───────┘    └─────────────┘    └─────────┘
  verifies ───────▶ verifies ──────▶ verifies ─────▶ (now in user space)
  Each stage cryptographically verifies the next BEFORE executing it.

PROBLEM 2: "~200 system services must come up, in some order, fast"
                                                 →  solved by LAUNCHD + DEMAND
                              ┌──────────────── launchd (PID 1) ───────────────┐
                              │ owns every Mach port and socket in advance,     │
                              │ spawns a daemon only when someone talks to it   │
                              └─────────────────────────────────────────────────┘
```

The one sentence that makes this concept worth knowing:

> **The boot chain is about *trust* — each stage is the only thing that can vouch for the next; `launchd` is about *dependency inversion* — it replaces "start things in the right order" with "hold the mailbox and start things on first message".**

Everything else is detail hanging off those two ideas.

## Why It Exists

### Why a signature chain

An iPhone is a computer you hand to an adversary. The attacker owns the hardware, can desolder the flash, can rewrite it. So the question is not "how do we stop code modification?" — you cannot — it is:

> **If every byte of writable storage is attacker-controlled, how can the device still refuse to run modified code?**

The answer is that **exactly one thing must be unwritable**, and everything else is verified transitively from it. That one thing is the **Boot ROM**: mask ROM, burned at the fab, physically immutable, containing the hash of Apple's Root CA public key. It is the *root of trust*. From there, trust is extended one stage at a time: ROM verifies iBoot, iBoot verifies the kernelcache, the kernel verifies everything else (code signing, trust cache, AMFI).

Three distinct properties are being bought, and naming them separately is what sounds senior:

| Property | Mechanism | Attack it defeats |
|---|---|---|
| **Authenticity** | RSA/ECDSA signature chained to Apple Root CA | Running your own bootloader or kernel |
| **Anti-downgrade** | Image4 manifest pins `ChipID`, `BoardID`, **`ECID`** (per-device serial) | Flashing a genuinely-Apple-signed *old* iOS with a known hole |
| **Anti-replay** | **Nonce** (`APNonce`) mixed into the manifest, regenerated per boot/restore | Replaying a signature blob you captured earlier |

Anti-downgrade and anti-replay are the parts people miss. A signature alone would let you install iOS 12 on an iOS 18 device forever.

### Why launchd

The pre-2005 Unix answer was `init` + shell scripts ordered by number, plus `inetd` for network services, `cron` for timers, `mach_init` for Mach services, `watchdog` for restarts. Five mechanisms, and the ordering was hand-maintained and serial — service 30 waited for service 29 even when unrelated.

On a phone this fails on all three axes that matter: **launch time** (serial startup), **memory** (every daemon resident even if never used), and **battery** (daemons polling for work).

`launchd` replaces all five with one idea, stated below.

## The one mental model: launchd holds the mailbox

> **`launchd` registers the service's Mach port and listening socket *for* the daemon, before the daemon exists. A client can therefore send a message to a service that is not running. That first message is what causes it to run.**

```
   Client                 launchd (PID 1)              locationd
     │                         │                       (not running)
     │  look up                │
     │  "com.apple.locationd"  │   launchd already owns
     ├────────────────────────▶│   the receive right ──────┐
     │◀───── send right ───────┤                           │
     │                         │                           │
     │  xpc_connection_send    │                           │
     ├────────────────────────▶│  message queued on port   │
     │                         ├── posix_spawn ───────────▶│ ● starts
     │                         │  hand over receive right  │
     │◀──────────── reply ─────┴───────────────────────────┤
```

Why this single trick solves everything:

- **Ordering disappears.** You never "start locationd before the app". The app's first request *is* the start signal. No dependency graph to maintain.
- **Parallelism is free.** Independent daemons start concurrently because nothing waits on an ordering number.
- **No lost messages, no races.** The port exists from boot, so there is no "service not up yet, retry" loop anywhere in the OS.
- **Memory is reclaimed.** A daemon that handled its work can exit; launchd still owns the port and will respawn it on the next message. Idle-exit, not idle-resident.
- **One restart policy.** `KeepAlive` replaces every daemon's bespoke "am I still alive" logic.

**Analogy.** `launchd` is a **hotel switchboard operator**. Guests dial "room service" at 3am. Room service staff are not standing in the kitchen all night waiting; the operator answers, takes the request, *wakes the right person*, and connects the call. The caller never knows whether anyone was on duty when they dialled.

Where the analogy breaks — and the break is the technically interesting part:

- A real operator **relays** the whole conversation. `launchd` does **not**: it hands the caller a direct send right and then steps out. After the handshake, client and daemon talk with zero `launchd` involvement, which is why `launchd` is not a throughput bottleneck. (Contrast with a proxy/broker design, which would be.)
- The operator cannot **recreate a staff member who quit mid-shift**. `launchd` can — it keeps the receive right, so a crashed daemon is respawned and the client's *next* message still lands. (Its in-flight connection does break; XPC surfaces that as an interruption your handler must deal with.)

## Boot Stages — the four-line version

| # | Stage | Lives in | Job | Verifies |
|---|---|---|---|---|
| 1 | **Boot ROM** (SecureROM) | Immutable mask ROM on the SoC | Minimal SoC init, bring up DRAM, find and load next stage | iBoot (via Apple Root CA hash in ROM) |
| 2 | **iBoot** | NAND/NOR flash | Full hardware init, display, USB, read APFS, build device tree + boot args, lock down kernel memory protections | the kernelcache |
| 3 | **kernelcache** (XNU + kexts) | Sealed system volume | Mach then BSD init, mount root snapshot, start PID 1 | all later code, via code signing / trust cache / AMFI |
| 4 | **launchd** | `/sbin/launchd`, PID 1 | Become the ancestor of every process; bring up daemons on demand; `SpringBoard`, then apps | — (delegates to the kernel) |

Older devices (pre-A9-ish, when there was a separate NOR) insert **LLB** (Low Level Bootloader) between ROM and iBoot — the ROM was small, so a first-stage loader in flash did the heavy lifting. Modern SoCs load iBoot directly. Say this only if asked; it's a dated detail.

In parallel, the **Secure Enclave (SEP)** runs its *own* independent boot chain: its own boot ROM, its own signed `sepOS`, its own Image4 images. The Application Processor cannot inspect or alter it. That independence is the entire reason Touch ID/Face ID data and your Keychain keys survive a fully compromised kernel.

## launchd — the five things to remember

1. **It is the only process creator.** `fork`/`exec` from your app is effectively unavailable on iOS (sandbox + no signed child), so **every** process traces back to PID 1. Your app's parent is `launchd`, not `SpringBoard`.
2. **Jobs are declarative plists**, not scripts: `/System/Library/LaunchDaemons` (system-wide, run as root at boot) and `/System/Library/LaunchAgents` (per-user context — mostly a macOS concern). iOS does **not** let third parties install launchd jobs.
3. **Launch triggers** are the whole API surface: `RunAtLoad`, `MachServices`, `Sockets`, `WatchPaths`, `StartInterval`, `StartCalendarInterval`, `QueueDirectories`. Almost everything should be on-demand, not `RunAtLoad`.
4. **`KeepAlive`** is the supervision policy (always, on crash only, while a path exists, while network is up) and `ThrottleInterval` (default 10s) stops a crash loop from burning the battery.
5. **Domains.** Jobs live in a labelled domain — `system`, `user/501`, `gui/501`, `pid/1234`. Modern tooling is domain-aware: `launchctl print system/com.apple.foo`, `launchctl kickstart -k`, `launchctl blame`. The old `load`/`unload` verbs are deprecated and domain-blind.

## How an app actually launches (the part interviews reward)

Tapping an icon does **not** make `SpringBoard` your parent:

```
user taps icon
   └▶ SpringBoard (the UI; FrontBoard logic)
        └▶ asks runningboardd  (iOS 13+: process-state & assertion broker)
             └▶ asks launchd   (PID 1 — the only thing allowed to spawn)
                  └▶ posix_spawn of xpcproxy
                       └▶ xpcproxy sets up the job context,
                          then execve()s YOUR binary — PID is reused,
                          so your process's parent is launchd
```

Two consequences worth stating out loud:

- **`xpcproxy`** is a stub that exists so `launchd` doesn't have to carry per-app setup; it `exec`s *into* your binary, replacing itself. Same PID, different image — which is why you see it in spindumps but never in your own process list.
- **`runningboardd`** owns everything about your process's *state* after that: suspension, expiry of background assertions, jetsam priority band. "Why did my background task get 30 seconds?" is a RunningBoard question, not a `launchd` one. → [IOS011](../IOS011/revision.md), [IOS018](../IOS018/revision.md)

## Before First Unlock (BFU) — the boot fact with daily consequences

The device finishes booting into a state where the user has **not yet entered the passcode since power-on**. The passcode is an input to the key hierarchy, so the class keys for protected data **do not exist in memory yet**.

| Protection class | Available BFU? | Typical use |
|---|---|---|
| Complete (`NSFileProtectionComplete`) | ❌ | Default for app data |
| Complete Unless Open | ❌ (can keep an already-open file) | Downloads in progress |
| Complete Until First Auth (`...UntilFirstUserAuthentication`) | ❌ until first unlock, then ✅ until reboot | **Keychain default**, most daemon data |
| None (`NSFileProtectionNone`) | ✅ | Non-sensitive caches |

So, after a reboot and before the first unlock: your app **cannot** read its own Keychain items or protected files, a silent push or background fetch that writes to protected storage will fail, and Core Data stores may refuse to open. This is a boot-architecture consequence, not a bug — and "we got crash reports only from freshly-rebooted devices" is a classic senior debugging story. → [IOS046](../IOS046/revision.md)

## When it matters / when it doesn't

**You will actually use this knowledge when:**
- Diagnosing BFU-only failures (as above) and reboot-only launch crashes.
- Explaining launch time: pre-`main` work, dyld, and the fact that the OS was already warm → [IOS036](../IOS036/revision.md).
- Reasoning about XPC service availability, respawn and connection interruption → [IOS016](../IOS016/revision.md).
- Explaining *why* you cannot ship a daemon on iOS, and what the sanctioned substitutes are (`BGTaskScheduler`, push, extensions) → [IOS011](../IOS011/revision.md).
- Arguing about security posture with a client: what jailbreak does and does not break, why keys in the SEP survive it.

**You cannot use it to:** install a launchd job, run code before your app is launched, keep a process alive outside RunningBoard's rules, or set boot args on a production device. Being clear about the *impossible* is as valuable as knowing the mechanism.

## Rapid-fire recall

- **Root of trust** = Boot ROM, immutable, holds Apple Root CA key hash.
- **Chain** = Boot ROM → (LLB on old devices) → iBoot → kernelcache → launchd.
- **Image4 (IMG4)** = `IM4P` payload + `IM4M` manifest + `IM4R` restore info; successor to IMG3.
- **Personalisation** = manifest bound to `ECID` + nonce ⇒ no downgrade, no replay. The server-side signing step is the *APTicket*.
- **DFU** = you are in **SecureROM** (lowest, can restore anything signed). **Recovery** = you are in **iBoot**.
- **SEP** boots independently, its own ROM and OS; AP cannot override it.
- **launchd is PID 1**, the sole spawner, ancestor of everything, replaces init + inetd + cron + mach_init + watchdog.
- **Core trick** = launchd owns the port/socket first ⇒ on-demand launch ⇒ ordering, races and idle memory all disappear.
- **App launch path** = SpringBoard → runningboardd → launchd → xpcproxy → `exec` your binary.
- **`checkm8`** = a SecureROM bug (A5–A11). Unpatchable in software *because* the root of trust is ROM — the strength and the risk are the same property.
