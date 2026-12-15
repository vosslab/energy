# Changelog

## 2026-12-14

### Fixes and Maintenance

- Treat Ecobee sensor capability values of `unknown` as unavailable readings instead of
  converting them to integers and failing dashboard generation. Initialize each sensor's
  temperature, humidity, and occupancy independently so missing readings cannot reuse values
  from another sensor. The dashboard excludes unavailable readings from its averages.

### Removals and Deprecations

- Prune repository-owned tests that pin presentation details, generic helper examples, a module
  docstring, an HTTPS prefix, and duplicate freshness outcomes. Remove six skip-only placeholder
  modules and an unreferenced Pyright test configuration. Leave propagated checks and support
  unchanged.
- Remove the HTML test module's global Ecobee replacement and the freshness tests' persistent
  `sys.modules` stub. Retain distinct stale-data display/control behavior, WeMo discovery/recovery,
  price statistics, unavailable Ecobee readings, credential persistence, and pickle security checks.
- Reduce credential scope round trips to the application's representative `SMART_WRITE` scope
  and stop pinning the AWTRIX progress-bar RGB value. Scope-specific variant and exact presentation
  coverage are intentionally dropped.

### Developer Tests and Notes

- Add an offline regression using real Pyecobee sensor objects to cover available, unknown,
  and omitted readings. Reproduce the reported integer-conversion failure before the fix.
- Before pruning, verify all six Ecobee tests and focused pyflakes checks on Debian Python 3.11.2. Confirm
  the running dashboard loop resumes writing fresh `ecobee.json` with eight reporting sensors
  and one unavailable sensor, without restarting the tmux session.
- Record the repository-owned baseline as 40 passing cases and six skipped modules. Propagated
  hygiene tests are outside the pruning inventory.
- After pruning, retain 18 passing cases across four repository-owned modules. Verify focused
  pyflakes checks, full-suite collection (1,162 cases), no references to removed test files, and
  an unchanged production-file checksum. The propagated checks are collected but not rerun.

## 2026-11-17

### Fixes and Maintenance

- Synchronized shared style guides, tests, and repository support files from the starter template.

## 2026-11-13

### Fixes and Maintenance

- Fix WeMo discovery failures passing a missing URL to pywemo and then reading state from
  a missing device. Clear stale handles on reconnect, mark connections ready only after
  discovery succeeds, and retry unavailable plugs on the next control action while other
  plugs continue. Remove the redundant discovery probe.
- Replace the hardware-only WeMo test skip with mocked regression coverage for unavailable
  URLs, failed descriptions, recovery, and continued control of other plugs.
- Validate the WeMo regression tests, ComEd freshness tests, and repository pyflakes checks
  with Debian's `/usr/bin/python3` (Python 3.11.2): all 81 tests pass.
- Synchronized shared style guides, tests, and repository support files from the starter template.
- Fix new Bandit findings: initialize the ComEd cache with owner-only permissions, mark MD5
  file checksums as non-security uses, and restrict Ecobee pickle globals to the types needed
  for existing credentials, including a constrained scope-enum lookup. Add offline tests for
  credential round trips and rejection of arbitrary globals and attribute lookups.
- Remove shebangs and executable bits from the four flagged HTML scripts. Add main guards to
  the ComEd plot script, remove its unused variables, and make the AWTRIX ComEd display
  executable.
- Split sports configuration and API fetching into
  [../awtrix3/sports_schedule_sources.py](../awtrix3/sports_schedule_sources.py) so the display
  script meets the source line limit without changing its layouts or CLI.
- Remove stale documentation links and the unused `bluepy` dependency after battery arbitrage
  was removed in favor of its separate repository.
- Refresh [CODE_ARCHITECTURE.md](CODE_ARCHITECTURE.md) and [FILE_STRUCTURE.md](FILE_STRUCTURE.md)
  from current entry points, manifests, launchers, and build scripts. Document the sports module
  split, dashboard JSON/build/deploy flow, disabled sports delivery in the main AWTRIX sender,
  runtime outputs, updated test gates, and deployment checks that still need live verification.
- Verify the fixes on Debian Python 3.11.2: the full test suite passes with 1,283 tests passed,
  six skipped hardware-dependent modules, and one existing AWTRIX guide line-limit warning.

## 2026-06-10

### Additions and New Features

