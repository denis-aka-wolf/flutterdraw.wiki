<html>
<body>
<!--StartFragment--><h1><span>Contributing to FlutterDraw</span></h1><p><span>First of all, thank you for your interest in contributing to FlutterDraw!</span></p><p><span>FlutterDraw is an open-source drawing and digital whiteboard application built with Flutter. Contributions of all kinds are welcome, including bug reports, feature suggestions, documentation improvements, design ideas, and code contributions.</span></p><p><span>This guide explains how to participate in the project.</span></p><h2><span>1. Ways to Contribute</span></h2><p><span>There are many ways to help improve FlutterDraw.</span></p><h3><span>Code Contributions</span></h3><ul><li><p><span>Implement new drawing tools.</span></p></li><li><p><span>Improve canvas performance.</span></p></li><li><p><span>Fix bugs.</span></p></li><li><p><span>Improve selection and editing workflows.</span></p></li><li><p><span>Add cross-platform support.</span></p></li><li><p><span>Improve rendering and interaction behavior.</span></p></li><li><p><span>Write automated tests.</span></p></li></ul><h3><span>Documentation</span></h3><ul><li><p><span>Improve the README.</span></p></li><li><p><span>Expand the Wiki.</span></p></li><li><p><span>Add code examples.</span></p></li><li><p><span>Improve installation instructions.</span></p></li><li><p><span>Document architecture and development workflows.</span></p></li></ul><h3><span>Bug Reports</span></h3><p><span>Found something that does not work as expected?</span></p><p><span>Please open an issue and provide enough information to reproduce the problem.</span></p><h3><span>Feature Suggestions</span></h3><p><span>Have an idea for FlutterDraw?</span></p><p><span>Feature proposals are welcome. Explain the problem, the proposed solution, and how it could improve the application.</span></p><h2><span>2. Before You Start</span></h2><p><span>Before contributing code, make sure you have:</span></p><ul><li><p><span>Git installed.</span></p></li><li><p><span>Flutter SDK installed.</span></p></li><li><p><span>Dart SDK compatible with the project.</span></p></li><li><p><span>An IDE such as Visual Studio Code or Android Studio.</span></p></li><li><p><span>A basic understanding of Flutter and Dart.</span></p></li></ul><p><span>The current Dart SDK constraint is:</span></p><pre><code><span>sdk: '&gt;=3.3.0 &lt;4.0.0'</span></code></pre><p><span>See </span><a href="Getting-Started"><span>Getting Started</span></a><span> for installation instructions.</span></p><h2><span>3. Setting Up the Repository</span></h2><p><span>Fork the repository on GitHub, then clone your fork:</span></p><pre><code><span>git clone https://github.com/YOUR_USERNAME/flutterdraw.git
cd flutterdraw</span></code></pre><p><span>Install dependencies:</span></p><pre><code><span>flutter pub get</span></code></pre><p><span>Check the Flutter environment:</span></p><pre><code><span>flutter doctor -v</span></code></pre><p><span>Run the application on Windows:</span></p><pre><code><span>flutter run -d windows</span></code></pre><p><span>Replace the target device as needed for other supported platforms.</span></p><h2><span>4. Creating a Branch</span></h2><p><span>Create a separate branch for each contribution.</span></p><p><span>Examples:</span></p><pre><code><span>git checkout -b feature/text-tool</span></code></pre><pre><code><span>git checkout -b fix/canvas-zoom</span></code></pre><pre><code><span>git checkout -b docs/update-installation-guide</span></code></pre><p><span>Use descriptive branch names that explain the purpose of the change.</span></p><h2><span>5. Development Guidelines</span></h2><p><span>FlutterDraw follows a layered architecture.</span></p><p><span>Before making significant changes, read the </span><a href="Architecture"><span>Architecture</span></a><span> page and the </span><code><span>docs/ARCHITECTURE.md</span></code><span> document.</span></p><p><span>Please follow these principles:</span></p><ol start="1"><li><p><span>Keep domain logic independent of Flutter widgets.</span></p></li><li><p><span>Avoid unnecessary platform-specific dependencies in shared code.</span></p></li><li><p><span>Keep canvas coordinates independent of screen pixels.</span></p></li><li><p><span>Separate temporary interaction previews from persistent document changes.</span></p></li><li><p><span>Preserve existing document data whenever possible.</span></p></li><li><p><span>Avoid unrelated changes in a Pull Request.</span></p></li><li><p><span>Add tests for new functionality and bug fixes.</span></p></li></ol><p><span>Prefer small, focused changes that are easy to review.</span></p><h2><span>6. Code Quality</span></h2><p><span>Before submitting a Pull Request, run:</span></p><pre><code><span>dart format .</span></code></pre><pre><code><span>flutter analyze</span></code></pre><pre><code><span>flutter test</span></code></pre><p><span>All new code should follow the existing project conventions and pass the relevant checks.</span></p><p><span>If a check cannot be completed, mention that in your Pull Request.</span></p><h2><span>7. Commit Messages</span></h2><p><span>Use clear and descriptive commit messages.</span></p><p><span>Recommended prefixes:</span></p>
Prefix | Purpose
-- | --
feat: | New functionality
fix: | Bug fixes
docs: | Documentation changes
refactor: | Code restructuring
test: | Tests
perf: | Performance improvements
chore: | Maintenance tasks

