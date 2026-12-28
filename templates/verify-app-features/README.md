# Feature map

One file per user-facing feature, named `<feature-slug>.md`. A browser verification must drive every entry point listed for the feature under test.

Each file:

```
# <Feature name>

What it does, one line, in plain words.

## Entry points
How a user reaches it (menu path, URL, button), one per line.

## Journey
Numbered steps to exercise it end to end, with what the user sees at each step.

## Sub-features
Variants or states worth a separate check (empty state, error state, permissions).

## Gotchas
Timing, selectors that change, data preconditions.
```
