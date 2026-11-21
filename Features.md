<html>
<body>
<!--StartFragment--><h1><span>Features</span></h1><p><span>FlutterDraw is an interactive digital whiteboard built with Flutter. It provides a canvas for sketching, arranging visual elements, and organizing ideas.</span></p><p><span>This page describes the features currently implemented and the capabilities planned for future releases.</span></p><h2><span>1. Canvas</span></h2><p><span>The canvas is the main workspace in FlutterDraw.</span></p><p><span>Current capabilities:</span></p><ul><li><p><span>Interactive drawing surface.</span></p></li><li><p><span>Canvas panning.</span></p></li><li><p><span>Zooming around the mouse pointer.</span></p></li><li><p><span>Adaptive canvas grid.</span></p></li><li><p><span>Support for multiple visual elements on the same canvas.</span></p></li></ul><h3><span>Navigation</span></h3>
Action | Control
-- | --
Pan canvas | Hold Space and drag
Alternative pan | Middle mouse button and drag
Zoom | Mouse wheel

<p><span>On macOS, use </span><code><span>Cmd</span></code><span> where the shortcut supports it. On Windows and Linux, use </span><code><span>Ctrl</span></code><span>.</span></p><h2><span>5. Planned Features</span></h2><p><span>The following capabilities are part of the development roadmap but are not yet available in the current implementation.</span></p><ul><li><p><strong><span>Text elements</span></strong><span> — add and edit text directly on the canvas.</span></p></li><li><p><strong><span>Image support</span></strong><span> — insert and arrange images.</span></p></li><li><p><strong><span>Document persistence</span></strong><span> — save and load boards.</span></p></li><li><p><strong><span>Undo and Redo</span></strong><span> — reverse and restore editing operations.</span></p></li><li><p><strong><span>Excalidraw import and export</span></strong><span> — exchange drawings using the Excalidraw file format.</span></p></li></ul><p><span>These features will be documented here as they become available.</span></p><h2><span>6. Platform Support</span></h2><p><span>FlutterDraw is designed as a cross-platform application using Flutter.</span></p><p><span>Target platforms:</span></p><ul><li><p><span>Windows</span></p></li><li><p><span>macOS</span></p></li><li><p><span>Linux</span></p></li><li><p><span>Web</span></p></li><li><p><span>Android</span></p></li><li><p><span>iOS</span></p></li></ul><p><span>Platform availability and feature parity may vary during early development.</span></p><h2><span>7. Project Status</span></h2><p><span>FlutterDraw is under active development. Its current focus is building a reliable canvas foundation, improving drawing and selection workflows, and expanding the application's editing capabilities.</span></p><p><span>For installation instructions, see </span><a href="Getting-Started"><span>Getting Started</span></a><span>.</span></p><p><span>For technical details, see </span><a href="Architecture"><span>Architecture</span></a><span>.</span></p><p><span>To follow development progress or report a problem, visit the </span><a href="https://github.com/denis-aka-wolf/flutterdraw"><span>GitHub repository</span></a><span>.</span></p><!--EndFragment-->
</body>
</html># Features

FlutterDraw is an interactive digital whiteboard built with Flutter. It provides a canvas for sketching, arranging visual elements, and organizing ideas.

This page describes the features currently implemented and the capabilities planned for future releases.

## 1. Canvas

The canvas is the main workspace in FlutterDraw.

Current capabilities:

- Interactive drawing surface.
- Canvas panning.
- Zooming around the mouse pointer.
- Adaptive canvas grid.
- Support for multiple visual elements on the same canvas.

### Navigation

| Action | Control |
|---|---|
| Pan canvas | Hold `Space` and drag |
| Alternative pan | Middle mouse button and drag |
| Zoom | Mouse wheel |

## 2. Drawing Tools

FlutterDraw currently supports several basic drawing primitives.

### Shapes

- Rectangle
- Ellipse
- Diamond

### Lines and Connectors

- Straight lines
- Arrows

### Freehand Drawing

- Freehand strokes for sketching and annotations.

These tools provide the foundation for diagrams, sketches, visual notes, and simple planning boards.

## 3. Selection and Editing

FlutterDraw supports selecting and editing individual elements as well as multiple elements.

### Selection

- Single-element selection.
- Marquee selection by dragging over an empty canvas.
- Add or remove elements from the current selection using `Shift + Click`.

### Transformations

- Move selected elements.
- Resize selected shapes.
- Edit multiple selected elements through group selection.

### Clipboard Operations

- Copy selected elements.
- Paste copied elements.
- Duplicate selected elements.

### Layer Ordering

- Bring selected elements to the front.
- Send selected elements to the back.

## 4. Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `Space` + Drag | Pan canvas |
| `Middle Mouse` + Drag | Pan canvas |
| Mouse Wheel | Zoom around pointer |
| `Shift` + Click | Add or remove an element from selection |
| Drag on empty canvas | Marquee selection |
| `Delete` / `Backspace` | Delete selected elements |
| `Escape` | Cancel current gesture and clear selection |
| `Ctrl/Cmd + C` | Copy |
| `Ctrl/Cmd + V` | Paste |
| `Ctrl/Cmd + D` | Duplicate |
| `Ctrl/Cmd + ]` | Bring to front |
| `Ctrl/Cmd + [` | Send to back |

On macOS, use `Cmd` where the shortcut supports it. On Windows and Linux, use `Ctrl`.

## 5. Planned Features

The following capabilities are part of the development roadmap but are not yet available in the current implementation.

- **Text elements** — add and edit text directly on the canvas.
- **Image support** — insert and arrange images.
- **Document persistence** — save and load boards.
- **Undo and Redo** — reverse and restore editing operations.
- **Excalidraw import and export** — exchange drawings using the Excalidraw file format.

These features will be documented here as they become available.

## 6. Platform Support

FlutterDraw is designed as a cross-platform application using Flutter.

Target platforms:

- Windows
- macOS
- Linux
- Web
- Android
- iOS

Platform availability and feature parity may vary during early development.

## 7. Project Status

FlutterDraw is under active development. Its current focus is building a reliable canvas foundation, improving drawing and selection workflows, and expanding the application's editing capabilities.

For installation instructions, see [[Getting Started](https://github.com/denis-aka-wolf/flutterdraw/wiki/Getting-Started)](Getting-Started).

For technical details, see [[Architecture](https://github.com/denis-aka-wolf/flutterdraw/wiki/Architecture)](Architecture).

To follow development progress or report a problem, visit the [[GitHub repository](https://github.com/denis-aka-wolf/flutterdraw)](https://github.com/denis-aka-wolf/flutterdraw).