# IOS013 — iOS Architecture Layers: Revision

A quick recap, for after you've read [deep-dive.md](./deep-dive.md). If you haven't read that yet, start there — this file is a reminder, not an explanation.

---

## The thing being explained

Your app is a thin layer of code sitting on top of a very tall stack of code that was already on the device before your app was installed.

When you write `Text("Hello")` you don't draw anything. You ask the layer above you to eventually make pixels light up. It asks the next thing down. Several steps later a chip puts voltage across a display panel.

A crash report is that stack, printed out. Learning this concept means being able to read it.

## Why layers exist

Two reasons, and neither is tidiness.

**To hide detail.** Each layer offers a simpler way of asking than the one below. You say "show a list of names." Something turns that into "draw these glyphs here." Something turns *that* into "put these bytes in this buffer." Going down is more precise and more tedious; going up is more convenient and less flexible.

**To allow replacement.** Because you only talk to the layer immediately below, Apple can replace anything deeper without breaking you — and has: the GPU architecture, 32-bit to 64-bit ARM, Apple Silicon, HFS+ to APFS. Your `UITableView` code survived all of it because it never knew what it was standing on.

> The deal: **each layer promises a stable way of being asked, and reserves the right to change how it does the work.**

**The restaurant.** The **waiter** takes your order in your language ("the salmon, no butter") — Cocoa Touch. The **kitchen line** applies heat and plates the dish, and won't accept an order phrased your way — Media. The **pantry and rota** are never seen by a diner but the kitchen can't run one service without them — Core Services. The **building and its locked basement** — Core OS.

Where it breaks, and both breaks matter: you *can* walk into the kitchen (the top three layers are a convention, not a wall), and the basement door is locked **by the building, not by an agreement among staff** (the kernel boundary is hardware).

## The four layers

```
┌────────────────────────────────────────────────────────┐
│ COCOA TOUCH     UIKit · SwiftUI · MapKit               │ ← you write here
├────────────────────────────────────────────────────────┤
│ MEDIA           Core Animation · Core Graphics ·       │
│                 Metal · AVFoundation                   │
├────────────────────────────────────────────────────────┤
│ CORE SERVICES   Foundation · URLSession · Core Data ·  │
│                 GCD                                    │
├────────────────────────────────────────────────────────┤
│ CORE OS         XNU kernel · drivers · security        │
└────────────────────────────────────────────────────────┘
```

