---
type: project
id: CFTS
issues: 4
status: active
parent: "[[Rocketry club]]"
created: 2026-11-02
updated: 2026-12-16
shared: club wiki build log (issues and team actions live there)
---
## Now
- Status: feed line layout reviewed 2026-12-15; P&ID update and relief valve resize in progress
- Next: leak check the regulator panel, then book the club test area

## Open items
```dataview
TASK
FROM [[]]
WHERE !completed
SORT regexreplace(text, ".*due ([0-9]{4}-[0-9]{2}-[0-9]{2}).*", "$1") ASC
```

## Decisions
- 2026-12-15 D: relief valve sized for full bottle pressure, not regulator setpoint, because the regulator can fail open [[2026-12-15 Design review - Feed line layout]]
- 2026-12-08 D: water only for first runs; no pressurized tank until leak checks pass [[2026-12-08 Status - Cold flow test stand]]

## Log
- 2026-12-16 Sam taking over data acquisition [[1on1 - Sam]]
- 2026-12-15 feed line design review, CFTS-2 to CFTS-4 raised [[2026-12-15 Design review - Feed line layout]]
- 2026-12-12 club now requires P&ID review and leak check before testing [[2026-12-12 All-hands - Rocketry club winter kickoff]]
- 2026-12-08 frame done, plumbing half delivered, CFTS-1 regulator back-order [[2026-12-08 Status - Cold flow test stand]]
- 2026-11-02 project started
