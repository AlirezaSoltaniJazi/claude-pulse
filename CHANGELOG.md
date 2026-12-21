# Changelog

All notable changes to the Claude Pulse extension will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.3.1] - 2026-12-21

### Security

- Dev toolchain updated to clear `npm audit` advisories in vite, cross-spawn, parse5, @azure/msal-node, qs
  and semver, and in the minimatch used by eslint and typescript-eslint. Only `package-lock.json` changes; the
  packaged extension is unaffected.

## [1.3.0] - 2026-10-26

### Performance

- **The weekly token scan no longer re-reads every transcript.** Each transcript is cached on its size and
  modification time, so an unchanged file is not read at all and a growing one is read only from where the
  last scan stopped. Files are streamed instead of loaded whole. On a machine with ~300 MB of transcripts this
  week, a repeat scan went from ~1 s and a ~510 MB memory spike to ~6 ms and no spike.
- **One scan and one refresh at a time.** A burst of session-file events used to start several full refreshes
  in parallel, each with its own scan (1.5 GB at peak for five). Session events are now debounced, and
  refreshes and scans that overlap share a single run.
- **A dashboard in a background tab stays idle.** It no longer rebuilds its page or scans subagent
  transcripts while hidden, and catches up when shown. While visible, rebuilds caused by Claude writing to its
  transcript happen at most every 5 seconds.
- The status bar only updates when its text actually changes, instead of every second.
- **Show loops streams transcripts** instead of loading each one whole, so scanning a long session no longer
  spikes memory by several times the transcript's size.
- **A hidden dashboard releases its page.** It no longer keeps its webview alive in the background; it is
  rebuilt when shown, which every update did anyway.

### Fixed

- Task-complete notifications stopped for a session whose transcript was rewritten shorter.
- A failed read in the task-complete detector leaked a file descriptor.

## [1.2.0] - 2026-10-26

### Added

- **Loops in the dashboard.** A new section after Usage lists every `/loop` your Claude sessions have
  scheduled, grouped by the session that holds it (name, PID, working directory, live or exited). Each loop
  shows its prompt, schedule — a cron interval in plain English, a one-shot time, or self-paced for `/loop`
  with no interval — status, run count, last and next run, and when Claude Code's seven-day limit expires it.
  Loops exist only in session memory, so they are read from the transcripts on demand: press **Show loops**
  to scan and **Refresh loops** to rescan; the scan time is shown beside the list.
- **Run now and Cancel on each active loop.** Run now sends the loop's prompt to its session immediately,
  leaving the schedule unchanged; Cancel asks the session to cancel the job. A loop can only be reached from
  inside its session, so both are typed into the VS Code terminal running that session after a confirmation,
  or copied to the clipboard when the session runs in the Claude Code panel or outside VS Code.

## [1.1.2] - 2026-10-25

### Security

- **Dashboard escapes every session field.** The Session card printed the PID, session id and working
  directory as raw HTML, so a project folder whose name contained markup could run script in the dashboard.
  The dashboard now also carries a Content-Security-Policy that only runs its own nonce-tagged script and
  blocks all network and file loads, and the webview can no longer read local files.
- **Session files are validated before use.** A session file must have an integer PID and a plain
  `[A-Za-z0-9_-]` session id before it is shown, signalled, or used to build a transcript path.
- **`claudePulse.claudeHomePath` is machine-scoped.** It can only be set in user settings, so a workspace's
  `.vscode/settings.json` can no longer point the extension at session files it ships.
- **Keychain lookup no longer goes through a shell**, and credential parse errors are logged without
  quoting the credential.
- `claudePulse.pollingIntervalSeconds` is clamped to its 5-second minimum.
- Dev toolchain updated to clear `npm audit` advisories in vitest, vite and source-map-js.

## [1.1.1] - 2026-10-04

## [1.1.0] - 2026-10-04

### Added

- **Agent Graph in the dashboard.** A tab per agent type — `general-purpose`, `Explore`, whatever your
  sessions actually ran — each showing the sessions that ran it, with that type's runs beneath each session.
  A leading **Sessions** tab holds the other direction: every session with its full subagent tree, nested
  subagents included, and it is where a session that spawned no agents at all still appears. Session nodes
  are purple, subagents teal, connected by the spawn links from each agent's own metadata. Each run shows
  its type, model, turns, duration, token cost and a status — running, completed, stopped by the user, or
  never finished — plus, in a type tab, which agent spawned it. The selected tab survives the dashboard's
  refresh. Turn the section off with `claudePulse.showAgentGraph`.
