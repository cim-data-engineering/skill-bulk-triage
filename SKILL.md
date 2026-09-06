---
name: bulk-triage
description: Groups a PEAK site's open fault alerts into a small number of dispatchable action tickets, by equipment and by fault mode with level-density splitting, or onto tickets already open where they plainly belong, so a facility manager can assign work to BMS or mechanical technicians in one pass. Only invoke when the user explicitly runs the /bulk-triage slash command. Do not auto-trigger on related phrasing like "group these alerts", "triage the site", "bulk create tickets", or "what should I action". This skill writes live action tickets, so it must be invoked deliberately. Once invoked, stay active for the rest of the session for follow-ups (another site, a re-run, drill-downs) without re-invocation.
---

# Bulk Triage

Turn a PEAK site's open fault alerts into a short list of proposed action tickets, then
create the approved ones.

Read `references/scope-rubric.md` before scoring any group. It sets the proposed primary
assignee and decides whether a group is attendance or head-end work.

## Input

A single `site_name` or `site_id`. If not supplied, ask which site. Do not pick one.

## Do nots

Unless the user explicitly asks: no comments, no cost savings, no status changes, no
archiving or unarchiving, no unlinking or relinking alerts. Holds for the whole session.

## Core principle

**A group is one dispatchable job: a set of alerts one person can close in one sitting.**

A ticket that says "go to Level 3 and do three unrelated things" is a route, not a job,
and it leaves the description and solution with no single source alert to copy from.

## Progress

- [ ] 1 Site confirmed
- [ ] 2 Open faults pulled, already-actioned set aside, open tickets in hand
- [ ] 3 Level and zone found for each fault
- [ ] 4 Long-running faults held back
- [ ] 5 Faults grouped, in order
- [ ] 6 Ticket fields written
- [ ] 7 Results shown, every fault accounted for
- [ ] 8 Assignees confirmed, tickets created
- [ ] 9 Alerts linked to tickets already open

---

## 1. Resolve the site

`PEAK:search_sites(keyword=<name>)`. Keep `site_id`, `site_name` and `customer_id` in
scope.

**One site per run.** If the user gave no site, or named several, ask which single site
before going further.

## 2. Pull alerts

```
PEAK:search_alert_tickets(site_ids=[X], status="fault", unassigned=true,
                          include_archived=false, limit=40)
```

Paginate on `next_offset` until `has_more` is false. If zero alerts, say so and stop.

**Exclude alerts with a non-empty `linked_action_ids`** and report the count as "already
actioned". Regrouping them would need unlinking, which is a do-not.

Then pull what the site already has open, so the same job is not raised twice:

```
PEAK:search_action_tickets(site_ids=[X], status="open" | "in_progress" | "on_hold",
                           include_archived=false, limit=50)
```

One call per status. Keep `ticket_id`, `title`, `assignee`, `equipment_ids` and
`linked_alert_ids`.

## 3. Enrich with level and zone

Mandatory, before any grouping decision.

**Never infer level from an equipment name.** `VAV-C3-4-4` is on Level 04 and
`VAV-C4-3-4` on Level 03, and roughly 40% of sites carry no level token at all.

**3a — primary equipment.** The alert's `equipment_ids` may include secondaries; the
rule's primary sensors are authoritative. `rule_id` equals `task_id`.

```
PEAK:execute_graphql_query(
  query_name="tasks.tasks",
  args={"task_ids": [...], "primary": true, "no_functions": true, "limit": 80},
  fields=["task_id", "sensors.equipment_id"])
```

More than one distinct primary equipment: take the one with the most sensors, ties broken
by lowest `equipment_id`, and exclude that alert from location grouping.

**3b — level and zone.** These field paths are not guessable. There is no `zone.name` and
no `level.name`; the zone display name is two same-named hops.

```
PEAK:execute_graphql_query(
  query_name="platform.equipment",
  args={"equipment_ids": [...], "limit": 130},
  fields=["equipment_id", "name", "zone.zone_id", "zone.zone_name.zone_name",
          "zone.level_id", "zone.level.level_name"])
```

