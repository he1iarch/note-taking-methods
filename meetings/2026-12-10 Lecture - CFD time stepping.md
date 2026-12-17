# 2026-12-10 · Lecture · CFD time stepping
type: lecture
attendees: class
goal: understand how time step size affects stability

## Notes
- explicit schemes: next time step computed only from known values
    - cheap per step, but step size is limited
- CFL number: C = u Δt / Δx
    - physically: how many cells information crosses in one time step
    - 1D explicit upwind is stable for C ≤ 1
- !: if information moves more than one cell per step, the scheme can't "see" it, so it blows up
- implicit schemes: solve a system of equations each step
    - stable at larger Δt for linear problems, but accuracy still drops with big steps
- Q: Does refining the mesh mean smaller time steps too? -> yes, for explicit; halve Δx, halve Δt
- ?: why the 2D/3D condition adds the terms for each direction
- example: u = 10 m/s, Δx = 1 mm -> Δt ≤ 0.1 ms

## Wrap-up (2 min after)
- Summary: Time step size is tied to cell size and flow speed through the CFL number. Explicit schemes need C ≤ about 1. Implicit schemes relax that but trade off accuracy.
- Open: ?: multi-dimensional CFL condition
- Actions: none
- Filed: [[CFL condition]]