- Add canonical `HYGIENE_SKIP_DIRS` frozenset to `tests/git_file_utils.py` containing `.git`, `.venv`, `__pycache__`, `legacy`, and `old_shell_folder`. All repo-wide hygiene lint tests (`test_pyflakes_code_lint.py`, `test_ascii_compliance.py`, `test_whitespace.py`, `test_import_dot.py`, `test_import_star.py`, `test_init_files.py`, `test_import_requirements.py`, `test_indentation.py`) now reference this constant instead of each maintaining their own local copy.
- Reference `HYGIENE_SKIP_DIRS` from `tests/conftest.py` as `HYGIENE_SKIP_DIRS` so the skip-dirs set is visible to callers that inspect conftest.
- `test_indentation.py` now uses a shared `path_has_skip_dir()` helper (using `SKIP_DIRS`) instead of an ad-hoc `startswith("old_shell_folder/")` check.

### Fixes and Maintenance

- Port stale-price logic from generated `html/dashboard.js` into the TypeScript source `html/dashboard.ts` so the fix survives future builds: widen `ComedData.current_rate` and `predicted_rate` to `number | null`, add optional `stale?: boolean` field, update `colorPriceHtml` signature to `number | null | undefined` returning a gray `???` span when null, and add `priceStale` gate in `renderComed` guarding gas-equivalent display and the House Usage Status badge (`Unknown` when stale). Rebuilt via `scripts/build_dashboard.sh`; both `html/build/dashboard.js` and `html/dashboard.js` regenerated from source. `html/dashboard.js` is git-ignored (generated).

- Fix `tests/test_comed_freshness.py`: replace three hardcoded `8.5` assertions with `therm.STALE_FALLBACK_PRICE_CENTS` so the test does not assert a tunable constant directly. Add `pytest.importorskip("yaml", "numpy", "requests")` guards before `import comed_price_display` so missing awtrix3 deps skip collection cleanly. Add `pytest.importorskip("pywemo")` at the top of `test_wemo_choose_action_disables_when_stale` so environments without pywemo skip the test rather than erroring. pyflakes clean; 11 tests pass.
- Audit `awtrix3/comed_price_display.py`: remove leading blank line so shebang is on line 1; move `import colorsys` from PIP3 block to Standard Library block; move `from requests.auth import HTTPBasicAuth` in-function import to module-level as `import requests.auth` (used as `requests.auth.HTTPBasicAuth`); delete dead function `get_current_price()` (unreferenced, also contained non-ASCII cent sign). pyflakes clean; 11 tests pass.
- Fix `getLastPriceTimestampSeconds` in `energylib/comedlib.py`: replace `item.get("millisUTC", 0)` with an explicit `"millisUTC" not in item` / `continue` guard so items missing the key are skipped rather than silently treated as epoch 0. All-missing data now returns `None`, causing `isPriceDataFresh` to return `False` (stale) as intended.
- Add return type annotations `-> float | None` to `getLastPriceTimestampSeconds` and `getAgeOfLastPriceSeconds`, and `-> bool | None` to `isLastPriceFromCurrentHour` in `energylib/comedlib.py` for consistency with the newer `isPriceDataFresh` and `formatCliStatusLines` methods.
- Fix TypeError in `scripts/generate_dashboard_data.py` log line: `comed['current_rate']` is intentionally None when the feed is stale, causing `:.1f` to raise TypeError inside the try/except, making the log print FAILED on every stale cycle. Guard with `rate_str = f"{comed['current_rate']:.1f}c" if comed['current_rate'] is not None else "stale"`.
- Guard `readThermostatDefs()` in `energylib/ecobeelib.py` against an empty or fully commented-out `ecobee_defs.yml`. `yaml.safe_load` returns `None` in that case, which previously produced a cryptic `TypeError: 'NoneType' object is not subscriptable`. Now raises a clear `ValueError` naming the config file. Root cause of the field failure was `/etc/energy/ecobee_defs.yml` having all three lines commented out.
- Fix ComEd stale-price reporting: the 5-minute price feed froze at 2:10pm and consumers reported the frozen price as current roughly 7 hours later. Root cause was that freshness was inferred per consumer (the awtrix3 display used a clock-minute check `minutes_past_hour <= 15`, while other consumers had no staleness guard at all).
- Add a single freshness authority in `energylib/comedlib.py`: module constant `STALE_PRICE_SECONDS` (20 min), a strict-boolean `isPriceDataFresh(data, now_seconds)`, and `formatCliStatusLines()` so the CLI prints `???` / `Unknown` when the feed is stale. No getter return contracts changed.
- Make the awtrix3 display age-first in `awtrix3/comed_price_display.py`: `compile_comed_price_data(data=None, now_seconds=None)` now checks `isPriceDataFresh` first and deletes the minute-only branch that showed stale data as a "previous hour" price. A stale feed shows `???`; a fresh prior-hour sample keeps the orange progress bar.
- Show `???` / `Unknown` in display consumers when the feed is stale: `energylib/htmltools.py` (the `comed.html` status header) and `scripts/generate_dashboard_data.py` plus `html/dashboard.js`. The `api/comed.json` payload now emits `current_rate` and `predicted_rate` as null with `stale: true`, and the renderer shows `???` and `Unknown`.
- Fail safe in control consumers when the feed is stale: `apps/wemoPlug-comed-multi.py` disables all plugs (fail safe off), and `apps/thermostat-comed.py` substitutes an app-local `STALE_FALLBACK_PRICE_CENTS = 8.5` and runs the normal price decision to conserve energy.

