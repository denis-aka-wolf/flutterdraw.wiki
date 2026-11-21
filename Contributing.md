# Contributing to FlutterDraw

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

See [[Getting Started](https://github.com/denis-aka-wolf/flutterdraw/wiki/Contributing/Getting-Started)](Getting-Started) for installation instructions.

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

Before making significant changes, read the [[Architecture](https://github.com/denis-aka-wolf/flutterdraw/wiki/Contributing/Architecture)](Architecture) page and the `docs/ARCHITECTURE.md` document.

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