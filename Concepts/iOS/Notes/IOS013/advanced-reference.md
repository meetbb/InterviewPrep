# IOS013 — iOS Architecture Layers: Advanced Reference

Where the deep dive explains how the layers work, this file explains **how the layering is actually realised on disk and at runtime** — what a framework physically is, how the dyld shared cache changes the picture, how the same stack serves five OSes and two CPU architectures, and which parts of the model are contractual versus observed.

It also marks the boundaries with [IOS014](../IOS014/revision.md) (boot, `launchd`) and [IOS015](../IOS015/revision.md) (XNU internals), which this concept maps but does not enter.

---

## 1. What a "layer" physically is

A layer is not a thing. It is a **label applied to a set of Mach-O dynamic libraries**, and understanding the physical reality dissolves most confusion about the model.

### 1.1 Mach-O and frameworks

```
UIKit.framework/
├── UIKit                  ← a Mach-O dylib: load commands, segments, symbol table
├── Headers/               ← (on disk in the SDK; not on device)
├── Modules/               ← Swift/Clang module maps
└── Info.plist
```

Each framework is a **dylib** with:
- **Load commands** naming its own dependencies (`LC_LOAD_DYLIB` entries), which is the *real* dependency graph;
- **Segments** — `__TEXT` (read-only, executable, shareable, clean pages), `__DATA` (writable, dirty, per-process), `__LINKEDIT` (symbol/relocation tables);
- An install name (`@rpath/...` or an absolute system path) used at link time.

The usable consequence: **you can read the real layering instead of trusting the diagram.**

```bash
# What does UIKit actually depend on?
otool -L /path/to/SDK/System/Library/Frameworks/UIKit.framework/UIKit

# What's loaded in a running app, and from where?
(lldb) image list
# Lazy/dynamic loading and dyld decisions:
DYLD_PRINT_LIBRARIES=1 DYLD_PRINT_STATISTICS=1 ./YourApp
```

Do this once and you will see `UIKit` pulling in `QuartzCore` (Media), `Foundation` and `CoreFoundation` (Core Services), `libobjc`, `libdispatch` and `libsystem_*` (Core OS) — four "layers" in one library's direct dependencies. That is the empirical proof that the four-layer stack is pedagogy.

### 1.2 The dyld shared cache

On device, the system frameworks are **not** separate files you can inspect in the normal way. At OS build time Apple pre-links essentially every system dylib into one enormous file: the **dyld shared cache** (`/System/Library/Caches/com.apple.dyld/` historically; on modern iOS it is part of the sealed system volume).

Why it exists — four reasons, each a real cost it removes:

1. **Symbol binding is pre-computed.** Resolving UIKit's thousands of external symbols at every launch would dominate startup. In the cache, the work is already done.
2. **`__TEXT` pages are shared across every process.** One copy of UIKit's code is mapped into every app simultaneously. On a 4 GB device with a dozen live processes, this is the difference between viable and not.
3. **Pages are clean and file-backed**, therefore evictable under pressure and never counted against your dirty footprint (the §1.4 `mmap` principle from the deep dive, applied system-wide).
4. **Locality.** Related code is laid out together, reducing page faults during launch.

Three consequences that show up in real work:

- **Your own dynamic frameworks are not in the cache**, so each embedded dylib adds measurable launch cost (dyld must map it, bind its symbols, run its initialisers). This is the mechanical reason the standard advice is to **prefer static linking or merge your dynamic frameworks** — and why an app with 40 embedded dylibs has a slow cold start that no amount of Swift optimisation fixes.
- **Pre-main time is real and measurable.** `DYLD_PRINT_STATISTICS=1` splits it: dylib loading, rebase/binding, ObjC setup, initialisers. Work in a `+load` method or a C++ static constructor happens *before* `main`, where you cannot profile it with ordinary tools and cannot defer it.
- **You cannot swizzle or inspect system frameworks on device as if they were ordinary files.** The cache is signed and the system volume is sealed.

### 1.3 Where things actually live

