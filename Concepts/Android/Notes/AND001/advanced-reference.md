# AND001 — Android Application Lifecycle (Advanced / Platform Reference)

> Concept_ID: AND001 | Quick revision: [revision.md](./revision.md) | Core depth: [deep-dive.md](./deep-dive.md)

This document is for **Technical Lead / Architect / platform-engineering**-level preparation: AOSP internals, Linux process mechanics, and senior interview scenarios that go beyond what a typical app-level senior engineer needs day to day. Everything here is **implementation detail**, not documented public API contract, unless explicitly marked otherwise — treat it as "how it actually works," useful for debugging and architecture discussions, not as guarantees to code against.

---

## Table of Contents

1. AOSP Internals
2. Linux and Android Process Management
3. Framework Implementation Details
4. Advanced Architecture Considerations
5. Performance and Reliability at the Platform Level
6. Advanced Interview Scenarios
7. Misconceptions Worth Re-Testing
8. Authoritative References

---

## Section 1: AOSP Internals

### Zygote

`zygote` is a process started early at boot that preloads core framework classes, common resources, and the ART runtime itself. When a new app process is needed, `ActivityManagerService` requests a `fork()` from zygote rather than booting a VM from scratch. The forked child inherits zygote's preloaded memory pages via **copy-on-write** — pages are only duplicated when a process actually writes to them — which is why app launch is dramatically faster than a cold VM boot would be.

### System Server and Core Services

The **System Server** process hosts most core system services as threads/objects within one process, including `ActivityManagerService`, `ActivityTaskManagerService`, `WindowManagerService`, and `PackageManagerService`. These services coordinate via in-process calls with each other, and via **Binder IPC** with every app process.

### Binder IPC's Role in the Lifecycle

Every lifecycle instruction your app receives from the system ("resume this Activity," "trim your memory") arrives as a Binder transaction crossing the process boundary from the System Server into your app's `ActivityThread`. Binder is also how your app process reports back ("I've resumed," "I'm about to stop") — the lifecycle is fundamentally a **two-way Binder conversation**, not a one-directional push.

---

## Section 2: Linux and Android Process Management

### Process Creation at the Linux Level

Each app process is a genuine Linux process. After the zygote `fork()`, the child process **specializes**: it's assigned a unique Linux UID/GID (the basis of Android's per-app sandboxing), has SELinux policy applied, and loads the app's actual code and resources.

### UID-Based Sandboxing

Each installed app normally gets its own Linux UID, which the kernel uses to enforce file-system permissions and process isolation — this is the foundation of "one app cannot read another app's private files" at the OS level, independent of any Android-specific permission check layered on top.

### `oom_adj` / `oom_score_adj` and the Low Memory Killer

