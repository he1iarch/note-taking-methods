# note-taking-methods

A plain-markdown note system for Obsidian, built around one rule: **anything that needs closing is a checkbox, so nothing gets lost.**

## Folders

| Folder | Holds | Named |
|---|---|---|
| `daily/` | one log per day | `YYYY-MM-DD` |
| `meetings/` | one note per meeting; one running file per 1:1 person | `YYYY-MM-DD Kind - Topic`, `1on1 - Name` |
| `projects/` | work with an end: one living note each | `Project name` |
| `areas/` | ongoing responsibilities with no end (a role, a course, upkeep) | `Area name` |
| `knowledge/` | lessons, resources, processes, concepts, topic hubs | see below |
| `archive/` | finished projects and retired areas, out of every Open items view | unchanged |
| `templates/` | blank templates (point Obsidian's Templates plugin here) | by note type |

Top-level dashboards:

- **`Open items`:** what needs closing: overdue, due this week, waiting on others, everything else.
- **`Weekly review`:** the 20-minute weekly checklist, plus the date it was last done.
- **`Someday`:** ideas and maybes, kept off Open items.

Daily, meeting and lecture notes are **source notes**: what happened, when. Projects, areas and knowledge notes are **kept current**. Things move from source notes to the others when they prove worth keeping.

## Hierarchy

Area → project → meetings and daily notes, linked by `parent:` in frontmatter. Each project and area shows its own open items and (for areas) its projects automatically. Knowledge notes join a topic hub with `topic:`.

## Conventions

- **The filename is the title.** No H1 heading.
- **Dates are ISO** everywhere: `2026-12-19`, including due dates.
- **Frontmatter** on every note, with `type` and `created`. Projects, areas and knowledge notes also have `updated`.
- **Knowledge note names:** lessons are named as the rule (`Size relief valves for…`), concepts by the concept (`CFL condition`), processes as `How to - …`, resources as `Resources - …`, hubs as `Topic - …`.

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
| `->` | answered, resolved or done; long ones go on indented lines starting with `->` |

**Checkbox = I'm responsible for closing it.** My actions, my open questions, my `?:` items, issues I own and unhandled inbox items are `- [ ]`. Tick when closed. To close something without doing it, tick it with `-> dropped, why`.

**Waiting on others:** someone else's action is a plain line with an owner, a due date and where it's tracked: `- A: [Sam] confirm flowmeter range, due 2026-12-18, shared: build log`. It shows under "Waiting on others" until you add `-> done YYYY-MM-DD` to the line.

**Issue IDs:** each project has an `id` (e.g. `CFTS`) and an `issues` counter in its frontmatter. Take the next number and bump the counter.

## Personal vs shared

Personal notes are for thinking, capture and my own to-dos. The shared system (wiki, tickets, build log) is the source of truth for anything other people act on or rely on:

- **Decisions on shared work:** record in the shared system; my notes link to it.
- **Other people's actions:** live in the shared tracker; my notes reference them with `shared:` and track them as waiting-for.
- **Issues on shared projects:** posted to the tracker under the same ID.
- **Processes and lessons** worth sharing: once published, set `published:` to the wiki link. From then on, **edit the wiki, not the note**.

Every meeting wrap-up has a `Shared:` line, so posting is a step that can't be skipped silently.

## Flow

1. **During:** type top to bottom in the meeting or daily note, tagging lines with markers. Don't jump between sections.
2. **Wrap-up (2 min after):** write the summary, file any knowledge notes, post shared items, and copy decisions into the project's Decisions log (decisions don't change, so copies can't drift).
3. **Filing:** when a knowledge note is made from a source note, move open `?:` items into it and tick them in the source with `-> [[that note]]`.
4. **Daily:** pick the day's Focus from `Open items`.
5. **Weekly:** run `Weekly review`: clear inboxes, deal with overdue items, chase waiting-fors, update projects and areas, archive finished work, skim Someday, add topic hubs.

## Plugins

- **Templates** (core): set its folder to `templates/`. `{{date:YYYY-MM-DD}}` fills in today's date.
- **Dataview** (community): powers every Open items view, waiting-for, area project lists and topic hubs. Without it, search `task-todo:` in Obsidian to see every open checkbox.
