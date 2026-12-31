# FotoweltBridge

<p>
  <img alt="Status: beta" src="https://img.shields.io/badge/status-beta-yellow">
  <a href="https://github.com/TechnikWeber/FotoweltBridge/releases/latest"><img alt="Download" src="https://img.shields.io/github/v/release/TechnikWeber/FotoweltBridge?include_prereleases&label=download&color=2ea44f"></a>
  <a href="https://github.com/TechnikWeber/FotoweltBridge/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/TechnikWeber/FotoweltBridge/total?color=blue"></a>
  <a href="https://github.com/TechnikWeber/FotoweltBridge/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/TechnikWeber/FotoweltBridge?style=flat&color=yellow"></a>
  <a href="https://github.com/TechnikWeber/FotoweltBridge/actions/workflows/ci.yml"><img alt="Build" src="https://img.shields.io/github/actions/workflow/status/TechnikWeber/FotoweltBridge/ci.yml?branch=main&label=build"></a>
  <img alt="Platform: Linux" src="https://img.shields.io/badge/platform-Linux-blue">
  <img alt="Messages: Deutsch" src="https://img.shields.io/badge/messages-Deutsch-informational">
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-green"></a>
  <a href="https://discord.gg/M7bQbTjmQw"><img alt="Join TechnikWeber on Discord" src="https://img.shields.io/badge/Discord-TechnikWeber-5865F2?logo=discord&amp;logoColor=white"></a>
</p>

<p>
  <a href="https://github.com/TechnikWeber/FotoweltBridge/releases/latest/download/fotoweltbridge"><b>Download</b></a> &nbsp;·&nbsp;
  <a href="#install"><b>Install</b></a> &nbsp;·&nbsp;
  <a href="#troubleshooting"><b>Troubleshooting</b></a> &nbsp;·&nbsp;
  <a href="https://technikweber.github.io/2026/rossmann-fotowelt-unter-linux/"><b>Blog post (German)</b></a> &nbsp;·&nbsp;
  <a href="CHANGELOG.md"><b>Changelog</b></a>
</p>

Run the official **ROSSMANN Fotowelt Software** on Linux, the Windows app for ordering
photo books, prints, calendars and photo gifts. FotoweltBridge fixes the crash that
happens right after start under Wine.