**Cocoa Touch** gives you *the idea of an app*: a lifecycle (you're launching, you're backgrounded), an event path (a finger touched glass, so run this button's action), a view system, and a layout engine. It's a translator — you phrase things the way a human would and it converts them for the layer below.

**Media** is anything that becomes pixels or sound. The fact worth remembering: **`UIView` does not draw. `CALayer` does.** Every view owns a layer, and the layer is what appears on screen — which is why `view.layer.cornerRadius` works, and why you've been reaching into this layer for years without noticing. Also here: Core Graphics (CPU drawing, what runs in `draw(_:)`), Metal (the GPU), Core Text, Core Image, AVFoundation.

**Core Services** is the fundamentals with no pixels. **Foundation** is the big one — `String`, `Date`, `URL`, `JSONDecoder`, `FileManager`. A good way to feel where it sits: **Foundation runs on a Linux server with no screen at all.** UIKit doesn't. Also here: URLSession, Core Data, GCD and the Swift Concurrency runtime, Core Location, CloudKit.

**Core OS (Darwin)** is what must exist before any of the above can: processes, threads, virtual memory, a file system, sockets, drivers, security. Names: **Darwin** is the whole foundation; **XNU** is the kernel; **Mach** and **BSD** are its two halves (Mach does memory/threads/messaging, BSD does processes/files/sockets); **`libSystem`** is what your app actually links against to reach it.

## Where the code lives

`import UIKit` does **not** copy UIKit into your app. It's already on the phone, shared by every app, and **dyld** connects your process to it at launch. That's why a 40MB app can use hundreds of megabytes of frameworks.

One copy of UIKit's code is mapped into every running app — a hundred apps don't cost a hundred copies. Apple goes further and pre-links essentially all system frameworks into one file, the **dyld shared cache**, at the time iOS is built. That's much of why launch is fast.

This is also why crash reports name `UIKitCore`, `QuartzCore`, `libdispatch.dylib` — those are the real binaries your code was executing inside.

## The one boundary that is real

**Three of the boundaries are suggestions.** Your app is one process with one address space, and UIKit, SwiftUI, Foundation and Core Animation are all loaded into it and run as your code. So the lines between the top three layers aren't enforced by anything. `view.layer.cornerRadius = 8` reaches two layers down in one line and nothing warns you.

**The fourth is a wall, enforced by the CPU.** The processor has two modes:

- **User mode** — restricted. Can't touch hardware, can't see other processes' memory. Your app *and every framework it uses* runs here.
- **Kernel mode** — unrestricted. Only the kernel.

This isn't a software rule. In user mode the privileged instructions simply fail; there's no way to ask nicely.

**You cross it with a system call.** A special CPU instruction that switches to kernel mode and jumps to a known entry point in the kernel. Three properties: **you don't choose where you land**, **the kernel validates everything and does the work itself**, and **it costs more than a function call** (so performance-sensitive code batches syscalls).

So `try Data(contentsOf: url)` is: Foundation prepares the request → `libSystem` → the special instruction → kernel mode → the kernel checks you're allowed to read that path, reads via a driver, copies bytes into your memory → back to user mode.

**What the wall buys:** **stability** (your crash kills your process, not the phone), **isolation** (you can't read Mail's database — it isn't reachable, not merely forbidden), **control** (every privileged operation passes one door with the kernel standing in it).

**Why iOS says no.** No writing drivers (they run in kernel mode, and iOS allows no third-party kernel extensions). No spawning a long-lived background process (creating processes is a kernel privilege given to one system process). No reading other apps' files. All of it follows from the wall rather than from Apple being awkward.

> **The reformulation worth remembering:** iOS has **one real boundary** — user mode versus kernel mode, enforced by hardware, crossed only through system calls — and **one organising convention**, the division of the user-mode code into Cocoa Touch, Media and Core Services.

## One tap, all the way down and back

1. **Hardware** — a finger changes capacitance; the touch controller reports a coordinate.
2. **Core OS** — a driver in the kernel turns that into a touch event.
3. **A system process** decides which app gets it (the frontmost one).
4. **Into your process** by inter-process messaging; your idle app wakes up.
5. **Cocoa Touch** — the main thread's run loop receives the event.
6. **Cocoa Touch** — hit testing walks your view hierarchy to find the deepest view under that point.
7. **Your code** — the button's action runs; you set a label's text.
8. **Cocoa Touch** — layout: the label may need a new size, so UIKit recalculates positions.
9. **Media** — the new geometry goes onto the `CALayer`; Core Animation **commits** the changed layer tree and sends it to the **render server**, a *different process*.
10. **Media / Core OS** — the render server issues GPU commands via Metal, through the GPU driver in kernel mode; the GPU composites.
11. **Hardware** — the image goes to the display at the next refresh.

Two things to carry from that: **compositing happens in another process**, which is why animations stay smooth while your app is briefly busy — and the whole round trip crossed the kernel wall four times and must fit in ~16ms.

## Reading a stack trace

Read **bottom to top** — the bottom is where execution started, the top is where it is now.

```
11  libsystem_kernel.dylib   mach_msg2_trap             ← Core OS: idle, waiting
10  libdispatch.dylib        _dispatch_main_queue_drain ← Core Services: main queue
9   UIKitCore                -[UIApplication _run]      ← Cocoa Touch: run loop
8   QuartzCore               CA::Layer::layout_if_needed← Media: Core Animation
7   UIKitCore                -[UIView layoutSubviews]   ← Cocoa Touch: layout
6   SwiftUI                  ViewRendering.render       ← Cocoa Touch
5   MyApp                    ProfileView.body.getter    ← your code
4   MyApp                    ProfileViewModel.load()    ← your code — the suspect
3   libswiftCore.dylib       swift_unexpectedError      ← a fatal Swift error
2–0 abort / pthread_kill                                ← the mechanics of crashing
```

**The skill: find the highest frame that belongs to you — that's usually the suspect.** Above it is the system reacting; below it is the system's normal path to reach you.

Two other shapes:

- **Parked in the kernel** (`__ulock_wait` under `_dispatch_semaphore_wait_slow` under your code) — the frames are in Core OS but the cause is yours. *The layer where you crash is often not the layer where you erred.*
- **No frames of yours at all** (a UIKit exception during a table view update) — almost never a UIKit bug. It's UIKit detecting that *you* put it in an impossible state earlier. Read the exception message, not the frames.

## Where the tidy diagram lies

- **A layer doesn't only call the one below.** `UIView` uses `CALayer` (Media), `NSArray` (Core Services), and kernel timing calls — three layers down from one class.
- **Layers aren't separate bodies of code.** `CoreFoundation` is filed under Core Services but nearly everything depends on it. Which layer a framework "is in" is a teaching label, not a property of the file.
- **Only one boundary is enforced** — the kernel one.

It's still the right *mental* model: data mostly does flow that way, the vocabulary genuinely does get more human going up, and "which altitude is this?" is nearly always the right first question. A model being a simplification isn't the same as being wrong — just know which parts are the simplification.

## See it for yourself

```
(lldb) e view.layer            # the CALayer behind a UIView
(lldb) image list              # every binary mapped into your process = the stack
```

```bash
# What UIKit itself depends on — three layers, from one framework
otool -L <iPhoneOS.sdk>/System/Library/Frameworks/UIKit.framework/UIKit
```

Then profile with the Time Profiler and look at the call tree: your functions inside UIKit functions inside run-loop functions inside kernel calls. Same structure as a crash report, but for working code.

## Quick answers

- **Why layers?** To hide detail, and to let Apple replace what's underneath without breaking your app.
- **What are they?** Cocoa Touch (the idea of an app) → Media (pixels and sound) → Core Services (fundamentals, no pixels) → Core OS (the machine).
- **Does `UIView` draw?** No. `CALayer` does. Views add touch handling, layout and a nicer API.
- **Where does UIKit live?** On the device, shared by every app, pre-linked into the dyld shared cache; dyld connects it to your process at launch.
- **How many boundaries are enforced?** One: user mode versus kernel mode, by the CPU. The rest is convention.
- **How do you reach the kernel?** A system call. You don't pick where you land, the kernel validates and does the work, and it costs more than a function call.
- **Why can't I write a driver / spawn a background process / read another app's files?** All three are kernel-mode privileges on the other side of the wall.
- **What's the first question when something breaks?** Which altitude is this happening at?
