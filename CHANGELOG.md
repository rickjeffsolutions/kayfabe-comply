# CHANGELOG

All notable changes to KayfabeComply will be noted here. I try to keep this updated but no promises.

---

## [2.4.1] - 2026-05-02

- Hotfix for the New Jersey suspension cross-state propagation logic that was silently swallowing errors when the event lookup spanned more than 30 days out (#1337). If you got a false "all clear" on a Texas booking this past month, re-run your clearance checks.
- Fixed a race condition in the purse bond PDF renderer that would occasionally spit out a blank page two. Nobody caught it for three months. Sorry.
- Performance improvements.

---

## [2.4.0] - 2026-03-18

- Overhauled the medical clearance tracker to support commission-specific expiry windows — California and Nevada have different rules and the old system just used whichever was shorter, which was technically safe but annoyed a lot of people (#892). You can now configure per-state thresholds in Settings → Commissions.
- Added bulk TV content advisory submission for multi-market syndication packages. This one took forever because every state's submission portal is its own special nightmare, but it works now for the 14 commissions that actually have a digital intake.
- Minor fixes to the suspension alert email templates.

---

## [2.3.2] - 2026-01-09

- Patched the roster import CSV parser to stop choking on special characters in ring names (#441). El Ligero Fantasma Oscuro del Diablo would like to be in your system without breaking everything.
- Bumped a few dependencies that were flagged in the security audit. Nothing exciting, nothing alarming.

---

## [2.3.0] - 2025-07-24

- First pass at the auto-generated purse bond filing workflow. Covers about 80% of commission formats — I'll keep adding templates as I get examples. If your state commission isn't in the dropdown yet, the manual upload path still works fine.
- Dashboard now surfaces expiring medical clearances in the next 60 days instead of just the next 30. Apparently 30 days wasn't enough lead time for anyone planning arena shows. Message received.
- Performance improvements and some long-overdue cleanup in the event scheduling module.