FotoweltBridge is a single script. It installs [Bottles](https://usebottles.com/) as a
user Flatpak, creates a Wine environment, runs the Fotowelt installer, applies the
fixes and adds a *Rossmann Fotowelt* entry to your application menu and desktop. It
needs no root rights.

![ROSSMANN Fotowelt Software 6.4.1 running on Fedora Linux 45 with FotoweltBridge – the start page with photo books, prints and calendars](docs/screenshot.png)

> ROSSMANN is a registered trademark of Dirk Rossmann GmbH. The Fotowelt Software is
> published by ORWO Net GmbH. FotoweltBridge is an independent community project. It is
> not affiliated with or endorsed by either company. It does not contain or redistribute
> any of their software. You download the installer yourself from Rossmann.

## Why

The installer runs under Wine, but the program shows *„Unerwarteter Fehler“* (unexpected
error) a moment after start. The crash report points at `Qt5WebEngineCore.dll`.

The Fotowelt start page is a web page shown by an embedded Chromium (QtWebEngine 5.15).
A Wine trace shows the last message before the access violation:

```
ERROR:platform_font_skia.cc(343)] Could not find any font: Tahoma, sans. Falling back to the default
```

Chromium asks for the Windows UI font **Tahoma**. Wine ships its own Tahoma, but only
in the runner's `share/wine/fonts`, not in the prefix's `C:\windows\Fonts`. Chromium's
DirectWrite font collection doesn't see it. The fallback path then crashes.

FotoweltBridge copies Wine's `tahoma.ttf`/`tahomabd.ttf` and Liberation Sans into
`C:\windows\Fonts` and registers them. It also adds substitutes for *Segoe UI*,
*MS Shell Dlg* and *sans*. After that, the start page loads and the program stays up.

### Other fixes

| Problem | Cause | Fix |
|---|---|---|
| Crash in `Qt5WebEngineCore.dll` after start | No default font for Chromium (see above) | Tahoma + Liberation Sans in `C:\windows\Fonts`, registry entries, font substitutes |
| Chromium sandbox / GPU process unstable under Wine | Sandbox and GPU process don't work under Wine | `QTWEBENGINE_DISABLE_SANDBOX=1`, `QTWEBENGINE_CHROMIUM_FLAGS=--no-sandbox --disable-gpu --disable-gpu-compositing --single-process`, `QT_OPENGL=software` |
| Installer: error in `installfont.bat` | The batch script fails under Wine for some fonts | Copy the app's fonts from `…\fonts` directly |
| Installer rejects the suggested target folder | Path check under Wine | Use a short path: `C:\Rossmann` |
| After a crash, every start asks *„Fortfahren oder Zurücksetzen?“* | Marker file `config\startupfile` | The script removes it. Otherwise just pick **Fortfahren**. |

## Install

1. Download the Windows version of the Fotowelt Software from
   [rossmann-fotowelt.de](https://www.rossmann-fotowelt.de) into your Downloads folder
   (`ROSSMANN_Fotosoftware_Setup_online_64.exe`).
2. Run FotoweltBridge:
   ```bash
   curl -fsSL https://github.com/TechnikWeber/FotoweltBridge/releases/latest/download/fotoweltbridge -o /tmp/fotoweltbridge && bash /tmp/fotoweltbridge
   ```
   It finds the installer in `~/Downloads`. You can also pass its path:
   `bash /tmp/fotoweltbridge /path/to/ROSSMANN_Fotosoftware_Setup_online_64.exe`.
   Or clone the repository and run `./fotoweltbridge`.
3. In the installer, set the target folder to **`C:\Rossmann`**.
4. If an error about `installfont.bat` appears, click **Ignorieren** (Ignore). The script
   installs the fonts afterwards.
5. Start **Rossmann Fotowelt** from the application menu or the desktop.

Already installed in a Bottles bottle? Apply only the fixes:

```bash
bash /tmp/fotoweltbridge --fix-only      # bottle name via BOTTLE=... (default: Rossmann)
```

The script is safe to run again. It doesn't add anything twice.

Tested on Fedora 45 (KDE Plasma), Bottles 67, runner `soda-11.0-10`, Fotowelt Software 6.4.1.
The fix itself was tested. A full fresh install with the script still needs a tester.

## Troubleshooting

- **Logs:** the app writes
  `~/.var/app/com.usebottles.bottles/data/bottles/bottles/Rossmann/drive_c/users/$USER/AppData/Local/Rossmann Fotowelt Software/ephoto.log`.
- **Crash reports** are in `…/AppData/Local/CrashRpt/UnsentCrashReports/`. `crashrpt.xml`
  names the module that crashed.
- **Wine trace:**
  ```bash
  BOT=~/.var/app/com.usebottles.bottles/data/bottles/bottles/Rossmann
  RUNNER=$(sed -n 's/^Runner: *//p' "$BOT/bottle.yml")
  flatpak run --command=sh --env=WINEPREFIX="$BOT" --env=WINEDEBUG=+seh,err+all \
    com.usebottles.bottles -c "cd '$BOT/drive_c/Rossmann/Rossmann Fotowelt Software' && \
    '$BOT/../../runners/$RUNNER/bin/wine' 'Rossmann Fotowelt Software.exe'" > wine.log 2>&1
  ```
  Look for `code=c0000005` and the lines just before it.
- ***„Programmstart nicht möglich. Die maximale Anzahl von offenen Programmen ist bereits
  erreicht.“*** An old instance is still running. Stop the bottle in Bottles or close it
  with `flatpak kill com.usebottles.bottles`.

Please open an issue with the crash report and the end of `ephoto.log`.

## Uninstall

```bash
rm -rf ~/.var/app/com.usebottles.bottles/data/bottles/bottles/Rossmann   # or delete the bottle in Bottles
rm -f ~/.local/share/applications/rossmann-fotowelt.desktop ~/.local/share/icons/rossmann-fotowelt.png
rm -f "$(xdg-user-dir DESKTOP)/rossmann-fotowelt.desktop"
```

## Deutsch

Ausführlich im [Blogbeitrag](https://technikweber.github.io/2026/rossmann-fotowelt-unter-linux/).
FotoweltBridge bringt die **ROSSMANN Fotowelt Software** unter Linux zum Laufen.
Installer herunterladen, `./fotoweltbridge` ausführen, im Installer **`C:\Rossmann`** als
Zielordner eintragen, fertig. Danach liegt eine Verknüpfung „Rossmann Fotowelt“ auf dem
Desktop.

Der Absturz „Unerwarteter Fehler“ kurz nach dem Start entsteht, weil der eingebaute
Chromium-Browser unter Wine keine Tahoma-Schrift findet. Das Skript installiert sie
in die Wine-Umgebung.

## License

[MIT](LICENSE). This covers only the scripts and documentation in this repository.
