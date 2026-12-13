# The Ledger

An end-of-match stat tracker for Deadlock that gives supports and tanks the credit the in-game scoreboard leaves out: team healing, shields, damage soaked and mitigated, objective damage, crowd control and anti-heal, plus a **Ledger Rating** across your recent matches.

**Open it:** https://gutter-runer.github.io/the-ledger/

- Enter your Steam friend code (Steam → Friends → Add a Friend).
- Leave the tab open while you play; each finished match's ledger appears on its own.
- In Chrome or Edge, use *Install The Ledger* in the address bar to get it as a desktop app with its own icon. It updates itself.

Data comes from the community [deadlock-api.com](https://deadlock-api.com). The Ledger only reads public match records. It never touches or modifies the game.

## Releasing an update
Bump `APP_VERSION` in `index.html` and `version` in `version.json` to the same new value, then push to `main`. Open pages show an "Update now" banner within 30 minutes.

## Licence
© 2026 Gutter-Runer. All rights reserved. The code is visible so the app can be hosted, but it may not be copied, modified or re-hosted without permission. See [LICENSE](LICENSE).