| Path | Contents |
|---|---|
| `/System/Library/Frameworks/` | Public frameworks (`UIKit`, `Foundation`, `AVFoundation`) |
| `/System/Library/PrivateFrameworks/` | Private ones (`BackBoardServices`, `PlugInKit`, `SpringBoardServices`) — not for App Store use |
| `/usr/lib/system/` | `libsystem_*`: `libsystem_kernel` (syscall stubs), `libsystem_malloc`, `libdispatch`, `libsystem_c` |
| `/usr/lib/libobjc.A.dylib` | The Objective-C runtime |
| `/usr/lib/swift/` | Swift runtime and standard library (back-deployed pre-iOS 12, now in-OS) |

The split between `Frameworks` and `PrivateFrameworks` is the enforced part of "layering" in practice: App Store review and, increasingly, runtime checks reject private framework use. `PlugInKit` from [IOS006](../IOS006/revision.md) lives here — you depend on its *behaviour* through `NSExtension`, never on its symbols.

---

## 2. The runtime architecture nobody draws

Apple's layer diagram shows your app. It omits that **your app is a minority shareholder in its own user interface.** The processes that matter:

| Process | Responsibility |
|---|---|
| **`launchd`** (PID 1) | Starts and supervises everything; owns all service lifecycles → [IOS014](../IOS014/revision.md) |
| **`SpringBoard`** | The home screen, app launching, the shell. The "UI" you think of as iOS |
| **`backboardd`** | **The render server** and event routing — composites every app's layers, delivers HID events |
| **`RunningBoard`** | Process assertions: why a process may live, at what priority (the modern lifecycle authority) |
| **`nsurlsessiond`** | Performs background `URLSession` transfers independent of your process ([IOS006](../IOS006/revision.md) §4.2) |
| **`pkd`** | PlugInKit — extension discovery, matching and launch ([IOS006](../IOS006/revision.md)) |
| **`mediaserverd`** | Audio/video decode and routing, outside your address space |
| **`securityd` / `keybagd`** | Keychain, key hierarchy, protection classes |
| **`containermanagerd`** | Data containers, App Group grants |
| **`dasd`** (DuetActivityScheduler) | Decides *when* discretionary background work runs ([IOS011](../IOS011/revision.md)) |
| **`jetsam`** (in kernel) | Memory-pressure and high-water-mark termination |

The architectural insight to voice: **iOS is better described as a constellation of cooperating daemons than as a stack of libraries.** The "layers" model describes the *API surface you compile against*; the daemon model describes *who actually does the work at runtime*. Senior work — performance, lifecycle, extensions, background execution — happens almost entirely in the second model.

Three recurring facts fall out of it:

- **Animation surviving a hung app** = `backboardd` owns animation.
- **Background uploads surviving extension death** = `nsurlsessiond` owns transfers.
- **"My background task never ran"** = `dasd` decided otherwise, and that is not your call.

Each is the same shape: a capability was deliberately moved out of your process so the system could manage it globally.

---

## 3. Execution sequence: app launch through the layers

This is the sequence that most directly exercises the whole stack, and it hands off to [IOS014](../IOS014/revision.md) at the top.

```
 1. SpringBoard receives the tap, asks launchd/RunningBoard to start your app
 2. launchd → posix_spawn → kernel creates a Mach task + BSD process     [Core OS]
       • address space, main thread, sandbox profile from entitlements
 3. dyld starts (it is the Mach-O's LC_LOAD_DYLINKER)                      [Core OS]
       • maps the shared cache (already pre-linked)
       • maps YOUR dylibs; rebase + bind their symbols      ← your cost lives here
       • runs ObjC +load and C++ static initialisers         ← and here
 4. ObjC runtime registers classes, fixes up categories, realises metadata
 5. main() → UIApplicationMain
 6. UIApplication created; Info.plist read; principal/delegate instantiated
 7. Main run loop created and started                                 [Core Services]
 8. Scene connects; UIWindow and root VC created                       [Cocoa Touch]
 9. First layout + display pass; CA transaction commits                [Media]
10. Layer tree → IPC → backboardd composites → first frame visible
11. RunningBoard assertion keeps you foreground-alive
```

