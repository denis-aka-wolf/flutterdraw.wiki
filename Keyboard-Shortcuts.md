<html>
<body>
<!--StartFragment--><h1><span>Keyboard Shortcuts</span></h1><p><span>FlutterDraw provides keyboard and mouse shortcuts for navigating the canvas and editing drawing elements.</span></p><p><span>This page is a quick reference for the currently implemented controls.</span></p><h2><span>1. Canvas Navigation</span></h2>
Action | Shortcut
-- | --
Pan the canvas | Hold Space and drag
Alternative canvas panning | Middle mouse button and drag
Zoom around the pointer | Mouse wheel

<h2><span>8. Notes</span></h2><ul><li><p><span>Shortcuts may evolve as the application develops.</span></p></li><li><p><span>Some shortcuts may behave differently depending on the active interaction or editing state.</span></p></li><li><p><span>This page documents currently implemented controls, not planned functionality.</span></p></li></ul><p><span>For a complete overview of available tools, see </span><a href="Features"><span>Features</span></a><span>.</span></p><p><span>For installation instructions, see </span><a href="Getting-Started"><span>Getting Started</span></a><span>.</span></p><p><span>For technical details, see </span><a href="Architecture"><span>Architecture</span></a><span>.</span></p><p><strong><span>Project repository:</span></strong><span> </span><a href="https://github.com/denis-aka-wolf/flutterdraw"><span>https://github.com/denis-aka-wolf/flutterdraw</span></a></p><!--EndFragment-->
</body>
</html># Keyboard Shortcuts

FlutterDraw provides keyboard and mouse shortcuts for navigating the canvas and editing drawing elements.

This page is a quick reference for the currently implemented controls.

## 1. Canvas Navigation

| Action | Shortcut |
|---|---|
| Pan the canvas | Hold `Space` and drag |
| Alternative canvas panning | Middle mouse button and drag |
| Zoom around the pointer | Mouse wheel |

Zooming is centered around the current mouse pointer position.

## 2. Selection

| Action | Shortcut |
|---|---|
| Select an element | Click the element |
| Add or remove an element from selection | `Shift` + Click |
| Select multiple elements | Drag on an empty canvas |
| Clear selection | `Escape` |

Marquee selection allows you to select multiple elements by drawing a selection rectangle around them.

## 3. Editing

| Action | Shortcut |
|---|---|
| Delete selected elements | `Delete` |
| Alternative delete shortcut | `Backspace` |
| Copy selected elements | `Ctrl/Cmd + C` |
| Paste copied elements | `Ctrl/Cmd + V` |
| Duplicate selected elements | `Ctrl/Cmd + D` |

## 4. Layer Ordering

| Action | Shortcut |
|---|---|
| Bring selected elements to front | `Ctrl/Cmd + ]` |
| Send selected elements to back | `Ctrl/Cmd + [` |

These commands change the visual stacking order of selected elements.

## 5. Gesture Cancellation

| Action | Shortcut |
|---|---|
| Cancel the current gesture | `Escape` |
| Clear the current selection | `Escape` |

Pressing `Escape` cancels the active gesture and clears the current selection.

## 6. Operating System Differences

FlutterDraw uses platform-specific modifier keys:

| Platform | Modifier key |
|---|---|
| Windows | `Ctrl` |
| Linux | `Ctrl` |
| macOS | `Cmd` |

For example:

- Windows/Linux: `Ctrl + C`
- macOS: `Cmd + C`

## 7. Mouse Controls Reference

| Mouse action | Result |
|---|---|
| Left click | Select or interact with an element |
| Left click and drag on empty canvas | Marquee selection |
| Left click and drag on an element | Move or interact with the selected element |
| Middle click and drag | Pan canvas |
| Mouse wheel | Zoom canvas |
| `Shift` + Left click | Modify selection |

## 8. Notes

- Shortcuts may evolve as the application develops.
- Some shortcuts may behave differently depending on the active interaction or editing state.
- This page documents currently implemented controls, not planned functionality.

For a complete overview of available tools, see [[Features](https://github.com/denis-aka-wolf/flutterdraw/wiki/Features)](Features).

For installation instructions, see [[Getting Started](https://github.com/denis-aka-wolf/flutterdraw/wiki/Getting-Started)](Getting-Started).

For technical details, see [[Architecture](https://github.com/denis-aka-wolf/flutterdraw/wiki/Architecture)](Architecture).

**Project repository:** https://github.com/denis-aka-wolf/flutterdraw