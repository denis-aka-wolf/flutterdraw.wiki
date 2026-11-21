<html>
<body>
<!--StartFragment--><h1><span>Architecture</span></h1><p><span>This page describes the architectural principles, internal structure, and technical direction of FlutterDraw.</span></p><p><span>FlutterDraw is built with Flutter and follows a layered architecture designed to support a cross-platform drawing and digital whiteboard application.</span></p><p><span>The architecture prioritizes separation of concerns, predictable rendering, testability, and long-term maintainability.</span></p><h2><span>1. Architectural Goals</span></h2><p><span>The main architectural goals are:</span></p><ul><li><p><span>Native Flutter rendering and interaction.</span></p></li><li><p><span>Shared application logic across all supported platforms.</span></p></li><li><p><span>Separation between UI, application logic, and document data.</span></p></li><li><p><span>Platform-independent geometry and domain models.</span></p></li><li><p><span>Extensible drawing tools and element types.</span></p></li><li><p><span>Reliable document serialization and persistence.</span></p></li><li><p><span>Compatibility with the Excalidraw file format.</span></p></li></ul><h3><span>Supported Platforms</span></h3><ul><li><p><span>Windows</span></p></li><li><p><span>macOS</span></p></li><li><p><span>Linux</span></p></li><li><p><span>Web</span></p></li><li><p><span>Android</span></p></li><li><p><span>iOS</span></p></li></ul><p><span>Development follows a desktop-first strategy, with Windows as the initial development target.</span></p><h2><span>2. Layered Architecture</span></h2><p><span>FlutterDraw uses five logical layers:</span></p><pre><code><span>Presentation
     |
Application
     |
Domain
     |
Infrastructure
     |
Platform Adapters</span></code></pre><p><span>Each layer has a distinct responsibility.</span></p><h3><span>Presentation</span></h3><p><span>The presentation layer contains Flutter widgets and user-facing interfaces.</span></p><p><span>Responsibilities:</span></p><ul><li><p><span>Workspace composition.</span></p></li><li><p><span>Canvas viewport.</span></p></li><li><p><span>Toolbars and inspectors.</span></p></li><li><p><span>Keyboard shortcuts.</span></p></li><li><p><span>Selection visualization.</span></p></li><li><p><span>User input handling.</span></p></li></ul><p><span>Presentation components should not contain document business rules.</span></p><h3><span>Application</span></h3><p><span>The application layer coordinates user actions and application workflows.</span></p><p><span>Responsibilities:</span></p><ul><li><p><span>Canvas controller.</span></p></li><li><p><span>Tool orchestration.</span></p></li><li><p><span>Selection management.</span></p></li><li><p><span>Editing commands.</span></p></li><li><p><span>Element transformations.</span></p></li><li><p><span>Undo and redo.</span></p></li><li><p><span>Interaction state management.</span></p></li></ul><p><span>This layer connects the presentation layer with domain operations.</span></p><h3><span>Domain</span></h3><p><span>The domain layer contains the core application model and geometry logic.</span></p><p><span>Responsibilities:</span></p><ul><li><p><span>Document model.</span></p></li><li><p><span>Drawing elements.</span></p></li><li><p><span>Element styles.</span></p></li><li><p><span>Geometry primitives.</span></p></li><li><p><span>Tool contracts.</span></p></li><li><p><span>Coordinate calculations.</span></p></li><li><p><span>Document invariants.</span></p></li></ul><p><span>The domain layer must remain independent of Flutter widgets, platform APIs, and storage implementations.</span></p><h3><span>Infrastructure</span></h3><p><span>The infrastructure layer implements technical services used by the application.</span></p><p><span>Responsibilities:</span></p><ul><li><p><span>Document serialization.</span></p></li><li><p><span>Native FlutterDraw file format.</span></p></li><li><p><span>Excalidraw import and export.</span></p></li><li><p><span>Document persistence.</span></p></li><li><p><span>Image asset storage.</span></p></li><li><p><span>Export encoders.</span></p></li></ul><p><span>Infrastructure implements interfaces defined at the appropriate application boundaries.</span></p><h3><span>Platform Adapters</span></h3><p><span>Platform adapters provide access to operating system capabilities.</span></p><p><span>Responsibilities:</span></p><ul><li><p><span>File dialogs.</span></p></li><li><p><span>Clipboard integration.</span></p></li><li><p><span>Keyboard and window integration.</span></p></li><li><p><span>Platform-specific file access.</span></p></li><li><p><span>Downloads and other platform services.</span></p></li></ul><p><span>Platform-specific code must not leak into shared domain logic.</span></p><h2><span>3. Source Code Organization</span></h2><p><span>The proposed project structure is:</span></p><pre><code><span>lib/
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

