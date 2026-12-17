---
type: area
created: {{date:YYYY-MM-DD}}
updated: {{date:YYYY-MM-DD}}
shared: where others track this, or "none"
---
<!-- An ongoing responsibility with no end date (a role, a course, upkeep). Projects end; areas don't. -->
## Purpose
- what I'm responsible for keeping up, and what "good" looks like

## Now
<!-- Rewrite this section; don't append to it. -->
- Status: one or two lines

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
- rules, contacts, recurring commitments that don't change often

## Log
<!-- Newest on top. One line each. -->
- YYYY-MM-DD what happened [[source note]]
