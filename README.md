# Beacon — the Design CI demo

A tiny product page whose design system has quietly drifted from its Figma
file, and the check that catches it. Clone, run one command, watch it fail for
the right reasons, fix the drift, watch it pass.

📚 **[Full Design CI documentation](https://github.com/usedesignci/designci/tree/main/docs)** —
[getting started](https://github.com/usedesignci/designci/blob/main/docs/getting-started.md) ·
[rules](https://github.com/usedesignci/designci/blob/main/docs/rules.md) ·
[the Figma plugin](https://github.com/usedesignci/designci/blob/main/docs/figma-plugin.md)

```bash
git clone https://github.com/usedesignci/demo && cd demo
npx designci check
```

```
Design CI — Beacon

  ✓ 34 of 36 tokens clean

  ✕ radius.control  src/styles/tokens.css:32
    radius.control is 4px in src/styles/tokens.css but 6px in design/figma.snapshot.json
  ⚠ color.primary   duplicates color.brand.primary (both are #6366f1)
  ⚠ color.state.danger  defined in Figma but has no counterpart in tokens.css

  Design health: 95%
```

Open `index.html` and the drift is visible: the buttons render at 4px radius
where the design says 6px, and the roll-back button's red is hardcoded because
the danger token never shipped.

## What is being compared

- **`design/figma.snapshot.json`** — the design source of truth, exported by
  the [Design CI Figma plugin](https://github.com/usedesignci/designci/tree/main/packages/figma-plugin)
  from the Beacon starter file. Committed like a lockfile.
- **`src/styles/tokens.css`** — what production ships. Notation differs from
  Figma throughout (`rgb()` vs hex, rem vs px, `0.16s` vs `160ms`) and none of
  that is flagged: values are compared, never strings.
- **`designci.config.json`** — the policy: which sources, which rules at which
  severity, and the explicit mappings that say which Figma variable is which
  custom property. Names are never guessed.

## Fix the drift, go green

1. `--radius-control: 4px` → `6px` (`src/styles/tokens.css`)
2. Add `--color-state-danger: #e11d48`, map it in `designci.config.json`, and
   use `var(--color-state-danger)` in `src/styles/app.css`
3. Delete the stray `--color-primary`

```bash
npx designci check   # Design health: 100%, exit 0
```

Or accept the current state and fail only on *new* drift, the way a team
adopts Design CI on a real codebase:

```bash
npx designci check --update-baseline   # writes designci.baseline.json
npx designci check                     # exit 0; drift still reported + scored
```

## In CI

`.github/workflows/design-ci.yml` runs the check on every PR via
[`usedesignci/designci-action`](https://github.com/usedesignci/designci-action):
violations become inline annotations on the exact lines, the job summary
carries the health score, and error-severity drift fails the check.

## Regenerating the snapshot

Edit tokens in the Beacon Figma file, run the Design CI plugin's
**Export snapshot**, and replace `design/figma.snapshot.json`. The diff shows
exactly which design decisions changed — that is the point.