Steps 3–4 are **pre-main** and are where launch-time regressions hide. Steps 8–10 are **post-main** and are where most people look first. A launch that is slow before `main` is a *linking and initialiser* problem — fewer dynamic frameworks, no `+load`, no eager static constructors — and no amount of lazy-loading your view controllers will touch it.

---

## 4. One stack, five OSes, two architectures

The layering's real payoff is portability, and knowing where the seams are is a strong senior signal.

### 4.1 Across Apple platforms

| | Shared | Differs |
|---|---|---|
| iOS / iPadOS | Darwin, Core Services, Media | iPadOS adds multitasking/pointer behaviours |
| macOS | Darwin, Core Services, Media | **AppKit** instead of UIKit; Catalyst bridges UIKit onto macOS |
| watchOS | Darwin, Core Services, (reduced) Media | WatchKit then SwiftUI-first; far tighter budgets |
| tvOS | Darwin, Core Services, Media, most of UIKit | **Focus engine** instead of touch |
| visionOS | Darwin, Core Services, Media | RealityKit; 3D compositing; UIKit/SwiftUI adapted |

The pattern: **the bottom two layers are nearly identical everywhere; divergence is concentrated in the top layer**, exactly where input and display differ. That is the layering doing its job — and it is why SwiftUI was strategically important to Apple, since it moves more of the top layer into shared, declarative description.

### 4.2 Across CPU architectures

Historically ARMv7 (32-bit) → ARM64 → ARM64e; plus x86_64 for the simulator and Apple Silicon Macs running iOS apps natively.

Two details worth having:

- **ARM64e and pointer authentication (PAC).** ARM64e signs pointers (return addresses, function pointers, some data pointers) with a key in a register and verifies them before use, so an attacker who overwrites a return address cannot produce a valid signature. It is a hardware mitigation in the Core OS layer that silently hardens every layer above. The practical consequence: **unusual pointer tricks and some older `objc_msgSend` hacks crash on ARM64e**, and crash reports may show PAC failures.
- **The simulator is a different binary target, not an emulator.** It compiles your code for the host architecture against simulator SDK frameworks running on macOS's Darwin. Therefore it has **macOS's memory behaviour, no jetsam limits, a different keychain and no real sandbox pressure** — which is exactly why extension memory ceilings ([IOS006](../IOS006/revision.md) §3) and App Group entitlement failures reproduce only on device. "Works in the simulator" is weak evidence for anything in the bottom two layers.

---

## 5. Public contract versus implementation detail

The division that separates engineers who ship durable code from those who ship code that breaks every September.

**Contractual — build on these:**
- Framework APIs with public headers and documentation, and their documented threading requirements.
- The **existence** of a render server / out-of-process compositing (Apple documents that animations are performed outside your process).
- `CALayer` model-versus-presentation semantics; the layout → display → commit ordering within a transaction.
- Run loop modes and observer activity stages; GCD queue/QoS semantics and priority inversion resolution.
- POSIX, `libdispatch`, `os_log`/`os_signpost`, `Security.framework`.
- The user/kernel boundary, the sandbox, code signing and entitlement enforcement.

**Implementation detail — observe, never depend on:**
- **Which daemon does what, and its name.** `backboardd`'s role has shifted across releases; `RunningBoard` is comparatively recent. Describe the *function* confidently; hedge the *process name*.
- **The dyld shared cache's location and format.** Changed repeatedly, now sealed.
- **GCD's pool size** (the oft-quoted 64 is a historical default, not a promise) and the exact thread the system runs your block on.
- **Whether a given view is layer-backed in a particular way**, `shouldRasterize` cache behaviour, and when exactly offscreen passes are triggered — these have changed with GPU generations.
- **Private frameworks** and any symbol not in a public header.
- **Jetsam limits** and extension memory ceilings as numbers (see [IOS006](../IOS006/revision.md)).
- **`objc_msgSend` internals, tagged pointers, ISA packing** — fascinating, version-specific, and not a foundation for shipping code.
- **Core Foundation's internal object layouts** — toll-free bridging is contractual for the documented type pairs; the layouts themselves are not.