### Developer Tests and Notes

- Add `tests/test_comed_freshness.py` with deterministic coverage of `getAgeOfLastPriceSeconds` (newest-pick, ms-to-s conversion, missing `millisUTC` treated as stale), `isPriceDataFresh`, the awtrix3 gate (stale shows `???`; prior-hour shows the orange bar), the CLI helper, and the control-app stale behavior.

## 2026-04-06

### Additions and New Features

- Add new static HTML + TypeScript energy dashboard (`html/dashboard.html`, `html/dashboard.ts`) with Chart.js price chart, dark mode (system-detected via `prefers-color-scheme`), and independent panels for ComEd/Ecobee/Solar that load in parallel.
- Add `scripts/generate_dashboard_data.py` to generate JSON data files for the dashboard, replacing Python CGI rendering with cron-generated static JSON.
- Add `scripts/deploy_dashboard.sh` to copy dashboard static files to web root.
- Merge `gen_html` and `gen_dashboard` into single `gen_dashboard` tmux session in `run_all_tmux.sh`; `generate_dashboard_data.py` now also writes `comed.html` directly (no atomic `.tmp` since `/var/www/html/` is file-writable but not directory-writable).
- Add links to new dashboard from `html/house.py` and `html/fullhouse.py`.

### Fixes and Maintenance

- Simplify deploy to flat layout: `dashboard.js` served alongside `dashboard.html` instead of in a `build/` subdirectory. Avoids needing to create directories in `/var/www/html/`.
- Add `scripts/build_dashboard.sh` to compile TypeScript on any system (installs TypeScript locally if needed). Requires `nodejs` and `npm` packages on Debian.
- Add auto-compile step to `scripts/deploy_dashboard.sh` when `npx` is available; otherwise requires pre-built `dashboard.js`.
- Add dark mode to generated `comed.html` via `prefers-color-scheme: dark` media query.
- Fix dark mode table backgrounds in `comed.html`: replaced hardcoded inline `background-color` (white/lightgray) with CSS classes (`rate-table`, `row-past`) so dark mode media query can override them.
- Fixed infinite loop bugs in `energylib/comedlib.py`: `getMostRecentRate()` and `getPredictedRate()` used `while data is None` which would hang forever on network failure. Changed to single attempt with None return.
- Fixed `getMedianComedRate()` cache check ordering: moved cache check before data download to avoid wasting work on every call after the first.
- Added None guards to `getCurrentComedRate()` and `getCurrentComedRateUnSafe()` for consistent None-safe behavior across all public methods.
- Updated delivery rate in `energylib/htmltools.py` equivalent gas cost calculation from stale 3.8c/kWh to current 6.354c/kWh (Winter 2025-26 bill).

## 2026-03-30
- Add `run_all_tmux.sh` as a tmux-based alternative to `run_all_screens.sh` for managing long-running energy monitoring sessions.

