# Hide Win32 Focus Borders

A standalone [Windhawk](https://windhawk.net/) mod that hides dotted focus rectangles and 1px solid black focus borders drawn by Win32 and UxTheme APIs (`DrawFocusRect`, `FrameRect`, `FillRect`, `DrawThemeBackground`, `DrawThemeBackgroundEx`) while preserving selection highlights.

Unlike symbol-based mods, this implementation hooks standard Windows drawing APIs directly, so it loads immediately without downloading symbols from Microsoft's symbol server.

## Screenshots

### File Explorer
| Before | After |
| :---: | :---: |
| ![Explorer Before](assets/explorer-before.png) | ![Explorer After](assets/explorer-after.png) |

## Key Features

- **No symbol downloads:** Loads instantly with no *"Loading symbols"* dialog.
- **Preserves selection highlights:** Clips only the outer border (`kInset = 1`) instead of blocking the entire element background.
- **Full Explorer view coverage:** Works from Details/List and navigation panes up to Large and Extra large icon views.
- **Task Manager support without symbols:** Covers Details and Services lists as well as Processes, App history, Startup apps, and Users.
- **Automatic Open/Save As support:** Handles standard Common Item Open/Save As dialogs (`#32770`) across 64-bit desktop apps, including `CommandModule` toolbar buttons (Organize, New folder, View split button, and Help button states).

## How It Targets Processes

Because Windows renders standard Open/Save As dialogs inside the calling application's own process, the mod uses `@include *` with targeted runtime filtering and an explicit `@exclude` list for system/shell hosts.

- **Full target apps:** `explorer.exe`, `Taskmgr.exe`, and `WinRAR.exe`.
  - Item backgrounds (`w > 40`, `h` between `18` and `450`) are clipped while excluding `Header` and `Window` theme classes so column headers are left intact.
  - Inside `Taskmgr.exe`, `FillRect` also suppresses dark 1px `DC_BRUSH` strips (`RGB <= 30` per channel, horizontal `w >= 40` or vertical `16 <= h <= 80`) used for row focus borders on Processes, App history, Startup apps, and Users.
- **Other 64-bit apps (`@include *`):** Suppression only runs when drawing inside an active Open/Save As dialog (a `#32770` root window containing `DUIViewWndClassName` or `SHELLDLL_DefView`, checked directly and recursively via `EnumChildWindows`):
  - Item backgrounds are clipped only when the theme class matches `ItemsView`, `ListView`, or `TreeView` (part `1` states `2–6`, part `3` states `1–6`).
  - Toolbar buttons are clipped only when the theme class matches `CommandModule` (parts `3–5`, states `2–6`, size `16–300 × 16–60`).
  - `FrameRect` only suppresses dark solid 1px borders (`RGB <= 30` per channel) matching item rect dimensions.
- **Headless/CLI safety:** `DrawThemeBackground` and `DrawThemeBackgroundEx` are resolved dynamically via `GetProcAddress`, so processes without `uxtheme.dll` already loaded are skipped.
- **Default `@exclude` list:** `windhawk.exe`, `dwm.exe`, `conhost.exe`, `consent.exe`, `lsass.exe`, `winlogon.exe`, `logonui.exe`, `svchost.exe`, `SearchHost.exe`, `StartMenuExperienceHost.exe`, `ShellExperienceHost.exe`, and `TextInputHost.exe`.

> **Anti-cheat note:** If you play competitive games with strict anti-cheat software, add those game executables to Windhawk's **Process exclusion list** (or add `// @exclude GameName.exe` lines in the mod header).

## Installation

1. Install [Windhawk](https://windhawk.net/) (x86-64).
2. Click **Create a New Mod** in Windhawk.
3. Replace the template code with the contents of [`mod.wh.cpp`](mod.wh.cpp).
4. Click **Compile Mod**, then **Exit Editing Mode**.
5. Restart any already-open desktop apps (or Explorer/Task Manager) so they pick up the mod.

## Customization

- **High DPI scaling:** If a thin border remains at 125%–200% scaling, increase `kInset` from `1` to `2` in `mod.wh.cpp` and recompile:
  ```cpp
  constexpr int kInset = 2;
  ```
- **Very tall items:** Raise the `h <= 450` limit inside `IsItemRect` if larger thumbnail views still show a border.
- **Excluding specific apps or games:** Add `// @exclude YourApp.exe` in the header of `mod.wh.cpp`, or manage exclusions directly in Windhawk's **Advanced** / global settings.

## Compatibility & Limitations

- **Tested on:** Windows 11 (x64).
- **Windows 10 (x64):** Uses the same Win32/UxTheme APIs and typically works, though theme part/state IDs may differ slightly. Feedback is welcome via Issues.
- **Architecture:** Currently built for `x86-64`; 32-bit applications and their Open/Save As dialogs are not targeted.
- **Not affected:** WinUI 3 / XAML / UWP controls and modern browsers.
- **Undocumented API note:** Theme class filtering relies on `uxtheme.dll` ordinal `74` (`GetThemeClass`). If a future Windows update changes it, the three full target apps keep working on item views while other apps and `CommandModule` toolbar checks safely skip UxTheme clipping.

## Credits

Inspired by *Disable Task Manager Navigation Border* by [GF-Huang](https://github.com/GF-Huang).

## License

[MIT](LICENSE) — © 2026 m3trixix