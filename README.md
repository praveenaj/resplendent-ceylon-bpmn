Sample prompt:

```
Create Eraser BPMN for Guest Profile & Data management in a hotel Guest Preference Management system.
Use swimlanes for roles (Guest, Front Office, Reservations, Ambassador, System). Use context7
Model the following workflows separately:

1. Duplicate Profile Resolution
- System detects suspected duplicates (name, email, passport).
- Duplicate flagged in weekly report.
- Reservations officer manually reviews.
- If match confirmed → merge records.
- If mismatch → keep separate profiles.
- Final profile synced with RMS.

2. Traces Workflow
- Guest marked as VIP / Celebration / Transfer requirement.
- Front Office adds a Trace to profile.
- System auto-creates tasks for relevant departments:
  • Housekeeping (flowers, room setup).
  • F&B (chocolates, dietary setup).
  • Concierge (transport, excursion).
- Departments complete tasks and update status.
- GM/RM notified of completion.

3. Preference Collection & Update
- Guest submits pre-arrival form (via Revinate or WhatsApp link).
- Preferences flow into platform.
- Ambassador validates and structures preferences (dropdowns, tags).
- System syncs preferences into RMS guest profile.
- Preferences visible to FO, F&B, Housekeeping dashboards.

4. Guest Profile Overview
- Front Office or Ambassador opens guest profile.
- See: status (in-house, arrival, departure), VIP/repeat/loyalty tags, preferences.
- Profile shows previous stays, future bookings.
- Handover notes shown if guest transfers to another property.

```

cursor rule file:
```
---
description: Best practices for using Eraser BPMN syntax
globs: **/*.eraserdiagram
alwaysApply: true
---
Generate Eraser BPMN syntax. use library https://docs.eraser.io/docs for docs.
- Use clear and descriptive names for processes and tasks
- Keep BPMN diagrams simple and avoid unnecessary complexity
- Utilize subprocesses to break down large processes
- Ensure proper use of gateways for decision points
- Use unique names. If the same name has to be used, incorporate the pool name too to make it unique.
```# resplendent-ceylon-bpmn
