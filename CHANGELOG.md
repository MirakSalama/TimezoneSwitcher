# Changelog

## [1.3.1] - 2026-12-01

### Fixed
- Pause the main window clock, particle timer, and looping animations while minimized; refresh and resume them when restored.
- Keep the floating clock widget updating independently while it remains visible.

## [1.3.0] - 2026-11-03

### Added
- Floating always-on-top US clock widget with local time and Eastern, Central, Mountain, Arizona, Pacific, Alaska, and Hawaii clocks.
- Collapse control to show only the local system clock; expand control restores all US zones.
- Daylight saving-aware time display and conversion using the Windows time-zone database.

### Fixed
- Converter now anchors the selected wall-clock time to the selected source zone's current date and advances past times skipped by a spring DST transition.
- Rounded clipping for the main app and floating widget so animated backgrounds and content stay inside the rounded window corners.

### Build
- Published as a self-contained single-file Windows x64 executable targeting .NET 10.