<p><span>Examples:</span></p><pre><code><span>feat: add text drawing tool
fix: correct canvas zoom behavior
docs: update keyboard shortcuts
refactor: separate canvas input handling
test: add rectangle geometry tests</span></code></pre><h2><span>8. Submitting a Pull Request</span></h2><p><span>When your changes are ready:</span></p><ol start="1"><li><p><span>Push your branch to your fork.</span></p></li><li><p><span>Open a Pull Request against the </span><code><span>main</span></code><span> branch.</span></p></li><li><p><span>Describe what the change does.</span></p></li><li><p><span>Explain why the change is needed.</span></p></li><li><p><span>Include steps to test the changes.</span></p></li><li><p><span>Attach screenshots or recordings for visual changes when useful.</span></p></li><li><p><span>Mention any known limitations.</span></p></li></ol><p><span>Keep Pull Requests focused on one feature or problem whenever possible.</span></p><p><span>The maintainers may request changes before merging.</span></p><h2><span>9. Reporting Bugs</span></h2><p><span>When opening a bug report, include:</span></p><ul><li><p><span>A clear title.</span></p></li><li><p><span>Operating system and version.</span></p></li><li><p><span>Flutter version.</span></p></li><li><p><span>Steps to reproduce the issue.</span></p></li><li><p><span>Expected behavior.</span></p></li><li><p><span>Actual behavior.</span></p></li><li><p><span>Screenshots or logs, if available.</span></p></li></ul><p><span>Please check existing issues before creating a duplicate report.</span></p><p><a href="https://github.com/denis-aka-wolf/flutterdraw/issues"><span>Report a Bug</span></a></p><h2><span>10. Suggesting Features</span></h2><p><span>Feature requests should describe:</span></p><ul><li><p><span>The problem or limitation.</span></p></li><li><p><span>The proposed functionality.</span></p></li><li><p><span>Why it would be useful.</span></p></li><li><p><span>Possible implementation ideas, if applicable.</span></p></li></ul><p><span>Large changes should be discussed before implementation to avoid unnecessary work.</span></p><p><a href="https://github.com/denis-aka-wolf/flutterdraw/discussions"><span>Open GitHub Discussions</span></a></p><h2><span>11. Community Guidelines</span></h2><p><span>Please keep contributions constructive and respectful.</span></p><ul><li><p><span>Be respectful of other contributors.</span></p></li><li><p><span>Discuss technical disagreements professionally.</span></p></li><li><p><span>Provide useful feedback.</span></p></li><li><p><span>Focus on improving the project.</span></p></li><li><p><span>Welcome different experience levels and perspectives.</span></p></li></ul><h2><span>12. Good First Contributions</span></h2><p><span>If you are new to the project, consider starting with:</span></p><ul><li><p><span>Documentation improvements.</span></p></li><li><p><span>Small UI fixes.</span></p></li><li><p><span>Reproducible bug reports.</span></p></li><li><p><span>Additional unit tests.</span></p></li><li><p><span>Minor rendering improvements.</span></p></li><li><p><span>Small usability enhancements.</span></p></li></ul><p><span>These contributions are a good way to become familiar with the codebase.</span></p><h2><span>13. Project Direction</span></h2><p><span>FlutterDraw is being developed as an independent open-source project.</span></p><p><span>The long-term vision includes:</span></p><ul><li><p><span>A powerful interactive canvas.</span></p></li><li><p><span>A flexible drawing and editing system.</span></p></li><li><p><span>Reliable document persistence.</span></p></li><li><p><span>Excalidraw import and export.</span></p></li><li><p><span>Cross-platform desktop, web, and mobile support.</span></p></li><li><p><span>An extensible architecture for future tools.</span></p></li></ul><p><span>Contributions should support this direction while keeping the application maintainable and accessible.</span></p><h2><span>14. License</span></h2><p><span>By contributing to FlutterDraw, you agree that your contributions will be distributed under the project's existing license.</span></p><p><span>Please review the repository's </span><code><span>LICENSE</span></code><span> file before submitting contributions.</span></p><h2><span>15. Get Involved</span></h2><p><span>There is no contribution too small.</span></p><p><span>Whether you report a bug, improve a sentence in the documentation, or implement a new drawing tool, your participation helps FlutterDraw grow.</span></p><ul><li><p><a href="https://github.com/denis-aka-wolf/flutterdraw"><span>GitHub Repository</span></a></p></li><li><p><a href="https://github.com/denis-aka-wolf/flutterdraw/issues"><span>Issues</span></a></p></li><li><p><a href="https://github.com/denis-aka-wolf/flutterdraw/discussions"><span>Discussions</span></a></p></li></ul><p><strong><span>Thank you for helping build FlutterDraw!</span></strong></p><!--EndFragment-->
</body>
</html># Contributing to FlutterDraw

