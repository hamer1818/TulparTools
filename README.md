<div align="center">

# ⚡ Tulpar Tools

**A terminal app store for Windows — pick apps from categories and install them in bulk with a single keystroke.**

Set up a fresh PC in minutes: browse curated categories & presets, search the whole
winget repository, and install, update, or remove packages from one flicker‑free TUI.

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![Platform](https://img.shields.io/badge/platform-Windows-0078D6?logo=windows)
![Built with TulparLang](https://img.shields.io/badge/built%20with-TulparLang-orange)
![Powered by winget](https://img.shields.io/badge/powered%20by-winget-2ea44f)
![Language: TR / EN](https://img.shields.io/badge/i18n-TR%20%2F%20EN-informational)

</div>

---

## What is this?

**Tulpar Tools** (`toolbox.exe`) is a keyboard‑driven, terminal app store for Windows.
It reads a curated catalog of programs, shows them in a master‑detail TUI grouped by
category, and installs your selection in bulk via **winget** — no clicking through a
dozen installers on a fresh machine.

It ships as a **single, self‑contained executable** (no runtime to install) and is
written **100 % in [TulparLang](https://github.com/hamer1818/TulparLang)**, AOT‑compiled
to native code.

```text
┌ ⚡ Tulpar Tools   winget store                     3 selected · 37 installed ┐
│ Ara: vs                                          (2 sonuç · / düzenle)       │
├──────────────────────────────┬──────────────────────────────────────────────┤
│ 💻 Geliştirici               │ Visual Studio Code                           │
│   ✓  Git                     │ ──────────────────────────────────────────── │
│ ▸ ◉  Visual Studio Code      │ Yayıncı   Microsoft                          │
│   ○  Node.js                 │ Kategori  💻 Geliştirici                     │
│ 🤖 Yapay Zeka                │ Paket     Microsoft.VisualStudioCode         │
│   ○  Ollama                  │ Sürüm     1.95.3                             │
│ 🎮 Oyun                      │ Site      https://code.visualstudio.com      │
│   ✓  Steam                   │                                              │
│                              │ ◉ Kurulum listesinde                         │
├──────────────────────────────┴──────────────────────────────────────────────┤
│ ↑↓ gez   ␣ seç   ⏎ kur   / ara   p preset   u güncelle   i kurulu   q çık    │
└──────────────────────────────────────────────────────────────────────────────┘
```

## Features

- 🗂️ **Master‑detail TUI** — categorized app list on the left, live detail card on the
  right, title bar and footer. Rendered **flicker‑free** (synchronized output) with clean
  box‑drawing and ANSI styling — no raw escape codes.
- 📦 **Bulk install** — tick the apps you want and install them all at once via winget.
- ⭐ **Categories & presets** — curated groups (Essentials, Developer, AI, Media, Games…)
  so a one‑key preset selects a whole workflow.
- ✅ **Installed detection** — already‑installed apps are marked ✓ and skipped.
- 🔎 **Live search + winget fallback** — filter the catalog as you type; if nothing
  matches, hit ⏎ to search the **entire winget repository** and install from the results.
- ⬆️ **Update tab** (`u`) — parse `winget upgrade`, see what's out of date, and update in bulk.
- 🗑️ **Installed / uninstall tab** (`i`) — list installed packages and remove them via winget.
- ℹ️ **Rich detail card** (`d`) — fetch version & website from `winget show` (lazy + cached).
- 🎞️ **Live animated progress** — install / update / uninstall run winget on a background
  thread while the UI shows a spinner, a progress bar `[n/N]`, and winget's live status.
- 🌍 **Bilingual** — full **Turkish or English** UI, auto‑selected from your OS language.
- 🪶 **Single self‑contained binary** — AOT‑compiled, runtime embedded (~13 MB), no install.

## Quick start

1. Download the latest **`toolbox.exe`** and **`apps.json`** from the
   [**Releases**](https://github.com/hamer1818/TulparTools/releases) page.
2. Put both files in the **same folder**.
3. Run it from **Windows Terminal** (for proper Unicode / box‑drawing):

   ```powershell
   .\toolbox.exe
   ```

> Requires [**winget**](https://learn.microsoft.com/windows/package-manager/winget/)
> (App Installer), which ships with modern Windows 10/11.
> `apps.json` must sit next to `toolbox.exe` — the app reads it at runtime.

## Keyboard reference

| Key        | Action                                   |
| ---------- | ---------------------------------------- |
| `↑` `↓`    | Move cursor                              |
| `Space`    | Select / deselect the highlighted app    |
| `Enter`    | Install selected apps                     |
| `a` / `n`  | Select all (visible) / select none       |
| `/`        | Search (⏎ on no match → search winget)    |
| `p`        | Presets                                   |
| `u`        | Updates (`winget upgrade`)                |
| `i`        | Installed apps / uninstall               |
| `d`        | Fetch details (version & website)        |
| `Esc`      | Clear search / go back                   |
| `q`        | Quit                                     |

## Catalog (`apps.json`)

The catalog lives **outside** the binary so you can edit it without recompiling.
`id` values are winget package IDs (verify with `winget search <name>`).

```json
{
  "apps": [
    {
      "name": "Visual Studio Code",
      "id": "Microsoft.VisualStudioCode",
      "cat": "Geliştirici",
      "pub": "Microsoft",
      "desc": "Hafif, güçlü kod editörü.",
      "desc_en": "Lightweight, powerful code editor."
    }
  ],
  "presets": [
    { "name": "Geliştirici", "ids": ["Git.Git", "Microsoft.VisualStudioCode", "OpenJS.NodeJS"] }
  ]
}
```

- `cat` — category (also used as the section header and icon lookup).
- `desc` / `desc_en` — Turkish / English descriptions (English falls back to Turkish).
- `presets[].ids` — winget IDs that a preset selects in one keystroke.

## Build from source

Tulpar Tools is a single TulparLang source file, AOT‑compiled to a native `toolbox.exe`.

```powershell
# Needs the TulparLang compiler v3.10.0+ (TUI builtins: screen_*, style, fit_width,
# display_width, term_*, read_key_timeout, sys_lang, ord — plus sys_run and threads).
tulpar --aot toolbox.tpr      # -> toolbox.exe (runtime embedded)
.\toolbox.exe                 # run; apps.json must be in the working directory
```

Editing **`apps.json`** does **not** require a rebuild — it's read at runtime. Only
changes to **`toolbox.tpr`** need recompiling.

## How it works

- **AOT‑native**: the whole app compiles to a standalone executable; the TulparLang
  runtime is embedded, so there's nothing to install.
- **winget engine**: every action shells out to winget via `sys_run`
  (`install` / `upgrade` / `uninstall` / `list` / `show` / `export`), parsing the
  column‑aligned output.
- **Flicker‑free rendering**: frames are built as plain strings and drawn atomically with
  synchronized output — the app never writes raw ANSI itself.
- **Live progress**: long winget jobs run on a **background thread** while the main thread
  animates a spinner and progress bar and tails winget's live output.

## Contributing

Contributions are welcome — especially **catalog additions**:

1. Add an entry to `apps.json` with a valid winget `id` (check `winget search`).
2. Keep categories consistent with the existing ones.
3. Open a pull request.

Bug reports and feature ideas are welcome via [Issues](https://github.com/hamer1818/TulparTools/issues).

## License

Released under the [MIT License](LICENSE) © 2026 Hamza ([@hamer1818](https://github.com/hamer1818)).

<div align="center">
<sub>Built with ⚡ <a href="https://github.com/hamer1818/TulparLang">TulparLang</a> · powered by winget</sub>
</div>
