---
type: dashboard
---
Every open checkbox in the vault, grouped by note. Review weekly.

```dataview
TASK
FROM "daily" OR "meetings" OR "projects" OR "knowledge"
WHERE !completed
GROUP BY file.link
```
