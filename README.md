<h1 align="center">nscale Query Tester</h1>

<p align="center">
  A standalone desktop application for running <b>NQL</b> queries against the
  <a href="https://www.ceyoniq.com/">Ceyoniq</a> <i>nscale Application Layer</i>.
</p>

<p align="center">
  <img alt="License" src="https://img.shields.io/badge/license-MIT-blue">
  <img alt="Java" src="https://img.shields.io/badge/java-21-orange">
</p>

<p align="center">
  <a href="#installation">Installation</a> ·
  <a href="#getting-started">Getting started</a> ·
  <a href="#features">Features</a> ·
  <a href="#settings">Settings</a> ·
  <a href="#building-from-source">Building from source</a>
</p>

> [!IMPORTANT]
> **This is an independent, community-driven project. It is neither supported nor maintained by Ceyoniq Technology
> GmbH.** Please do not contact Ceyoniq support about this plugin — use the [issue list][2] instead.

![screenshot](docs/screenshot_small.png)

---

## What is it?

The nscale Application Layer is the core component of Ceyoniq's enterprise information management system. Testing a
query against it usually means switching tools, retyping connection data and squinting at raw output.

**nscale Query Tester** puts that loop into one window: pick a connection, type an NQL query with full completion
support, hit <kbd>Ctrl</kbd>+<kbd>Enter</kbd>, and browse the result as a paged, editable table — including basic
repository operations such as creating, locking and deleting resources straight from the result row.

> Formerly an IntelliJ IDEA plugin. This version is a standalone Swing application (FlatLaf) without any IDE
> dependency. The IntelliJ plugin lives on as a sister project: [homburgs/querytester][5].

## Features

### Query

- **Multiple query tabs** — every tab is an independent query context with its own connection, mode and result set.
- **Query modes** — *Repository*, *Masterdata* and *Principals*, each with its own options panel.
- **Query variants** — `Aggregate` and `Version` for repository queries, `Aggregate` for principals.
- **Scoped repository search** — set a root resource id and search only below that folder, or jump into a folder from
  the result table via *Search From Here* / *Search Parent*.
- **NQL editor** — syntax highlighting and completion for keywords, named operators, query functions, `$`-constants
  and context variables. The indexing property names of the selected document area are fetched live from the session
  and offered as completions.
- **NQL reference** — <kbd>F1</kbd> in the query editor opens the bundled NQL reference (PDF) in the default viewer.
- **Query history** — the last queries are kept and are one dropdown away.
- **CSV export** — *Export result to CSV...* in the editor context menu writes the complete result (all pages) to a
  UTF-8 CSV file, using the configured field separator.

### Results

- **Dynamic result table** — columns follow the result table returned by the server, no fixed schema.
- **Paging** — first / previous / next / last with a page counter; the page size is the configured max result size.
- **Inline editing** — single-value properties of simple types (string, number, boolean, date, timestamp) can be edited
  directly in the table, for repository and masterdata results.
- **Change objectclass** — change the objectclass of a repository resource inline; only objectclasses allowed by the
  parent folder configuration and your permissions are offered.
- **Lock indicator** — optional padlock column marks locked resources and updates immediately on lock/unlock.
- **Clipboard helpers** — *Copy Key* for the resource id, *Copy Selected Values* for the whole row with a configurable
  field separator.

### Repository operations

Right-click any result row. Select multiple rows with <kbd>Ctrl</kbd>/<kbd>Shift</kbd>; *Lock*, *Unlock* and *Delete*
apply to all selected rows, the other actions need a single selection.

| Action                           | Description                                                                  |
|----------------------------------|------------------------------------------------------------------------------|
| Search From Here / Search Parent | Re-run the query rooted at the selected folder or its parent                 |
| Show Path                        | Show the full repository path and optionally navigate to a node              |
| Lock / Unlock                    | Lock or unlock the selected resources                                        |
| Add Document / Add Folder        | Create a new resource below the selected folder                              |
| Delete                           | Delete the selected resources, logically or physically (also <kbd>Del</kbd>) |

In *Masterdata* mode, *Delete* (and <kbd>Del</kbd>) physically deletes the selected masterdata entries. Every delete
asks for confirmation.

### Look & feel

Light and dark mode, switchable via the toolbar button or the settings dialog. Window size/position and splitter
positions are restored on the next start.