integration_test/</span></code></pre><p><span>The structure separates core logic from user-facing features and platform integrations.</span></p><p><span>Individual directories may evolve as the implementation grows.</span></p><h2><span>4. Document and Coordinate Model</span></h2><p><span>FlutterDraw separates persistent document content from transient editor state.</span></p><h3><span>Document State</span></h3><p><span>The document contains persistent drawing elements represented in world coordinates.</span></p><p><span>Initial element types:</span></p><ul><li><p><span>Rectangle</span></p></li><li><p><span>Ellipse</span></p></li><li><p><span>Diamond</span></p></li><li><p><span>Line</span></p></li><li><p><span>Arrow</span></p></li><li><p><span>Freehand</span></p></li><li><p><span>Text</span></p></li><li><p><span>Image</span></p></li></ul><p><span>Each element has a stable identifier and its own geometry and visual properties.</span></p><h3><span>Transient Editor State</span></h3><p><span>The following information belongs to the editor rather than the document:</span></p><ul><li><p><span>Camera position.</span></p></li><li><p><span>Zoom level.</span></p></li><li><p><span>Active tool.</span></p></li><li><p><span>Hover state.</span></p></li><li><p><span>Current selection.</span></p></li><li><p><span>Selection handles.</span></p></li><li><p><span>Interaction previews.</span></p></li></ul><p><span>Transient state must not be serialized as document content.</span></p><h3><span>Coordinate Invariants</span></h3><ul><li><p><span>World coordinates are independent of screen pixels.</span></p></li><li><p><span>Zooming and panning never modify element geometry.</span></p></li><li><p><span>UI-only state is not stored in document elements.</span></p></li><li><p><span>Editing preserves element IDs.</span></p></li><li><p><span>Copying and duplicating create new IDs.</span></p></li><li><p><span>Rendering must be deterministic for a given element seed and style.</span></p></li></ul><h2><span>5. Canvas and Rendering Pipeline</span></h2><p><span>The canvas uses a single viewport transformation as the source of truth.</span></p><p><span>Core transformations:</span></p><ul><li><p><code><span>worldToScreen</span></code></p></li><li><p><code><span>screenToWorld</span></code></p></li><li><p><code><span>worldRectToScreen</span></code></p></li><li><p><code><span>screenDeltaToWorld</span></code></p></li></ul><p><span>The canvas widget normalizes pointer input, while an interaction controller routes events to the active tool.</span></p><p><span>The renderer paints document snapshots and should avoid unnecessary work outside the visible canvas region.</span></p><h3><span>Rendering Stages</span></h3><ol start="1"><li><p><span>Geometry generation and bounds calculation.</span></p></li><li><p><span>Style resolution.</span></p></li><li><p><span>Flutter Canvas painting.</span></p></li><li><p><span>Optional rendering caches.</span></p></li></ol><p><span>Caches may be keyed by element revision and render scale.</span></p><h3><span>Sketch Rendering</span></h3><p><span>FlutterDraw aims to support a hand-drawn visual style.</span></p><p><span>Technical references include:</span></p><ul><li><p><span>Rough.js for rough geometric strokes.</span></p></li><li><p><span>perfect-freehand for pressure-aware freehand outlines.</span></p></li></ul><p><span>A Dart-native implementation is preferred. Upstream code and dependency licenses must be reviewed before reuse.</span></p><h2><span>6. Interaction System</span></h2><p><span>Drawing tools should be implemented as state machines rather than scattered conditionals inside Flutter widgets.</span></p><p><span>Each tool receives normalized pointer events in world coordinates and produces previews or document commands.</span></p><h3><span>Desktop Input</span></h3><ul><li><p><span>Mouse.</span></p></li><li><p><span>Trackpad.</span></p></li><li><p><span>Keyboard shortcuts.</span></p></li><li><p><span>Context menus.</span></p></li></ul><h3><span>Touch and Stylus Input</span></h3><p><span>The architecture also accounts for:</span></p><ul><li><p><span>One-finger drawing and selection.</span></p></li><li><p><span>Two-finger panning and zooming.</span></p></li><li><p><span>Optional stylus pressure support.</span></p></li></ul><p><span>Platform-specific input is normalized before reaching the tool logic.</span></p><h2><span>7. Editing History</span></h2><p><span>Persistent document changes are represented as commands or transactions.</span></p><p><span>A continuous user gesture should create a single undo entry.</span></p><p><span>For example, dragging a shape should be treated as one operation rather than dozens of independent history entries.</span></p><p><span>The initial implementation should prioritize correctness through immutable snapshots.</span></p><p><span>Reversible patches or other optimizations can be introduced after profiling.</span></p><h2><span>8. File Formats and Excalidraw Compatibility</span></h2><p><span>Excalidraw compatibility is a first-class architectural requirement.</span></p><p><span>FlutterDraw must not use Excalidraw JSON as its internal domain model.</span></p><p><span>Instead, a dedicated codec maps between the internal document representation and the Excalidraw JSON envelope.</span></p><p><span>The envelope includes:</span></p><ul><li><p><code><span>type</span></code></p></li><li><p><code><span>version</span></code></p></li><li><p><code><span>source</span></code></p></li><li><p><code><span>elements</span></code></p></li><li><p><code><span>appState</span></code></p></li><li><p><code><span>files</span></code></p></li></ul><h3><span>Compatibility Milestones</span></h3><ol start="1"><li><p><span>Import and export common shapes, lines, arrows, text, and styles.</span></p></li><li><p><span>Preserve unknown fields and unsupported elements.</span></p></li><li><p><span>Support image data and file references.</span></p></li><li><p><span>Handle groups, bindings, frames, and text metrics.</span></p></li><li><p><span>Maintain round-trip tests using real Excalidraw files.</span></p></li></ol><p><span>An element that cannot yet be rendered must not be silently discarded during import or export.</span></p><h3><span>Native FlutterDraw Format</span></h3><p><span>FlutterDraw will also have its own versioned JSON format.</span></p><p><span>Image bytes are stored as assets addressed by stable IDs. Document elements reference these assets rather than platform-specific file paths.</span></p><h2><span>9. Cross-Platform Strategy</span></h2><p><span>The following components should be shared across platforms:</span></p><ul><li><p><span>Domain models.</span></p></li><li><p><span>Application logic.</span></p></li><li><p><span>Geometry.</span></p></li><li><p><span>Serialization.</span></p></li><li><p><span>Rendering.</span></p></li></ul><p><span>Platform adapters handle differences in:</span></p><ul><li><p><span>File access.</span></p></li><li><p><span>Clipboard operations.</span></p></li><li><p><span>Downloads.</span></p></li><li><p><span>Window integration.</span></p></li></ul><p><span>Shared code must avoid direct dependencies on </span><code><span>dart:io</span></code><span> where Web compatibility is required.</span></p><p><span>Desktop receives the first complete workflow. Mobile platforms will receive adaptive panels and touch-first interactions as development progresses.</span></p><h2><span>10. Testing Strategy</span></h2><p><span>FlutterDraw uses several levels of testing.</span></p>
Test type | Main purpose
-- | --
Domain tests | Geometry, transformations, IDs, invariants
Codec tests | Import/export and unknown-field preservation
Application tests | Tool state machines and undo/redo
Widget tests | Toolbar, canvas input, selection
Golden tests | Deterministic rendering
Integration tests | Create, save, reopen, export

