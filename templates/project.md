---
type: project
id: PROJ
issues: 0
status: active | paused | done
created: {{date:YYYY-MM-DD}}
updated: {{date:YYYY-MM-DD}}
shared: where the team tracks this (wiki page, board, build log), or "none"
---
## Now
<!-- Rewrite this section; don't append to it. -->
- Status: one or two lines
- Next: the next concrete step

## Open items
<!-- Every open checkbox in notes that link to this project. -->
```dataview
TASK
FROM [[]]
WHERE !completed
GROUP BY file.link
```

## Decisions
- YYYY-MM-DD D: what was decided, and why in a few words [[source note]]

## Log
<!-- Newest on top. One line each; detail lives in the linked note. -->
- YYYY-MM-DD what happened [[source note]]
