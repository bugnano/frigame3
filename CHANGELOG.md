# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [3.0.2] - 2026-12-26

### Fixed

- The `suppressWarning` option was being treated weirdly. Now a warning is logged unless you explicitly pass `suppressWarning: true`.
- `Animation.radius` now corresponds to its halfWidth, to be coherent with the rest of friGame
- Passing 0 as the alpha value in the constructor for a gradient now correctly sets the alpha to 0

### Changed

- All tuples are now named tuples
- Shaker duration now defaults to 0

## [3.0.1] - 2026-11-28

### Fixed

- Actually include the files in dist/ in the published package

## [3.0.0] - 2026-11-28

### Changed

- Completely rewritten in TypeScript

