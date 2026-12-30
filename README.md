# bulk-triage

A PEAK skill that groups a site's open fault alerts into a short list of action tickets, each one a job you can send to one person. You approve the list in chat before it creates anything.

| Ticket | Alerts | Send to | Why these go together |
| --- | --- | --- | --- |
| **Multiple VAVs L03, L05 & L07 - Zone Temperature Broken Sensor**<br>P3, Comfort | 6 | BMS | Same sensor fault, one trip across three floors |
| **Multiple AHUs Site-wide - Running Out of Hours**<br>P3, Energy | 5 | BMS | Same schedule check, done from the BMS without a site walk |
| **VAV-5-12 - Multiple Mechanical alerts**<br>P2, Comfort | 2 | Mechanical | Low airflow and poor heating on the same unit |

Shortened example with made-up faults. In chat, the table also lists the faults in each ticket, linked to PEAK.

## Install

1. Connect PEAK to your AI assistant, which the skill needs: [PEAK AI Connector (MCP)](https://support.cim.io/en/articles/14883828-peak-ai-connector-mcp)
2. On this page, click **Code > Download ZIP**
3. Upload that one zip as a skill: Claude **Customize > Skills**, ChatGPT **Plugins > Skills**, Copilot Studio **Build > Skills**

## Use

```
/bulk-triage <site name>
/bulk-triage <site ID>
```

It works on one site at a time, and asks which one if you don't say. It only starts when you type the command, because it can create live tickets in PEAK.

1. Review the suggested tickets
2. Say which ones to create, and name an assignee for each
3. The skill creates them in PEAK and replies with the links

| In the results | Meaning |
| --- | --- |
| Suggested tickets | Two or more faults on the same equipment, or the same fault across several units |
| Goes on a ticket already open | The same job already has a ticket, so the alerts are linked to it once you approve |
| Needs its own ticket | A P1 or P2 fault that doesn't group with anything else |
| Counted only | Faults already on a ticket, lower-priority single faults, and faults that have lasted more than 6 months. Ask to see any of these |

| Send to | Kind of fault |
| --- | --- |
| BMS | Sensors, actuators, controllers, setpoints and schedules |
| Mechanical | The plant itself: valves, coils, dampers, filters, belts, refrigerant |
| Facilities | Needs the building operator: hours of use, complaints, safety, lost service |

Unless you ask, it doesn't add comments or cost savings, change statuses, archive alerts, or move alerts off tickets they are already on.

## Releases

- **7 Sep 2026**: Alerts can go on a ticket that is already open for the same job, and tickets are kept to about 50 to 60 alerts
- **15 Aug 2026**: First release. Groups a site's open faults into suggested action tickets, then creates the ones you approve
