# Windows Printing

**Namespace:** `ParentElement.RichText.Avalonia.Printing`
**Platform:** Windows only (`[SupportedOSPlatform("windows")]`)

The `WinPrint` class is an internal Windows GDI / Common Dialog P/Invoke surface that enables physical printing. All members are Windows-only; callers must guard with `OperatingSystem.IsWindows()` before invoking any printing code.

## Overview

Printing is implemented by:

1. Showing the Windows **Print dialog** (`PrintDlg`) to let the user select a printer and configure options.
2. Obtaining a printer Device Context (HDC) from the dialog result.
3. Using GDI print-job functions (`StartDoc`, `StartPage`, `EndPage`, `EndDoc`) to bracket page output.
4. Rendering the document as a `SKBitmap` via SkiaSharp and blitting it to the printer HDC using `StretchDIBits`.

## High-Level Flow

```
Show PrintDlg
  │
  └── User confirms → hDC available
        │
        ├── StartDoc(hDC, docInfo)
        │     │
        │     └── for each page:
        │           ├── StartPage(hDC)
        │           ├── DocumentController.Draw() → SKBitmap
        │           ├── RenderBitmapToHdc(hDC, bitmap, destW, destH)
        │           └── EndPage(hDC)
        │
        ├── EndDoc(hDC)
        └── DeleteDC(hDC)
```

## P/Invoke Surface

### Print Dialog

```csharp
[DllImport("comdlg32.dll", EntryPoint = "PrintDlgW")]
static extern bool PrintDlg(ref PRINTDLG lppd);
```

The `PRINTDLG` structure carries the printer HDC (`hDC`) after the user confirms. Relevant flags:

| Flag | Value | Meaning |
|------|-------|---------|
| `PD_ALLPAGES` | `0x0000` | All pages selected by default |
| `PD_PAGENUMS` | `0x0002` | Enable page-range selection |
| `PD_NOSELECTION` | `0x0004` | Disable "Selection" radio button |
| `PD_RETURNDC` | `0x0100` | Return a printer HDC in `hDC` |

### GDI Print-Job Functions

| Function | Purpose |
|----------|---------|
| `StartDoc(hdc, ref DOCINFO)` | Begins a print job; returns a job ID |
| `StartPage(hdc)` | Begins a page |
| `EndPage(hdc)` | Ends a page and ejects it to the spooler |
| `EndDoc(hdc)` | Ends the print job |
| `DeleteDC(hdc)` | Releases the printer DC |

### Device Capabilities

```csharp
int GetDeviceCaps(IntPtr hdc, int nIndex);
```

Used to query the printable area and resolution before rendering:

| Constant | Index | Returns |
|----------|-------|---------|
| `LOGPIXELSX` | 88 | Horizontal DPI of the printer |
| `HORZRES` | 8 | Printable width in pixels |
| `VERTRES` | 10 | Printable height in pixels |

## RenderBitmapToHdc

```csharp
internal static void RenderBitmapToHdc(IntPtr hdc, SKBitmap bitmap, int destWidth, int destHeight)
```

Blits a `SKBitmap` (BGRA8888 format) to the printer HDC, stretching it to fill `destWidth × destHeight` pixels using `StretchDIBits` with `SRCCOPY`. A negative `biHeight` value in the `BITMAPINFOHEADER` is used to indicate a top-down bitmap, matching SkiaSharp's default row order.

## Platform Guard

Always check `OperatingSystem.IsWindows()` before calling any printing code:

```csharp
if (OperatingSystem.IsWindows())
{
    // invoke printing logic
}
```

This is enforced at the attribute level (`[SupportedOSPlatform("windows")]`) and will produce CA1416 analyzer warnings if called from platform-neutral code paths.
