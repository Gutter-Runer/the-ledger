# HANDOFF.md — The Ledger

_Written 2026-12-21 from the Claude project handoff and the `the-ledger` git repo at commit `69e7f20` (v4.0.1). Assume no prior context._

This repository is **only The Ledger**, a Deadlock stat-tracker web app. A separate local-only Hidden King announcer voice mod existed in the same Claude project; it does not live here and is out of scope for this repo.

| | The Ledger |
|---|---|
| What | End-of-match stat tracker that gives supports/tanks credit, plus profile, history, rating, squad, etc. |
| Status | **Shipped and live**, v4.0.1, https://gutter-runer.github.io/the-ledger/ |
| Lives in | GitHub repo `Gutter-Runer/the-ledger` (branch `main`, served by GitHub Pages from root) |

---

## 1. Goal, stack, hosting

- **Goal:** Extended end-of-match stats that credit supports and tanks (team healing, shields, damage soaked/mitigated, objective damage, crowd control, anti-heal), grown into a full personal tracker with a support/tank-aware **Ledger Rating**.
- **Hard principle:** It is a **separate app that only reads public match data**. It never injects into, reads memory from, or modifies the game (ban risk; Elliott explicitly chose this).
- **Stack:** One self-contained static page: vanilla HTML/CSS/JS in a single `index.html` (~117 KB, 1,583 lines), no framework, no build step, no backend. Data from the free community API **https://api.deadlock-api.com**. State/caching in the browser's `localStorage`. Installable as a PWA (`manifest.webmanifest`). Google Fonts: Cinzel, Barlow Condensed, Cormorant Garamond.
- **Hosting:** GitHub Pages, repo `Gutter-Runer/the-ledger`, branch `main`, folder `/ (root)`. Public repo with an **all-rights-reserved** licence (no open-source licence, by Elliott's choice). The repo is public only because free GitHub Pages requires it.
- **Design vision:** Deadlock-inspired 1920s art-deco/occult look: dark teal background (`#0d1413`), brass/gold accents, "Hidden King gold vs Archmother blue" team colours. Dashboard layout inspired (layout/UX only) by a screenshot of the "Deadlock Labs" tracker Elliott liked: left sidebar, bold profile header, side cards, rich match cards. The Ledger keeps its **own name, palette and branding**.
- **Elliott's account:** Steam friend code **96873429** (in-game name "Parsaw Wact"). Currently **unranked**, mostly plays Standard (unranked) mode.

---

## 2. Repo structure

```
the-ledger/
├── index.html            # THE ENTIRE APP: markup, CSS and JS (APP_VERSION = "4.0.1")
├── version.json          # {"version": "4.0.1"}, polled by open pages to show "Update now"
├── manifest.webmanifest  # PWA manifest (name, theme #0d1413, icons)
├── favicon.ico           # brass diamond sigil
├── icon-192.png / icon-512.png
├── README.md             # usage + release steps + licence summary
├── LICENSE               # © 2026 Gutter-Runer, all rights reserved (custom text, NOT an OSS licence)
├── HANDOFF.md            # this file
└── .cursor/rules/        # agent constraints for this repo
```

- Live URL: https://gutter-runer.github.io/the-ledger/
- Friend's ledger deep link: `?id=<friend code>` (used by the Squad page; doesn't overwrite the saved account).
- Clone: `git clone https://github.com/Gutter-Runer/the-ledger`

---

## 3. Hard rules & constraints

