# 1. Use Streamlit for the app and Supabase (Postgres) for meal logs

Date: 2026-12-14
Status: accepted

## Context

v1 logs meals from a phone browser, from anywhere (mess, canteen, food stalls), against daily targets. Constraints: one user; free hosting only; a Windows laptop limited to Microsoft Store apps with 8 GB RAM; Python is the language I know best; target date 10 January 2027. Logs must be visible on any device and survive browser data being cleared, so they need online storage.

## Decision

Streamlit for the interface, hosted free on Streamlit Community Cloud. Meal logs stored in a Supabase free-tier Postgres database. Database credentials live in Streamlit secrets, never in Git.

## Options considered

- **Supabase (Postgres):** a real SQL database, natural for weekly averages and the v2 recommendations. Free projects pause after one week without activity; daily logging prevents that, and data survives a pause. More setup.
- **Google Sheet:** never pauses, simplest setup. Weaker for queries and analysis, and teaches Google API credentials rather than SQL.
- **Device-only storage in the browser:** no account needed, but logs are lost if browser data is cleared and can't be seen on another device. Rejected.
- **Custom web front end (HTML/JS plus an API):** more control, far more work than the v1 timeline allows. Rejected for v1.

## Consequences

- Easier: everything is Python; SQL for analysis; deploys straight from GitHub.
- Harder: the database password must be handled as a secret; network calls can fail, so saving a meal needs error handling.
- Risk: Streamlit Community Cloud puts apps to sleep after 12 hours without visits, so the first log each morning may miss the 60-second target. Measure in week 4 and revisit hosting if it fails.
- Revisit if Supabase's free-tier pausing rules or limits change.