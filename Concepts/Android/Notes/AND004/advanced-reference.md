# AND004 — Activity Launch Modes and Task Management (Advanced / Platform Reference)

> Concept_ID: AND004 | Quick revision: [revision.md](./revision.md) | Core depth: [deep-dive.md](./deep-dive.md)

For **Technical Lead / Architect** preparation: framework-level task management internals and senior-architecture interview scenarios. Section 1 describes **implementation detail**, not public API contract, unless marked otherwise.

---

## Table of Contents

1. Framework Internals — How Tasks Are Actually Managed
2. Multi-Window, Freeform, and Large-Screen Considerations
3. Technical Lead / Architect Interview Questions
4. Challenging Follow-Up Questions
5. References

---

## Section 1: Framework Internals — How Tasks Are Actually Managed

**Public API vs. implementation detail**: this section describes how the framework is implemented internally, useful for building intuition but **not** a documented contract — these classes/flows can and do change across AOSP versions.

### `ActivityTaskManagerService` and Task Records

Task/back-stack bookkeeping is owned by `ActivityTaskManagerService` (see [AND002/advanced-reference.md, Section 1](../AND002/advanced-reference.md#section-1-android-framework-internals) for its role in individual Activity lifecycle dispatch). Internally, each task is tracked as a record containing its ordered stack of Activity records, its affinity, and its windowing metadata. When an Intent targets a launch-mode/flag combination that implies reuse or clearing, `ActivityTaskManagerService` is the component that resolves which existing task record (if any) matches, and performs the pop/clear/reuse decision **before** any Binder call reaches your app process.

### Root Tasks and Task Containers

Modern AOSP window-management internals organize on-screen content into a hierarchy of task-like containers (used to support split-screen, freeform, and other multi-window presentations simultaneously). The classic single-task-per-app mental model from Section 5 of the deep-dive is the externally-documented behavior; internally, the windowing hierarchy that realizes it has grown more layered to support simultaneous multi-window configurations. Treat this as "the public task/back-stack model is the stable contract; the internal container hierarchy implementing it is not," and avoid designing app logic around the internal hierarchy's exact shape.

### Recents (`RecentTasks`) as a Separate Concern

The Recents/overview UI is backed by its own internal bookkeeping (historically `RecentTasks`) layered on top of the task model — it decides retention, ordering, and eviction of task entries somewhat independently of the live task stack itself (e.g., a task can be "forgotten" from Recents under memory pressure while technically still resumable if the user had another way back to it). This is why Recents behavior (how long a card survives, exact ordering after a process kill) is less strictly specified than the documented task/back-stack model itself.

### Process-Task Relationship

A task is a UI/navigation construct; a process is a memory/execution construct (see [AND001/deep-dive.md, Section 1](../AND001/deep-dive.md#section-1-application-fundamentals)) — the two are **orthogonal**. Activities in the same task are not necessarily in the same process (an app-to-app task hand-off spans processes), and a single process can host Activities belonging to several different tasks simultaneously. Framework-internal task bookkeeping lives entirely in the system process (`ActivityTaskManagerService`), independent of which app processes happen to host the Activities referenced by a given task record.

---

## Section 2: Multi-Window, Freeform, and Large-Screen Considerations

On large screens and foldables, the single-task-per-launch assumption from phone-era design can break in ways that only surface under real multi-window/freeform conditions: a launch-mode/flag combination tuned and tested only on a single-window phone profile may produce a second, unexpected task entry — or fail to — once genuinely simultaneous multi-instance windowing is possible. This is why Scenario 8 in the deep-dive ("multi-window/large-screen task duplication confusion") is specifically called out as something that doesn't reproduce on a team's default phone test devices — it requires testing on, or at minimum emulating, an actual large-screen/foldable/freeform-capable configuration, not inferring behavior from phone testing alone.

---

## Section 3: Technical Lead / Architect Interview Questions

1. How would you architect a multi-module app's launch-mode/task-affinity strategy so feature teams can't accidentally merge or fragment each other's tasks?
2. A support ticket reports that force-stopping and reopening the app from a notification sometimes lands on the wrong screen. How would you investigate whether this is a task-management bug versus a state-restoration bug?
3. How would you design automated test coverage for deep-link task construction (cold-start vs. already-running) as part of CI, rather than relying on manual QA?
4. Explain the architectural tradeoffs of a document-centric multi-task design (`FLAG_ACTIVITY_NEW_DOCUMENT`/`MULTIPLE_TASK`) versus a single-task app with in-app document switching.
5. How would you decide, for a payment/SDK hand-off Activity, whether it should share the host app's task or deliberately open in its own?
6. What engineering guardrails would you put in place to prevent `singleTask` from being misused as a "duplicate screen" fix across a large team?
7. How would you validate that your app's launch-mode/task assumptions hold correctly on large-screen and foldable devices before a release?
8. Explain how you'd design a logout flow that is provably safe against any authenticated screen remaining reachable via Back, across every entry point into the app.
9. A deep link works correctly cold-start but misbehaves when the app is already open on an unrelated screen. How would you structure a fix that prevents this class of bug from recurring?
10. How would you explain, to a non-technical stakeholder, why a seemingly small task-affinity misconfiguration caused a visible "app feels broken" regression?

### Answer Key

1. Establish an explicit, documented task-affinity convention per module (or deliberately shared, when intended), and require any `FLAG_ACTIVITY_NEW_TASK` usage from a shared entry point to be reviewed against that convention rather than left to each module's default.
2. Check whether the symptom correlates with the Intent/flag combination used to relaunch (a task-management issue) versus whether `savedInstanceState`/persisted state was correctly restored on the correct, already-identified screen (a state-restoration issue) — these are independent failure modes that can look similar from a bug report alone.
3. Add instrumentation tests that launch deep links via both a cold process state and an already-running Activity state (mirroring `adb shell am start -W`), asserting the resulting task/back-stack shape and the correct `onCreate()` vs. `onNewIntent()` path was taken.
4. A document-centric multi-task design gives each document a persistent, independently-resumable Recents presence at the cost of more complex task-lifecycle management and potential Recents clutter (deep-dive Scenario 12); a single-task app is simpler to reason about but loses that "jump directly back to this specific document" affordance.
5. Base it on the desired UX continuity: if the hand-off should feel like a seamless part of the host app's flow, align task affinity and avoid `FLAG_ACTIVITY_NEW_TASK`; if it should feel like a deliberate, separable step (e.g., a third-party auth flow), isolating it in its own task is more honest to the user about what's happening.
6. A code-review checklist item requiring justification for any `android:launchMode` other than `standard`/`singleTop`, paired with the guidance that most "duplicate screen" reports should first be investigated as a trigger-debouncing fix.
7. Run representative launch-mode/flag scenarios on an actual large-screen/foldable device or a large-screen emulator profile with multi-window/freeform enabled, not only a standard single-window phone profile, before sign-off.
8. Require every entry point that can present an authenticated screen to pass through a single, shared "launch authenticated area" helper that always applies `FLAG_ACTIVITY_NEW_TASK or FLAG_ACTIVITY_CLEAR_TASK` on logout, rather than relying on each call site to remember to clear the task correctly.
9. Add a regression test specifically covering the already-running-app path (not just cold-start), and audit `onNewIntent()` implementations app-wide for the `setIntent()` call, since this specific omission is the most common root cause of this bug class.
10. Frame it in terms of the user-visible symptom (e.g., "tapping a link sometimes takes you to the wrong part of the app, or loses your place") and tie it to the business cost (lost engagement, confused support contacts) rather than naming task affinity directly.

---

## Section 4: Challenging Follow-Up Questions

1. If `FLAG_ACTIVITY_NEW_TASK` is set but the target Activity's task affinity matches a task that's already running, does a genuinely new task get created, or does the existing one get reused? What does this imply about treating `FLAG_ACTIVITY_NEW_TASK` as "always creates a new task"?
2. Can two Activities with the same task affinity end up in different tasks simultaneously? Under what circumstance?
3. Does `singleInstance`'s "only Activity in its task" guarantee survive a configuration change that recreates the Activity? Why or why not?
4. If a task's root Activity finishes while other Activities remain above it in the stack, what happens to the task as a whole?
5. Is task affinity enforced at the process level, the Linux UID level, or purely as an `ActivityTaskManagerService`-level bookkeeping concept? What does your answer imply about whether two affinity-matched Activities from different apps can truly share a task?

### Answer Key

1. The existing matching task is reused — `FLAG_ACTIVITY_NEW_TASK` means "ensure this runs in a task matching its affinity, creating one only if none exists," not "unconditionally create a brand-new task every time." Treating it as "always creates a new task" is a common misconception.
2. Yes — e.g., if one instance was launched into a task before an affinity change (or before a reparenting decision), or if `allowTaskReparenting` hasn't yet triggered a move; task affinity is a *preference* evaluated at specific decision points (like a new `FLAG_ACTIVITY_NEW_TASK` launch), not a continuously-enforced invariant across every existing instance.
3. Yes, the constraint survives — a configuration change recreates the Activity *instance* but does not change which task it belongs to or that task's `singleInstance` constraint; the new instance still is, and remains, the only Activity allowed in that specific task.
4. The task is generally removed/finished once its root is gone in the standard case where Activities are finished in proper (top-down) order; however, if Activities above it are still active when the root finishes, the system's exact handling is an implementation nuance — in practice, well-behaved apps finish Activities in stack order (top to bottom) rather than relying on this edge case.
5. It's purely an `ActivityTaskManagerService`-level bookkeeping concept — a string comparison used in task-matching decisions — not tied to process or UID. This implies two affinity-matched Activities from *different* apps genuinely can share one task (different UIDs, different processes, same task), which is exactly what enables intentional app-to-app hand-off flows to feel seamless.

---

## References

- Tasks and the Back Stack: https://developer.android.com/guide/components/activities/tasks-and-back-stack
- AOSP (framework internals verification): consult current AOSP source for `ActivityTaskManagerService` and windowing-hierarchy internals, as these are not part of the stable public API and may change.
- Related: [AND002/advanced-reference.md](../AND002/advanced-reference.md) (Activity-level framework internals) · [AND001/advanced-reference.md](../AND001/advanced-reference.md) (process-level platform internals)

**Note on verification**: Section 1 and Section 2 describe framework *implementation* details and device-class-specific behavior; exact internal class responsibilities and large-screen/multi-window specifics have shifted across AOSP versions and device manufacturers, and should be re-confirmed against current AOSP source and official large-screen guidance when precision matters.