First of all, thank you for your interest in contributing to FlutterDraw!

FlutterDraw is an open-source drawing and digital whiteboard application built with Flutter. Contributions of all kinds are welcome, including bug reports, feature suggestions, documentation improvements, design ideas, and code contributions.

This guide explains how to participate in the project.

## 1. Ways to Contribute

There are many ways to help improve FlutterDraw.

### Code Contributions

- Implement new drawing tools.
- Improve canvas performance.
- Fix bugs.
- Improve selection and editing workflows.
- Add cross-platform support.
- Improve rendering and interaction behavior.
- Write automated tests.

### Documentation

- Improve the README.
- Expand the Wiki.
- Add code examples.
- Improve installation instructions.
- Document architecture and development workflows.

### Bug Reports

Found something that does not work as expected?

Please open an issue and provide enough information to reproduce the problem.

### Feature Suggestions

Have an idea for FlutterDraw?

Feature proposals are welcome. Explain the problem, the proposed solution, and how it could improve the application.

## 2. Before You Start

Before contributing code, make sure you have:

- Git installed.
- Flutter SDK installed.
- Dart SDK compatible with the project.
- An IDE such as Visual Studio Code or Android Studio.
- A basic understanding of Flutter and Dart.

The current Dart SDK constraint is:

```yaml
sdk: '>=3.3.0 <4.0.0'
```

