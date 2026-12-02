# Change Log
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/)
and this project adheres to [Semantic Versioning](https://semver.org/).

<!-- next-header -->
## [Unreleased] - ReleaseDate

## [1.1.2] - 2026-12-02

## [1.1.1] - 2026-07-16

### Fixes

- Ensure hyperlinks are escaped

## [1.1.0] - 2026-03-13

### Fixes

- Make 4:0 removes all underline styles
- Support SGR 59 (reset underline color to default)
- Support SGR 22-29 (off codes)

## [1.0.0] - 2026-02-11

## [0.1.12] - 2025-11-19

### Fixes

- Switch to kitty's opacity value for `dimmed`

## [0.1.11] - 2025-09-17

### Fixes

- Fix custom background colors for SVGs

## [0.1.10] - 2025-08-05

### Features

- Add `Term::render_html_fragments`

## [0.1.9] - 2025-06-16

### Features

- Add `Term::render_html`

## [0.1.8] - 2025-06-04

### Features

- Respect hyperlink ANSI escape codes and render them as `<a>` tags

## [0.1.7] - 2024-10-24

## [0.1.6] - 2024-10-10

### Internal

- Update `unicode-width` to 0.2

### Compatibility

- Update MSRV to 1.66

## [0.1.5] - 2024-07-25

## [0.1.4] - 2024-05-02

### Fixes

- Drop MSRV to 1.65

## [0.1.3] - 2024-02-22

### Fixes

- Reduce noise in SVG

## [0.1.2] - 2024-02-20

### Fixes

- Ensure each section has a blank line inbetween
- Add configurable padding
- Allow setting min width
- Use round numbers for width

## [0.1.1] - 2024-02-18

### Documentation

- Specify what the API does

## [0.1.0] - 2024-02-18

<!-- next-url -->
[Unreleased]: https://github.com/rust-cli/anstyle.git/compare/anstyle-svg-v1.1.2...HEAD
[1.1.2]: https://github.com/rust-cli/anstyle.git/compare/anstyle-svg-v1.1.1...anstyle-svg-v1.1.2
[1.1.1]: https://github.com/rust-cli/anstyle/compare/anstyle-svg-v1.1.0...anstyle-svg-v1.1.1
[1.1.0]: https://github.com/rust-cli/anstyle/compare/anstyle-svg-v1.0.0...anstyle-svg-v1.1.0
[1.0.0]: https://github.com/rust-cli/anstyle/compare/anstyle-svg-v0.1.12...anstyle-svg-v1.0.0
[0.1.12]: https://github.com/rust-cli/anstyle/compare/anstyle-svg-v0.1.11...anstyle-svg-v0.1.12
[0.1.11]: https://github.com/rust-cli/anstyle/compare/anstyle-svg-v0.1.10...anstyle-svg-v0.1.11
[0.1.10]: https://github.com/rust-cli/anstyle/compare/anstyle-svg-v0.1.9...anstyle-svg-v0.1.10
[0.1.9]: https://github.com/rust-cli/anstyle/compare/anstyle-svg-v0.1.8...anstyle-svg-v0.1.9
[0.1.8]: https://github.com/rust-cli/anstyle/compare/anstyle-svg-v0.1.7...anstyle-svg-v0.1.8
[0.1.7]: https://github.com/rust-cli/anstyle/compare/anstyle-svg-v0.1.6...anstyle-svg-v0.1.7
[0.1.6]: https://github.com/rust-cli/anstyle/compare/anstyle-svg-v0.1.5...anstyle-svg-v0.1.6
[0.1.5]: https://github.com/rust-cli/anstyle/compare/anstyle-svg-v0.1.4...anstyle-svg-v0.1.5
[0.1.4]: https://github.com/rust-cli/anstyle/compare/anstyle-svg-v0.1.3...anstyle-svg-v0.1.4
[0.1.3]: https://github.com/rust-cli/anstyle/compare/anstyle-svg-v0.1.2...anstyle-svg-v0.1.3
[0.1.2]: https://github.com/rust-cli/anstyle/compare/anstyle-svg-v0.1.1...anstyle-svg-v0.1.2
[0.1.1]: https://github.com/rust-cli/anstyle/compare/anstyle-svg-v0.1.0...anstyle-svg-v0.1.1
[0.1.0]: https://github.com/rust-cli/anstyle/compare/f6784b0002e4fbd4c3532dc66aad8b86fc3c7748...anstyle-svg-v0.1.0

