# Attendance Tracker
> **Unified Minimalist Office Attendance, Grace Time & Compensatory Off Tracker**

A mobile-first web app combining **Grace Time** (`300m` / `16th–15th` cycle) and **Compensatory Off** (`10h` extra / calendar month) on top of **one shared attendance dataset**:

- **Homepage Mode Toggle (`Grace Time` | `Comp-Off`)** — switches Home, Attendance Log, and Office Hours Settings cleanly between Grace Time and Comp-Off views.
- **Shared SPARK Attendance Importer** — imports PDF, screenshot OCR (with calendar auto-crop), Excel/CSV, clipboard image (`Ctrl+V`), and table text across both windows (`P`, `PH`, `OD`, `COFF`, `L`, `H`, `A`), prompting to upload the previous month when toggling to Grace Time during `1st–15th`.
- **Grace Time Engine** — exact `MM:SS` / `HH:MM:SS` deductions, Forenoon (`10:15`–`13:15`) & Afternoon (`14:00`–`17:15`) half-day detection from punch timings, `60:00` daily cap (`Leave (>60m)` highlighted), `300:00` pool exhaustion, and single-punch/holiday/COFF/OD/leave exclusions.
- **Comp-Off Engine** — positive overtime beyond 7h and worked-holiday hours toward `10:00:00` Comp-Off per calendar month.
- **Zero Build Step & Offline Persistence** — Vanilla HTML5/CSS3/JS with `localStorage` persistence and ready for GitHub Pages.

---

## Live Deployment (swaroopvp)

- **Live URL:** `https://swaroopvp.github.io/Attendance_Tracker/`
- **Repository:** `https://github.com/swaroopvp/Attendance_Tracker.git`
