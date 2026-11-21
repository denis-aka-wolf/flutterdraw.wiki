# Architecture

This page describes the architectural principles, internal structure, and technical direction of FlutterDraw.

FlutterDraw is built with Flutter and follows a layered architecture designed to support a cross-platform drawing and digital whiteboard application.

The architecture prioritizes separation of concerns, predictable rendering, testability, and long-term maintainability.

## 1. Architectural Goals

The main architectural goals are:

- Native Flutter rendering and interaction.
- Shared application logic across all supported platforms.
- Separation between UI, application logic, and document data.
- Platform-independent geometry and domain models.
- Extensible drawing tools and element types.
- Reliable document serialization and persistence.
- Compatibility with the Excalidraw file format.

### Supported Platforms

- Windows
- macOS
- Linux
- Web
- Android
- iOS

Development follows a desktop-first strategy, with Windows as the initial development target.

## 2. Layered Architecture

FlutterDraw uses five logical layers:

```text
Presentation
     |
Application
     |
Domain
     |
Infrastructure
     |
Platform Adapters
```

Each layer has a distinct responsibility.

### Presentation

The presentation layer contains Flutter widgets and user-facing interfaces.

Responsibilities:

- Workspace composition.
- Canvas viewport.
- Toolbars and inspectors.
- Keyboard shortcuts.
- Selection visualization.
- User input handling.

Presentation components should not contain document business rules.

### Application

The application layer coordinates user actions and application workflows.

Responsibilities:

- Canvas controller.
- Tool orchestration.
- Selection management.
- Editing commands.
- Element transformations.
- Undo and redo.
- Interaction state management.

This layer connects the presentation layer with domain operations.

### Domain

The domain layer contains the core application model and geometry logic.

Responsibilities:

- Document model.
- Drawing elements.
- Element styles.
- Geometry primitives.
- Tool contracts.
- Coordinate calculations.
- Document invariants.

The domain layer must remain independent of Flutter widgets, platform APIs, and storage implementations.

### Infrastructure

The infrastructure layer implements technical services used by the application.

Responsibilities:

- Document serialization.
- Native FlutterDraw file format.
- Excalidraw import and export.
- Document persistence.
- Image asset storage.
- Export encoders.

Infrastructure implements interfaces defined at the appropriate application boundaries.

### Platform Adapters

Platform adapters provide access to operating system capabilities.

Responsibilities:

- File dialogs.
- Clipboard integration.
- Keyboard and window integration.
- Platform-specific file access.
- Downloads and other platform services.

Platform-specific code must not leak into shared domain logic.

## 3. Source Code Organization

The proposed project structure is:

```text
lib/
  main.dart
  app/
  core/
  domain/
    document/
    elements/
    styles/
    tools/
  application/
    canvas/
    commands/
    selection/
    history/
  infrastructure/
    serialization/
    persistence/
    assets/
    export/
  platform/
  features/
    workspace/
    canvas/
    toolbar/

test/
  domain/
  application/
  serialization/
  rendering/
  fixtures/

integration_test/
```

The structure separates core logic from user-facing features and platform integrations.

Individual directories may evolve as the implementation grows.

## 4. Document and Coordinate Model

FlutterDraw separates persistent document content from transient editor state.

### Document State

The document contains persistent drawing elements represented in world coordinates.

Initial element types:

- Rectangle
- Ellipse
- Diamond
- Line
- Arrow
- Freehand
- Text
- Image

Each element has a stable identifier and its own geometry and visual properties.

### Transient Editor State

The following information belongs to the editor rather than the document:

- Camera position.
- Zoom level.
- Active tool.
- Hover state.
- Current selection.
- Selection handles.
- Interaction previews.

Transient state must not be serialized as document content.

### Coordinate Invariants

- World coordinates are independent of screen pixels.
- Zooming and panning never modify element geometry.
- UI-only state is not stored in document elements.
- Editing preserves element IDs.
- Copying and duplicating create new IDs.
- Rendering must be deterministic for a given element seed and style.

## 5. Canvas and Rendering Pipeline

The canvas uses a single viewport transformation as the source of truth.

Core transformations:

- `worldToScreen`
- `screenToWorld`
- `worldRectToScreen`
- `screenDeltaToWorld`

The canvas widget normalizes pointer input, while an interaction controller routes events to the active tool.

The renderer paints document snapshots and should avoid unnecessary work outside the visible canvas region.

### Rendering Stages

1. Geometry generation and bounds calculation.
2. Style resolution.
3. Flutter Canvas painting.
4. Optional rendering caches.

Caches may be keyed by element revision and render scale.

### Sketch Rendering

FlutterDraw aims to support a hand-drawn visual style.

Technical references include:

