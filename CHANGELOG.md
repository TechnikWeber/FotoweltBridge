# Changelog

## 0.1.0 – 2026-12-14

First release.

- Installs Bottles (user Flatpak), creates the `Rossmann` bottle and runs the Fotowelt installer.
- Fixes the start crash in `Qt5WebEngineCore.dll`: installs Wine's Tahoma and Liberation Sans
  into `C:\windows\Fonts` and registers them, plus font substitutes.
- Sets QtWebEngine variables (no sandbox, no GPU, software OpenGL).
- Installs the app fonts that `installfont.bat` fails to install under Wine.
- Removes the crash marker so the app doesn't ask "Fortfahren oder Zurücksetzen?".
- Adds an application menu entry and a desktop shortcut with the app's icon.
- `--fix-only` applies the fixes to an existing installation.
