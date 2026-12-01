# AND003 — Fragment Lifecycle and FragmentManager (Daily Revision)

> **Target reading time: 5–10 minutes.** For depth: [deep-dive.md](./deep-dive.md). For tech-lead scenarios: [advanced-reference.md](./advanced-reference.md).

---

## Simple Definition

A `Fragment` is a reusable, self-contained piece of UI+behavior that must live inside a host (an Activity, or another Fragment). Unlike an Activity, the system **cannot** launch it directly via Intent — a `FragmentManager` must create and place it.

## Why It Exists

- Lets one Activity host multiple, independently manageable UI regions (e.g., tablet list+detail panes).
- Enables reusing a self-contained chunk of UI+logic across multiple Activities.

## THE Critical Fact (most-tested concept here)

**A Fragment has two separate `LifecycleOwner`s, of different lengths:**

- **The Fragment itself** — lifecycle spans `onAttach()` → `onDetach()`.
- **`viewLifecycleOwner`** — spans only `onViewCreated()` → `onDestroyView()`.

The Fragment instance can be **alive with no View at all** (e.g., backstacked). Observing `LiveData`/`Flow` with the Fragment itself instead of `viewLifecycleOwner` is dangerous — the observer survives past `onDestroyView()` and can crash updating a destroyed View.

## Important Lifecycle Callbacks

| Callback | Instance alive? | View exists? |
|---|---|---|
| `onAttach()` → `onCreate()` | Yes | No |
| `onCreateView()` → `onViewCreated()` → `onViewStateRestored()` | Yes | Yes |
| `onStart()` / `onResume()` / `onPause()` / `onStop()` | Yes | Yes |
| `onSaveInstanceState()` | Yes | Yes (at call time) |
| **`onDestroyView()`** | **Yes** | **No, after this returns** |
| `onDestroy()` → `onDetach()` | No, after this | No |

## Essential Technical Facts

- `onDestroyView()` fires **far more often** than `onDestroy()` — every hide/backstack/ViewPager2-recycle event can trigger it while the instance survives.
- `hide()`/`show()` never touch the View's existence. `detach()`/`attach()` destroy/recreate the View but keep the instance. `remove()` (or non-backstacked `replace()`) destroys the instance entirely.
- `commitAllowingStateLoss()` suppresses a crash, it does not fix the underlying timing problem — it can silently lose state.

## Important Comparisons

| | Fragment-scoped ViewModel | Activity-scoped shared ViewModel | Nav-graph-scoped ViewModel |
|---|---|---|---|
| Scope | This Fragment only | All Fragments of the Activity | One flow/sub-graph |
| Use case | Private state | Ongoing two-way sibling sharing | Bounded multi-step flow sharing |

## One Practical Example

```kotlin
override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
    super.onViewCreated(view, savedInstanceState)
    // CORRECT: tied to viewLifecycleOwner — ends exactly at onDestroyView().
    viewLifecycleOwner.lifecycleScope.launch {
        viewLifecycleOwner.repeatOnLifecycle(Lifecycle.State.STARTED) {
            viewModel.articles.collect { binding?.recycler?.adapter = ArticleAdapter(it) }
        }
    }
}
override fun onDestroyView() {
    super.onDestroyView()
    binding = null // break the View reference exactly when it's torn down
}
```

## Five Common Interview Questions (Concise Answers)

1. **Why use `viewLifecycleOwner` instead of the Fragment itself?** Because the Fragment's own lifecycle can outlive its View; observing with it risks updating a destroyed View.
2. **Difference between `hide()`/`show()` and `detach()`/`attach()`?** `hide`/`show` never touch the View at all; `detach`/`attach` destroy and recreate it.
3. **What does `childFragmentManager` do?** Lets a Fragment host its own nested child Fragments, independent of the Activity's FragmentManager.
4. **Does `commitAllowingStateLoss()` fix the underlying problem?** No — it suppresses the safety check; the transaction's effect may still not be reflected in restored state.
5. **Can a Fragment exist without a View?** Yes — e.g., while `detach()`ed or backstacked behind another Fragment.

## Five Common Mistakes

1. Observing with the Fragment itself instead of `viewLifecycleOwner`.
2. Not nulling ViewBinding in `onDestroyView()`.
3. Calling `commitAllowingStateLoss()` as a reflex fix instead of guarding commit timing.
4. Adding a Fragment unconditionally in `onCreate()` without a `savedInstanceState == null` check.
5. Confusing `parentFragmentManager`/`childFragmentManager`.

## Rapid-Revision Checklist

- [ ] Can you explain, precisely, why the Fragment instance and its View have different lifecycle lengths?
- [ ] Can you state what each of `add/replace/remove/hide/show/detach/attach` does to the View versus the instance?
- [ ] Can you justify a ViewModel-scope choice (Fragment vs. Activity vs. nav-graph) for a given sharing requirement?
- [ ] Can you explain why `commitAllowingStateLoss()` is a risk, not a fix?
- [ ] Can you explain ViewPager2/`FragmentStateAdapter`'s View-recycling behavior?

---
Full depth: [deep-dive.md](./deep-dive.md) · Tech-lead scenarios: [advanced-reference.md](./advanced-reference.md) · Host lifecycle: [AND002](../AND002/revision.md) · Process context: [AND001](../AND001/revision.md)