Stating the split out loud is itself the senior behaviour. "Animations run in a separate process — on current iOS that's `backboardd`, though the process name isn't contractual" is a materially better answer than either naming it with false certainty or not knowing it exists.

---

## 6. Version landmarks that reshaped the stack

| Release | Change, and which layer it moved |
|---|---|
| iPhone OS 2 | SDK opens the stack to third parties at all |
| iOS 4 | **GCD** and blocks (Core Services): concurrency becomes a system-scheduled resource. Limited multitasking |
| iOS 7 | Full-screen UI redesign; **TextKit**, dynamic behaviours; `NSURLSession` replaces `NSURLConnection` |
| iOS 8 | **App extensions + App Groups** (Cocoa Touch/Core OS): the first break in strict app isolation ([IOS006](../IOS006/revision.md)). **Metal** (Media) and **Swift** |
| iOS 9 | Metal on macOS; app thinning/bitcode; `canOpenURL` restrictions |
| iOS 10 | OpenGL ES **deprecated** in favour of Metal; `UserNotifications` framework |
| iOS 11 | **APFS** becomes the file system (Core OS): copy-on-write clones, snapshots, atomic operations |
| iOS 12 | Swift runtime moves **into the OS** — binaries shrink, launch improves; Network.framework |
| iOS 13 | **SwiftUI** and Combine (new top-layer paradigm); **scene-based lifecycle** replaces the single-window app model; dark mode |
| iOS 14 | **WidgetKit** replaces Today extensions: from "a running process" to "a timeline the system renders" |
| iOS 15 | `async`/`await` + structured concurrency (Core Services): a **cooperative** thread pool with non-blocking semantics, addressing GCD's thread explosion at the language level |
| iOS 16 | Live Activities; Lock Screen widgets; Swift Charts |
| iOS 17 | Interactive widgets via **App Intents**; Observation framework replaces much of Combine's UI role |
| iOS 18+ | App Intents as the universal capability-exposure mechanism; Controls as a widget family; on-device model integration |

Read vertically, there are **two long arcs** worth naming in an interview:

1. **Scheduling authority moves from the app to the system.** Threads → GCD → `BGTaskScheduler`/`dasd` → WidgetKit timelines → App Intents. Each step takes a decision away from you and gives it to something with a global view of battery, thermals and user behaviour. You lose control; the platform gains the ability to keep a phone alive all day. Every "why can't I just run code in the background?" question is this arc.
2. **Description replaces imperative control.** `drawRect:` → `CALayer` properties → declarative SwiftUI views → declarative widget timelines → declarative intents. You increasingly *describe* what should be true and let the system decide when and how to realise it, which is also what makes the same description work on a watch, a TV and a headset.

---

## 7. Reasoned trade-off summary

| Situation | Correct altitude | Why |
|---|---|---|
| Standard list/form/navigation UI | Cocoa Touch (UIKit/SwiftUI) | Free accessibility, Dynamic Type, dark mode, new-device adaptation |
| Custom visual effect, moderate complexity | Media via `CALayer` properties | Compositor-side, cheap, GPU-accelerated without your own pipeline |
| Complex vector/text rendering in one view | Media via Core Graphics | Beats hundreds of layers; accept the CPU bitmap cost knowingly |
| Sustained 120 fps, shaders, game | Media via Metal | Nothing above exposes the pipeline control you need |
| Professional audio with hard latency bounds | Media via Core Audio render callbacks | The only place a real-time deadline can be honoured |
| Concurrency | Core Services (Swift Concurrency, else GCD) | System-wide scheduling, QoS, inversion handling — do not create threads |
| Large read-only assets under memory pressure | Core OS via `mmap` | Clean, evictable pages instead of dirty footprint; no upper API expresses this |
| Custom network protocol | Core Services via `Network.framework` | Modern TLS/TCP/UDP with system integration; raw sockets only if it truly can't express it |
| High-resolution timing/measurement | Core OS via `mach_absolute_time`, `os_signpost` | Monotonic, cheap, and signposts integrate with Instruments |
| "Make it faster" with no measurement | **none — profile first** | Most descents are premature, and the wrong-altitude fix is the commonest wasted effort in iOS work |
