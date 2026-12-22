# Changelog — Genius Assistant (Public Index)

## v2.9.1 — 2026-12-22
- Updated public showcase and `registry.json` (`pro_release`) to **`v2.9.1`** (clean 12-entry package root: 7 files + 5 folders, secondary docs moved under `docs/`, `V3_MASTER_HINT.md` inside `v3/`).
- Fixed updater `CORE_UPDATE_PATHS` to include `.agent` and `v3` and removed stale PDF/root doc entries. *(Upgrade note: existing `v2.7.1` / `v2.9.0` users should run `python core/cli.py update` followed by `python core/cli.py update --force`, or download the zip once from Gumroad, to pull `.agent/` and `v3/`.)*
- Enforced `proResProfile: "4444"` with a 5-frame Alpha Gate (`yuva444p12le` / `yuva444p10le`) and symmetric `safeLeft == safeRight` vertical margins.

## v2.9.0 — 2026-12-22
- Updated public showcase and `registry.json` (`pro_release`) to **`v2.9.0`**.
- Highlighted the new **`paper-cut-studio`** clean-room skill (procedural paper cut-out explainers, zero bundled assets, native Arabic RTL with `Cairo` & `dir="ltr"` token isolation, cooled dark-paper edges, `NO_MUSIC_HARD_LOCK`).
- Highlighted the new **`V3` Auto-Edit Layer** (`Auto-Router`, portable `GENIUS_WORK_ROOT` / `GENIUS_CACHE_ROOT` configuration, multi-track `V1–V4` `FilmCraft` / `DaVinci Resolve` `OTIO` & `FCPXML` export, `ProRes 4444` Alpha & `QR Alpha` overlays).
- Public repository remains MIT-licensed index & docs only (no paid Pro binaries or `.zip` packages included).
