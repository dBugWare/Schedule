# Work Schedule Webapp

This is a  website that lets my coworkers view the work schedule at any time. The schedule is basically just a google sheet with extra layers

## 1. Overview

| | |
|---|---|
| **Purpose** | Employees view the schedule on their phones, request changes, and report bugs / give feedback |
| **Live URL** | https://schedule.dbugware.com |
| **Repo** | https://github.com/dBugWare/Schedule |
| **Date started** | `2026-12-04` |
| **Last updated** | `2026-12-05` |

### Features
- [x] Full schedule table for the week, plus a per-person view (pick your name; the phone remembers it)
- [ ] Today's day is highlighted automatically
- [x] Multiple weeks with a week switcher (This week / Next week / Week 3)
- [x] Weeks nobody has filled in show "That week hasn't been scheduled yet"
- [x] Access code required to view
- [x] Last saved copy shows instantly, then refreshes (also works offline)
- [x] "Report a bug / Submit feedback" form that directs to my email
- [x] Anonymous option for bugs, feedback and questions (not for schedule changes)
- [ ] Banners/Reminders for special events
- [ ] Message Board
- [ ] 

---

## 2. How it works

```
 Google Sheet                Google Apps Script            GitHub Pages
 (I edit here)             (web app, "the feed")         (the website)
 ┌──────────────┐  reads    ┌────────────────────┐ JSON   ┌────────────────┐
 │ Input Wk1..3 │ ───────▶  │ Code.gs            │ ─────▶ │ index.html     │
 │ Print Wk1..3 │           │  doGet  -> schedule │        │  shows weeks   │
 └──────────────┘           │  doPost -> sends    │ ◀───── │  sends reports │
                            │            email    │  POST  └────────────────┘
                            └────────────────────┘
```

1. I enters shifts on the **Input Wk#** tabs (dropdowns). The **Print Wk#** tabs are the clean copy.
2. The **Apps Script** reads every tab named `Print Wk#` and returns it as JSON when the website asks.
3. The **website** (`index.html`, hosted on GitHub Pages) fetches that JSON and displays it.
4. When an employee submits the form, the website POSTs it to the same Apps Script, which emails the manager.

