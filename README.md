# Daily Compass

A small morning and evening check-in for two people. This repository holds only the app's code. Entries live in a private Supabase database, where each person can reach only their own.

- `index.html` is the whole app
- `supabase.js` is the Supabase library (supabase-js 2, unmodified)
- `.github/workflows/keep-awake.yml` contacts the database every four hours so the free plan doesn't pause it
