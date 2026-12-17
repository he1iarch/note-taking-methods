---
type: area
created: 2026-09-01
updated: 2026-12-10
shared: course site
---
## Purpose
- understand CFD well enough to set up and sanity-check my own simulations, not just pass the course

## Now
- Status: covering time stepping and stability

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
- lectures go in meetings/ with `parent` set to this note; concepts worth keeping go to knowledge/

## Log
- 2026-12-10 time stepping lecture, filed [[CFL condition]] [[2026-12-10 Lecture - CFD time stepping]]
