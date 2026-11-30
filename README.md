# Orbit

Radial app launcher for Windows. Press Ctrl+Alt+W and your apps pop up in a half circle around the mouse, with the time in the middle. Click one to open it.

## Download

Get `Orbit.exe` from the [latest release](../../releases/latest) and run it. It's a single exe, there's nothing to install. Works on Windows 10 and 11.

The exe isn't signed, so the first time Windows might say "Windows protected your PC". Click "More info" and then "Run anyway".

## How to use

- Run Orbit.exe and it sits in the tray.
- Ctrl+Alt+W opens the wheel at your cursor (running Orbit.exe again does the same). It starts out empty: right-click the middle and pick "Add apps...", or drag shortcuts onto it.
- Right-click the middle for edit mode, start with Windows, the settings file and quit.
- Right-click an app to run it as admin, open its file location, rename it or remove it.
- Mouse wheel, Tab or Page Down goes to the next page. There are 8 apps per page.
- Drag an app to move it. Scroll while dragging to move it to another page.
- Middle-click File Explorer to browse the folders on C:\ right from the wheel. Middle-click a folder you've added to browse inside it.
- Keys: arrows to move around, Enter or 1-9 to open, Tab / Shift+Tab for pages, F2 to rename, Esc to close.
- Clicking anywhere outside the wheel closes it, and the click doesn't go through to the window behind.

Command line: `--background` starts it in the tray without showing the wheel, `--edit` opens the wheel in edit mode and `--quit` closes a running Orbit.

## Building

No Visual Studio or .NET SDK needed. It builds with the C# compiler that comes with Windows (.NET Framework 4.8):

```
powershell -ExecutionPolicy Bypass -File build.ps1
```

The exe goes to `bin\`. If Orbit is running, the script closes it first. `tools\make_icon.py` draws the icon and only runs if `assets\orbit.ico` is missing (needs Python with Pillow).

## Settings

Settings are in `%APPDATA%\Orbit\settings.json`. Orbit reloads the file when you save it, so you can edit it by hand.

| Setting | Default | What it does |
|---|---|---|
| `hotkey` | `Ctrl+Alt+W` | key that opens the wheel |
| `layout` | `fan` | `fan` (half circle) or `circle` (full wheel) |
| `style` | `slim` | `slim` bars or `wedge` slices |
| `outerRadius` | `330` | size of the wheel in pixels (110-340) |
| `holeRatio` | `0.39` | size of the middle (0.25-0.6) |
| `sliceWidth` | `48` | bar width (28-90) |
| `shortRays` | `0.7` | length of every other bar compared to the long ones (0.4-1) |
| `perFace` | `8` | apps per page (2-12) |
| `gap`, `roundness` | `6`, `6` | space between bars, corner rounding |
| `accent` | `#8AB4FF` | color for drop targets |
| `apps` | | your apps: `name`, `path`, and optionally `args`, `icon`, `admin` |

Log file: `%APPDATA%\Orbit\orbit.log`. Icon cache: `%LOCALAPPDATA%\Orbit\icons`.

## License

[MIT](LICENSE)
