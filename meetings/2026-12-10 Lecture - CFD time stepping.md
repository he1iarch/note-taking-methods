---
type: meeting
kind: lecture
created: 2026-12-10
parent: "[[CFD course]]"
attendees: [class]
goal: understand how time step size affects stability
---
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
- [x] ?: why the 2D/3D condition adds the terms for each direction -> moved to [[CFL condition]]
- example: u = 10 m/s, Δx = 1 mm -> Δt ≤ 0.1 ms

## Wrap-up (2 min after)
- Summary: Time step size is tied to cell size and flow speed through the CFL number. Explicit schemes need C ≤ about 1; implicit schemes relax that but trade off accuracy.
- For me: check the time step whenever I refine a mesh in an explicit solver
- Filed: [[CFL condition]]
- Shared: none
