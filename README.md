# Project Tabs

A JetBrains IDE plugin that adds a **tab bar of open projects** at the top of the IDE, so that several projects behave like one tabbed window.

## Why

On macOS, JetBrains IDEs can merge project windows into tabs (*Window → Merge All Project Windows*). On Linux and Windows that option doesn't exist: every project opens in its own window, and you switch between them with Alt+Tab or the *Window* menu.

Project Tabs brings that workflow to Linux (and Windows). Each project keeps its own window, and so its own index, terminal, VCS and tool windows (unlike *Attach Project*). The tab bar makes them feel like a single window.

## Features

- **Tab bar of open projects** above the editor, identical in every project window, with the current project highlighted.
- **One-click switching**: clicking a tab brings that project's window to the front, at the same position, size and maximized state as the window you left. Switching feels like changing tabs, not windows.
- **Drag and drop** to reorder tabs, with the same order in every window.
- **Close button** (×) on hover to close a project from its tab.
- **Updates live** when a project is opened or closed. If the visible project closes, another open project's window takes its place.

## Limitations

- The tab bar is styled for **dark themes** (New UI dark). Light themes are not supported yet.
- Tab order is kept in memory only, so it resets when the IDE restarts.
- Targets IntelliJ Platform **2025.3** (builds `253.*`).

## Installation

1. Build the plugin (see [Development](#development)). The zip lands in `build/distributions/`.
2. In the IDE: **Settings → Plugins → ⚙ → Install Plugin from Disk…** and pick the zip.

It only depends on the base platform, so it works in any IntelliJ-based IDE 2025.3: PhpStorm (the development target), IntelliJ IDEA, WebStorm…

## How it works

| Concern | IntelliJ Platform API |
|---|---|
| Tab bar placement | `IdeRootPaneNorthExtension`: one panel per project frame, above the editor |
| New project opened | `postStartupActivity`: brings the new window to the front and refreshes every tab bar |
| Project closed | `ProjectManagerListener`, registered as an application listener |
| Switching | `WindowManager` frames: copies bounds and `extendedState`, then `toFront()` / `requestFocus()` |
| Reordering | Swing drag and drop (`DragSource` + `TransferHandler`) on a shared, synchronized order list |

The code lives in `src/main/kotlin/com/github/artificyal/projecttabs/`.

## Development

Requires JDK 21.

```sh
./gradlew runIde       # starts a sandboxed PhpStorm 2025.3 with the plugin installed
./gradlew buildPlugin  # build/distributions/phpstorm-project-tabs-<version>.zip
```

Built with Kotlin 2.1 and the [IntelliJ Platform Gradle Plugin 2.x](https://github.com/JetBrains/intellij-platform-gradle-plugin).

## License

[MIT](LICENSE)
