# BMS vs Mechanical vs Facilities

Scope tells you who fixes it: the controls people or the plant people. It fills the
"Send to" column and decides whether a group is attendance or head-end work.

Attendance and head-end are working labels for deciding how to group. Do not put them in
what the user reads — say the work needs a trip to the unit, or that it can be done from
the head-end.

## Contents

1. [The three scopes](#the-three-scopes)
2. [Picking a scope](#picking-a-scope)
3. [Edge cases](#edge-cases)
4. [Attendance vs head-end](#attendance-vs-head-end)

## The three scopes

**BMS** — anything to do with sensing, signalling or deciding. Sensors reading wrong,
drifting or dead. Actuators not matching their command. Controllers, networks, points,
mappings. And everything the control system decides: setpoints, schedules, sequences,
modes, thresholds, drive settings. The plant would behave if it were told the truth, or
told the right thing.

> Ask: is the fault in what the system knows, decides or commands?

**Mechanical** — the plant itself. Valve bodies, coils, dampers, linkages, filters,
belts, bearings, ducts, pipework, refrigerant, water. Needs tools, parts and usually an
isolation. The controls are right and the plant still fails to deliver.

> Ask: is metal, media or a moving part at fault?

**Facilities** — the building operator has to know or act. Hours of use, after-hours
requests and charging, comfort and fresh-air complaints, safety, or a service the
building has lost today. Almost never sits alone.

## Picking a scope

Pick **every** scope the alert cannot rule out. Fault contacts and Not Operating usually
take all three.

The trade to send it to is the first of those in diagnostic order: BMS, then Mechanical,
then Facilities. Name that one in the "Send to" column and mention the others in the last
column, so whoever attends first knows who to hand it to.

PEAK's own `category` field does not follow this rubric. It tags broken zone temp sensors
as "Mechanical". Use the rubric, not the field.

## Edge cases

| Case | Scope | Why |
|---|---|---|
| Not Tracking Command | BMS | The claim is command against feedback |
| Stuck valve inferred from temperature | Mechanical | No feedback point is being disputed |
| Same valve disobeying its feedback point | BMS | Now it is command against feedback |
| Safety or compliance work | adds Facilities | The operator has to act |
| Energy waste alone | never Facilities | No lost service, no operator decision |

## Attendance vs head-end

Classify on **where the diagnosis starts**, not where the fix lands.

| | Examples | One sitting means |
|---|---|---|
| **Attendance** | Not operating, broken sensor, short cycling, unit fail | One trip. Location matters — apply level density. |
| **Head-end** | Out-of-hours running, schedules, setpoints, overrides | One terminal session. Location is worth nothing — never split by level. |

A unit that is not running may turn out to be a BMS override, but the technician starts
at the unit, so it is attendance work.