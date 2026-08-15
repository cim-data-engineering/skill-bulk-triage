---
name: bulk-triage
description: Groups a PEAK site's open fault alerts into a small number of dispatchable action tickets, by equipment and by fault mode with level-density splitting, so a facility manager can assign work to BMS or mechanical technicians in one pass. Only invoke when the user explicitly runs the /bulk-triage slash command. Do not auto-trigger on related phrasing like "group these alerts", "triage the site", "bulk create tickets", or "what should I action". This skill writes live action tickets, so it must be invoked deliberately. Once invoked, stay active for the rest of the session for follow-ups (another site, a re-run, drill-downs) without re-invocation.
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

- [ ] 1 Site resolved
- [ ] 2 Alerts pulled, already-actioned excluded
- [ ] 3 Level and zone enriched from primary equipment
- [ ] 4 Stale gate applied
- [ ] 5 Passes run in order
- [ ] 6 Fields derived
- [ ] 7 Output rendered with coverage line
- [ ] 8 Assignees asked for, tickets written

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

**3d — render the enrichment table**: equipment, level, zone, fault mode, priority. No
dates or fault durations; this table shows location shape.

## 4. Stale gate

`time_in_fault_hours > 4380` (6 months) is held out of grouping into a separate **stale**
table warning that these have never recovered. No tickets proposed. Report the count.

Use current fault duration, not creation age. They disagree on roughly 13% of alerts, and
creation age buries live faults on long-lived rules.

## 5. Group, in pass order

**The first pass to claim an alert keeps it.** That is the whole clash rule.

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
tickets. If the sweep remainder is one alert, it drops to the ungrouped list.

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

Slot-filling when a group spans values: **Type** takes the nearest common parent
(`Pumps` for CWP + PCHWP), falling back to `Units`; **Level** is filled only when every
member shares one, otherwise `Site-wide`; **Rule name** takes the most common.

Compose description and solution directly, concisely, without presenting for approval.
Where a group mixes templates, summarise very concisely and set solution to
`Refer to linked alerts`.

## 7. Output

1. Scope line: in scope, already actioned, stale.
2. Enrichment table.
3. **P1/P2 singletons** above the proposal table, with level, for individual escalation.
4. Proposal table:

| Proposed action title | Linked alerts | Proposed primary assignee | Rationale |
|---|---|---|---|
| Title, priority/impact beneath | Names linked to `alert_link` | BMS, Mechanical or Facilities | Why they group, which pass, any secondary scopes |

5. Ungrouped singletons: alert, equipment, level, priority. No proposed actions.
6. Stale table.
7. Coverage line: every live alert accounted for as grouped, ungrouped, stale or already
   actioned.

**Only groups of ≥2 get tickets.** Around 20% of alerts are singletons and a third of
sites produce nothing else; ticketing each turns this into a ticket factory. A site with
nothing to group gets an honest null result.

Then ask which rows to action.

## 8. Write

**Ask specifically for the assignee.** The assignee column is a trade, not a person. Do
not default to unassigned, do not resolve a person from the scope, do not batch-assign.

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