# tickit ✓

**small promises, ticked daily ~**

A gentle family habit journal. Log your small promises in ten seconds, watch your month turn green, and let family cheer you on — no leaderboard, no guilt, partial credit counts.

Live: https://shatakshist24.github.io/tickit/

## v0.2 — real accounts + sync (1 Jan 2027)

Single-file app (`index.html`) on GitHub Pages, backed by Firebase
(project `tickit-9f82e`, Spark free plan, Firestore in asia-south1 Mumbai):

- Username + password accounts (Firebase Auth; stay signed in on device)
- Family circles with invite codes; anyone can create their own circle
- Habit picker: template cards + add your own promise, each person chooses their own
- Today: graded 0–3 tap logging per habit, gym rest-day state, private daily note
- My month: green calendar heatmap per habit, tap a day to fix it, simple stats
- Family: shared weekly summaries + one-tap cheers, no leaderboard
- Me: per-habit visibility (only me / family sees weekly count / family sees
  full calendar), archive, add habit, JSON export, sign out
- Privacy enforced in Firestore security rules (`firestore.rules`): notes are
  owner-only always; daily entries shared only at calendar visibility;
  weekly aggregates power summary visibility; circles are isolated
- v0.1 local prototype data auto-imports on first sign-in — upgrades migrate
  data, never wipe it

Public Firebase web config lives in `firebase-config.js` (client identifiers,
safe to publish; security is rules + auth). Secrets and family data are never
committed to this repo.

## Roadmap

1. **PWA:** installable, offline logging queue, gentle reminders (FCM)
2. **Data safety:** scheduled backups, staging vs production, versioned migrations
3. **Dashboards:** in-app React charts (trends, day-of-week consistency,
   correlations with sample sizes); BigQuery/Power BI as a personal analytics layer
4. **Later:** WhatsApp check-in; public launch only if family week-2 retention is real
   (revisit the tickit name first — existing Tickit apps in app stores)

## Design

Doodly handwritten journal: cream dotted paper, Caveat headings, sketchy borders,
watercolour greens, large tap targets and plain words for parents.