See [[Getting Started](https://github.com/denis-aka-wolf/flutterdraw/wiki/Getting-Started)](Getting-Started) for installation instructions.

## 3. Setting Up the Repository

Fork the repository on GitHub, then clone your fork:

```bash
git clone https://github.com/YOUR_USERNAME/flutterdraw.git
cd flutterdraw
```

Install dependencies:

```bash
flutter pub get
```

Check the Flutter environment:

```bash
flutter doctor -v
```

Run the application on Windows:

```bash
flutter run -d windows
```

Replace the target device as needed for other supported platforms.

## 4. Creating a Branch

Create a separate branch for each contribution.

Examples:

```bash
git checkout -b feature/text-tool
```

```bash
git checkout -b fix/canvas-zoom
```

```bash
git checkout -b docs/update-installation-guide
```

Use descriptive branch names that explain the purpose of the change.

## 5. Development Guidelines

FlutterDraw follows a layered architecture.

Before making significant changes, read the [[Architecture](https://github.com/denis-aka-wolf/flutterdraw/wiki/Architecture)](Architecture) page and the `docs/ARCHITECTURE.md` document.

Please follow these principles:

1. Keep domain logic independent of Flutter widgets.
2. Avoid unnecessary platform-specific dependencies in shared code.
3. Keep canvas coordinates independent of screen pixels.
4. Separate temporary interaction previews from persistent document changes.
5. Preserve existing document data whenever possible.
6. Avoid unrelated changes in a Pull Request.
7. Add tests for new functionality and bug fixes.

Prefer small, focused changes that are easy to review.

## 6. Code Quality

Before submitting a Pull Request, run:

```bash
dart format .
```

```bash
flutter analyze
```

```bash
flutter test
```

All new code should follow the existing project conventions and pass the relevant checks.

If a check cannot be completed, mention that in your Pull Request.

## 7. Commit Messages

Use clear and descriptive commit messages.

Recommended prefixes:

| Prefix | Purpose |
|---|---|
| `feat:` | New functionality |
| `fix:` | Bug fixes |
| `docs:` | Documentation changes |
| `refactor:` | Code restructuring |
| `test:` | Tests |
| `perf:` | Performance improvements |
| `chore:` | Maintenance tasks |

Examples:

```text
feat: add text drawing tool
fix: correct canvas zoom behavior
docs: update keyboard shortcuts
refactor: separate canvas input handling
test: add rectangle geometry tests
```

## 8. Submitting a Pull Request

When your changes are ready:

1. Push your branch to your fork.
2. Open a Pull Request against the `main` branch.
3. Describe what the change does.
4. Explain why the change is needed.
5. Include steps to test the changes.
6. Attach screenshots or recordings for visual changes when useful.
7. Mention any known limitations.

Keep Pull Requests focused on one feature or problem whenever possible.

The maintainers may request changes before merging.

## 9. Reporting Bugs

When opening a bug report, include:

- A clear title.
- Operating system and version.
- Flutter version.
- Steps to reproduce the issue.
- Expected behavior.
- Actual behavior.
- Screenshots or logs, if available.

Please check existing issues before creating a duplicate report.

[[Report a Bug](https://github.com/denis-aka-wolf/flutterdraw/issues)](https://github.com/denis-aka-wolf/flutterdraw/issues)

## 10. Suggesting Features

Feature requests should describe:

- The problem or limitation.
- The proposed functionality.
- Why it would be useful.
- Possible implementation ideas, if applicable.

Large changes should be discussed before implementation to avoid unnecessary work.

[[Open GitHub Discussions](https://github.com/denis-aka-wolf/flutterdraw/discussions)](https://github.com/denis-aka-wolf/flutterdraw/discussions)

## 11. Community Guidelines

Please keep contributions constructive and respectful.

- Be respectful of other contributors.
- Discuss technical disagreements professionally.
- Provide useful feedback.
- Focus on improving the project.
- Welcome different experience levels and perspectives.

## 12. Good First Contributions

If you are new to the project, consider starting with:

- Documentation improvements.
- Small UI fixes.
- Reproducible bug reports.
- Additional unit tests.
- Minor rendering improvements.
- Small usability enhancements.

These contributions are a good way to become familiar with the codebase.

## 13. Project Direction

FlutterDraw is being developed as an independent open-source project.

The long-term vision includes:

- A powerful interactive canvas.
- A flexible drawing and editing system.
- Reliable document persistence.
- Excalidraw import and export.
- Cross-platform desktop, web, and mobile support.
- An extensible architecture for future tools.

Contributions should support this direction while keeping the application maintainable and accessible.

## 14. License

By contributing to FlutterDraw, you agree that your contributions will be distributed under the project's existing license.

Please review the repository's `LICENSE` file before submitting contributions.

## 15. Get Involved

There is no contribution too small.

Whether you report a bug, improve a sentence in the documentation, or implement a new drawing tool, your participation helps FlutterDraw grow.

- [[GitHub Repository](https://github.com/denis-aka-wolf/flutterdraw)](https://github.com/denis-aka-wolf/flutterdraw)
- [[Issues](https://github.com/denis-aka-wolf/flutterdraw/issues)](https://github.com/denis-aka-wolf/flutterdraw/issues)
- [[Discussions](https://github.com/denis-aka-wolf/flutterdraw/discussions)](https://github.com/denis-aka-wolf/flutterdraw/discussions)

**Thank you for helping build FlutterDraw!**