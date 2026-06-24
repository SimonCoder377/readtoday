# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.3.0] - 2026-06-24

### Added
- Multi-book management: add, edit, delete, and switch between any number of books
- Per-book settings: title, author, total pages, daily goal, start page, current page, start date, optional deadline
- Deadline-aware stats: "days to deadline" and "pages/day to finish on time", with red warning when behind pace
- Modal form for adding and editing books with input validation
- Empty state on first launch with a prompt to add the first book
- Automatic migration from legacy single-book storage to the new multi-book format

### Changed
- Storage key renamed from `readtoday_data` to `readtoday_books`
- Daily goal is now configurable per book (no longer hard-coded)
- All UI text and code are in English

## [0.2.0] - 2026-05-28

### Added
- Calendar view with per-day target page indicators
- Done/today/future visual states on calendar cells
- Light theme replacing the original dark one

### Changed
- Calendar pages now recompute dynamically from the current actual progress instead of a fixed plan from the start date
- Today's hint simplified to "you're on page X, read N more to reach page Y"

## [0.1.0] - 2026-05-28

### Added
- Initial release: single-book reading tracker
- Progress bar, daily goal hint, stats panel
- Per-day reading log
- localStorage persistence
