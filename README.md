# CYD Installer

**Install page: https://grey-lancaster.github.io/CYD-Installer/**

One web page to flash any of my ESP32 touchscreen projects (Cheap Yellow Display, Freenove 2.8"/4.0", CrowPanel) from Chrome or Edge. Pick the project, pick your board, click Connect.

The page holds no firmware. Every board entry points at the file that project's own installer site already serves on grey-lancaster.github.io, so it always flashes the current build without being updated.

## Adding a project or board

Edit `docs/projects.json`:

- If the project has an esp-web-tools manifest, add `{ "board": "<key>", "manifest": "<Repo>/<file>.json" }`.
- If it only has a merged factory bin (flashed at 0x0), add `{ "board": "<key>", "bin": "<Repo>/firmware/<file>.bin", "chip": "ESP32" | "ESP32-S3" }`.
- New board types go in the `boards` section with a label and a hint.

Paths are relative to `https://grey-lancaster.github.io/`. The project needs a GitHub Pages site; files attached to a GitHub Release can't be fetched by the browser.

You can link straight to a choice: `?project=fishtank&board=cyd28`.

## WiFi Update page

**https://grey-lancaster.github.io/CYD-Installer/ota.html** updates a board that is already on WiFi without wiping it, so the WiFi login, touch calibration and settings are kept. Pick the project and board; button A downloads the app-only update file from the project's latest release, button B opens the board's own update page (`http://<name>.local/update`, ElegantOTA or the project's own form) where you pick that file.

It is two clicks rather than one because a page on github.io can't send files to a device on your home network (browsers block https → http-on-the-LAN requests), and browsers can't speak the ArduinoOTA/espota protocol at all. Every project that has ArduinoOTA also has the web update page, so nothing is lost.