- **Terminate a session from the dashboard or the command palette.** Session nodes carry a Kill button, and
  **Claude Pulse: Terminate a Claude Session** reaches the same path without opening the dashboard. Both
  confirm first, send `SIGTERM` so Claude Code flushes its transcript on the way out, and offer `SIGKILL`
  only after the polite signal has demonstrably been ignored. A PID is only ever signalled when it still
  matches a known session's id, so a button left on screen by a stale render cannot be aimed at a recycled
  PID.
- **Stop button on a running subagent.** Subagents have no process of their own — they run inside their
  session — so this terminates the session that owns the agent, and the confirmation says exactly that,
  naming the other agents that go down with it. There is no way to stop a single subagent from outside
  Claude Code.

### Security

- **Cleared all 16 dependency advisories (11 high, 5 moderate).** None were in the shipped extension — every
  one was in build and test tooling — but they ran on every developer machine and in CI. `vitest` and
  `@vitest/coverage-v8` move to 4.1.11 for a path-traversal fix, and `@vscode/vsce` moves to 4.0, which is the
  only way out of a `braces` denial-of-service that has no patched release. vsce 4 needs Node 22, so the
  release workflow now runs on Node 22. The packaged extension contains exactly the same files as before.

## [1.0.0] - 2026-09-19

### Added

- **Model-specific usage windows, including Fable.** Claude now reports a separate weekly limit for some
  models, and the dashboard and status bar tooltip show each one — `This Week (Fable)` alongside the session
  and all-models bars. Nothing is hardcoded to a model name: whatever windows the API reports are the windows
  you see, so a model introduced next month appears without an update.
- **Model-specific usage in the status bar.** Once a model-scoped weekly limit registers above 0%, it appears
  at the end of the bar with its own reset countdown — `Fable 2% 4d 5h`. These windows are sub-caps *within*
  the overall weekly limit, not separate budgets, so the usage is also counted in the all-models percentage.
  Turn it off with `claudePulse.statusBar.showScopedUsage`.
- **Agents section in the dashboard.** Lists the subagents the current session spawned, dearest first, with the
  task, agent type, model, turns, duration and tokens for each. Subagents are invisible from the main
  transcript — one tool call in, no sign that it cost 60k tokens — yet routinely account for most of a
  session's usage. Turn it off with `claudePulse.showAgentMap`.
- **Prompt cache countdown.** A "Prompt Cache" card showing roughly how long your prompt cache stays warm, and
  an optional status bar segment (`$(flame) ~42m`) behind `claudePulse.statusBar.showCacheWarmth`. Coming back
  before it lapses is cheaper and faster; afterwards the next message reprocesses the whole context. The value
  is estimated from your last request rather than reported by Claude Code, so it is always marked with `~` —
  adjust the assumed lifetime with `claudePulse.promptCacheTtlMinutes` if your account is served a shorter one.

### Fixed

- **"Token Breakdown by Model" was permanently empty.** It read a stats file Claude Code no longer writes. It
  now comes from your session transcripts, which means it also lists every model you actually used, with totals
  and each one's share of the week.
- **"Activity by Hour" was permanently empty**, for the same reason, and is now built from transcript timestamps.
- **No model-specific usage was shown at all.** The weekly Sonnet and Opus windows had moved to a new format in
  the API and were being read from fields that are now always empty.
- **Malformed data from the usage API could reach the dashboard unchecked** and render as `NaN%`. The response
  is now read field by field instead of trusted wholesale.
- **Model names are escaped before display.** A model id containing angle brackets could previously break the
  layout of the breakdown table.

### Changed

- Updated build tooling: ESLint 10.8.1, typescript-eslint 8.67.0, esbuild 0.28.2 and `@types/node` 26.2.0.
  TypeScript stays on 6.0.3 — typescript-eslint has no release that supports TypeScript 7 yet, and linting
  refuses to run against it. Nothing shipped inside the extension changed.

## [0.3.0] - 2026-08-01

### Added

- **Model and effort level in the status bar** — see which model you are on and its reasoning effort at a glance,
  e.g. `Opus 5 · xhigh`. Hide either half with the new `claudePulse.statusBar.showModel` and
  `claudePulse.statusBar.showEffort` settings.
- **Each window now follows its own project.** If you run Claude in several projects at once, every window shows
  that project's session — its model and its reset timer — instead of whichever session was found first.
- **`/model` shows up immediately**, in about a quarter of a second, rather than after the next refresh.
- **Usage updates when a task finishes**, not only once an hour, so the percentage is current when you look at it.
- **"API data refreshed" pop-ups can be turned off** with `claudePulse.notifications.onApiRefresh`. Errors and
  warnings are always shown.

### Security

- Cleared 8 advisories in build-time dependencies. Nothing shipped inside the extension was ever affected.

### Fixed

- **The model name vanished from the status bar while Claude was working**, leaving just the effort level. Most
  visible if you use `/model default`, which had nothing to fall back on to hide it.