The access code is checked by the **Apps Script**, not the website. (Anything in `index.html` is public, so the check can't live there.)

---

## 3. Files

| File | Where it lives | What it does |
|---|---|---|
| `index.html` | GitHub repo (published by GitHub Pages) | The whole website: layout, styling, login screen, week switcher, report form |
| `Code.gs` | Apps Script editor (Sheet → Extensions → Apps Script) | The feed: `doGet`, `getSchedule_`, `parseWeek_`, `doPost`, `authorizeMail` `weeklyRollover` |
| `Images/latte-art.png` | GitHub repo | Browser tab icon |
| `README.md` | GitHub repo | This file |

**Backup tip:** keep a copy of `Code.gs` in the repo (e.g. `apps-script/Code.gs`) with `ACCESS_CODE` left blank, so you can recover it if the Apps Script project is ever lost.

---

## 4. Settings reference

### In `Code.gs` (top of file)
| Setting | What it does | Current value |
|---|---|---|
| `ACCESS_CODE` | Code employees type to view the site. `''` = no code. Changing it (then redeploying) logs everyone out. | _(private notes)_ |
| `NOTIFY_EMAIL` | Where request/bug emails go. `''` = the Google account that owns the script. | _(private notes)_ |

### In `index.html`
| Setting | What it does |
|---|---|
| `API_URL` | The Apps Script web app URL (ends in `/exec`). Must be the `/exec` link, not `/dev`. |

### Built-in limits
- Messages are capped at 1,000 characters.
- Spam guard: at most 10 messages per ~10 minutes, all employees combined.
- Google's daily email limit: about 100/day (regular Gmail) or 1,500/day (Workspace).

---

## 5. Google Sheet requirements

The script finds columns by their **header labels**, so layout can change a bit, but these rules must hold:

- [ ] Tabs are named **`Print Wk1`**, **`Print Wk2`**, **`Print Wk3`**, … (a new `Print Wk4` is picked up automatically)
- [ ] **Row 3** holds the day labels, formatted like `Sunday (12/13)` (the page reads the `(m/d)` to highlight today)
- [ ] **Row 4** holds the column headers `Start`, `End`, `Lunch` (optional), `Hrs` under each day
- [ ] **Column A** holds employee names, starting at **row 5**
- [ ] A row starting with **`Daily Totals`** marks the end of the employee list
- [ ] A column labeled **`Total Hours`** (row 3) holds each person's weekly total
- [ ] Row 1, column B holds the title shown at the top of the page
- [ ] Other tabs (`Input Wk#`, `Lists`, `Data`) are ignored by the site

> **Dates note:** the day labels are built from `TODAY()`, so `Wk1` always means "the current week." Each week the dates move forward but typed shifts do not. Decide on a weekly routine (see section 7).

---

## 6. Setup from scratch

### A. Apps Script
1. In the Sheet: **Extensions → Apps Script**. Paste `Code.gs`. Set `ACCESS_CODE` / `NOTIFY_EMAIL`.
2. Select **`authorizeMail`** in the toolbar and click **Run**. Approve the permissions (one time). You should get a test email.
3. **Deploy → New deployment → Web app**
   - Execute as: **Me**
   - Who has access: **Anyone**
4. Copy the **Web app URL** (`.../exec`).
5. Check it: opening the URL in a browser should show JSON starting with `{"weeks":[...`.

### B. Website
1. Put the URL into `API_URL` in `index.html`.
2. Commit `index.html` (and `Images/`) to the repo.
3. **Settings → Pages**: choose the branch to publish.
4. Custom domain (optional): set it under **Settings → Pages**, add a **CNAME** record at your DNS provider pointing to `<github-username>.github.io`, then tick **Enforce HTTPS**.

DNS provider: `________` &nbsp; Subdomain: `________`

### C. Give coworkers
- Link: https://schedule.dbugware.com
- Access code: #####

---

## 7. Routines

### Updating the website code
- **`index.html` changes:** commit to GitHub, wait 1–2 minutes, hard refresh (Ctrl+Shift+R).
- **`Code.gs` changes:** save, then **Deploy → Manage deployments → ✏️ Edit → Version: _New version_ → Deploy**.
  Saving alone does **not** update the live site. This was the cause of several confusing bugs.

### Weekly schedule routine
- [ ] Input data from new week into Wk3, on Sunday
- [ ] Double check weekly rollover automation triggered successfully
- [ ] Make changes when coworkers swap shifts

### Rotating the access code
1. Change `ACCESS_CODE` in `Code.gs` and deploy a **new version**.
2. Tell employees the new code. Everyone is asked again on their next visit and old saved copies are erased.

---

## 8. Troubleshooting log

| Problem | Cause | Fix |
|---|---|---|
| Shifts show as `TRUE-7.0`, times appear in the "hours" slot | Code assumed 3 columns per day; the sheet has 4 (Start, End, **Lunch**, Hrs) | Script now finds columns by header label |
| A code fix doesn't show up | Old deployment still live | Deploy → Manage deployments → Edit → **New version** |
| Form says "Couldn't send that" | Email permission not granted, or old deployment | Run `authorizeMail` once, then deploy a new version; check **Executions** in Apps Script for the error |
| Request emails aren't in the Inbox | Gmail files mail you send to yourself under All Mail | Set `NOTIFY_EMAIL` to a different address, and/or add a Gmail filter on subject `[Schedule]` |
| Send button stuck on "Sending…" | Form code still looked for a contact box that was commented out | Removed that reference from the send code |
| CSS code visible on the page | Missing `>` at the end of the `<link rel="icon" …>` line | Add the `>` |
| Can't find the anonymous option | Form opens on "Schedule change request", where anonymous is disabled | Checkbox is now always visible, greyed out for schedule changes |
| Changes don't appear on the live site | Browser/GitHub Pages cache | Wait a minute, hard refresh, or use a private window |

### Add new problems here
| Problem | Cause | Fix |
|---|---|---|
| | | |

### Useful checks
- Open the `/exec` URL directly: you should see JSON. A Google sign-in page means access isn't set to **Anyone**. `{"error":...}` tells you what's wrong.
- **Apps Script → Executions** (left sidebar) lists every run and any error.

---

## 9. Change log

| Date | Change | Notes |
|---|---|---|
| 2026-12 | Initial version | Apps Script web app reading the Print tab |
| 2026-12 | Moved site to GitHub Pages | Apps Script now only serves JSON |
| 2026-12 | Fixed column layout bug | Header-based column detection |
| 2026-12 | Added access code | Checked by the Apps Script |
| 2026-12 | Added bug / feedback / change request form | Emails the manager |
| 2026-12 | Added anonymous option | Not available for schedule changes |
| 2026-12 | Added multi-week support | Reads all `Print Wk#` tabs; week switcher on the page |
| | | |

---

## 10. Backlog / ideas

- [ ] Install-to-home-screen (PWA) so it opens like an app
- [ ] "30 min lunch" note on shifts where lunch is checked
- [ ] Per-employee PINs instead of one shared code (lets you revoke one person)
- [ ] Pin shifts to fixed dates so nothing has to be moved each week
- [ ] Shift Swapping

---
