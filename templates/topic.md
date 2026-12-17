---
type: topic
created: {{date:YYYY-MM-DD}}
updated: {{date:YYYY-MM-DD}}
---
<!-- Name the file "Topic - Subject". Make one once a subject has about 5 knowledge notes. Notes join it by setting `topic:` to this note. -->
## Start here
- [[note]]: the 2–3 notes to read first, and why

## All notes
```dataview
TABLE WITHOUT ID file.link AS Note, type AS Type, updated AS Updated
FROM "knowledge"
WHERE topic = this.file.link
SORT type ASC, file.name ASC
```