- **The model and effort could stay stuck on an old value** for the rest of a session.
- **The status bar could briefly flip back to an out-of-date model** after a refresh.
- **Changing `claudePulse.claudeHomePath` did nothing** until the window was reloaded.
- **Task-completion notifications showed a broken project path** when the folder name contained a hyphen —
  `claude-pulse` was reported as `claude/pulse`.
- **The published extension included development files** that should never have shipped.
- **GitHub Releases were published without the `.vsix` file attached.**
- The `~` "not confirmed yet" marker now applies only to the value it actually describes.

### Changed

- Releases are now cut by labelling a pull request `release:patch`, `release:minor` or `release:major` and
  merging it. Release notes come from this changelog.
- Updated development dependencies and build tooling. VS Code 1.85 and above is still supported.

## [0.2.7] - 2026-04-04

### Added

- **Style*: fix style issue


## [0.2.6] - 2026-04-04

### Added

- **Lifetime stats**: total tokens, favorite model, active days, longest streak, current streak, and most active day in the dashboard
- Derived stats computed from existing `dailyActivity` and `modelUsage` data — no new data sources needed

## [0.2.5] - 2026-04-04

### Changed

- Bump `vitest` from 1.6.1 to 4.1.2
- Bump `@vitest/coverage-v8` from 1.6.1 to 4.1.2
- Bump `typescript` from 5.9.3 to 6.0.2
- Bump `esbuild` from 0.27.4 to 0.28.0
- Bump `eslint` from 10.1.0 to 10.2.0
- Bump `@typescript-eslint/parser` from 8.57.2 to 8.58.0
- Bump `@typescript-eslint/eslint-plugin` from 8.57.2 to 8.58.0
- Bump `@types/node` from 25.5.0 to 25.5.2

## [0.2.4] - 2026-04-04

### Added

- **Collapsible dashboard sections** — dashboard reorganized into Usage, Sessions, Tokens, and Activity sections with click-to-toggle expand/collapse
- **Date-aware reset times** — weekly reset times now show the full date (e.g., `at Sun Apr 6 22:00`) instead of just the time
- **Usage status subtitle** — dashboard header now shows "Live data", "Cached data", or "Cached data (API rate limited)" based on actual fetch status
- `npm run audit:security` script for local dependency vulnerability checks
- `currency` field support in Extra Usage for correct currency symbol display

### Fixed

- **Extra Usage showing `$0.00 / $1000.00`** — values are now correctly converted from cents to the main currency unit (e.g., `£0.00 / £10.00`)
- Extra Usage now shows "Not enabled" when `is_enabled` is false, and hides entirely when the monthly limit is zero
- Currency symbol now matches account currency (GBP → £, EUR → €, etc.) instead of hardcoded `$`
- Working directory in session cards now wraps properly — label stays on one line, path wraps up to 3 lines with ellipsis, full path on hover

### Changed

- Added `@vscode/vsce` as a dev dependency for local packaging and publishing

## [0.2.3] - 2026-04-04

### Changed

- Added `@vscode/vsce` as a dev dependency for local packaging and publishing

## [0.2.2] - 2026-04-04

### Added

- **Security audit workflow** — `npm audit` runs on every PR and weekly (Monday 3 AM UTC), checking production deps, all deps, and package signatures
- **Dependabot** — automated weekly dependency update PRs with `dependencies` and `security` labels
- **Pre-push hook** — blocks `git push` when production dependencies have critical vulnerabilities
- `npm run audit:security` script for local security checks
- `PUBLISHING.md` — step-by-step guide for VS Code Marketplace publishing

### Changed

- Status bar now displays the 5-hour window utilization percentage, with color coding based on the max window utilization
- Reset timer matches the displayed window instead of always using the 5-hour window directly
- Usage data refresh now supports force refresh and shows errors/warnings automatically
- Consolidated duplicate refresh-and-notify calls into `refreshUsageData(showFeedback, forceRefresh)`

### Fixed

- `.gitignore` now excludes `claude-pulse-monitor-*` packaged extension files

## [0.2.1] - 2026-03-30

### Changed

- Updated README with screenshots for VS Code Marketplace listing
- Updated status bar description to reflect five-tier color coding

## [0.2.0] - 2026-03-30

### Added

- **Task completion notifications** — detects when Claude finishes a task and sends both VS Code and OS-level system notifications
- Multi-session task monitoring — watches all active sessions independently with per-session idle timers and cooldowns
- New settings: `notifications.onTaskComplete` and `taskCompletionIdleSeconds`
- System Notifications setup guide for macOS in README

### Fixed

- System notifications now work correctly (`node-notifier` marked as external in esbuild, included in VSIX package)
- Removed stale local file usage fallback — status bar shows loading state until real API data arrives
- No more flash of incorrect usage percentage on startup