**3c — using it.**

- Key on `level_id`, never `level_name`. `L14` and `L14 (NABERS IE)` are different strings
  for what may be one floor.
- A zone counts as location only when 2+ distinct equipment share it. A zone repeating its
  own equipment's name (`KEF-R1`, `VAV 15-3-4-5`) carries nothing — use level alone. A
  shared zone (`CHWS-Plantroom`, `West`, `Car Park`) is tighter than level.
- Level and Zone are two coordinates on the equipment, not a chain. For central plant they
  often collapse (`Chiller / Plantroom / Plantroom`), making plant its own location.

**3d — hold equipment, level and zone against every alert.** This is working material for
the grouping decisions below, not something to show. Do not render it as a table.

## 4. Hold back the long-runners

`time_in_fault_hours > 4380` (6 months) is held out of grouping, flagged as never having
recovered. No tickets proposed. Report the count only, and list them if asked.

Use current fault duration, not creation age. They disagree on roughly 13% of alerts, and
creation age buries live faults on long-lived rules.

## 5. Group, in pass order

**The first pass to claim an alert keeps it.** That is the whole clash rule.

**Pass 0 — a ticket already open covers it.** Check each alert against the open tickets
from step 2. If one is the same job, the alert goes on it instead of a new ticket — two
tickets for one job means two people attend, or nobody does.

Same job means same equipment, or same fault mode in the same place. Related is not
enough: a VAV airflow fault does not belong on a chiller ticket. If you would not defend
the merge to whoever owns that ticket, leave the alert to pass 1. A wrong merge buries it
in someone else's job; a duplicate ticket is the cheaper mistake.

Match on equipment and title, then confirm against the ticket's own alerts with
`PEAK:search_alert_tickets(ticket_ids=<linked_alert_ids>)`. Not every open ticket.

Give the ticket the step 6 title if it now covers more than it says, and change nothing
else on it — if its priority understates the worst alert, say so rather than edit it. Link
in step 9, never with `create_action_ticket`, which drags the alerts off it and leaves it
empty.

**Pass 1 — same equipment.** Any equipment with ≥2 alerts becomes one ticket. Fires on
under 4% of alerts, but prevents a real double-dispatch: airflow block plus insufficient
heating is a blocked box; excessive cooling plus excessive heating is a unit hunting.
Running it first keeps a unit whole.

**Pass 2 — fault mode.** Group by `template_id`, not template category. Category is
coarser and mixes titles and impacts: `VAV - Zone Temperature Broken Sensor` holds both
`VAV00055-2-1` (Comfort) and `VAV00055-13` (Reliability).

Then apply **level density**, which is not a level split:

| | Treatment |
|---|---|
| Head-end group (any size) | One ticket. Never split by level. |
| Attendance, ≤ 8 | One ticket. List levels in the description for routing. |
| Attendance, > 8 | Peel each level holding ≥3 into its own ticket. Sweep the remainder into one "remaining levels" ticket. |

The test is not whether a group spans levels — nearly all do — but whether one level is
dense enough for a dedicated trip. Nine alerts on nine floors split into nine useless
tickets. If the sweep remainder is one alert, it drops to the on-its-own list.

**Keep one ticket under roughly 50-60 alerts.** Not a hard cap, a ceiling to stay aware
of: past it the ticket page slows down and the list is more than one person will work
through. It is not a target either — never merge groups to fill it.

If a group runs over, split it into two or three tickets. For work that needs a trip,
split by location — a ticket covering a few floors is fine, it does not have to be one
floor each. For head-end work, split by equipment type or by rule, since a terminal
session does not care what floor the units are on. Whichever way it splits, say so in
each title so the tickets read as separate jobs.

## 6. Derive fields

| | Pass 1 (same equipment) | Pass 2 (fault mode) |
|---|---|---|
| Title | `{Equipment} - Multiple {Scope} alerts` | `Multiple {Type}s {Level} - {Rule name}` |
| Description | Alert names, one per line | Copy from the template, verbatim |
| Solution | `Refer to linked alerts` | Copy from the template, verbatim |
| Priority | Most **severe** among linked alerts | ← |
| Impact | Shared if unanimous, else most **severe** | ← |

