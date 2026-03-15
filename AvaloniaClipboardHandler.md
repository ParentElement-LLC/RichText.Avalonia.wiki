# AvaloniaClipboardHandler

**Namespace:** `ParentElement.RichText.Avalonia.Platform`

`AvaloniaClipboardHandler` is the Avalonia implementation of `IClipboardHandler` from `ParentElement.RichText.Core`. It delegates all clipboard operations to the Avalonia `IClipboard` service obtained from the top-level window that owns the control.

## Construction

```csharp
var handler = new AvaloniaClipboardHandler(myControl);
```

`myControl` must already be attached to the visual tree so that `TopLevel.GetTopLevel(control)` can resolve successfully. Typically construct the handler inside `OnAttachedToVisualTree`.

## Methods

### GetTextAsync

```csharp
Task<string?> GetTextAsync()
```

Returns the clipboard's current plain-text content, or `null` if the clipboard is unavailable or holds no text.

### SetTextAsync

```csharp
Task SetTextAsync(string text)
```

Writes `text` to the clipboard as plain text, replacing any previous content.

### GetImageDataAsync

```csharp
Task<byte[]?> GetImageDataAsync()
```

Reads the clipboard bitmap and re-encodes it as a PNG byte array. Returns `null` if the clipboard holds no image or is unavailable.

### SetImageBytesAsync

```csharp
Task SetImageBytesAsync(byte[] pngData)
```

Decodes `pngData` (PNG-encoded) into an Avalonia `Bitmap` and places it on the clipboard together with an empty text entry. The empty text entry satisfies applications that require at least one text format in the data object.

### SetRichDataAsync

```csharp
Task SetRichDataAsync(IReadOnlyList<ContentBlock> blocks, string? plainText)
```

Serializes `blocks` to RTF via `RtfExporter` and places the result on the clipboard under the `"Rich Text Format"` format. If `plainText` is not `null`, it is included as the plain-text representation as well.

> **Note:** The RTF serialization path currently uses `RtfExporter` directly. Future versions will abstract this through a pluggable `IExporter` interface to support additional clipboard formats.

## Null-Safety

Every method guards against a null `IClipboard` reference (which can occur if `TopLevel.GetTopLevel` returns null). Read methods return `null` in that case; write methods are no-ops.

## Example

```csharp
using ParentElement.RichText.Avalonia.Platform;

public class MyEditor : Control
{
    private AvaloniaClipboardHandler _clipboard = null!;

    protected override void OnAttachedToVisualTree(VisualTreeAttachmentEventArgs e)
    {
        base.OnAttachedToVisualTree(e);
        _clipboard = new AvaloniaClipboardHandler(this);
    }

    private async Task CopySelectionAsync(IReadOnlyList<ContentBlock> blocks, string plain)
    {
        await _clipboard.SetRichDataAsync(blocks, plain);
    }

    private async Task PasteTextAsync()
    {
        var text = await _clipboard.GetTextAsync();
        if (text != null)
            // insert text into document
    }
}
```
