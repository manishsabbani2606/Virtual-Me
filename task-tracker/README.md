# Daily Work Report Tracker (WorkLog)

A lightweight, single-file web app for logging daily support tasks and attendance,
and exporting a branded **weekly PDF report** for management review.

**Author:** Manish Kumar Sabbani — Technical Support Analyst, TechSquad LLC
**Version:** 2.0

## Quick start

Open **`task-tracker-2.0.html`** in any modern browser (Chrome or Edge recommended).
No installation, no server, no sign-in — it runs straight from the file, fully offline.

## Daily use

1. Click **In** to clock in on arrival, **Out** when you leave.
2. Log each task — description, optional ticket #, category, priority, minutes — then **Add task**.
3. Update each task's status (Open → In Progress → Resolved) as work progresses.
4. Click **Submit** to lock the day.

Every change auto-saves to the browser instantly (a "✓ Saved" confirmation appears).

## Weekly report

In the **Weekly report** section, pick the week's Monday and click **Export PDF**.
The report includes an attendance summary table and full daily task detail, branded for TechSquad LLC.

## Data & backup

- **Automatic:** entries persist in the browser between days.
- **Backup file:** *Save backup file* exports all data to a `.json` you can keep in OneDrive; *Restore from file* loads it back (also on another computer).
- **Auto-save to file (Chrome/Edge):** link a data file once and every change writes straight to it — combine with OneDrive for synced, cross-device history.

## Features

- Task fields: ticket #, category (9 types), priority (Low/Medium/High/Urgent), status, time
- Clock in/out with automatic hour calculation
- KPI dashboard (hours today, task time, open tasks, week total)
- Weekly hours bar chart
- One-click branded weekly PDF report
- Light & dark themes

## Files

| File | Description |
|------|-------------|
| `task-tracker-2.0.html` | The application (current version) |
| `task-tracker.html` | Working copy (identical to 2.0) |
| `Daily_Work_Report_Tracker_Documentation.pdf` | Full project documentation |
| `Weekly_Report_sample.pdf` | Sample of the exported weekly report |

## Tech

HTML + CSS + vanilla JavaScript in one file. PDF generation via [jsPDF](https://github.com/parallax/jsPDF)
(client-side). Charts and icons are inline SVG. Storage uses `localStorage` with optional
File System Access API auto-save. No frameworks, no backend, no telemetry.
