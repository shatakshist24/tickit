# tickit ✓

**small promises, ticked daily ~**

A gentle family habit journal. Log your small promises in ten seconds, watch your month turn green, and let family cheer you on — no leaderboard, no guilt, partial credit counts.

## Prototype v0.1 (this folder)

Single-file, local-first demo (`index.html`) built 1 Jan 2027:

- Welcome + prototype username screen (passwords are never stored in the prototype)
- Habit picker: template cards + add your own promise
- Today: graded 0–3 tap logging per habit, gym rest-day state, private daily note
- My month: green calendar heatmap per habit, tap a day to fix it, simple stats
- Family: sample circle with weekly summaries + one-tap cheers
- Me: per-habit visibility (only me / family sees weekly count / family sees full calendar), archive, add habit, JSON export
- Data saved in `localStorage` under a versioned schema (`tickit.v1`) — UI versions migrate data, never wipe it

## Roadmap

1. **Accounts + sync:** Supabase (username + password auth, Postgres, row-level security for visibility levels), invite-only family circles
2. **Hosting:** GitHub Pages + GitHub Actions deploy; installable PWA with offline logging queue
3. **Data safety:** versioned DB migrations, soft deletes, backups, export, staging vs production
4. **Dashboards:** in-app React charts (trends, day-of-week consistency, correlations with sample sizes); Power BI as a personal analytics layer
5. **Later:** WhatsApp check-in, reminders, public launch only if family week-2 retention is real

Full product brief: `habit-tracker-mvp-brief.md` (kept with project notes).

## Design

Doodly handwritten journal: cream dotted paper, Caveat headings, sketchy borders, watercolour greens, large tap targets and plain words for parents.
