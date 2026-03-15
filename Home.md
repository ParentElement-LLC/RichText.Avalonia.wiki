# ParentElement.RichText.Avalonia

**ParentElement.RichText.Avalonia** is the Avalonia UI integration layer for [ParentElement.RichText.Core](https://github.com/ParentElement-LLC/RichText.Avalonia). It wires the platform-agnostic core library into the Avalonia rendering and input pipeline using SkiaSharp for drawing and Avalonia's clipboard service for copy/paste.

## Pages

| Page | Description |
|------|-------------|
| [Getting Started](Getting-Started) | Installation and minimal setup |
| [AvaloniaClipboardHandler](AvaloniaClipboardHandler) | Clipboard integration — text, images, and RTF |
| [Key Code Mapping](Key-Code-Mapping) | Avalonia `Key` → core `KeyCode` conversion |
| [Rendering Architecture](Rendering-Architecture) | How `DocumentRenderer` and `DocumentRenderOp` drive Skia rendering |
| [Windows Printing](Windows-Printing) | Physical printing via Windows GDI |

## Package

```
dotnet add package ParentElement.RichText.Avalonia
```

NuGet: [ParentElement.RichText.Avalonia](https://www.nuget.org/packages/ParentElement.RichText.Avalonia)

## Dependencies

| Package | Purpose |
|---------|---------|
| `ParentElement.RichText.Core` | Platform-agnostic document model, controller, and IO |
| `Avalonia.Skia` | Skia canvas access inside Avalonia's rendering pipeline |

## Target Framework

.NET 10.0
