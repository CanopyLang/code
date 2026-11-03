# Changelog

## Unreleased

### Added

- `Code.Theme.withContainer : List Style -> Theme -> Theme` replaces a theme's
  container styles while preserving every token, line-number and selection
  style. The registry client (`canopy/server` `DesignTokens.codeTheme`) relied
  on this function, which was described in that repo's commit `5cbf00c` but
  never landed in this package, so `App`, `AdminApp` and `DashboardApp` failed
  to compile.
- `Code.Theme.extendContainer : List Style -> Theme -> Theme` appends styles to
  a theme's existing container (later declarations win).
- Tests for both functions in `tests/Test/Theme.can`.
