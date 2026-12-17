---
type: area
created: 2026-09-10
updated: 2026-12-12
shared: club wiki
---
## Purpose
- stay an active member and use the club's shop and test area safely for personal projects

## Now
- Status: test stand needs a safety review sign-up before the January test window

## Open items
```dataview
TASK
FROM [[]]
WHERE !completed
SORT regexreplace(text, ".*due ([0-9]{4}-[0-9]{2}-[0-9]{2}).*", "$1") ASC
```

## Projects
```dataview
TABLE WITHOUT ID file.link AS Project, status AS Status
FROM "projects" OR "archive"
WHERE parent = this.file.link
SORT status ASC
```

## Standing info
- pressurized systems need a reviewed P&ID and a leak check before testing (from 2026-12-12)
- test area: sign-up plus safety review for personal projects
- shop open weekends only from January
- club has a regulator and spare fittings to borrow

## Log
- 2026-12-12 winter kickoff: April static fire goal, new pressure safety rule [[2026-12-12 All-hands - Rocketry club winter kickoff]]
