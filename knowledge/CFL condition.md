---
type: concept
topic:
created: 2026-12-10
updated: 2026-12-10
source: "[[2026-12-10 Lecture - CFD time stepping]]"
---
## In my own words
- The CFL number compares how far the flow moves in one time step to the size of a cell. If information crosses more than about one cell per step, an explicit scheme can't keep up and the solution blows up. So the time step is tied to both cell size and flow speed.

## Key details
- C = u Δt / Δx
- 1D explicit upwind: stable for C ≤ 1
- Refining the mesh in an explicit solver forces a smaller time step too
- Implicit schemes are stable at larger C for linear problems, but accuracy still drops with large steps

## Example
- u = 10 m/s, Δx = 1 mm -> Δt ≤ 1 × 10⁻⁴ s (0.1 ms)

## Related
- [[2026-12-10 Lecture - CFD time stepping]]

## Open
- [ ] ?: why the multi-dimensional condition adds the terms for each direction
