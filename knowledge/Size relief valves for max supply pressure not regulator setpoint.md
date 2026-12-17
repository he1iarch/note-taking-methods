---
type: lesson
topic: "[[Topic - Fluid systems]]"
created: 2026-12-15
updated: 2026-12-15
source: "[[2026-12-15 Design review - Feed line layout]]"
published:
---
## What happened
- Sized the test stand relief valve against the 100 psi regulator setpoint
- Design review pointed out the regulator can fail open, which puts full bottle pressure downstream

## Why
- I treated the regulator as a guarantee, not a component that can fail
- Didn't ask "what's the worst pressure this line can see?"

## What I'll do differently
- For any regulated system, list the credible upstream failures first, then size relief for the worst one
- Relief capacity must cover the regulator's max flow when failed open, and set pressure must sit below the weakest component's rating

## When this applies
- Any pressurized system fed through a regulator: gas panels, pressurant systems, shop air
- Design reviews: ask this question of other people's systems too
