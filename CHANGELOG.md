# Changelog

## v1.3.0 - 2026-12-29

- Synced the AIHOT inventory from 65 to 54 entries (TRAE daily check-in now 50 credits, CodeArts daily 50, new PhanthyWork and 商汤 daily entries, and removed retired campaigns).
- Fixed AStudio coverage matching after the provider was renamed to 讯飞 AStudio (still maps to AStudio-Daily).
- Added 商汤 daily 300 credits coverage to Raccoon-Daily.
- Updated README counts, translated guides, inventory snapshots, and regression tests (existing_repo 9, manual 8, quota_or_free_api 37).

## v1.2.0 - 2026-11-27

- Synced the AIHOT inventory from 61 to 65 entries.
- Replaced index-based coverage mapping with stable provider/title rules so inserted rows cannot attach the wrong provider repository.
- Reclassified WorkBuddy Hy4 flash as quota-only and added current MonkeyCode, Qwen Work, Unisound, and related activities.
- Updated Chinese and translated README counts, inventory snapshots, and regression tests.

## v1.1.0 - 2026-11-24

- Added DuMate, TeleAgent, DeepAI Code, Codar, MonkeyCode, Kakou, Xingchi,
  Trustoken, WPS Lingxi, Croli, Baipiao, AgentRouter, Sub2API, and NewAPI to
  the unified provider scheduler.
- Added explicit status-mode support where the provider exposes a read-only
  status or query action.
- Synchronized the Chinese README and five translated guides with the new
  independent repository table and credential variable names.

## v1.0.2 - 2026-11-23

- Fixed a scheduler test that depended on a locally installed Meoo checkout.
- Verified the Release zip in an isolated extraction directory.

## v1.0.1 - 2026-11-23

- Split MiniMax, Meoo, MobileClaw, and Inkstone into standalone repositories.
- Removed all provider implementation scripts from this repository.
- Changed the runner to discover every provider from adjacent repositories.
- Reclassified the split providers under `existing_repo`.
- Replaced the claim workflow with catalog validation and inventory drift checks.

## v1.0.0 - 2026-11-23

- Added the AIHOT Free Tokens inventory sync with 61 classified entries.
- Added bundled MiniMax, Meoo, MobileClaw, and Inkstone scripts.
- Added a unified provider runner for bundled scripts and adjacent L0NE-6
  provider repositories.
- Added fake-session and subprocess regression tests.
- Added GitHub Actions, privacy rules, usage policy, and third-party notices.
