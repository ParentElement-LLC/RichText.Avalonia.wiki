# Rendering Architecture

**Namespace:** `ParentElement.RichText.Avalonia.Platform`

The rendering pipeline is split across two internal classes — `DocumentRenderer` and `DocumentRenderOp` — to work around a specific constraint in Avalonia's custom drawing API.

## The Problem

Avalonia's `ICustomDrawOperation` contract calls `Dispose()` on the previous frame's operation whenever `Equals()` returns `false`. If the same object were reused across frames and its `Dispose()` released the cached `SKPicture`, blank frames would result. The solution is to separate the long-lived cache from the short-lived per-frame descriptor.

## DocumentRenderer

`DocumentRenderer` is the long-lived owner of the `SKPicture` cache. One instance lives for the entire lifetime of the editor control.

```
┌──────────────────────────────────┐
│         DocumentRenderer         │
│                                  │
│  _doc : DocumentController       │
│  _cache : SKPicture?             │  ← recorded once, reused until dirty
│  _documentDirty : bool           │
└──────────────────────────────────┘
```

### Render Caching

On each call to `Render(SKCanvas, SKRect)`:

1. If `_documentDirty` is `true`, the old `SKPicture` is disposed, a new `SKPictureRecorder` captures `_doc.Draw(...)`, and the resulting picture is cached.
2. The cached picture is drawn to the supplied canvas via `canvas.DrawPicture(_cache)`.

This means re-recording only happens when the document has actually changed, not on every frame.

### Invalidation

```csharp
renderer.InvalidateDocument();
```

Sets the dirty flag. Call this whenever document content changes, then also call `InvalidateVisual()` on the host control to trigger a new Avalonia render pass.

### Disposal

```csharp
renderer.Dispose();
```

Releases the cached `SKPicture`. Call this when the host control is detached from the visual tree. `Dispose()` is safe to call multiple times.

## DocumentRenderOp

`DocumentRenderOp` is a lightweight, stateless descriptor created **fresh on every frame** inside the control's `Render()` override. It implements `ICustomDrawOperation`.

```
┌──────────────────────────────────┐
│         DocumentRenderOp         │
│                                  │
│  _renderer : DocumentRenderer    │  ← reference only, owns nothing
│  Bounds    : Rect                │
└──────────────────────────────────┘
```

### Key Behaviours

| Member | Behaviour |
|--------|-----------|
| `Equals(other)` | Always `false` — forces Avalonia to call `Render()` every frame so cursor/selection updates are always visible |
| `HitTest(point)` | Always `false` — hit-testing is handled by the host control directly |
| `Dispose()` | No-op — this object owns no resources; the cache lives in `DocumentRenderer` |
| `Render(context)` | Leases an `SKCanvas` from Avalonia's Skia feature, then delegates to `DocumentRenderer.Render()` |

### Render Implementation

```csharp
public void Render(ImmediateDrawingContext context)
{
    if (!context.TryGetFeature<ISkiaSharpApiLeaseFeature>(out var feature) || feature == null)
        return;

    using var lease = feature.Lease();
    var canvas = lease.SkCanvas;
    if (canvas == null) return;

    var skBounds = SKRect.Create(0, 0, (float)Bounds.Width, (float)Bounds.Height);
    _renderer.Render(canvas, skBounds);
}
```

If the Skia feature is unavailable (e.g., a non-Skia Avalonia backend), `Render` is a silent no-op.

## Frame Lifecycle

```
Control.Render(DrawingContext)
  │
  ├── new DocumentRenderOp(renderer, Bounds)
  │
  └── context.Custom(op)
        │
        └── Avalonia render thread calls op.Render(immediateContext)
              │
              └── DocumentRenderer.Render(canvas, skBounds)
                    │
                    ├── [if dirty] re-record SKPicture from DocumentController.Draw()
                    │
                    └── canvas.DrawPicture(_cache)
```

## Integration Example

```csharp
public class MyEditor : Control
{
    private DocumentController _document;
    private DocumentRenderer _renderer;

    public MyEditor()
    {
        var clipboard = /* constructed after attach */;
        _document = new DocumentController(new DocumentSettings(), clipboard);
        _renderer = new DocumentRenderer(_document);
    }

    public override void Render(DrawingContext context)
    {
        context.Custom(new DocumentRenderOp(_renderer, new Rect(Bounds.Size)));
    }

    // Call this whenever document content changes:
    private void OnDocumentChanged()
    {
        _renderer.InvalidateDocument();
        InvalidateVisual();
    }

    protected override void OnDetachedFromVisualTree(VisualTreeAttachmentEventArgs e)
    {
        base.OnDetachedFromVisualTree(e);
        _renderer.Dispose();
    }
}
```
