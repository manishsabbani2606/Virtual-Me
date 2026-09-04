# Daily Work Report Tracker (WorkLog)

A lightweight, single-file web app for logging daily support tasks and attendance,
and exporting a branded **weekly PDF report** for management review.

**Author:** Manish Kumar Sabbani — Technical Support Analyst, TechSquad LLC
**Version:** 2.1 (adds user login)

## Quick start

Open **`task-tracker-2.0.html`** in any modern browser (Chrome or Edge recommended).
No installation, no server — it runs straight from the file, fully offline.

## Accounts & login

On first open you create a profile (name, company, role, email, password) and sign in.
The file can be shared with others — **each person has a private, on-device profile** and
sees only their own timesheets; a **Sign out** button switches profiles. Passwords are
stored hashed (salted SHA-256), never in plain text.

> **On-device only:** accounts and data live in each user's own browser. The author does
> not receive other users' data, profiles don't sync across devices, and the login is a
> convenience gate — not server-grade security. Keep a backup file.

## Daily use

0. **Sign in** to your profile (or create one on first use).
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

- User accounts / login — private, per-user local profiles in one shared file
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
