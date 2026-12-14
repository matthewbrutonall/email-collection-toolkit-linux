# Linux desktop app

`ect-linux [ARCHIVE]` starts the Email Collection Toolkit desktop app on Linux. Install first as
described in [`../LINUX.md`](../LINUX.md).

What the launcher sets:

- `PYWEBVIEW_GUI=qt`: use pywebview's Qt (PyQt6 + Qt WebEngine) backend. It installs from wheels
  with `pip install 'pywebview[qt]'` and needs no system packages. The GTK backend would need PyGObject.
- `QTWEBENGINE_CHROMIUM_FLAGS="--disable-gpu --disable-gpu-compositing"`: with GPU drawing on, the page
  area was solid black on an AMD GPU. Override the variable to test with GPU drawing on.
- `QT_QPA_PLATFORM=xcb`: X11/XWayland window. Unset it to try native Wayland.

To add it to the applications menu, create `~/.local/share/applications/ect.desktop`:

```ini
[Desktop Entry]
Type=Application
Name=Email Collection Toolkit
Exec=/full/path/to/email-collection-toolkit-linux/linux-app/ect-linux
Terminal=false
Categories=Office;Email;
```

## Known gaps on Linux

- Drag-and-drop of files into the window is off (`file_drag_supported` in
  `src/mailarchiver/gui_app.py` covers macOS and Windows only)
- Menus and Quit/Preferences handling are written for Cocoa and Windows
- No self-update (upstream uses Sparkle/WinSparkle). Update with `git pull`.
- ClamAV comes from the system (`apt install clamav`), not bundled

## Plan

1. Enable drag-and-drop under Qt.
2. Review the remaining macOS/Windows-only branches in `gui_app.py`.
3. Package: `.desktop` file + icon, then an AppImage or `.deb` with the PST reader and OST converter.
4. Offer generally useful fixes upstream.