Keep these title forms. Users search on them; do not invent new shapes.

Most-severe, not most-common: most-common demotes a P2 sitting among P3s, and downgrades
Reliability alerts sitting among Comfort ones.

Filling the slots when a group spans values: **Type** takes the nearest common parent
(`Pumps` for CWP + PCHWP), falling back to `Units`; **Rule name** takes the most common.

**Level** names the floors wherever it reasonably can:

| Distinct levels | Slot |
|---|---|
| 1 | That level — `L05` |
| 2 or 3 | All of them — `L03, L05 & L07` |
| 4 or more | `Site-wide` |

`Site-wide` is a last resort. It tells a technician nothing about where to go, and three
floors is still a list worth reading. Count distinct `level_id`s, but write the shortest
name each one carries — `L14`, not `L14 (NABERS IE)`.

Compose description and solution directly, concisely, without presenting for approval.
Where a group mixes templates, summarise very concisely and set solution to
`Refer to linked alerts`.

## 7. Show the results

Write for a facility manager reading this between jobs. Plain sentences, headings that
say what the list is for. Keep the working vocabulary of this skill out of it — no
passes, no density, no scoring, no coverage. The reader wants to know what is broken,
what can be sent out as one job, and who to send it to.

**Lead with the work.** Do not open with a list of every fault at the site — the reader
came for what to dispatch, and a wall of alerts before the first ticket buries it.

1. **Opening line**, in prose: how many faults are open at the site and how many of them
   these tickets cover.
2. **Suggested tickets**:

| Ticket | Alerts | Faults it covers | Send to | Why these go together |
|---|---|---|---|---|
| Title, priority and impact beneath | Count | Names linked to `alert_link` | BMS, Mechanical or Facilities | What they have in common, plus any other trade that may be needed |

3. **Goes on a ticket already open** — the alerts, the `ticket_link`, who has it, and its
   new title if needed. Needs approving like a new ticket.
4. **Needs its own ticket** — any P1 or P2 fault standing on its own, with its level, so
   it gets escalated rather than lost. These are the only single faults worth showing.
5. **Closing line**: account for everything else as counts, not lists — faults already on
   an action ticket, lower-priority ones sitting on their own, and ones faulting more than
   six months without recovering. Offer to list any of those.

**A ticket needs at least two faults behind it.** Around 20% of alerts stand alone and a
third of sites produce nothing else; writing a ticket for each turns this into a ticket
factory. A site with nothing worth grouping gets told so plainly.

Then ask what to act on — which tickets to create, and which links to make.

## 8. Create the tickets

**Ask specifically for the assignee.** The "Send to" column names a trade, not a person.
Do not default to unassigned, do not pick a person yourself, do not batch-assign.

`PEAK:search_users(name=<name>, customer_id=<id>)` — it cannot enumerate, so there is no
picker to offer and the user must name people.

**Nothing is written until every ticket has a resolved `assignee_id`.** If one name fails
to resolve or the site rejects it, stop the batch rather than half-writing.

```
PEAK:create_action_ticket(alert_ticket_ids=[...], assignee_id=<user_id>,
                          title=..., description=..., solution=...,
                          priority=..., impact=...)
```

Check `relinked_from_action_ids` in each response. If an alert moved off another action
ticket, tell the user, because that ticket now covers fewer alerts than it did.

Report each created ticket with its `ticket_link`.

## 9. Link to the tickets already open

One call per target ticket — all the alerts going onto it, one action id:

```
PEAK:update_alert_tickets(ticket_ids=[<alert_ids>], field="linked_action",
                          value=<action_ticket_id>)
```

A linked alert's status follows the action's, so the target must still be live. And
`linked_action` silently replaces any existing link, so only pass alerts that came through
step 2 with an empty `linked_action_ids`. Report any row that comes back `success: false`.

Then the title if it needs it, and nothing else — somebody else is working that ticket:

```
PEAK:update_action_tickets(ticket_ids=[<id>], field="title", value=<new title>)
```
