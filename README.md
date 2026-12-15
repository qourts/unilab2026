# UNILAB 1st Invitational Team Tournament 2026 · Player Portal

Published with GitHub Pages.

- `index.html` is the public portal: live courts, My Games, team matchups, schedule and standings.
- `qourtsadmin/` is **Match Control**, where organizers sign in to score. Only accounts with a staff role can see or change anything.
- `config.js` holds the Supabase project URL and publishable key (both public by design). Never put a secret or service_role key here. Left empty, the portal shows the schedule without results and Match Control says it is not set up.

Do not edit `index.html`, `assets/` or `qourtsadmin/` by hand: they are built from the private admin source repository.
