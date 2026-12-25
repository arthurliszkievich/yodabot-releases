# ⚡ Yoda Bot v2.2.3 — Official Releases & Distribution

[![Release](https://img.shields.io/badge/Release-v2.2.3-gold?style=for-the-badge&logo=github)](https://github.com/arthurliszkievich/yodabot-releases/releases/tag/v2.2.3)
[![Platforms](https://img.shields.io/badge/Platforms-Windows%20%7C%20Linux%20%7C%20Android-blue?style=for-the-badge)](https://github.com/arthurliszkievich/yodabot-releases/releases/tag/v2.2.3)
[![License](https://img.shields.io/badge/License-Proprietary-red?style=for-the-badge)](https://github.com/arthurliszkievich/yodabot-releases)

Welcome to the official distribution repository for **Yoda Bot v2.2.3**, the premier high-performance automation suite and box management engine for *Dragon Ball Z: Dokkan Battle* (Global & Japan).

---

## 📦 Direct Download Links (Release `v2.2.3`)

Download the release package designed specifically for your operating system:

| Platform / Component | Architecture / Format | Direct Download Link | Description |
| :--- | :--- | :--- | :--- |
| **Windows Desktop** | `x64` (`.zip`) | [📥 **yodabot_2.2.3_windows.zip**](https://github.com/arthurliszkievich/yodabot-releases/releases/download/v2.2.3/yodabot_2.2.3_windows.zip) | Standalone package for Windows 10 & 11. Includes `Launch_Windows.py` (with pure-Python AES fallback for Smart App Control & `--pure-aes`), self-repairing `launch_windows.bat`, SAC/MOTW unblock, and pure-Python Web GUI vault. |
| **Android / Termux** | `ARM64` (`.zip`) | [📥 **yodabot_2.2.3_mobile.zip**](https://github.com/arthurliszkievich/yodabot-releases/releases/download/v2.2.3/yodabot_2.2.3_mobile.zip) | Free Mobile package for Android via Termux ARM64 (free for all Discord server members, with VIP/APEX roles unlocked). Includes `mobile_setup.sh` and global `yoda` command. |
| **Linux Desktop** | `x86_64` (`.zip`) | [📥 **yodabot_2.2.3_linux.zip**](https://github.com/arthurliszkievich/yodabot-releases/releases/download/v2.2.3/yodabot_2.2.3_linux.zip) | High-speed native Cython-compiled `.so` build for Ubuntu, Debian, Fedora, and Arch Linux x64. |
| **Google Auth Helper** | `Android APK` (`.apk`) | [📥 **yoda-auth-helper.apk**](https://github.com/arthurliszkievich/yodabot-releases/releases/download/v2.2.3/yoda-auth-helper.apk) | Dedicated Android companion app that intercepts Google OAuth callbacks, enabling 100% automated Google login in Termux. |

---

## 📖 Official Guides & Documentation

Comprehensive step-by-step installation, authentication, and feature manuals are available below:

- 📖 **[Complete Command Reference (COMMANDS.md)](./COMMANDS.md)**
  - Comprehensive reference of all CLI commands and parameters.
  - Golden Rule of Navigation: `Space + Enter` instant clear & menu return (plus `2x Enter` mid-farm stop).
  - Farming suites (`omega_farm`, `db_story_all`, `kagi`, `eza_run`).
  - Mission batch claiming (`mission`, `auto_mission`).
  - Team builder (`smart_team`), Ultimate Clash (`clash`), and box cleaner (`clean_box`).
  - APEX Web GUI feature walkthrough and 1-click workflows.

- 🖥️ **[Desktop Guide (Windows 10/11 & Linux x64)](./README_DESKTOP.md)**
  - Windows double-click setup & Smart App Control bypass.
  - Linux launchers (`launch_linux.sh` & `start_gui.sh`).
  - Discord OAuth verification & Google Auto-Login via Chrome DevTools Protocol (CDP).
  - Interactive APEX Web GUI walkthrough.

- 📱 **[Mobile Guide (Android Termux & Yoda Auth Helper APK)](./README_MOBILE.md)**
  - Installing Termux, Termux:API, and `yoda-auth-helper.apk`.
  - Zero-friction automated setup script (`mobile_setup.sh`).
  - Touchscreen Web GUI on Android (`http://127.0.0.1:8080`).
  - Google account linking and mobile troubleshooting.

---

## 🌟 What's New in v2.2.3

- 🔐 **Pure-Python AES Fallback (Windows 11 Smart App Control Fix)**:
  - Eliminated `pycryptodome` `_raw_aes.pyd` / `_raw_cbc.pyd` Code Integrity (`0xc0e90007`) crashes on Windows 11 with a built-in FIPS-197 pure-Python AES-128/192/256 (CBC & ECB) fallback (`utils/pure_aes.py`).
  - Uses silent `SetThreadErrorMode`/`SetErrorMode` (`SEM_FAILCRITICALERRORS`) during the initial probe and caches the fallback permanently; `Launch_Windows.py` also persists `venv\.pure_aes_mode` automatically (supports `YODABOT_PURE_AES=1` and `--pure-aes`).
  - `pysqlsimplecipher/decryptor.py` now shows a ~1 min notice and inline `%` progress during `gb.db` updates when pure-Python AES is active.
- 🛡️ **Centralized Tier Gating (`35 Free / 32 VIP / 2 APEX`)**:
  - Unified all 69 commands under a single `REQUIRED_TIER` source of truth enforced centrally by `cli.execute()` (covering aliases and `custom_file` scripts) and synchronized `[VIP]`/`[APEX]` badges in `help`.
  - Free members keep full access to `omega_farm`, `auto_ds`, `custom_file`, `stage`, `area`, `db_story`, `eza`, and `zbattle`, while Portal of Memories (`kagi` / Keys), batch missions (`mission`, `auto_mission`), advanced EZA/medal/Zeni farms, Ultimate Clash (`clash`), and bulk box/shop tools require VIP (`gui` & `hidden_potential` remain APEX).
  - Enforced per-tier save limits (`10` Free / `100` VIP / `250` APEX) in `new` and removed the duplicate `baba_treasure.py` command collision.

## 🌟 What's New in v2.2.2

- 🔍 **Unmasked Google Transfer & OAuth Error Diagnostics**:
  - `network.post_auth_link()` no longer raises raw `HTTPError` on `4xx`/`5xx` responses; it safely preserves API error JSON or structured `http_<code>` payloads while keeping `client_version` auto-healing intact.
  - `commands/transfer.py` now reports exact server error codes/messages, logs technical details to `yoda.log`, and prints actionable hints for `verification_requested` (k-ID), `client_transferred`, `invalid_token`, unlinked Google accounts, and `503`/maintenance.
  - `network.request_gtoken()` now prints a clear `[Hint]` when Google returns `invalid_grant` (expired/reused code or `redirect_uri` mismatch; paste within ~60s).

## 🌟 What's New in v2.2.1

- 🎯 **Mission & Smart Team Fixes (`30556`, `30597+`, `35082`)**:
  - Fixed `No module named 'smart_team'` in `mission.py`, deduplicated category lookups, and avoided clobbering Smart Team decks with `fill=False`.
  - Enforced exact Super (`10..14`) vs Extreme (`20..24`) matching in `change_team.py` (fixing Mission `30556`) and prioritized live/visible `sugoroku_map_ids` (`17370795` over retired/hidden `17330035`).
- 🔑 **Automatic *Portal of Memories* Key Resolver & Error Handling**:
  - Added `KagiService.resolve_portal_key` (resolving exact DB/API keys, costs, and owned balances beforehand), stopped masking `invalid_requiring_card_quest_limitation_conditions` as `unavailable_quest`, and suppressed `Unknown server response` dumps for handled stage errors.
  - Added temporary compliant deck recovery (restoring the original deck on retry failure) and per-run `(stage_id, diff)` block caching for unmet card limitations.
- ⏭️ **Skip Completed Stages in `omega_farm` & `seza_run`**:
  - `omega_farm` skips completed `(stage_id, difficulty)` entries using `/user_areas` and exits cleanly with zero stamina/DS refills when 0 pending; `seza_run` skips completed SEZAs (`max_clear_level >= MAX(level)`) while preserving `--all`/`--force` replay for awakening medals.
- 🪟 **Windows Launcher Python Check**: `launch_windows.bat` verifies real Python 3 (ignoring Microsoft Store `WindowsApps` stubs) with clear Winget/PATH instructions, and `Launch_Windows.py` keeps interactive consoles open on fatal bootstrap errors.

## 🌟 What's New in v2.2.0

- 🆕 **Dokkan Battle Global `6.7.5` Compatibility**:
  - Updated client version + official hash (`6.7.5-2e191f7d...`) across Desktop and Mobile (`config.py`, `config.json`), plus hardened `auto_update_client_version()` fallback so new versions never mix with legacy `6.6.5` hashes.
- 🪪 **k-ID Age Verification Integration (`AgeGateFlowController`)**:
  - Full support for `oauth2_bearer_rails/verification_requested` -> `POST /auth/generate_auth_url` -> callback extraction (`sessionId` / `PASS`) -> `POST /auth/sign_in` (`k_id_session_id`) across **account creation (`new`)**, **login (`load`)**, **Google transfer**, and **Web GUI** (non-blocking HTTP `403` with link).
  - Enforces clear English 18+ restriction handling and prevents saving incomplete `.json` files on underage/cancelled verification.
- 🗄️ **Dokkan `6.7.5+` Database Schema Sync (`gb.db`)**:
  - Added dynamic `sync_models_to_db()` to prune dropped `created_at`/`updated_at` and legacy columns from Peewee ORM models at runtime — fixing `mission`, `db_story_all`, and **Web GUI Box Viewer** card names, rarities, and types.
  - Added hybrid `CardCategoryIdAggregations` support in `smart_team` and `change_team` (with automatic fallback to `card_card_categories` on older DBs).
- ⌨️ **`Space + Enter` Clear Screen & `eza_run`/`seza_run` Enter Fix**:
  - Replaced empty Enter screen-clearing with **`Space + Enter`** in `cli.py` and sub-prompts (`ask_double_enter`), unblocking *"press Enter to run all"* in `eza_run` and `seza_run`.
- 🛠️ **Global CLI & Packaging Fixes**:
  - Fixed `network.get_user_zbattles()` returning integer `0` instead of `[]` (fixing `TypeError` across `eza_list`, `seza_run`, `eza_id`, `eza`, `eza_exact`, `zeni`, and `complete_zbattle_stage`).
  - Fixed `complete_zbattle_stage` CLI full-clear `NameError ('full_clear')`, `sell_cards` integer rarity lookup (`0=N, 1=R, 2=SR`), `sell_medals` wrong-medal loop bug, and `change_team` graceful `'q'` cancellation.
  - **Mobile Free Access** (aligned with Desktop for any Discord member while keeping `VIP`/`APEX` commands exclusive) & **Clean Windows Packaging** (strict exclusion of `venv`/`.pyd` binaries + self-repairing `launch_windows.bat`).
  - **100% English CLI Messages** across auth, k-ID, network refresh, and account transfer prompts.
  - Verified with **284/284 automated tests passing**.

## 🌟 What's New in v2.1.0

- 💎 **Auto-Refill Stamina (`auto_ds_stamina`) + Guardrails**: New toggle in Web GUI (`Auto-Refill DS`) and CLI (`auto_ds on|off|status`). Strictly consumes Aged Meat (`L > M > S`) before Dragon Stones and includes a **0-DS Circuit Breaker**.
- ⚡ **Continuous 1-Click Dokkan Awaken & DS Popup Fix**: Fixed `ReferenceError: confirmSpendDsModal is not defined`, fixed Aged Meat endpoint (`PUT /user/recover_act_with_items`), fixed Web GUI `stdin` deadlock, and fixed medal target math so 77-medal & multi-step awakenings finish in 1 click.
- 🎯 **Mission & CLI Stability Overhaul**:
  - Multi-stage missions (`Mission 4271` 1/8) now advance properly across stages instead of locking on the first stage, plus **2x Enter** graceful stop.
  - Clear terminal & `yoda.log` diagnostics when a stage or mission fails (e.g. `Mission 3006`).
  - Fixed `link_farm` `IndexError`, `unfinished_zbattles` missing `config.ZBattles`, `sell_zeni`, `unfinished_quests`, and `unfinished_events`.
  - `load` without args now lists available saves cleanly; `oauth2_bearer_rails/client_transferred` shows a clear re-import message; `TrainService` stops immediately when training items are exhausted.
- 🖥️ **Cross-Version Windows Web GUI Vault**: `_gui_vault.py` is now version-independent Python (zero `bad magic number` errors on Windows Python 3.12 vs 3.13).
- 🛡️ **Hard Lock Kai Shield & Box SA 20**: Protects F2P/farmable cards from wasting Elder/Grand Kais while allowing explicit 1-Click SA 20 leveling for summonable cards.

## 🌟 Highlights from v2.0.0

- 🚀 **Full APEX Interactive Web GUI**: Browser interface (`http://127.0.0.1:8080`) with card sorting, instant filters, 1-Click Level & SA Max, 1-Click 100% Hidden Potential, and step-by-step Dokkan Awakening with in-browser stamina refill popups.
- 🛡️ **Native Browser Google Auto-Login (CDP)**: Direct Chromium WebSocket automation for Google login—no ChromeDriver downloads, selenium-wire, or proxy configurations needed on Desktop.
- 📲 **Android Companion Helper**: `yoda-auth-helper.apk` enables 100% automated Google login on Android Termux.
- 🔄 **Game Version Auto-Update**: Self-healing engine that detects new Dokkan Battle client versions and updates hashes dynamically.
- ⚡ **Dedicated OS Packaging**: Strictly clean builds with zero cross-platform script pollution and fully compiled in-RAM GUI vaults.

---

## 💬 Community & Support

Join the official Yoda Community on Discord for roles, news, updates, and discussion.

