# 2026-12-15 · Design review · Feed line layout
type: design-review
attendees: me, Sam, Priya
goal: walk through the feed line P&ID before ordering parts

## Notes
- reviewed P&ID rev B, regulator panel through to the pump inlet
- supply is a standard nitrogen bottle, regulated down to about 100 psi
- Q: What's the relief valve set pressure? -> 150 psi, but sized against regulator setpoint
- I-1: relief valve must handle the regulator failing open, i.e. full bottle pressure downstream
    - Priya: this is the standard failure case for any regulated system
- D: resize relief valve for regulator fail-open case
- I-2: check valve orientation not shown on drawing
- Q: Can the flowmeter handle the pump's max flow?
- I-3: no isolation valve before the flowmeter, can't swap it without draining
- A: [me] update P&ID with relief valve and check valve direction, 12/19
- A: [Sam] confirm flowmeter range from datasheet, 12/18
- !: always size relief for the worst credible upstream failure, not the normal setpoint

## Wrap-up (2 min after)
- Summary: Layout is mostly sound. Relief valve was sized for the wrong case, and two drawing gaps need fixing before ordering parts.
- Open: flowmeter range (Q), I-3 isolation valve (not decided)
- Actions:
    - A: [me] update P&ID with relief valve and check valve direction, 12/19
    - A: [Sam] confirm flowmeter range from datasheet, 12/18
- Filed: [[Size relief valves for max supply pressure not regulator setpoint]]
