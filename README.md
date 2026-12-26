# Hide Win32 Focus Borders

Removes dotted focus rectangles and 1px solid black focus borders drawn by Win32/UxTheme APIs in File Explorer, Task Manager, WinRAR, and standard Open/Save As dialogs (including CommandModule and top navigation bar controls) while preserving selection highlights.

## Screenshots
| Before | After |
| :---: | :---: |
| ![Explorer Before](https://raw.githubusercontent.com/m3trixix/hide-win32-focus-borders/main/assets/explorer-before.png) | ![Explorer After](https://raw.githubusercontent.com/m3trixix/hide-win32-focus-borders/main/assets/explorer-after.png) |

## Key Features
- **No symbol downloads required** (loads instantly without the "Loading symbols" dialog).
- **Preserves selection background highlights** by skipping `ItemsView` focus frames (`part 3, state 1`) and clipping only the outer border on selected/hot items and top navigation bar controls.
- **DPI-aware** inset and size thresholds scaled via `GetDpiForWindow` (96 DPI baseline).
- **File Explorer & WinRAR:** covers list views from Details/List up to Large and Extra large icons using an explicit theme-class allowlist so push buttons, tabs, and unrelated toolbars stay untouched.
- **Task Manager:** covers Details, Services, Processes, App history, Startup apps, and Users without symbols.
- **Open/Save As dialogs (`#32770`):** handled across 64-bit desktop apps by registering hooks once in `Wh_ModInit` and gating drawing hooks behind an atomic flag until a dialog window is created.

## How This Differs from Existing Mods
Several existing Windhawk mods address parts of this problem:
- **File Explorer Focus Border Remover (`explorer-hide-focus-border`)** targets `explorer.exe` only and skips `ItemsView` part 3, state 1. It does not cover Open/Save As dialogs in other apps, Task Manager, WinRAR, or selection/navigation-bar outer borders.
- **No Focus Rectangle (`no-focus-rectangle`)** hooks `DrawFocusRect` in `explorer.exe` only and does not handle UxTheme solid borders or other apps.
- **Disable Task Manager Navigation Border (`disable-taskmgr-navigation-border`)** removes Task Manager borders using symbol downloads. This mod covers Task Manager lists without symbols.
- **Win32 Modernizer (`win32-ui-modernizer`)** hides focus rectangles globally across all apps. This mod intentionally scopes suppression to `explorer.exe`, `Taskmgr.exe`, `WinRAR.exe`, and active `#32770` file dialogs so unrelated UI stays unchanged.

This mod consolidates all four surfaces into a single symbol-free mod with DPI-aware border clipping for selection highlights and dialog navigation bars.

## How It Targets Processes
- **Full target apps:** `explorer.exe`, `Taskmgr.exe`, and `WinRAR.exe`.
  - Theme-class clipping uses an allowlist (`ItemsView`, `ListView`, `TreeView`, `CommandModule`, and navigation bar controls).
  - Inside `Taskmgr.exe`, `FillRect` also suppresses dark 1px (DPI-scaled) `DC_BRUSH` strips used on Processes, App history, Startup apps, and Users rows.
- **Other apps (`@include *`):**
  - Heavy Chromium/Electron child processes (`--type=renderer`, `--type=gpu-process`, `--type=crashpad-handler`) are skipped immediately.
  - Drawing hooks are registered in `Wh_ModInit` without calling `Wh_ApplyHookOperations()` later, and return immediately until `CreateWindowExW` sees a `#32770`, `DUIViewWndClassName`, or `SHELLDLL_DefView` window.
  - Borders are only suppressed inside an active Open/Save As dialog (`#32770` containing `DUIViewWndClassName` or `SHELLDLL_DefView`).

If you play competitive games with strict anti-cheat software, add those game executables to Windhawk's **Process exclusion list** (or add `// @exclude GameName.exe` lines in the header).

## Notes & Limitations
- Does not affect WinUI 3 / XAML / UWP controls or modern browsers' own UI.
- Currently built for `x86-64` processes; 32-bit Open/Save As dialogs are not targeted.
- Theme class filtering relies on the undocumented `uxtheme.dll` ordinal `74` (`GetThemeClass`). If a future Windows update changes it, `DrawFocusRect` and `FrameRect` keep working while UxTheme clipping safely skips.
- Tested on Windows 11 x64. Windows 10 uses the same Win32/UxTheme APIs and typically works, though theme part/state IDs may differ slightly.

## Credits

Inspired by *Disable Task Manager Navigation Border* by [GF-Huang](https://github.com/GF-Huang).

## License

[MIT](LICENSE) — © 2026 m3trixix
