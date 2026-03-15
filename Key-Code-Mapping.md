# Key Code Mapping

**Namespace:** `ParentElement.RichText.Avalonia.Platform`

`AvaloniaExtensions` provides a single extension method that converts Avalonia's `Key` enum to the platform-agnostic `KeyCode` enum used by `ParentElement.RichText.Core`.

## API

```csharp
public static KeyCode ToKeyCode(this Key key)
```

Returns the matching `KeyCode`, or `KeyCode.None` if the key is not in the conversion map.

## Usage

```csharp
using Avalonia.Input;
using ParentElement.RichText.Avalonia.Platform;

protected override void OnKeyDown(KeyEventArgs e)
{
    KeyCode code = e.Key.ToKeyCode();
    if (code != KeyCode.None)
    {
        // forward to document controller
    }
}
```

## Mapping Table

### Letters

| Avalonia `Key` | `KeyCode` |
|----------------|-----------|
| A–Z | A–Z |

### Digit Row

| Avalonia `Key` | `KeyCode` |
|----------------|-----------|
| D0–D9 | D0–D9 |

### Numpad

| Avalonia `Key` | `KeyCode` |
|----------------|-----------|
| NumPad0–NumPad9 | NumPad0–NumPad9 |

### Numpad Operators

| Avalonia `Key` | `KeyCode` |
|----------------|-----------|
| `Divide` | `Divide` |
| `Multiply` | `Multiply` |
| `Add` | `Add` |
| `Subtract` | `Subtract` |

### Function Keys

| Avalonia `Key` | `KeyCode` |
|----------------|-----------|
| F1–F24 | F1–F24 |

### Modifier Keys

| Avalonia `Key` | `KeyCode` |
|----------------|-----------|
| `LeftCtrl` | `LControlKey` |
| `RightCtrl` | `RControlKey` |
| `LeftShift` | `LShiftKey` |
| `RightShift` | `RShiftKey` |

### Navigation and Editing

| Avalonia `Key` | `KeyCode` |
|----------------|-----------|
| `Return` | `Enter` |
| `Back` | `Back` |
| `Tab` | `Tab` |
| `Space` | `Space` |
| `Insert` | `Insert` |
| `Delete` | `Delete` |
| `Home` | `Home` |
| `End` | `End` |
| `PageUp` | `PageUp` |
| `PageDown` | `PageDown` |
| `Left` | `Left` |
| `Right` | `Right` |
| `Up` | `Up` |
| `Down` | `Down` |
| `Separator` | `Separator` |

### OEM / Punctuation

| Avalonia `Key` | `KeyCode` |
|----------------|-----------|
| `OemComma` | `OemComma` |
| `OemPeriod` | `OemPeriod` |
| `OemQuestion` | `OemQuestion` |
| `OemPlus` | `OemPlus` |
| `OemMinus` | `OemMinus` |
| `OemTilde` | `OemTilde` |
| `OemOpenBrackets` | `OemOpenBrackets` |
| `OemCloseBrackets` | `OemCloseBrackets` |
| `OemPipe` | `OemPipe` |
| `OemQuotes` | `OemQuotes` |
| `OemSemicolon` | `OemSemicolon` |
| `OemBackslash` | `OemBackslash` |

## Unmapped Keys

Keys not present in the map (e.g., `Escape`, `CapsLock`, `NumLock`, `PrintScreen`, `Pause`, `Scroll`) return `KeyCode.None`. Callers should check for `KeyCode.None` before forwarding to the document controller.
