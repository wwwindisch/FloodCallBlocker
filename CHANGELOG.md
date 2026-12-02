# Changelog

All notable changes to this project are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and the project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [1.0.2] - 2026-12-02

### Fixed
- "Blocked until" chip on the overview is now readable in dark mode (text and lock icon
  use the matching on-container color).

## [1.0.1] - 2026-11-25

### Changed
- Status-bar icon of the block notification is now a compact version of the app icon
  (struck-through handset with bars) instead of a plain handset that looked like an active call.

## [1.0.0] - 2026-11-24

### Added
- Monitor numbers or contacts; block them temporarily when they call too often
  (allowed calls, sliding window, block duration, reject or silence).
- "Always blocked" mode (allowed calls = 0).
- Contact entries: all numbers of a contact count together and follow the address book.
- Ongoing notification with countdown and "Lift block" action, restored after reboot.
- Log of blocks and rejected calls (30 days), filterable per entry.
- JSON export/import of entries.
- First-run wizard, status card for missing prerequisites.
- Light/dark theme, Material You, German and English.
