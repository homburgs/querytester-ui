# Changelog

All notable changes to this project are documented in this file.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [1.0.1] - 2026-12-15

### Added

- README: notice that this is an independent, community-driven project not supported by Ceyoniq Technology GmbH

### Fixed

- README: link to the IntelliJ plugin sister project ([homburgs/querytester](https://github.com/homburgs/querytester))
  and the broken issue list link

## [1.0.0] - 2026-12-10

First release as a standalone desktop application; formerly an IntelliJ IDEA plugin
([homburgs/querytester](https://github.com/homburgs/querytester)).

### Added

- Standalone Swing application (FlatLaf) for running NQL queries against the nscale Application Layer, without any
  IntelliJ IDEA dependency
- Multiple query tabs, each an independent query context with its own connection, mode and result set
- Query modes *Repository*, *Masterdata* and *Principals*; query variants `Aggregate` and `Version`
- Scoped repository search via root resource id and *Search From Here* / *Search Parent*
- NQL editor with syntax highlighting and completion (keywords, named operators, query functions, `$`-constants,
  context variables, live indexing property names of the selected document area)
- `Ctrl+Enter` executes the query, `F1` opens the bundled NQL reference (PDF)
- Query history
- CSV export of the complete result (all pages) from the editor context menu, UTF-8 with configurable field separator
- Dynamic, paged result table with inline editing of single-value properties of simple types (repository and
  masterdata)
- Inline objectclass change, restricted to objectclasses allowed by the parent folder configuration and permissions
- Optional lock indicator column; clipboard helpers *Copy Key* and *Copy Selected Values*
- Repository operations on selected rows: lock, unlock, logical/physical delete, add document, add folder, show path
- Physical delete of masterdata entries
- Light and dark mode, switchable at runtime
- Window bounds and splitter positions are restored on the next start
- Settings, connections and history stored as JSON in `%APPDATA%\QueryTester` (`~/.querytester` elsewhere);
  connection passwords encrypted with Windows DPAPI
- Distributions `-nojre.zip`, `-jre.zip` (with bundled jlink runtime) and `-fat.jar`; the fat jar is the only jar in
  `lib/` of both ZIPs
- GitHub workflow building the distributions and attaching them to GitHub releases; issue templates

[Unreleased]: https://github.com/homburgs/querytester-ui/compare/v1.0.0...HEAD

[1.0.0]: https://github.com/homburgs/querytester-ui/releases/tag/v1.0.0