<p><span>These milestones describe the planned development sequence, not a claim that every capability is currently implemented.</span></p><h2><span>12. Architectural Guardrails</span></h2><p><span>The following rules should guide future development:</span></p><ol start="1"><li><p><span>Do not embed the React Excalidraw application inside a WebView.</span></p></li><li><p><span>Do not couple domain objects to Flutter widgets or Canvas APIs.</span></p></li><li><p><span>Do not store viewport pixel coordinates in document elements.</span></p></li><li><p><span>Do not silently discard unsupported imported fields or elements.</span></p></li><li><p><span>Do not optimize rendering before profiling representative scenes.</span></p></li><li><p><span>Keep platform-specific dependencies outside shared domain logic.</span></p></li></ol><h2><span>13. Related Resources</span></h2><ul><li><p><a href="https://github.com/denis-aka-wolf/flutterdraw"><span>GitHub Repository</span></a></p></li><li><p><a href="Getting-Started"><span>Getting Started</span></a></p></li><li><p><a href="Features"><span>Features</span></a></p></li><li><p><a href="Keyboard-Shortcuts"><span>Keyboard Shortcuts</span></a></p></li><li><p><a href="https://github.com/denis-aka-wolf/flutterdraw/blob/main/docs/ARCHITECTURE.md"><span>Project Architecture Document</span></a></p></li></ul><div><hr></div><p><strong><span>Architecture principle:</span></strong><span> Keep the core independent, make rendering predictable, and let platform-specific code remain at the edges.</span></p><!--EndFragment-->
</body>
</html># Architecture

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