1. **NEVER touch the game.** No injection, overlays hooked into the game process, memory reading or file modification. Separate app only (ban risk; Elliott's explicit rule). An in-game Panorama end-screen mod was considered and rejected.
2. **Licence stays all-rights-reserved.** Don't add MIT/GPL/any open-source licence. Footer shows "© 2026 Gutter-Runer".
3. **Don't copy other trackers' branding.** "Deadlock Labs" was layout inspiration only. Keep The Ledger's name, sigil, and brass-and-teal look.
4. **Estimates must be labelled as estimates** ("≈ Sentinel 1", "estimate"). Never present the predicted rank as Valve's MMR.
5. **Be gentle with the free API:** poll every 60 s (`POLL_MS`), 700 ms between backfill requests (`BACKFILL_GAP_MS`), sleep 10 s on HTTP 429, batch rank lookups 200 IDs at a time, cache everything per match in `localStorage`, and cache benchmarks for 24 h.
6. **Release = bump two places together:** `APP_VERSION` in `index.html` **and** `version` in `version.json`, then push to `main`. Open pages check `version.json` every 30 min and show an "Update now" banner. If they don't match, the banner loops forever or never shows. Docs/rules-only changes do **not** bump the app version.
7. **Cache-shape changes need a new cache key.** Analysed matches are stored as `ledger.m5.<match_id>`. If you change the shape of `analyse()` output, bump to `ledger.m6.` **and** update the purge regex in `init()` (currently `/^ledger\.m[34]?\./`; it must also remove `ledger.m5.*`).
8. **Single file, no build step.** GitHub Pages serves the repo root as is. Keep it that way unless there's a strong reason.
9. **Elliott does GitHub settings himself.** He created the repo and turned on Pages (Deploy from a branch → `main` → `/ (root)`).
10. **Update checks only work when hosted.** `checkForUpdate()` is skipped unless `location.protocol` starts with `http`, so old zip/installer copies never auto-update. Point people at the URL.

Agent-facing copies of these rules live in `.cursor/rules/`.

---

## 4. deadlock-api facts (verified 2026-12-13 to 12-21)

- Base: `https://api.deadlock-api.com`. Free, no key, fair-use rate limit. It was **blocked from the Claude cloud container**, so it was tested through a browser. It's reachable normally from a local machine.
- The API **only knows matches someone uploaded**. There's no fixed schedule. Players who aren't connected get patchy, delayed coverage. Uploader: https://deadlock-api.com/ingest-cache (one-time drag-and-drop of Steam's `httpcache` folder, or a background tool; it reads only Steam's download cache).
- Typical delay after a match: 2 to 10 minutes. Sometimes the metadata never arrives (the match then shows in history without a breakdown).
- `match_result` in match history = **winning team**, not win/loss for the player. The app treats a win as `match_result === player_team`.
- In `match_info.players[].stats[-1]` (last snapshot): `teammate_healing` (healing on others; `player_healing` **includes self-healing**, so it's only a fallback), `absorption_provided` (shields; `teammate_barriering` is now always 0), `player_damage_taken`, `damage_mitigated`, `boss_damage` (= objective damage), `heal_prevented` (anti-heal), `player_damage`, `net_worth`, `shots_hit`/`shots_missed`.
- Crowd control: `match_info.damage_matrix`, sources whose `source_details.stat_type[index] === 6` are CC in **milliseconds**.
- **Unranked matches have no lobby badge** (`average_badge_team0/1` = 0). Ranked ones do (badge = tier*10 + subrank).
- Modes: `game_mode === 4` → Street Brawl; `match_mode` 4 = Ranked, 1 = Standard/unranked, 3 = Bots, else Custom.
- Rank index used by the app: 0 = Initiate 1 … 65 = Eternus 6 (11 tiers × 6 subranks).

**API endpoints used:** `/v1/assets/heroes`, `/v1/assets/items/by-type/upgrade`, `/v1/assets/ranks`, `/v1/players/{id}/match-history`, `/v1/matches/{id}/metadata`, `/v1/players/{id}/rank`, `/v1/players/{id}/rank/image?format=webp`, `/v1/players/rank?account_ids=`, `/v1/players/steam?account_ids=`, `/v1/players/{id}/mate-stats`, `/v1/analytics/player-stats/metrics`.

---

## 5. Key algorithms (in `index.html`)

- **`analyse(meta)`** turns `/v1/matches/{id}/metadata` into compact cached rows per player: K/D/A, souls, hero damage, accuracy, `heal` (teammate_healing), `barrier` (absorption_provided), `support = heal + barrier`, `antiheal`, `cc` (seconds), `taken`, `mitig`, `tank = taken + mitig`, `obj` (boss_damage), denies, items (unsold, last 24), plus a team timeline of souls/damage from stat snapshots.
- **Tank discount:** `tankEff = tank / sqrt(1 + deaths)` so feeding isn't rewarded.
- **Team Impact:** for each of 6 areas `[dmg, support, tankEff, obj, cc, kp]` (kp = (kills + assists) / team kills), take the player's share of their team's total, average the 6 shares, then multiply by team size × 100. **100 = exactly a fair share.**
- **Role played** (from behaviour, not hero): `assignRoles()` picks the first that fits, where "even" is 1/teamSize. `support`: support share ≥ max(0.3, 1.8 × even) and support/min ≥ 250, or ≥ 100 unless they earned carry with ≥ 1.3 × even damage. `frontline`: tankEff share > 1.15 × even and > dmg share. `carry`: average of dmg and souls shares ≥ even. `pusher`: obj share ≥ 1.5 × even and obj/min ≥ 100. `playmaker`: assist share ≥ 1.2 × even and ≥ 10 assists (if both fit, the one further past its bar). Else `flex`. It also runs on cached matches as they are read, so rule changes relabel old matches without a cache bump.
- **Ledger Rating** = average Team Impact of the last **20** analysed matches (`RATING_WINDOW`). Tiers: 0 Passenger, 85 Contributor, 100 Pillar, 115 Linchpin, 130 Kingmaker.
- **Awards:** Lifeline (support), Iron Wall (tank), Wrecking Crew (obj), Puppeteer (cc), Wingman (assists), Spoilsport (antiheal).
- **Estimated rank (`predicted`)**: lobby level = Valve's average badge if ranked. Otherwise the average current rank of other lobby players (`/v1/players/rank`) blended with a **pool** of all ranked players from your last 20 lobbies (`POOL_MIN = 5`, `POOL_WEIGHT = 3`). Then nudge by `(impact - 100) / 10` sub-ranks, capped at ±6 (one tier). Overall = **median** of the last 20 estimates (needs ≥ 3). Elliott's showed ≈ Sentinel 1 on 12-14, with usual lobby level around Acolyte 4–5.
- **Benchmarks ("vs players like you")**: `/v1/analytics/player-stats/metrics?bucket=hero&min_average_badge=…&max_average_badge=…` over ±1 tier around actual (else estimated) rank. Percentile interpolated from published p1…p99. Cached as `ledger.bench.<lo>-<hi>` for 24 h.
- **Squad:** `/v1/players/{id}/mate-stats`, mates with ≥ 5 shared matches, top 15.
- **Polling/backfill:** `poll()` fetches match history every 60 s. On a new top match it jumps to that ledger, flashes the tab title, and (if alerts are on) sends a notification and chime. `backfill()` analyses the newest `depth()` matches (50, +50 per "Analyse 50 more", stored in `ledger.depth`).

**localStorage keys:** `ledger.account` (saved friend code), `ledger.m5.<match_id>` (analysed match; oldest 50 dropped if storage is full), `ledger.bench.<lo>-<hi>`, `ledger.depth`, `ledger.alerts` ("1" = on).

**Input parsing:** accepts a friend code (account ID, up to 10 digits), `[U:1:N]`, or SteamID64 (`7656…`, minus `76561197960265728`).

**Testing done:** each release was tested against live API data in a browser (a public player's account, and Elliott's for v3.0.2/v4), and test data was cleared afterwards. There's **no automated test suite**.

---

## 6. Version history (all live, all in git)

| Version | Commit | What |
|---|---|---|
| v1 (not in git) | — | Single file `Deadlock Stat Tracker.html`: enter friend code, polls every 60 s, Team Impact for all 12 players, awards, sortable table, art-deco style, embedded SVG favicon. Offline zip + installer copies existed outside this repo and never auto-update. |
| 2.0.0 | `c4ece22` | Profile (rank, Ledger Rating + tier, role split, trend chart), Matches, Heroes, Match Ledger. localStorage cache, backfills last 50. PWA manifest/icons/version.json. |
| — | `992a103` | All-rights-reserved LICENSE + footer notice. |
| 2.1.0 | `d603fee` | Predicted rank per match + overall predicted vs actual rank ("Rank Check"). |
| 3.0.0 | `135fc25` | Dashboard redesign: sidebar (Overview/Matches/Heroes/Performance/Match Ledger), profile header + win/loss streak, side cards (rank actual vs est, rating, performance, top heroes), rich match cards (portrait, ribbon, K/D/A, items, both rosters), mode + hero filters, contrast/mobile polish. |
| 3.0.1 | `32ec3f4` | Item icons shrink to fit narrow windows. |
| 3.0.2 | `7895beb` | Rank estimate fixed for unranked lobbies (pooling) + reasons shown when missing. |
| 4.0.0 | `13dae3a` | Squad page, "vs players like you" percentiles, Tonight recap + opt-in alerts/chime, builds column + soul-lead timeline, share-as-image, hero pages, "Analyse 50 more", tank credit discounted by deaths. |
| 4.0.1 | `69e7f20` | Hero page placeholder portrait; percentiles from your average. **Current live version.** |

---

## 7. Key decisions & dead ends

### Decisions (with reasons)

- **Stat tracker as a separate web app, not an in-game mod.** A Panorama end-screen mod could only show stats the client already receives, breaks every patch, and injecting is a ban risk. An overlay window was offered, but Elliott chose a plain tracker page.
- **Host on GitHub Pages** for over-the-air updates (Elliott chose this over re-sending zips).
- **Public repo + all-rights-reserved** (Elliott chose this over a private repo on Cloudflare Pages/Netlify). Any web page's code is visible anyway, so the notice is the real protection.
- **v2 scope** = Profile, history, rating first (option A). The squad page came later in v4.
- **Predicted rank built as a clearly labelled estimate** (Elliott said "Yes, build it").
- **v4: all six improvements** (Elliott: "Can we do all of them").
- **Didn't install the "ui-ux-pro-max" Claude plugin** Elliott linked. It's generic design catalogs; a UX checklist pass was done by hand instead.

### Dead ends / corrections (don't repeat)

- **Unranked matches don't carry a lobby rank.** The first idea (use `average_badge_team*` for every match) failed because it's 0 for unranked games.
- **Requiring ≥ 4 ranked players per lobby** left Elliott's estimates stuck on "Working it out…" forever. His unranked lobbies usually have only 0–2 of 11 players with a current rank. Fixed in v3.0.2 with the cross-lobby pool.
- **`teammate_barriering` is always 0** now. Use `absorption_provided` for shields.
- **`player_healing` includes self-heal**, so use `teammate_healing` for support credit.
- **Raw `damage taken` rewarded feeding**, so v4 divides it by `sqrt(1 + deaths)`.
- **The GitHub repo was first created private** (Pages needs public on free plans), and the first Pages save didn't take. Elliott had to redo Source → "Deploy from a branch" → `main` / root.
- **`force_refetch` on match history doesn't recover missing matches.** The data simply isn't in deadlock-api until someone uploads it.

---

## 8. Current state & known issues

The Ledger v4.0.1 is live and working.

- **Open issue (data, not code):** deadlock-api had **no matches for Elliott after 2026-12-14** (his account showed no uploads). The Ledger doesn't cache the match list, so the gap is upstream. **Fix is on Elliott's side:** use https://deadlock-api.com/ingest-cache (one-time `httpcache` upload or the background tool). Uploading his cache also backfills every game his friends played *with* him, but not their solo games. **His call; nothing has been changed.**
- Estimated rank is a rough guide (few ranked players in his lobbies). Matches can show "Est. rank –" with a hover reason.
- Some matches never get detailed metadata from the API; they appear in history without a breakdown.
- `localStorage` limit: when full, the oldest 50 cached matches are dropped silently.
- Obsolete offline zip/installer copies existed outside this repo. They work offline but never auto-update. Don't distribute them. This repo does not contain those artefacts.
- No automated tests, no linting. `index.html` is one 1,583-line file.

---

## 9. Next steps (maintenance mode)

1. If Elliott uses the deadlock-api ingest tool, confirm new matches appear and the Tonight/streak/rating views refresh correctly.
2. Optional: show a "the API hasn't received your recent games" hint when the newest match is more than ~2 days old, linking the ingest-cache page.
3. Optional cleanup: consider splitting `index.html` into modules only if hosting stays a no-build-step static root.
4. When changing anything: bump `APP_VERSION` + `version.json` together. If `analyse()` output changes, bump the cache key and update the purge regex (rule 7). Test against the live API in a real browser with Elliott's friend code `96873429`.