- Rough.js for rough geometric strokes.
- perfect-freehand for pressure-aware freehand outlines.

A Dart-native implementation is preferred. Upstream code and dependency licenses must be reviewed before reuse.

## 6. Interaction System

Drawing tools should be implemented as state machines rather than scattered conditionals inside Flutter widgets.

Each tool receives normalized pointer events in world coordinates and produces previews or document commands.

### Desktop Input

- Mouse.
- Trackpad.
- Keyboard shortcuts.
- Context menus.

### Touch and Stylus Input

The architecture also accounts for:

- One-finger drawing and selection.
- Two-finger panning and zooming.
- Optional stylus pressure support.

Platform-specific input is normalized before reaching the tool logic.

## 7. Editing History

Persistent document changes are represented as commands or transactions.

A continuous user gesture should create a single undo entry.

For example, dragging a shape should be treated as one operation rather than dozens of independent history entries.

The initial implementation should prioritize correctness through immutable snapshots.

Reversible patches or other optimizations can be introduced after profiling.

## 8. File Formats and Excalidraw Compatibility

Excalidraw compatibility is a first-class architectural requirement.

FlutterDraw must not use Excalidraw JSON as its internal domain model.

Instead, a dedicated codec maps between the internal document representation and the Excalidraw JSON envelope.

The envelope includes:

- `type`
- `version`
- `source`
- `elements`
- `appState`
- `files`

### Compatibility Milestones

1. Import and export common shapes, lines, arrows, text, and styles.
2. Preserve unknown fields and unsupported elements.
3. Support image data and file references.
4. Handle groups, bindings, frames, and text metrics.
5. Maintain round-trip tests using real Excalidraw files.

An element that cannot yet be rendered must not be silently discarded during import or export.

### Native FlutterDraw Format

FlutterDraw will also have its own versioned JSON format.

Image bytes are stored as assets addressed by stable IDs. Document elements reference these assets rather than platform-specific file paths.

## 9. Cross-Platform Strategy

The following components should be shared across platforms:

- Domain models.
- Application logic.
- Geometry.
- Serialization.
- Rendering.

Platform adapters handle differences in:

- File access.
- Clipboard operations.
- Downloads.
- Window integration.

Shared code must avoid direct dependencies on `dart:io` where Web compatibility is required.

Desktop receives the first complete workflow. Mobile platforms will receive adaptive panels and touch-first interactions as development progresses.

## 10. Testing Strategy

FlutterDraw uses several levels of testing.

| Test type | Main purpose |
|---|---|
| Domain tests | Geometry, transformations, IDs, invariants |
| Codec tests | Import/export and unknown-field preservation |
| Application tests | Tool state machines and undo/redo |
| Widget tests | Toolbar, canvas input, selection |
| Golden tests | Deterministic rendering |
| Integration tests | Create, save, reopen, export |

Golden tests should use fixed seeds and fixed render scales to ensure reproducible results.

## 11. Development Roadmap

The architecture supports the following development milestones.

| Milestone | Focus |
|---|---|
| M0 | Foundation and canvas infrastructure |
| M1 | Drawing tools and selection |
| M2 | Text, images, editing, undo/redo |
| M3 | Document persistence and Excalidraw compatibility |
| M4 | Sketch renderer |
| M5 | Desktop release |
| M6 | Web and mobile |

These milestones describe the planned development sequence, not a claim that every capability is currently implemented.

## 12. Architectural Guardrails

The following rules should guide future development:

1. Do not embed the React Excalidraw application inside a WebView.
2. Do not couple domain objects to Flutter widgets or Canvas APIs.
3. Do not store viewport pixel coordinates in document elements.
4. Do not silently discard unsupported imported fields or elements.
5. Do not optimize rendering before profiling representative scenes.
6. Keep platform-specific dependencies outside shared domain logic.

## 13. Related Resources

- [[GitHub Repository](https://github.com/denis-aka-wolf/flutterdraw)](https://github.com/denis-aka-wolf/flutterdraw)
- [[Getting Started](https://github.com/denis-aka-wolf/flutterdraw/wiki/Getting-Started)](Getting-Started)
- [[Features](https://github.com/denis-aka-wolf/flutterdraw/wiki/Features)](Features)
- [[Keyboard Shortcuts](https://github.com/denis-aka-wolf/flutterdraw/wiki/Keyboard-Shortcuts)](Keyboard-Shortcuts)
- [[Project Architecture Document](https://github.com/denis-aka-wolf/flutterdraw/blob/main/docs/ARCHITECTURE.md)](https://github.com/denis-aka-wolf/flutterdraw/blob/main/docs/ARCHITECTURE.md)

---

**Architecture principle:** Keep the core independent, make rendering predictable, and let platform-specific code remain at the edges.