## Requirements

- A reachable nscale Application Layer instance and valid credentials
- Java 21 — only for the `-nojre` ZIP and the fat jar; the `-jre` ZIP brings its own runtime

## Installation

Download the latest release [from GitHub][1] and pick one of:

| Artifact                          | Start                                     | Needs Java 21 |
|-----------------------------------|-------------------------------------------|---------------|
| `QueryTester-<version>-jre.zip`   | `bin/QueryTester.bat` / `bin/QueryTester` | no            |
| `QueryTester-<version>-nojre.zip` | `bin/QueryTester.bat` / `bin/QueryTester` | yes           |
| `QueryTester-<version>-fat.jar`   | `java -jar QueryTester-<version>-fat.jar` | yes           |

Settings, connections and query history are stored as JSON in `%APPDATA%\QueryTester` (`~/.querytester` elsewhere).
Connection passwords are encrypted with Windows DPAPI (bound to the Windows user account); on other platforms they are
stored in plain text.

## Getting started

1. Start the application.
2. Open the **Settings** from the toolbar, add a connection and enter server, port, instance, credentials and
   (optionally) SSL and timeouts.
3. Select the connection and a **document area** in the settings panel of the query tab.
4. Choose a query mode tab — *Repository*, *Masterdata* or *Principals* — and set its options.
5. Type your NQL query and press <kbd>Ctrl</kbd>+<kbd>Enter</kbd> (or hit **Execute Active Query** next to the query
   editor).

> Paging is added automatically: the application injects the `paging(...)` clause and the result count into the query,
> so you write plain NQL and still get a paged table back.

## Settings

Gear icon in the toolbar:

| Setting               | Default                 | Description                                            |
|-----------------------|-------------------------|--------------------------------------------------------|
| Max result page size  | `100`                   | Rows per page                                          |
| Max history size      | `25`                    | Number of remembered queries                           |
| Show id column        | on                      | Show the synthetic line number column                  |
| Show key column       | on                      | Show the resource key column                           |
| Fix id and key column | on                      | Keep id and key column visible on horizontal scrolling |
| Display lock icon     | off                     | Show the padlock column; costs one server call per row |
| Font face / size      | `JetBrains Mono` / `14` | Font of the result table                               |
| Field separator       | <code>&#124;</code>     | Separator for *Copy Selected Values* and CSV export    |
| Dark mode             | off                     | Dark look & feel                                       |
| Connections           | —                       | Add, edit and remove nscale connections                |

## Building from source

```bash
./gradlew build                 # compile + assemble
./gradlew run                   # launch the app
./gradlew installDist           # distribution in build/install/QueryTester (needs Java 21)
./gradlew jpackageImage         # self-contained app image incl. jlink runtime in build/jpackage/QueryTester
./gradlew packageDistributions  # build/distributions: -nojre.zip, -jre.zip (both with the fat jar), -fat.jar
```

Requires JDK 21. The app version (`pluginVersion`) lives in `gradle.properties`.

The nscale connector (`com.ceyoniq.nscale.applicationlayer:al-advanced-connector`) comes from a private Maven
repository configured in `settings.gradle` (Gradle Repository Manager plugin). Without credentials the build cannot
resolve its dependencies. Provide them as Gradle properties `repository_manager_repo_<id>_url`,
`repository_manager_repo_<id>_token_name` and `repository_manager_repo_<id>_token_value` (e.g. in
`~/.gradle/gradle.properties`). CI (`.github/workflows/build.yml`) passes them from the secret `CEYONIQ_GITLAB_TOKEN`.

## Caveats

The application is fully operational, but it is developed alongside day-to-day work and may still contain bugs.
`BPNM` and `Workflow` exist in the query model but are not implemented yet.

## Related projects

- [querytester][5] — sister intellij plugin of this application.

## Contributing

Bug reports, feedback and suggestions are very welcome — please open an entry in the [issue list][2]. Pull requests are
just as welcome; note that there is no test suite, so please verify your change via `./gradlew run` against a real
Application Layer and describe what you tested.

## License

Released under the [MIT license][3].

[1]: https://github.com/homburgs/querytester-ui/releases

[2]: https://github.com/homburgs/querytester-ui/issues

[3]: https://github.com/homburgs/querytester-ui/LICENSE

[5]: https://github.com/homburgs/querytester-ui
