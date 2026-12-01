# AND003 — Fragment Lifecycle and FragmentManager (Advanced / Tech-Lead Reference)

> Concept_ID: AND003 | Quick revision: [revision.md](./revision.md) | Core depth: [deep-dive.md](./deep-dive.md)

For **Technical Lead / Architect** preparation. Unlike AND001 (which has genuine Linux/AOSP depth) and AND002 (which has `ActivityThread`/Binder internals), Fragments are an AndroidX **library** concern, not an OS-level one — so "advanced" here means architecture-at-scale and tech-lead scenario depth, not kernel internals.

---

## Table of Contents

1. Architecture Notes for Staff/Lead-Level Design
2. Technical Lead / Architect Interview Questions
3. Challenging Follow-Up Questions
4. References

---

## Section 1: Architecture Notes for Staff/Lead-Level Design

### Nested FragmentManagers at Scale

In a deeply nested UI (tabs within tabs, each level hosting its own `childFragmentManager`), every level adds an independent back stack. Without an explicit ownership convention, it becomes easy for a deeply nested child to reach for `parentFragmentManager` when it meant its own `childFragmentManager` (see [deep-dive.md, Section 5](./deep-dive.md#section-5-fragment-back-stack-and-navigation)) — and the bug often doesn't crash immediately (see the Challenging Follow-Up on this below), surfacing instead as a confusing Back-button regression reported much later by QA or users.

**Architectural guardrail**: document which `FragmentManager` owns which UI region explicitly, and treat any cross-level FragmentManager access from a deeply nested child as a smell requiring deliberate justification, not a convenience shortcut.

### ViewModel Scope Boundaries as an Architectural Contract

The choice between Fragment-scoped, Activity-scoped, and nav-graph-scoped ViewModels (see [deep-dive.md, Section 7](./deep-dive.md#section-7-state-preservation-and-dependency-management)) is not just a technical detail — it's a **sharing contract** between screens. At scale, undocumented Activity-scoped ViewModels become a common source of "spooky action at a distance" bugs, where a change made by one Fragment silently affects a sibling nobody realized was reading the same ViewModel. Treat each scope choice as something to call out explicitly in code review, the same way a public API's visibility would be.

### `commitAllowingStateLoss()` as an Organizational Risk, Not Just a Code Risk

Because `commitAllowingStateLoss()` silences a crash rather than fixing a timing bug (see [deep-dive.md, Section 8](./deep-dive.md#section-8-memory-management-and-common-bugs)), it tends to accumulate across a codebase as a "known safe-ish escape hatch" — each individual use looks reasonable in isolation, but the aggregate effect is a codebase with many silent, hard-to-audit state-loss points. A lint rule or periodic grep-based audit for this call is a reasonable staff-level investment for a large Fragment-based codebase.

---

## Section 2: Technical Lead / Architect Interview Questions

1. Design a migration strategy for moving a large Fragment+Navigation-Component app incrementally toward Compose, screen by screen, without destabilizing existing navigation.
2. How would you architect shared state across a multi-step Fragment-based flow (e.g., checkout) so sharing is bounded to the flow, not Activity-wide?
3. A production crash cluster shows `IllegalStateException` after `onSaveInstanceState()`, concentrated around a specific background-sync feature. How would you investigate and fix it architecturally, not just locally?
4. What code-review or lint guardrails would you introduce to prevent `LiveData.observe(this, ...)` misuse across a large team?
5. How would you decide, for a given screen, between `hide()`/`show()` and `detach()`/`attach()` as a memory/performance trade-off?
6. Explain the architectural implications of nested FragmentManagers for a deeply nested tab-within-tab UI, and how you'd avoid back-stack confusion.
7. How would you design Hilt Fragment-scoping conventions to prevent dependencies from accidentally leaking into a broader scope than intended?
8. A team reports that a ViewPager2 screen "forgets" user input when swiping away and back. How would you diagnose whether this is a state-preservation gap versus an unrelated bug?
9. How would you justify, to a non-technical stakeholder, prioritizing a fix for a Fragment Result API misuse causing intermittent data loss between two screens?
10. Design a testing strategy that would have caught a `commitAllowingStateLoss()`-masked state-loss bug before it reached production.

### Answer Key

1. Migrate screen-by-screen behind the existing Navigation Component graph (keeping destinations stable), introducing `ComposeView`-hosted Fragments or direct Compose destinations incrementally, with each migrated screen independently tested before moving to the next.
2. Use a navigation-graph-scoped ViewModel tied to the specific sub-graph representing the flow, rather than an Activity-scoped ViewModel, so the sharing boundary matches the flow's actual lifetime.
3. Correlate crash timestamps with background-sync completion times and app-backgrounding events; the architectural fix is ensuring any UI-mutating callback from a background operation checks lifecycle state before committing, rather than patching each call site with `commitAllowingStateLoss()`.
4. A custom lint rule flagging `LiveData.observe()`/Flow collection calls inside Fragment code that don't reference `viewLifecycleOwner`, plus a PR checklist item for Fragment lifecycle-observation calls.
5. `hide()`/`show()` costs more memory (View stays inflated) but is cheaper CPU-wise for frequent toggling; `detach()`/`attach()` saves memory but costs more CPU per toggle — choose based on toggle frequency versus memory pressure for the specific screen.
6. Document which FragmentManager (parent vs. child) owns which UI region explicitly, and treat cross-level FragmentManager access from a deeply nested child as an architectural smell requiring explicit justification.
7. Scope DI bindings explicitly to `@FragmentScoped`/`@ViewModelScoped` matching the intended lifetime, and review any binding consumed by a broader-scoped component for whether that's actually intended.
8. Check whether the page's state is wired to `SavedStateHandle`/arguments (a preservation gap) versus whether the issue reproduces even without scrolling involved (an unrelated bug) — isolate by testing the page Fragment standalone via `FragmentScenario` first.
9. Frame it in terms of the specific user-visible consequence ("a user's selection on screen A is silently lost when they return from screen B") rather than naming the Fragment Result API internally.
10. Add an instrumentation test that deliberately triggers a transaction attempt after simulating `onSaveInstanceState()` has run, asserting the app handles it via a lifecycle-state guard rather than relying on `commitAllowingStateLoss()` silently passing.

---

## Section 3: Challenging Follow-Up Questions

1. If a Fragment is `detach()`ed and its View destroyed, but the instance remains tracked by the FragmentManager, does `onSaveInstanceState()` still get called on it? What does this imply about state preservation across `detach()`/`attach()` versus `hide()`/`show()`?
2. Can `viewLifecycleOwner` throw if accessed at the wrong time? When, specifically, is it unsafe to access?
3. In a `FragmentStateAdapter`-backed ViewPager2, if a page Fragment holds an Activity-scoped shared ViewModel, does scrolling away and back create a new ViewModel instance or reuse the existing one? Why?
4. If a child Fragment commits a transaction on `parentFragmentManager` instead of its own `childFragmentManager`, what specifically breaks, and why doesn't this always crash immediately?
5. Does `onViewStateRestored()` fire for a Fragment that was `add()`ed fresh (never previously had a View destroyed/recreated)? What does this imply about when this callback is actually meaningful to use?

### Answer Key

1. Yes — `onSaveInstanceState()` is still called on `detach()` (the instance and its state remain tracked); `detach()`/`attach()` preserves saved state the same way back-stacked `replace()` does, while `hide()`/`show()` never even triggers it since the View/instance were never torn down — there was nothing to re-save.
2. Yes — accessing `viewLifecycleOwner` before `onCreateView()` has run, or after `onDestroyView()` has completed, throws `IllegalStateException`, since there is no View at those points.
3. It reuses the existing ViewModel instance — `by activityViewModels()` ties it to the Activity's `ViewModelStore`, unaffected by a page Fragment's View being destroyed/recreated by the adapter; only a page's *own* Fragment-scoped ViewModel would be tied to that specific instance's lifetime instead.
4. The transaction still executes, but on the wrong FragmentManager's back stack/container — it doesn't always crash immediately because the operation (e.g., `replace()` into a container ID that also exists at that level) can succeed syntactically while producing the wrong visual/navigational result, surfacing later as a Back-button or nested-UI bug rather than an immediate exception.
5. It still fires, but with an empty/no-op effect, since there's no previously-saved View state to restore on a true first creation — it's primarily meaningful on paths where the View was previously destroyed and is now being recreated with prior state to reapply (e.g., after `detach()`/`attach()` or a configuration change).

---

## References

- Fragment Lifecycle: https://developer.android.com/guide/fragments/lifecycle
- FragmentManager: https://developer.android.com/guide/fragments/fragmentmanager
- Navigation: https://developer.android.com/guide/navigation
- Related: [AND002/advanced-reference.md](../AND002/advanced-reference.md) (host-Activity framework internals) · [AND001/advanced-reference.md](../AND001/advanced-reference.md) (process-level platform internals)
