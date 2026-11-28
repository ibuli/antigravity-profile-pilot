# Changelog

All notable changes to **Profile Pilot for Antigravity** will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [3.4.0] - 2026-11-28

### Added
- **Gemini 4 Hydrogen & Neon Lineup**: Added full support for Antigravity v2.36.0's latest Gemini 4 models:
  - `Gemini 4 Hydrogen` (`Orchestrator`, `XHigh`, `High`, `Medium`, `Low`)
  - `Gemini 4 Neon` (`XHigh`, `High`, `Medium`, `Low`)
  - `Gemini 4 Carbon` thinking tiers (`High`, `Medium`, `Low`)
- **Server-Synced Usage Quotas**: Extracts real-time `remainingFraction` per model directly from Antigravity's `state.vscdb` (`antigravityUnifiedStateSync.userStatus` protobuf) and displays server-synced remaining percentages in the sidebar and usage drill-down modal.
- **Active Model Placeholder & Metadata Mapping**: Added `MODEL_PLACEHOLDER_M526` (`Gemini 4 Hydrogen (Medium)`), `M319`, `M322`, `M35` mappings and unified `mapRawModelIdToFriendly` helper across active model detection and turn attribution.

### Changed
- Expanded `scheduleBinaryModelDiscovery` regexes to detect `Hydrogen`, `Neon`, `Argon`, `Carbon`, `(XHigh)`, `(Orchestrator)`, and `Claude 5.5` models from the `language_server` binary.
- Updated `getSlotTierInfo` Pro-tier heuristic and `isModelAvailableForSlot` gating for Gemini 4 models.
- Marked legacy `Gemini 3.8 Flash` entries with Nov 30, 2026 deprecation awareness and promoted `Claude Sonnet 5.5` / `Claude Opus 5.5` in the default catalog.

---

## [3.3.7] - 2026-11-07

### Added
- **Gemini 4 Argon Thinking Tiers**: Added support for Gemini 4 Argon tunable thinking levels (`Gemini 4 Argon (High)`, `Gemini 4 Argon (Medium)`, `Gemini 4 Argon (Low)`), alongside the canonical `Gemini 4 Argon` entry.
- **Gemini 4 Carbon Preview**: Preloaded Google DeepMind's newly announced frontier model (`Gemini 4 Carbon`) with `Upcoming Preview` badge and informational notices regarding the Fairwind Program and voluntary pre-release testing.
- **Expanded Binary Model Discovery**: Upgraded language server binary scanner regex in `scheduleBinaryModelDiscovery` to detect Gemini 4 series models and effort tiers.
- **Active Model Detection**: Updated `detectActiveModel` to parse `gemini-4-argon` and `gemini-4-carbon` from conversation SQLite generation metadata.
- **Turn Attribution**: Extended `calculateTurnVolume` to record turns for Argon thinking tiers and Carbon.

### Changed
- Generalized model availability and restriction modals to display model-specific notice text instead of hardcoded fallbacks.
- Updated documentation and README with the latest Antigravity AI Model Suite lineup.

---

## [3.3.6] - 2026-10-18

### Added
- Ground-truth model availability and plan tier synchronization with Antigravity's unified session database (`state.vscdb`).
- Gated access logic for Gemini 4 Argon, distinguishing between Google AI Ultra and Pro plan subscribers.

### Fixed
- Quota turn volume attribution and rolling decay window calculation.
- Model availability badge display for Pro-exclusive models on Free tier accounts.

---

## [3.3.5] - 2026-10-18

### Added
- Dynamic enablement of Gemini 4 Argon for Ultra and paid Pro subscribers.
- Status bar badge enhancements and modal notices.

---

## [3.3.4] - 2026-10-18

### Changed
- Synchronized Gemini 4 Argon notice text to match the native Antigravity app.

---

## [3.3.3] - 2026-10-17

### Added
- Native Antigravity pill badges and exact model notice dialogs.
