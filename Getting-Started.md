# Getting Started

## Installation

```
dotnet add package ParentElement.RichText.Avalonia
```

This package targets **.NET 10.0** and depends on `ParentElement.RichText.Core` and `Avalonia.Skia`.

## Minimal Setup

The integration has two responsibilities: rendering the document onto an Avalonia control, and bridging clipboard and keyboard input.

### 1. Create a DocumentController

`DocumentController` (from `ParentElement.RichText.Core`) owns the document state. Construct it once for the lifetime of the editor control, providing a `DocumentSettings` instance and an `IClipboardHandler` implementation.

```csharp
using ParentElement.RichText.Core.Controllers;
using ParentElement.RichText.Core.Data;
using ParentElement.RichText.Avalonia.Platform;

// Clipboard handler resolves itself from the control's top-level window.
// Construct it after the control is attached to the visual tree.
var clipboard = new AvaloniaClipboardHandler(myControl);

var settings = new DocumentSettings();
var document = new DocumentController(settings, clipboard);
```

### 2. Set Up Rendering

Create a `DocumentRenderer` backed by the controller and a lightweight `DocumentRenderOp` each frame. See [Rendering Architecture](Rendering-Architecture) for the full design.

```csharp
using ParentElement.RichText.Avalonia.Platform;

// Long-lived — one per editor control.
var renderer = new DocumentRenderer(document);

// Override Render() on your Avalonia control:
public override void Render(DrawingContext context)
{
    var op = new DocumentRenderOp(renderer, new Rect(Bounds.Size));
    context.Custom(op);
}
```

Whenever document content changes, call:

```csharp
renderer.InvalidateDocument();
InvalidateVisual(); // triggers Avalonia to request a new frame
```

### 3. Forward Keyboard Input

Convert Avalonia key events to the core `KeyCode` type using the `ToKeyCode()` extension method, then pass them to the document controller.

```csharp
using ParentElement.RichText.Avalonia.Platform;

protected override void OnKeyDown(KeyEventArgs e)
{
    var keyCode = e.Key.ToKeyCode();
    // pass keyCode + modifiers to document.HandleKeyDown(...)
}
```

See [Key Code Mapping](Key-Code-Mapping) for the full mapping table.

### 4. Dispose

Dispose the `DocumentRenderer` when the editor control is destroyed to release the cached `SKPicture`.

```csharp
protected override void OnDetachedFromVisualTree(VisualTreeAttachmentEventArgs e)
{
    base.OnDetachedFromVisualTree(e);
    renderer.Dispose();
}
```
