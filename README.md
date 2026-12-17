# note-taking-methods

A plain-markdown note system for Obsidian, built around one rule: **anything that needs closing is a checkbox, so nothing gets lost.**

## Folders

| Folder | Holds | Named |
|---|---|---|
| `daily/` | one log per day | `YYYY-MM-DD` |
| `meetings/` | one note per meeting; one running file per 1:1 person | `YYYY-MM-DD Kind - Topic`, `1on1 - Name` |
| `projects/` | one living note per project | `Project name` |
| `knowledge/` | lessons, resources, processes, concepts | see below |
| `templates/` | blank templates (point Obsidian's Templates plugin here) | by note type |

`Open items.md` at the top level lists every unticked checkbox in the vault.

Daily, meeting and lecture notes are **source notes**: what happened, when. Knowledge notes are **refined by topic** and kept up to date. Things move from source to knowledge when they prove worth keeping.

## Conventions

- **The filename is the title.** No H1 heading (Obsidian shows the filename as the title).
- **Dates are ISO** everywhere: `2026-12-19`, including due dates.
- **Frontmatter** on every note, with `type` and `created`. Project and knowledge notes also have `updated`.
- **Knowledge note names:** lessons are named as the rule (`Size relief valves for…`), concepts by the concept (`CFL condition`), processes as `How to - …`, resources as `Resources - …`.

## Markers

| Marker | Meaning |
|---|---|
| plain bullet | information |
| `Q:` | question |
| `?:` | something I didn't follow; look up later |
| `I: PROJ-n` | issue / risk / blocker, numbered per project |
| `D:` | decision, with a few words of why |
| `A:` | action, with `due YYYY-MM-DD` |
| `!:` | key takeaway |
| `->` | answer or resolution; long ones go on indented lines starting with `->` |

**Checkbox = I'm responsible for closing it.** My actions, my open questions, my `?:` items, issues I own and unfiled inbox items are `- [ ]`. Tick when closed; it drops off `Open items`.

Someone else's action or an issue tracked elsewhere is a plain line with an owner and where it lives: `- A: [Sam] confirm flowmeter range, due 2026-12-18, shared: build log`.

**Issue IDs:** each project has an `id` (e.g. `CFTS`) and an `issues` counter in its frontmatter. Take the next number and bump the counter.

## Personal vs shared

Personal notes are for thinking, capture and my own to-dos. The shared system (wiki, tickets, build log) is the source of truth for anything other people act on or rely on:

- **Decisions on shared work:** record in the shared system; my notes link to it.
- **Other people's actions:** live in the shared tracker; my notes reference them with `shared:`.
- **Issues on shared projects:** posted to the tracker under the same ID.
- **Processes and lessons** worth sharing: once published, set `published:` to the wiki link. From then on, **edit the wiki, not the note**.

Every meeting wrap-up has a `Shared:` line, so posting is a step that can't be skipped silently.

## Flow

1. **During:** type top to bottom in the meeting or daily note, tagging lines with markers. Don't jump between sections.
2. **Wrap-up (2 min after):** write the summary, file any knowledge notes, post shared items, and copy decisions into the project's Decisions log (decisions don't change, so copies can't drift).
3. **Filing:** when a knowledge note is made from a source note, move open `?:` items into it and tick them in the source with `-> [[note]]`.
4. **Weekly:** clear daily Inbox items and review `Open items`.

## Plugins

- **Templates** (core): set its folder to `templates/`. `{{date:YYYY-MM-DD}}` fills in today's date.
- **Dataview** (community): powers the project "Open items" sections and the `Open items` dashboard. Without it, search `task-todo:` in Obsidian's search to see every open checkbox.
