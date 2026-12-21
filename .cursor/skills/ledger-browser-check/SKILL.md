---
name: ledger-browser-check
description: >-
  Live-browser checklist for The Ledger against deadlock-api.com using
  Elliott's friend code 96873429. Use local Playwright MCP or a browser on
  Elliott's PC. Cloud containers may get HTTP 403 from the Deadlock API.
---

# Ledger browser check

There is no automated test suite. After a behaviour change, verify the app
in a real browser against live data from deadlock-api.com
(`https://api.deadlock-api.com`). Use Elliott's friend code **96873429**
(in-game name "Parsaw Wact").

## Where to run it

- Prefer **local Playwright MCP**, or a **browser on Elliott's PC**.
- Cloud containers may receive **HTTP 403** from the Deadlock API. A 403
  from the cloud is not proof the app is broken. Re-run the check locally
  or on Elliott's PC before treating it as a regression.
- Serve the page over `http`/`https` (local static server, or the live
  site https://gutter-runer.github.io/the-ledger/). `file://` skips
  `checkForUpdate()`.

Stay gentle with the free API: do not hammer Track, and do not shrink
`POLL_MS` (60 s) or `BACKFILL_GAP_MS` (700 ms) just to test faster.

## Checklist

Open the page, then:

1. Footer shows **v** plus the current `APP_VERSION`, and that value
   matches `version.json`.
2. Enter `96873429` and press **Track**. Status should move off the empty
   prompt. Sidebar nav (Overview, Matches, Heroes, Performance, Squad,
   Match Ledger) should enable.
3. Overview: profile header, Ledger Rating, recent matches. Rank
   estimates must be labelled (`≈` / "estimate"), never as Valve MMR.
4. Matches: cards load; mode and hero filters work. Open one match into
   **Match Ledger** and confirm Team Impact, support/tank credit, and
   both rosters.
5. Heroes, Performance, and Squad each render without a stuck error.
6. Deep link `?id=96873429` loads that ledger without overwriting a
   different saved account if one was already stored.
7. After a cache-key bump, confirm old `ledger.m4.*` (or previous
   generation) keys are gone and new analysed matches use the new prefix.

## Known data gaps (not app bugs)

- deadlock-api only knows matches someone uploaded. Elliott had no
  uploads after 2026-12-14 in the last handoff; missing recent games are
  usually an ingest gap. `force_refetch` does not recover them.
- Some matches appear in history without a breakdown when metadata never
  arrives.
- Unranked lobbies often have few ranked players; "Est. rank –" with a
  hover reason is expected.

Clear test `localStorage` for this origin when you are done if you used
a shared or public browser.
