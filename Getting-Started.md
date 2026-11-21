# Getting Started

This guide explains how to set up FlutterDraw from source and run it on your development machine.

FlutterDraw is currently in early development. Windows is the primary development target, while macOS, Linux, Web, Android, and iOS are part of the cross-platform strategy.

## 1. Prerequisites

Before getting started, install the following tools:

- **Git** — to clone the repository.
- **Flutter SDK** — FlutterDraw is built with Flutter.
- **Dart SDK** — included with Flutter.
- **IDE (optional)** — Visual Studio Code or Android Studio.

The project currently requires Dart SDK `>=3.3.0 <4.0.0`.

### Install Flutter

Follow the official Flutter installation guide:

https://docs.flutter.dev/get-started/install

After installation, verify your environment:

```bash
flutter --version
flutter doctor -v
```

Resolve any issues reported by `flutter doctor` for your target platform.

## 2. Clone the Repository

Clone FlutterDraw from GitHub:

```bash
git clone https://github.com/denis-aka-wolf/flutterdraw.git
```

Navigate to the project directory:

```bash
cd flutterdraw
```

## 3. Install Dependencies

Download the project's dependencies:

```bash
flutter pub get
```

## 4. Run FlutterDraw

Choose the command for your target platform.

### Windows

Windows is the primary development target.

```bash
flutter config --enable-windows-desktop
flutter run -d windows
```

You may need Visual Studio with the **Desktop development with C++** workload installed.

### macOS

```bash
flutter config --enable-macos-desktop
flutter run -d macos
```

You need macOS and Xcode installed.

### Linux

```bash
flutter config --enable-linux-desktop
flutter run -d linux
```

A compatible Linux desktop development environment and required system libraries must be installed.

### Web

Make sure Chrome is installed and available to Flutter:

```bash
flutter run -d chrome
```

### Android

Start an Android emulator or connect a physical Android device.

Check available devices:

```bash
flutter devices
```

Then run:

```bash
flutter run -d <device-id>
```

### iOS

iOS development requires macOS and Xcode.

Start an iOS simulator or connect an iPhone, then run:

```bash
flutter devices
flutter run -d <device-id>
```

## 5. Verify the Project

Before making changes, run the analyzer and tests:

```bash
flutter analyze
flutter test
```

These commands help identify code issues and verify existing tests.

## 6. Development Workflow

A typical development workflow looks like this:

1. Pull the latest changes.
2. Install dependencies if necessary.
3. Make your changes.
4. Run the analyzer.
5. Run the tests.
6. Test the application on your target platform.
7. Commit and submit your changes.

Useful commands:

```bash
git pull
flutter pub get
flutter analyze
flutter test
flutter run -d windows
```

## 7. Project Structure

The main application source code is located in `lib/`.

Important directories include:

- `lib/app/` — application entry points and configuration.
- `lib/core/` — shared utilities and foundational functionality.
- `lib/domain/` — document models and drawing elements.
- `lib/application/` — application logic and commands.
- `lib/infrastructure/` — persistence, serialization, and export.
- `lib/features/` — user-facing application features.

The architecture is evolving as development progresses. For more details, see the [[Architecture](https://github.com/denis-aka-wolf/flutterdraw/wiki/Architecture)](Architecture) page.

## 8. Troubleshooting

### Flutter command not found

Make sure the Flutter SDK's `bin` directory is included in your system PATH.

Restart your terminal and run:

```bash
flutter --version
```

### No devices available

Run:

```bash
flutter devices
```

Make sure your emulator, simulator, browser, or desktop development environment is properly configured.

### Dependency problems

Try:

```bash
flutter clean
flutter pub get
```

### Build errors

Run:

```bash
flutter doctor -v
flutter analyze
```

Check that all required platform development tools are installed.

## 9. Useful Links

- [[Flutter Documentation](https://docs.flutter.dev/)](https://docs.flutter.dev/)
- [[Flutter Installation](https://docs.flutter.dev/get-started/install)](https://docs.flutter.dev/get-started/install)
- [[Dart Documentation](https://dart.dev/guides)](https://dart.dev/guides)
- [[FlutterDraw Repository](https://github.com/denis-aka-wolf/flutterdraw)](https://github.com/denis-aka-wolf/flutterdraw)
- [[Report a Bug](https://github.com/denis-aka-wolf/flutterdraw/issues)](https://github.com/denis-aka-wolf/flutterdraw/issues)

---

**Thank you for exploring FlutterDraw!**

If you encounter a problem or have an idea for improvement, feel free to open an issue on GitHub.