## [0.1.9] - 2026-03-30

### Fixed

- Fix crash when `extra_usage` fields are null (Cannot read properties of null reading 'toFixed')
- Status bar reset timer now always shows the 5-hour session window instead of whichever window has highest utilization
- API data no longer overwritten by stale local file data on file watcher refresh

## [0.1.6] - 2026-03-29

### Added

- Multi-session support in dashboard — shows all active Claude sessions with individual cards
- Five-tier usage color coding: very low (blue), low (green), medium (amber), high (orange), critical (red)
- 24-hour clock time in status bar reset display: `80% 1h 32m (14:45)`

### Changed

- New marketplace icon — dark navy background with cyan pulse line (256x256, crisp quality)
- Status bar warning threshold lowered from 75% to 70% for earlier visual feedback
- Dashboard usage bars now use five-tier colors instead of two
- Reset times in dashboard use 24-hour format

## [0.1.5] - 2026-03-29

### Changed

- ESLint migrated to flat config (`eslint.config.mjs`) for ESLint v10 compatibility
- Downgraded Vitest to v1 for Node 18 compatibility in CI

## [0.1.4] - 2026-03-29

### Added

- `npm run release` command — single command to lint, test, build, package, and publish
- Marketplace icon (`"icon"` field in package.json)
- Auto-assign author workflow for pull requests
- GitHub pull request template

### Changed

- API refresh interval default changed from 60s to 1 hour (3600s)
- Differentiated notifications: "API data refreshed" vs "Local data refreshed" for manual refreshes
- Background API refreshes are now silent (no notification popups)
- Renamed extension to "Claude Pulse Monitor" (`claude-pulse-monitor`)

## [0.1.3] - 2026-03-29

### Added

- Prettier code formatting with `.prettierrc` config
- Enhanced ESLint rules (`eqeqeq`, `no-throw-literal`, Prettier integration)
- Husky pre-commit hooks with lint-staged for automatic linting and formatting
- Vitest test suite with 66 unit tests covering dataAggregator, statsReader, sessionReader, configManager, and formatting utilities
- VS Code mock for testing (`test/__mocks__/vscode.ts`)
- CI workflow (`.github/workflows/ci.yml`) — lint, format check, build, and test on PRs (Node 18 & 20)
- Release workflow (`.github/workflows/release.yml`) — automated Marketplace publishing on version tags
- `PUBLISHING.md` — comprehensive guide for VS Code Marketplace publishing with regulatory and policy requirements
- `CHANGELOG.md` — changelog following Keep a Changelog format

### Changed

- Extracted magic numbers into named constants (`src/constants.ts`)
- Deduplicated `formatDuration`, `formatNumber` into shared `src/utils/formatting.ts`
- Deduplicated `getCurrentWeekBounds`, `formatDate` into shared `src/utils/dateUtils.ts`
- Updated all source files to import from shared utilities and constants
- Added logging to previously empty catch blocks in usageApi, fileWatcher, notificationManager, and extension entry point
- Formatted all source files with Prettier

## [0.1.0] - 2025-03-28

### Added

- Status bar with usage percentage, reset timer, message count, and session count
- Interactive dashboard webview with usage bars, session info, weekly stats, model breakdown, and hourly activity chart
- Real-time file watching for Claude Code stats and sessions (`~/.claude/`)
- OAuth-based usage API integration with retry logic and caching (macOS keychain + file-based credentials)
- Session start/end detection via PID liveness monitoring
- VS Code in-app and OS-level system notifications (via node-notifier)
- Configurable settings: polling intervals, notification preferences, session reset interval, custom Claude home path
- Commands: Show Dashboard, Refresh Data, Reset Timer, Toggle Notifications

[Unreleased]: https://github.com/AlirezaSoltaniJazi/claude-pulse/compare/v1.3.1...HEAD
[1.3.1]: https://github.com/AlirezaSoltaniJazi/claude-pulse/compare/v1.3.0...v1.3.1
[1.3.0]: https://github.com/AlirezaSoltaniJazi/claude-pulse/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/AlirezaSoltaniJazi/claude-pulse/compare/v1.1.2...v1.2.0
[1.1.2]: https://github.com/AlirezaSoltaniJazi/claude-pulse/compare/v1.1.1...v1.1.2
[1.1.1]: https://github.com/AlirezaSoltaniJazi/claude-pulse/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/AlirezaSoltaniJazi/claude-pulse/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/AlirezaSoltaniJazi/claude-pulse/compare/v0.3.0...v1.0.0
[0.3.0]: https://github.com/AlirezaSoltaniJazi/claude-pulse/compare/v0.2.7...v0.3.0