Android's process importance levels (foreground/visible/service/cached) map onto Linux-level **`oom_score_adj`** values that the kernel's out-of-memory killer (and historically, Android's own Low Memory Killer Daemon, LMKD) uses to decide which process to sacrifice first under memory pressure. Lower `oom_adj`/`oom_score_adj` values are harder to kill (foreground), higher values are killed first (cached, LRU order). `ActivityManagerService` continuously recalculates and pushes these values as process importance changes.

*(LMKD internals and the Low Memory Killer Daemon in depth are the dedicated scope of a separate concept — see AND019 in the OS Internals category. This section covers only what's directly relevant to understanding why AND001's "process can be killed without warning" claim is true at the kernel level.)*

### Why "No Guaranteed Callback" Is Actually True

A kernel-level or LMKD-level kill is not a cooperative shutdown — it is closer to sending `SIGKILL` to the process. There is no mechanism for the dying process to run arbitrary Dalvik/ART code (like an `onDestroy()` callback) in response to its own `SIGKILL`, which is precisely why the Android framework cannot and does not promise one.

---

## Section 3: Framework Implementation Details

- **`ActivityThread`**: the main-thread entry point for a process's components; receives Binder calls from the System Server and dispatches lifecycle callbacks to the correct object.
- **`Instrumentation`**: the layer `ActivityThread` uses to actually instantiate and invoke callbacks on Activity (and, by extension, Application) objects — also the hook test frameworks like `ActivityScenario` use to drive components under test.
- **`ActivityManagerService` vs. `ActivityTaskManagerService`**: historically a single service, later split — `ActivityTaskManagerService` owns task/back-stack/Activity-lifecycle-state decisions, while `ActivityManagerService` retains broader process-and-component management including the `oom_adj` bookkeeping described above. This split is an **implementation detail that has changed across AOSP versions** and should not be treated as a stable API surface.

```mermaid
sequenceDiagram
    participant ATMS as ActivityTaskManagerService
    participant AMS as ActivityManagerService
    participant Zygote
    participant AppProcess as App Process (ActivityThread)

    ATMS->>AMS: Request process for component
    AMS->>Zygote: fork() request
    Zygote->>AppProcess: Copy-on-write fork
    AppProcess->>AppProcess: Specialize (UID, SELinux, app code)
    ATMS->>AppProcess: scheduleLaunchActivity() [Binder]
    AppProcess->>ATMS: activityResumed() [Binder, ack]
    Note over AMS,AppProcess: AMS continuously recalculates oom_adj\nas the process's importance changes
```

---

## Section 4: Advanced Architecture Considerations

### Multi-Process App Design Trade-offs

Splitting an app across multiple `android:process` declarations isolates memory and crash blast radius (a crash in a `:sync` process doesn't take down the `:ui` process) at the cost of losing automatic shared in-memory state — every cross-process interaction needs explicit IPC (a bound Service, a Content Provider, or a Messenger/AIDL interface). This is a genuine architectural trade-off, appropriate mainly for large apps with a clearly isolatable, heavy component (e.g., a media-playback engine), not a default pattern.

### Designing for Unreliable Process Lifetime

At a platform-engineering level, the correct mental model is: **the process is a cache, not a guarantee.** Architecture should treat any purely in-memory state as disposable by default, and require an explicit, deliberate decision (and mechanism) any time state needs to outlive the process — rather than state durability being an afterthought bolted on after a bug report.

---

## Section 5: Performance and Reliability at the Platform Level

- **ANR mechanics**: input-dispatch timeout detection involves the System Server's own watchdog timers monitoring whether the app process's main thread has acknowledged input within the expected window; a sufficiently severe ANR can itself lead to the System Server requesting the process be killed.
- **Startup tracing**: platform-level tools (method tracing, system tracing) can attribute cold-start time precisely to zygote fork time vs. `Application.onCreate()` vs. first-frame rendering — useful for distinguishing "slow because of app code" from "slow because of device/OS-level contention."
- **Memory pressure cascades**: a single memory-hungry foreground app can trigger LMKD to kill multiple cached processes in sequence; this is why a seemingly unrelated app can "lose" its background state purely because of a different app's memory spike — a useful fact when explaining an intermittent, hard-to-reproduce field bug to stakeholders.

---

## Section 6: Advanced Interview Scenarios (Technical Lead / Architect)

1. **Explain, at the Linux level, why a process kill is fundamentally different from an Activity's `onDestroy()`.**
   *Answer*: `onDestroy()` is cooperative Dalvik/ART code execution requested by the framework; a process kill under memory pressure is closer to the kernel/LMKD sending `SIGKILL`, which gives the process no opportunity to run further code at all — there is no "clean shutdown" path at that level.

2. **How does `ActivityManagerService` decide which of several cached processes to kill first?**
   *Answer*: via `oom_adj`/`oom_score_adj` values it maintains and pushes to the kernel as process importance changes; cached processes are killed in roughly least-recently-used order among equally-low-importance candidates.

3. **Why does forking from zygote make app startup faster than booting a fresh VM?**
   *Answer*: the forked process inherits zygote's already-loaded core framework classes and resources via copy-on-write memory pages, avoiding redundant class-loading and VM-initialization work for every new process.

4. **If `ActivityManagerService` and `ActivityTaskManagerService` have historically been split/merged differently across AOSP versions, why is it risky to architect your app around their exact responsibilities?**
   *Answer*: because that boundary is an internal implementation detail of the OS, not a public API — code or design decisions that depend on its exact shape can break across OS versions with no warning, unlike documented public API behavior.

5. **How would you explain an intermittent "my app's background state disappeared for no reason" field bug that turns out to be caused by a different, memory-hungry app?**
   *Answer*: the other app's memory spike raised system-wide memory pressure, causing LMKD/the kernel to kill lower-importance cached processes — including yours — even though your app's own code and memory usage were unchanged; this is a system-wide resource contention effect, not a bug in the affected app itself.

---

## Section 7: Misconceptions Worth Re-Testing

These are platform-level extensions of the misconceptions already covered in [deep-dive.md](./deep-dive.md) and [revision.md](./revision.md) — included here because they specifically trip up engineers who already know the app-level facts but haven't connected them to the OS layer:

- **"The OS 'asks nicely' before killing a process."** No — a kernel/LMKD-driven kill is closer to `SIGKILL`; there's no cooperative shutdown path, which is *why* `onLowMemory()`/`onTrimMemory()` can never be upgraded into a guarantee.
- **"`ActivityManagerService` and `ActivityTaskManagerService` are a stable architecture I can design around."** No — this split is an AOSP implementation detail that has already changed historically.
- **"Multi-process apps automatically share static state because they're 'the same app.'** No — each declared process is a fully separate Linux process with its own memory; sharing requires explicit IPC regardless of being the same application.

---

## Section 8: Authoritative References

- Processes and Threads (AOSP): https://source.android.com/docs/core/architecture/processes-and-threads
- Process Lifecycle (public API guarantees): https://developer.android.com/guide/components/activities/process-lifecycle
- `Application` reference: https://developer.android.com/reference/android/app/Application
- Related concept for LMKD/system-service depth: AND015 (System Server and Android System Services), AND019 (Low Memory Killer Daemon and Process Prioritization) in `concepts.csv` — this document intentionally does not duplicate their full scope.

**Verification note**: AOSP implementation details (service boundaries, exact `oom_adj` scoring, zygote internals) change across Android versions. Where this document states "how it works," confirm against the current AOSP source tree for the specific Android version under discussion before treating it as current fact rather than general platform intuition.
