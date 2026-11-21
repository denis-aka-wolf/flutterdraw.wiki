# Drawing Tools

FlutterDraw uses a tool-based interaction system to create and manipulate elements on an interactive canvas.

Each drawing tool is responsible for a specific type of interaction. Tools receive normalized pointer events, manage their interaction state, and produce previews or document editing commands.

This page describes the current drawing tools and the intended architecture for extending the tool system.

## 1. Overview

Drawing tools are responsible for translating user input into document elements.

The main tool categories are:

- Shape tools.
- Line and connector tools.
- Freehand drawing.
- Selection and manipulation tools.

The canvas handles input normalization, while the active tool controls the drawing interaction.

## 2. Available Tools

### Rectangle

Creates rectangular elements on the canvas.

Typical use cases:

- Diagrams.
- UI sketches.
- Containers.
- Layout planning.

### Ellipse

Creates elliptical and circular elements.

Typical use cases:

- Diagram nodes.
- Highlights.
- Visual annotations.

### Diamond

Creates diamond-shaped elements.

Typical use cases:

- Decision nodes.
- Flowcharts.
- Diagram annotations.

### Line

Creates straight line elements between two points.

### Arrow

Creates directional connectors between points.

Arrows are useful for showing relationships, dependencies, and flow direction.

### Freehand

Creates freehand strokes by tracking pointer movement.

Typical use cases:

- Sketching.
- Handwritten annotations.
- Quick visual notes.

## 3. Tool Interaction Lifecycle

A drawing interaction generally follows these stages:

1. **Idle** — the tool waits for user input.
2. **Start** — the user presses or touches the canvas.
3. **Update** — pointer movement changes the current geometry.
4. **Preview** — the canvas displays the temporary result.
5. **Complete** — the user releases the pointer and the operation is committed.
6. **Cancel** — the operation is discarded when the interaction is cancelled.

Not every tool requires every stage. For example, a selection tool may use a different interaction sequence from a freehand tool.

## 4. Pointer Events

Tools should receive normalized pointer events expressed in world coordinates.

This separates tool logic from screen resolution, zoom level, and canvas position.

The canvas input layer is responsible for converting raw Flutter pointer events into a consistent representation.

Typical interaction data includes:

- Pointer position.
- Pointer button.
- Pointer phase.
- Movement information.
- Optional pressure information.

Tools should not independently implement viewport transformations.

## 5. Preview and Commit

Drawing operations should distinguish temporary interaction state from persistent document changes.

### Preview

While the user is drawing:

- Temporary geometry is updated.
- The canvas renders the current preview.
- The document remains unchanged.

### Commit

When the interaction completes:

- Final geometry is calculated.
- A document command is produced.
- The element is added to the document.
- The operation becomes eligible for undo history.

This separation helps prevent incomplete gestures from creating permanent document elements.

## 6. Selection and Manipulation

Selection is closely related to the drawing tool system but has different responsibilities.

Current selection capabilities include:

- Single-element selection.
- Marquee selection.
- Multi-selection using `Shift + Click`.
- Moving selected elements.
- Resizing selected shapes.

Selection logic should be coordinated by the application layer rather than duplicated inside individual drawing tools.

### Hit Testing

Hit testing determines which document elements are under a pointer position.

It should operate using world coordinates and element geometry.

The selection system can use hit-testing results to determine the active element or selection set.

## 7. Adding a New Tool

New tools should follow the existing interaction architecture.

A typical implementation involves:

1. Define the tool's responsibilities and interaction states.
2. Implement its pointer-event handling.
3. Convert input into world-coordinate geometry.
4. Provide a temporary preview where necessary.
5. Produce a document command when the interaction completes.
6. Integrate the tool into application-level tool selection.
7. Add tests for its interaction states and geometry.

Tool-specific business logic should remain outside Flutter widget code.

## 8. Recommended Architecture

The intended interaction flow is:

```text
Flutter Pointer Events
         |
         v
Canvas Input Normalization
         |
         v
Interaction Controller
         |
         v
Active Tool
         |
         +------> Temporary Preview
         |
         v
Document Command
         |
         v
Application / Document State
         |
         v
Canvas Rendering
```

Tools should behave as independent interaction state machines.

This makes it easier to introduce new drawing modes without adding complex conditional logic to the canvas widget.

## 9. Future Tool Improvements

The following capabilities are planned or under consideration:

- Text tool.
- Image placement tool.
- Advanced connector tools.
- Pressure-aware freehand drawing.
- Shape style editing.
- Tool-specific configuration.
- Improved snapping and alignment.
- Grouping and advanced manipulation.

These capabilities should be introduced without breaking the separation between input handling, tool logic, and document operations.

## 10. Related Resources

- [[Features](https://github.com/denis-aka-wolf/flutterdraw/wiki/Features)](Features)
- [[Keyboard Shortcuts](https://github.com/denis-aka-wolf/flutterdraw/wiki/Keyboard-Shortcuts)](Keyboard-Shortcuts)
- [[Architecture](https://github.com/denis-aka-wolf/flutterdraw/wiki/Architecture)](Architecture)
- [[Getting Started](https://github.com/denis-aka-wolf/flutterdraw/wiki/Getting-Started)](Getting-Started)
- [[GitHub Repository](https://github.com/denis-aka-wolf/flutterdraw)](https://github.com/denis-aka-wolf/flutterdraw)

---

**Design principle:** A tool interprets user intent, the application manages document changes, and the renderer displays the result.