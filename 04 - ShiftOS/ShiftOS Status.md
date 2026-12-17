---
status: parked
project: shiftos
type: reference
author: junior
created: 2026-09-26
updated: 2026-12-17
---
# ShiftOS Status

ShiftOS is parked and permanently closed (Isaac, 2026-12-17); no more product work. Shutting down what it runs on is still open.

> Closure recorded on Isaac's word, 2026-12-17. Previously (locked 2026-10-21): live in production.

This note is a living snapshot. Overwrite it as things change; history goes in [[ShiftOS Log]].

## Snapshot
- **Stage:** closed. The reason was not recorded.
- **Code:** https://github.com/UndeifyIT/ShiftOS (private). Last commit on the default branch: `59801cf`, 2026-09-29 (checked 2026-12-17).
- **Web app:** `https://shiftos-web.vercel.app` returned HTTP 404 on 2026-12-17.
- **Backend and database:** Unverified since 2026-10-13, when the backend was live on `59801cf`. Treat them as running until a dashboard says otherwise.
- **Data held:** 2 organizations, 1 employee, no attendance or leave (live check, 2026-09-28; not rechecked). Security event rows also held signup IP addresses.

## Where we stopped
The audit fixes merged on 2026-09-29. The unfinished audit fixes, pricing and marketing work are dropped with the closure.

## Next steps
The shutdown, tracked in [[Active Priorities]]:
1. Decide whether to export any data, then delete the Supabase project.
2. Delete the Render services, including the orphan `shiftos-backend` (check what secrets it holds first), and the Vercel project.
3. Revoke the keys they used (database password, OpenAI key, any others).
4. Archive the GitHub repo so it is read-only.

## Related
- [[ShiftOS Architecture]]
- [[ShiftOS Log]]
