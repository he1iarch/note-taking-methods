---
type: meeting
kind: design-review
created: 2026-12-15
project: "[[Cold flow test stand]]"
attendees: [me, Sam, Priya]
goal: walk through the feed line P&ID before ordering parts
---
## Notes
- reviewed P&ID rev B, regulator panel through to the pump inlet
- supply is a standard nitrogen bottle, regulated down to about 100 psi
- Q: What's the relief valve set pressure? -> 150 psi, but sized against the regulator setpoint
- I: CFTS-2 relief valve can't handle the regulator failing open (full bottle pressure downstream), shared: build log
    - Priya: this is the standard failure case for any regulated system
    - -> resolved by decision below
- D: resize relief valve for the regulator fail-open case, because that's the worst credible upstream pressure
- I: CFTS-3 check valve orientation not shown on drawing, shared: build log
    - -> closes with the P&ID update below
- Q: Can the flowmeter handle the pump's max flow? -> Sam checking the datasheet
- I: CFTS-4 no isolation valve before the flowmeter, so it can't be swapped without draining, shared: build log
- [ ] A: update P&ID: resized relief valve, check valve direction (CFTS-3), due 2026-12-19
- [ ] A: decide on isolation valve before flowmeter (CFTS-4), due 2026-12-19
- A: [Sam] confirm flowmeter range from datasheet, due 2026-12-18, shared: build log
- !: size relief for the worst credible upstream failure, not the normal setpoint

## Wrap-up (2 min after)
- Summary: Layout is mostly sound. The relief valve was sized for the wrong case, and two drawing gaps need fixing before ordering parts.
- Filed: [[Size relief valves for max supply pressure not regulator setpoint]]
- Shared: CFTS-2 to CFTS-4, the relief valve decision and Sam's action posted to build log