## 2026-01-28
- Add argparse support to all apps/*.py scripts for consistent command-line interfaces.
- Update `apps/ecobeeEndOfHourOverride.py` to support both --heat and --cool flags via mutually exclusive group.
- Add argparse to `apps/thermostat-comed.py` with configurable cooltemp, hightemp, debug, and humidity settings.
- Add argparse to `apps/wemoPlug-comed-old2.py` with configurable WeMo IP, refresh timing, and price bounds.
- Add argparse to `apps/checkPrices-comed.py` with --plot/--no-plot flags to control matplotlib display.
- Display previous hour's price during first 15 minutes of new hour when current hour data is not yet available, with orange progress bar to distinguish from current data.
- Reserve "???" display for actual system downtime (data older than 20 minutes or unavailable beyond the 15-minute grace period).
- Change AWTRIX ComEd price display progress bar to show time since last data update (0-60 minutes mapped to 0-100%) instead of minutes past the hour.

## 2026-01-27
- Show "???" on the AWTRIX ComEd price display when the latest price sample is older than 20 minutes.
- Show "???" on the AWTRIX ComEd price display when the newest data is from a previous hour.
- Add ComEd helpers to report the most recent price timestamp and its age in seconds.
- Add a ComEd helper to confirm the latest sample is from the current hour.

## 2026-01-20
- Replace non-ASCII symbols in AWTRIX authoring/spec docs with ASCII-safe diagrams and markers.
- Fix pyflakes findings by removing unused imports, replacing legacy `file()` calls with `open()`, and updating Python 3 print syntax.
- Document ASCII-only table and diagram rules in `docs/MARKDOWN_STYLE.md`.
- Add a simple Markdown table example to `docs/MARKDOWN_STYLE.md`.
- Force enable in `apps/wemoPlug-comed-multi.py` when the raw recent price is below 1.0c.
- Normalize Python script shebangs to `#!/usr/bin/env python3`, add missing shebangs for CGI scripts, and remove the library shebang from `legacy/lib_oled96/lib_oled96.py`.
- Fix mixed indentation in `energylib/ecobeelib.py`, `html/house.py`, and `legacy/wemoPlug-comed.py`.
- Add initial pytest coverage for `apps/` and `energylib/` with skips for IO-bound scripts.

## 2026-01-16
- Refresh `README.md` with a standardized doc map and quick start.
- Add `README.md` with repo overview, documentation links, and a quick start.
- Add [INSTALL.md](INSTALL.md) and [USAGE.md](USAGE.md) covering dependencies,
  entry points, and configuration files.
- Update [FILES.md](FILES.md) to list the new documentation.
- Add [CODE_ARCHITECTURE.md](CODE_ARCHITECTURE.md) with component and data flow notes.
- Add [FILE_STRUCTURE.md](FILE_STRUCTURE.md) with a directory map and conventions.
- Fix `apps/checkPrices-comed.py` plot alpha to use a valid 0-1 range.
- Add architecture and file structure links to `README.md`.
- Link file references across `README.md` and docs for easier navigation.
- Normalize internal Markdown link text to match target file paths.

## 2026-01-14
- Resolve merge conflict artifacts in `AGENTS.md`.
- Add per-file progress markers to `tests/run_ascii_compliance.sh`: green `.` for clean, yellow `+` for auto-fixed, red `!` for unfixable issues.
- Include the offending character after the U+ codepoint in `tests/check_ascii_compliance.py` output when printable.
- Auto-fix common arrow characters in `tests/check_ascii_compliance.py` (for example, `\u2192` to `->`, `\u2190` to `<-`).
- Report the total number of files with ASCII errors in `tests/run_ascii_compliance.sh`, listing paths when fewer than five.
- Convert the ASCII compliance runner to `tests/run_ascii_compliance.py`, leaving `tests/run_ascii_compliance.sh` as a wrapper.
- Add top-5 Unicode character counts to the ASCII compliance report, plus per-file error counts when five or fewer files fail.
- Add [../awtrix3/AWTRIX3_AUTHORING_GUIDE.md](../awtrix3/AWTRIX3_AUTHORING_GUIDE.md) documenting how to author AWTRIX 3 custom app scripts in this repo.
- Sports schedule league mode shows weekday tokens (for example, `Sat`) instead of hour counts for future games, and shows a compact time token (for example, `3p`) for games happening today.
- Rename `awtrix3/sports_countdown.py` to `awtrix3/sports_schedule.py` and update callers.
- Remove remaining "countdown" naming in `awtrix3/` (function names, comments, and app name suffixes) in favor of schedule/next-game terms.

## 2026-01-10
- Football leagues (NFL, NCAAF) use fixed-width layout: 9px team boxes + 14px center time area.
- Football leagues always use 2-letter team abbreviations (never 3).
- Football countdown shows game time (e.g., `I2p`, `3a`) when under 24 hours away.
- Football countdown shows days for 4+ days, hours with `'` otherwise (e.g., `36'`).
- Football time display uses 'I' instead of '1' for narrow display (AWTRIX 'I' is 1px wide).
- Team abbreviations use serifed 'I' (3px) when no M/W present, narrow 'I' (1px) otherwise.
- Football leagues prefer primary ESPN color as background; swap to alternate only if R+G+B < 128.
- Add `--debug` summary table showing team colors, RGB values, and background selection.
- Improved time centering in football layout (round-up bias for odd pixel differences).
- Add College Football Playoffs (CFP) league mode entry to `sports_teams.yaml`.
- Add [../awtrix3/sports_schedule.py](../awtrix3/sports_schedule.py) for sports game countdown display (originally added as `sports_countdown.py`).
- Add [../awtrix3/sports_teams.yaml](../awtrix3/sports_teams.yaml) config for team tracking with enable/disable flags.
- Add [../awtrix3/AWTRIX3_PYTHON_SPEC.md](../awtrix3/AWTRIX3_PYTHON_SPEC.md) describing AWTRIX script conventions.
- Document text spacing/width budgeting patterns used by `sports_schedule.py` and `display_date.py`.
- Support league-wide countdown entries (for example, "next NFL game") alongside team-specific countdown apps.
- Add compact single-screen league matchup+countdown display via `show_matchup: true` (for example, `[LA] 7H [Ca]`).
- Auto-fit league matchup boxes to use 3-letter abbreviations when they fit (for example, `[LAC] 7H [Car]`).
- Fall back to 2-letter abbreviations when wide letters (like `W`/`M`) prevent 3-letter boxes from fitting.
- Prefer brighter team color for box background with darker text when possible (better contrast when one color is black).
- Clamp `<1H` countdown token to `1H` (no minutes displayed).
- Round league countdown tokens up (ceiling) so the display doesn't understate time remaining (for example, `150m` -> `3H`).
- Add `--debug` flag to `sports_schedule.py` for verbose color/layout/ESPN data decisions.
- Document upstream AWTRIX font glyph reference link in the AWTRIX spec.
- Document AWTRIX display constraints and ESPN API fields relevant to future sports countdown expansions.
- Support ESPN API for NFL, NBA, MLB, NHL, WNBA leagues.
- Support Ergast API for Formula 1 race schedule.
- Add `active_months` config to skip API calls for off-season leagues.
- Config file lookup checks CWD first, then script directory.
- Add `--dry-run` (`-d`) flag to all AWTRIX scripts for testing without sending.
- Add letter-in-box display mode with dynamic box width based on letter.
- Add `letter`, `letter_color`, `box_color`, `text_color` config options.
- Layout: `[League Icon] countdown [Team Letter Box]`.
- Compact time format `7:25` instead of `7h 25m`.
- Fix duplicate `center` key in `display_date.py`.

## 2025-12-21
- Add argparse flags for WeMo debug, refresh timing, and plug IP overrides.
- Add WeMo connection diagnostics to the multi-plug controller.

## 2025-12-20
- Add [FILES.md](FILES.md) with a per-file guide for the repo.
- Move PECMAC125A tooling, SMBus logger, and miner scripts into `legacy/`.
- Add `apps/`, `energylib/`, and `plots/` directories with compatibility wrappers.
- Move usage plotting and usage readers into `legacy/`.
- Update CGI usage links to point at the legacy usage plots.
- Replace wrapper `import *` usage with explicit module proxies.
- Fix AWTRIX wrappers to add repo root to `sys.path` for `energylib` imports.
- Remove compatibility wrappers and update imports to use `energylib` directly.
- Update app and plot entrypoints to resolve `energylib` from the repo root.
- Point `run_all_screens.sh` at the `apps/` entrypoints.
- Add [pip_requirements.txt](../pip_requirements.txt) and `Brewfile` for repo dependencies.
- Comment out legacy-only Python dependencies in [pip_requirements.txt](../pip_requirements.txt).
- Add clarifying comments across the `awtrix3/` scripts.
- Improve AWTRIX date spacing and add subtle weekday/month color accents.
- Update AWTRIX weekday color palette to the provided day-specific colors.
- Update AWTRIX month color palette to the provided month-specific colors.
- Annotate AWTRIX weekday/month color hex values with approximate color names.
- Deepen November/December AWTRIX month colors for higher saturation.
- Add `apps/wemoPlug-comed-multi.py` for multi-plug support using the old2 pricing logic.
- Move legacy WeMo scripts to `legacy/`.
- Add ComEd library comments and replace `sys.exit()` with exceptions.
- Make ComEd cache writes atomic to prevent partial reads.
- Fix regex escape warnings in [energylib/commonlib.py](../energylib/commonlib.py).
- Add commentary on the multi-plug WeMo decision logic.
- Add [wemoPlug-comed-multi.md](wemoPlug-comed-multi.md) documenting the decision flow.
- Move documentation guides into `docs/`.
