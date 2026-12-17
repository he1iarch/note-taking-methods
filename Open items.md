---
type: dashboard
---
Everything that still needs closing. Work it top down; review it weekly with [[Weekly review]].

```dataview
TABLE WITHOUT ID last-review AS "Last weekly review"
FROM "Weekly review"
```

## Overdue
```dataview
TASK
FROM "daily" OR "meetings" OR "projects" OR "areas" OR "knowledge"
WHERE !completed
  AND regextest("due [0-9]{4}-[0-9]{2}-[0-9]{2}", text)
  AND date(regexreplace(text, ".*due ([0-9]{4}-[0-9]{2}-[0-9]{2}).*", "$1")) < date(today)
SORT regexreplace(text, ".*due ([0-9]{4}-[0-9]{2}-[0-9]{2}).*", "$1") ASC
```

## Due in the next 7 days
```dataview
TASK
FROM "daily" OR "meetings" OR "projects" OR "areas" OR "knowledge"
WHERE !completed
  AND regextest("due [0-9]{4}-[0-9]{2}-[0-9]{2}", text)
  AND date(regexreplace(text, ".*due ([0-9]{4}-[0-9]{2}-[0-9]{2}).*", "$1")) >= date(today)
  AND date(regexreplace(text, ".*due ([0-9]{4}-[0-9]{2}-[0-9]{2}).*", "$1")) <= date(today) + dur(7 days)
SORT regexreplace(text, ".*due ([0-9]{4}-[0-9]{2}-[0-9]{2}).*", "$1") ASC
```

## Waiting on others
Others' actions with no `->` yet. Chase anything past due.
```dataview
TABLE WITHOUT ID L.text AS "Waiting on", file.link AS "From"
FROM "daily" OR "meetings" OR "projects" OR "areas"
FLATTEN file.lists AS L
WHERE !L.task AND startswith(L.text, "A: [") AND !contains(L.text, "->")
SORT regexreplace(L.text, ".*due ([0-9]{4}-[0-9]{2}-[0-9]{2}).*", "$1") ASC
```

## Everything else open
Due later, or no due date (open questions, `?:`, inbox).
```dataview
TASK
FROM "daily" OR "meetings" OR "projects" OR "areas" OR "knowledge"
WHERE !completed
  AND (!regextest("due [0-9]{4}-[0-9]{2}-[0-9]{2}", text)
    OR date(regexreplace(text, ".*due ([0-9]{4}-[0-9]{2}-[0-9]{2}).*", "$1")) > date(today) + dur(7 days))
GROUP BY file.link
```
