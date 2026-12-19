# Changelog

All notable changes to fastfetch-tweak-tool are documented here.

## 2026.12.19

### What Changed

- **fastfetch now names the window manager:** the default config shows a `wm` line under `desktop`. On awesome,
  i3, bspwm, qtile, chadwm and the other window-manager editions the `desktop` line stayed empty (fastfetch counts
  them as window managers, not desktops), so `ff` named no desktop at all. Desktop editions show both lines.

### Technical Details

- Added a `wm` module block (key `wm`, same colour as `desktop`) right after the `de` block. Checked on the
  kirotux-awesome VM: `wm > awesome (X11)`; the `de` module prints nothing there.

### Files Modified

- `usr/share/fastfetch-tweak-tool/data/fastfetch/config.jsonc`

## 2026.12.17

### What Changed

- **Links open on every desktop and window manager:** the Support/Ko-fi buttons opened no browser in a bare tiling-WM session (seen on awesome). They went through
  `Gtk.UriLauncher`, which asks the xdg-desktop-portal; without a working OpenURI backend nothing opened and
  no error was shown.

### Technical Details

- `_open_url()` no longer uses the portal: `Gio.AppInfo.launch_default_for_uri()` (the default https handler),
  else in a daemon thread `xdg-open` (a non-zero exit = failed, still running after 5 s = opened, it waits for
  the browser when there is no desktop), else the first installed browser of ATT's list. Each failure is logged.
- Tested offline with fake browsers in an isolated HOME/XDG env: default handler, broken handler → xdg-open,
  failing xdg-open → browser list, a browser that keeps running, nothing installed.

### Files Modified

- `usr/share/fastfetch-tweak-tool/ff_gui.py`
- `CHANGELOG.md`

## 2026.12.14 — A new small Kiro logo

### What Changed
- New Kiro art logo **kiro-small**: a 7-line K drawn with slashes, in Kiro blue with the green wedge. It is the
  default in the bundled Kiro config. The older kiro-color-24 and kiro-color-40 pictures can still be picked under
  Logo → Type → Kiro art.
- **No box frame any more:** the info lines stand on their own, so the whole output fits in a half-screen
  terminal (the 75-column frame needed about 91 columns and wrapped). The logo starts 2 lines down
  (`logo.padding.top` 2, was 1), and colors follows memory directly.

### Technical Details
- Frame removed from `config.jsonc`: the two `display.constants` border strings, the `{$2}` prefix on every key,
  the `╔╗` title format with its `\u001b[76D` cursor jump, the `╠╣` divider and the `╚╝` closing line.
- `data/ascii/kiro-small.txt` carries its colours as 24-bit escapes, like the other Kiro art files, so it needs no
  `logo.color` keys. The Kiro art dropdown lists every `.txt` in `data/ascii/`, so no code change was needed.

### Files Modified
- `usr/share/fastfetch-tweak-tool/data/ascii/kiro-small.txt` (new)
- `usr/share/fastfetch-tweak-tool/data/fastfetch/config.jsonc`

## 2026.12.11 — A Kiro icon of its own

### What Changed
- The app has its own icon: a white `>_` prompt with three info bars, on a purple disc. It borrowed the `utilities-terminal` icon before,
  so the menu showed it as a plain terminal.
  Alacritty-, Fish- and Fastfetch-tweak-tool now share one icon family, also in the Calamares install slideshow.

### Technical Details
- `Icon=fastfetch-tweak-tool` in the desktop entry and its template `po/fastfetch-tweak-tool.desktop.in`, so `po/make-mo.sh`
  keeps it. Surfn Kiro (flat disc) and neo-candy (candy line) ship their own version under that name; the app
  ships the flat Surfn one in hicolor as the fallback for every other icon theme.

### Files Modified
- `usr/share/applications/fastfetch-tweak-tool.desktop`
- `po/fastfetch-tweak-tool.desktop.in`
- `usr/share/icons/hicolor/scalable/apps/fastfetch-tweak-tool.svg` (new)

## 2026.11.29

### What Changed
- **No local IP from the tool's defaults.** With no user config, the tool started from `fastfetch --gen-config`,
  which lists `localip`; the first save wrote that list to `~/.config/fastfetch/config.jsonc`, which then overrode
  the system config KiroTux ships without the IP (kiro-wayland-dotfiles 2026-11-29). Seen on riker (KiroTux Niri
  Noctalia): `ff` showed the LAN address again after the tool had run.
- **Reset to Kiro default** no longer adds the `localip` ("network") line either (same change as kiro-dot-files and
  ATT). Local IP stays available as an option for users who want it.

### Technical Details
- `builtin_default_model()` first reads the system config fastfetch falls back to (`/etc/xdg/fastfetch/config.jsonc`,
  then `/etc/fastfetch/config.jsonc`); only without one does it run `--gen-config`, and then drops `localip`.
- `data/fastfetch/config.jsonc`: the 5-line `localip` block removed (the file still differs from kiro-dot-files' copy elsewhere).

### Files Modified
- `usr/share/fastfetch-tweak-tool/ff_config.py`, `usr/share/fastfetch-tweak-tool/data/fastfetch/config.jsonc`,
  `CHANGELOG.md`

## 2026.10.31

### What Changed
- **Fastfetch Tweak Tool speaks 13 languages**: Dutch, German, Spanish, French, Portuguese (Brazil), Russian,
  Hungarian, Italian, Turkish, Polish, Japanese, Chinese (simplified) and Romanian, besides English. It follows the
  system language (Portugal reads Brazilian Portuguese, Taiwan/Hong Kong simplified Chinese).
- **Language dropdown in the header, top right** (next to Support and Quit, as in the other Kiro apps), with
  **Restart now**. The menu entry is translated too.

### Technical Details
- New `ff_i18n.py`, the shared Kiro i18n module (domain `fastfetch-tweak-tool`, catalogs in `usr/share/locale`, the
  choice in the app's prefs via `ff_config`, `FFTT_LANGUAGE` test pin, sibling fallback pt→pt_BR, zh→zh_CN).
- 293 strings in `_()` (GUI and the option descriptions in `ff_options.py`); fastfetch module and option names,
  JSONC keys and paths stay as they are.
- `po/`: template, 13 `.po` files, `make-mo.sh` (also writes the menu entry from `po/fastfetch-tweak-tool.desktop.in`),
  `.codespellrc`.
- Code and drafts by GitHub Copilot (GPT-6 Luna) from the Kiro-HQ brief; review by a second AI (Luna; GPT-6.1 Terra
  for Russian, Hungarian, Turkish, Polish, Japanese, Chinese and Romanian): 221 findings, 208 taken through guarded
  automatic fixes. German and Russian windows checked off-screen.

### Files Modified
- `usr/share/fastfetch-tweak-tool/ff_i18n.py` (new), `ff_gui.py` (header language dropdown), `ff_options.py`
- `po/` (new), `usr/share/locale/*/LC_MESSAGES/fastfetch-tweak-tool.mo` (new),
  `usr/share/applications/fastfetch-tweak-tool.desktop` (now generated), `.codespellrc` (new)
- `README.md`, `CLAUDE.md`, `CHANGELOG.md`

## 2026.10.25

### What Changed
- Starting the Fastfetch Tweak Tool while it is open brings its window to the front instead of opening a second window.

### Technical Details
- GTK keeps one instance per `application_id`, so a second launch runs the activate handler again in the running app. It now presents `get_active_window()` when there is one. Same fix as ATT, ohmychadwm-tweak-tool and the KiroTux premium apps. Tested on a test box (Xvfb, own D-Bus session). Second launch: old 2 windows, new 1.

### Files Modified
- `usr/share/fastfetch-tweak-tool/fastfetch-tweak-tool.py`
- `CHANGELOG.md`

## 2026.10.17

### What Changed
- On fish, "Run at shell startup" now writes `status is-interactive; and fastfetch` instead of a bare `fastfetch`.
  Fish reads config.fish for every shell, including non-interactive ones (scp, rsync, `ssh host command`), so
  fastfetch output broke file copies. Bash and zsh keep the plain line. An old bare line is upgraded on the next
  write.
- New **Fastfetch default** button on the Start tab, next to Kiro default: it takes fastfetch back to its own
  look with the distro logo (Arch logo on Arch and KiroTux) by removing `config.jsonc`. The current config is
  backed up first, so **Restore backup** brings it back.
- Without a config the editor now shows fastfetch's real default modules instead of an empty list. It opens that
  way on KiroTux too, which ships no fastfetch config.

### Technical Details
- `ff_install.FISH_INTERACTIVE` prefixes the line when the rc is `config.fish`. `_without_fish_guard()` lets
  `startup_state()` and `write_startup()` recognize the guarded, plain and commented forms. This is the same form
  archlinux-tweak-tool writes, so each tool reads the other's line (tested both ways on a scratch config.fish).
- `ff_config.use_fastfetch_default()` runs the usual `backup_config()` and then removes `config.jsonc`. A second
  click finds no config and leaves the backup alone. "No config" is no editor state you could Apply, so unlike the
  other Start-tab buttons this one acts at once. The intro text and the button tooltip say so.
- `ff_config.builtin_default_model()` runs `fastfetch --gen-config <tmp>` in a temporary folder and parses the
  result (only `$schema` plus the module list, so the logo stays automatic). `read_config()` uses it when no
  config exists, and falls back to the empty model if fastfetch is missing or the output is unusable.
- Tested in a scratch `HOME`: remove after backup, a second click keeps the backup, the editor model holds the 29
  default modules, and Restore puts the old config back byte for byte. The button was checked visually on a Kiro VM.

### Files Modified
- `usr/share/fastfetch-tweak-tool/ff_config.py`, `usr/share/fastfetch-tweak-tool/ff_gui.py`,
  `usr/share/fastfetch-tweak-tool/ff_install.py`

## 2026.09.28

### What Changed
- Added `ruff.toml` pinning ruff to the classic rule set. ruff 0.16 widened its implicit rules, so the
  global pre-commit hook started rejecting commits over untouched code (BLE001, PLW1510, I001, ...).

### Technical Details
- Same file as archlinux-tweak-tool: `line-length = 120`, `select = ["E4", "E7", "E9", "F"]`, `E402`
  ignored for `gi.require_version()`. `ruff check .` passes with no code changes.

### Files Modified
- `ruff.toml` (new)

## 2026.06.29

### Added to the new "Kiro Apps" menu
- Appended `X-Kiro-Apps;` to `usr/share/applications/fastfetch-tweak-tool.desktop` so
  it appears in the new Kiro Apps launcher folder. Non-destructive — still shows under
  Settings/System.

## 2026.06.23

### Support button
- Added a tasteful **♥ Support** button to the header (next to Quit) that opens a small
  **Support Kiro** dialog: a warm one-liner plus a button per funding channel — **GitHub
  Sponsors** (first; ~100% payout), **Ko-fi**, **Patreon**, **YouTube membership**, **PayPal**
  — each opening in the browser via `Gtk.UriLauncher`. Discoverable but never naggy (no
  launch-time popup), in keeping with the free-project / volunteer-time doctrine.
- Links are the canonical handles from the website's `.github/FUNDING.yml` (`erikdubois`
  Sponsors/Ko-fi/PayPal, `kiroproject` Patreon), kept in a single `_FUNDING` list with a
  note to re-sync if they change. The ♥ gets a subtle rose accent via `att.css`.

### Nerd Font icon picker for Key icon + Key label
- The **Key icon** *and* **Key label** fields (every module's curated options) now pair their
  free entry with a **searchable dropdown of ~246 curated Nerd Font icons** (cpu, gpu, memory,
  disk, network, terminal, package, clock, temperature, battery, the `linux-*` distro logos,
  common `dev-*` app/language logos, …). Type "cpu"/"arch"/"memory" to filter.
- **Two insert behaviours.** Key icon **replaces** the value with the picked glyph (it's the
  dedicated single-glyph `keyIcon` field — note fastfetch only renders it when *Appearance →
  Key style* is Icon/Both). Key label **inserts** the glyph at the cursor inside the existing
  label text (e.g. `{$2}{#31} kernel`), which is how the shipped default embeds its icons —
  so the picker is useful for that layout style too. The dropdown is a pure launcher that
  resets to "icon…" after each pick, so the same glyph can be inserted repeatedly; the entry
  stays editable for custom glyphs or to clear it.
- **Correct by construction, no hand-typed codepoints.** The icon set is generated from the
  installed **Hack Nerd Font** via `tools/gen-nerd-icons.py` (fontTools, dev-time only — not
  a runtime dep) and shipped as `data/nerd_icons.json`; the generator is idempotent and
  re-runnable to extend the set. `keyIcon` became a new curated kind `icon`; the picker
  (`_icon_picker`) is silent on build and on the "icon…" sentinel, emitting only on a real
  pick. `ff_config.load_nerd_icons()` + `ff_logos.nerd_icons()` (cached) back it.

### Module browser with descriptions
- The Modules tab is no longer a bare list of 75 cryptic type names. The **Add module**
  picker is now **searchable** and shows a **live one-line description** of the selected
  module beneath it (e.g. `terminalfont` → "Print the font name and size used by the
  current terminal"), and every row in the **Shown modules** list carries the same
  description as a **hover tooltip**.
- Descriptions for **all 75 modules** come straight from fastfetch
  (`--list-modules autocompletion` emits `Name:Description`), so they are **self-maintaining**
  — new fastfetch releases add modules with no edits here, and nothing is hand-authored to
  drift out of date.
- **Guided special modules.** `separator` joined `break` / `custom` / `command` as a
  repeatable module (it stays in the picker after being added, and the description notes
  "can be added multiple times"), so layout separators can be placed between sections.
- **Technical:** `ff_config.list_module_descriptions()` parses the CLI into a
  `{name: description}` dict; `ff_logos.module_descriptions()` caches it (cleared by
  `catalog.clear()` after a fastfetch install). In `ff_gui.py` the add-module combo became
  `_searchable_dropdown`, a wrapping `add_module_desc` label updates on `notify::selected`
  + every combo refresh (`_update_add_module_desc`), and `_rebuild_modules_list` sets a
  per-row `set_tooltip_text`. Missing descriptions fall back to empty (no error when
  fastfetch is absent). Verified: 75 descriptions parse, cache matches, ruff clean, module
  compiles + imports.

### New bundled default config
- Replaced the shipped Kiro default (`data/fastfetch/config.jsonc`, the "Kiro default"
  button + empty-config fallback) with Erik's current boxed layout: the truecolor Kiro **K**
  logo (`kiro-color-24.txt`), `>  ` separator with a red separator colour, and the
  ╔══╣══╚ box-drawing frame around kernel/uptime/distro/desktop/term/shell/cpu(+temp)/gpu/
  disk/memory/network + a colors row. Captured verbatim from `~/.config/fastfetch/config.jsonc`
  with the logo `source` **privacy-scrubbed** from `/home/erik/KIRO/...` to the installed
  path `/usr/share/fastfetch-tweak-tool/data/ascii/kiro-color-24.txt` (works for every user).

### What Changed
- **Many more curated module options.** The Modules tab now offers dedicated widgets for
  **15 additional module types** beyond the original 8 — `command`, `physicaldisk`,
  `netio`, `weather`, `publicip`, `loadavg`, `display`, `diskio`, `cpuusage`, `codec`,
  `brightness`, `users`, `sound`, `packages`, `bluetooth` — so their common settings
  (e.g. `weather.location`, `packages.combined`, `cpuusage.separate`, `publicip.ipv6`)
  no longer require the raw-key editor.
- **`keyWidth` is now a universal option.** Every module gains a "Key width (0 = off)"
  field — a per-module override of the key column width — rendered alongside key label /
  icon / colour for all 75 module types.
- **New display options in the Appearance tab.** Added: **Separator colour**, **Bright
  ANSI colors** toggle (`display.brightColor`), **Key style** (`display.key.type` —
  None/Text/Icon/Both) + **Key left padding**, **Size binary prefix** (IEC/SI/JEDEC) +
  **Largest size unit**, **Temperature unit** (C/F/K), and **Threshold colours** — green/
  yellow/red severity colours for both percentages (`display.percent.color`) and
  temperatures (`display.temp.color`).

### Technical Details
- **#2 is pure data in `ff_options.py`** — `UNIVERSAL` gained `keyWidth`; `MODULE_OPTIONS`
  gained the 15 entries. Each module's key set, value types, and the `display.*` enums
  were verified against fastfetch 2.64.2's JSON schema (`doc/json_schema.json`), not
  assumed — the originally-planned `memory`/`os`/`kernel`/`uptime`/`datetime` turned out
  to be **format-only** (no curatable scalars), so the real option-rich modules were
  curated instead. Array-valued (`packages.disabled`) and nested (`*.percent` object)
  keys are still left to the Advanced raw editor by design.
- **#4 widgets in `ff_gui.py`** — new `_enum_combo` / `_enum_setting_row` (DropDown with a
  leading "(default)" that clears the key) and `_switch_setting_row` (writes an explicit
  `true`/`false`, since `display.brightColor` defaults to true). The roadmap's flat key
  names map to **nested** real paths (`display.temp.unit`, `display.size.binaryPrefix`,
  `display.{temp,percent}.color.{green,yellow,red}`), handled natively by the existing
  deep-tuple `_set_path`. `display.percent.type` (numeric/array bitfield) and most of
  `display.bar` are deliberately deferred — they need a nested editor.
- **Reload-sync** — enum/switch/spin widgets are now registered in `window.enum_combos`
  / `setting_switches` / `setting_spins` (initialised in `build()` before any tab, since
  `_spin_row` is shared with the Logo tab) and re-synced in `_reload_widgets`, so loading
  a preset or pressing Reload updates them. This also fixes a pre-existing gap where the
  Key-width and Logo width/height spins did not refresh on reload.
- Verified with a GTK smoke test (builds the window, renders all 15 new module panels,
  reloads) and an end-to-end fastfetch run exercising every new key — `fastfetch --config`
  exits 0 and applies the values (e.g. SI prefix renders "GB", `key.type:both` shows icons).

### Save / export / import user presets
- The Start / Presets tab gained a **Your presets** section: **Save current as preset**
  (name entry → button), **Export…**, and **Import…**. Saved presets are written to
  `~/.local/share/fastfetch/presets/<name>.jsonc` — a real fastfetch data path, so they
  immediately appear in the tool's preset dropdown **and** the Preset Gallery (with a
  "no preview yet" placeholder), and are usable directly via `fastfetch -c <name>`.
- **No black box about *where*.** Saving prints the **full path** to the terminal log and
  the in-app status line, the "Your presets" section carries a persistent hint naming the
  save directory + the `fastfetch -c <name>` usage, and `save_user_preset` returns the path
  it wrote.
- **Technical:** verified `fastfetch --list-presets` scans that directory before building
  on it. New `ff_config` helpers: `save_user_preset` (sanitized name), `resolve_preset_path`
  (searches user → `~/.config` → `/usr/local/share` → `/usr/share`, replacing the old
  hardcoded `/usr/share` path — built-in presets like `examples/2` still load, regression-
  tested), `export_config`, `read_model_file`. Export/Import use `Gtk.FileDialog`
  save/open. Gallery's `_preset_is_small` and the dropdown refresh (`catalog.clear()` +
  `set_model`) updated to match.

### Real color picker
- The named-colour dropdown is now a composite **colour editor** wherever a colour is set
  (Appearance tab + every per-module `keyColor`/`outputColor`): named dropdown **+ a GTK
  colour picker** (`Gtk.ColorDialogButton`, emits `#rrggbb`) **+ a free entry** for hex or
  raw SGR (256-colour `38;5;N`, truecolor `38;2;r;g;b`) — all formats verified accepted by
  fastfetch 2.64.2.
- **Technical:** `_color_combo` replaced by `_color_editor(value, on_change) -> (widget,
  set_value)`. Construction sets all three sub-widgets under a guard so building a row never
  spuriously mutates the model; the entry fires on **`activate`** (not `changed`) so adding
  a key in a curated row can't destroy the entry mid-type via the options-panel rebuild.
  `color_combos` now stores the `set_value` closure and `_reload_widgets` calls it, so
  reload/preset-load re-syncs custom colours too.
- **Picker hidden until needed.** The GTK colour-picker button + free entry are shown
  **only** when the row is in "custom…" mode; a named/default colour row is just the
  dropdown. Fixes every colour row showing a misleading red swatch button regardless of
  its actual value.

### Files Modified
- `usr/share/fastfetch-tweak-tool/ff_options.py` — `keyWidth` in UNIVERSAL; 15 new MODULE_OPTIONS entries.
- `usr/share/fastfetch-tweak-tool/ff_config.py` — `USER_PRESET_DIR`/search dirs, `resolve_preset_path`, `save_user_preset`, `sanitize_preset_name`, `export_config`, `read_model_file`.
- `usr/share/fastfetch-tweak-tool/ff_gui.py` — enum/switch helpers + expanded `_appearance_tab` + reload registries (#2/#4); `_color_editor` composite colour widget (#3); Your-presets UI + save/export/import helpers + `resolve_preset_path` wiring (#1).

## 2026.06.22

### What Changed
- **Divider is now draggable smaller and remembers your position.** The left pane's
  minimum width dropped from 360→280px so the handle can be dragged further left, and the
  split logic (`_init_split_5050`→`_init_split_position`) no longer snaps back to 50/50 on
  every resize — it centres only until you first drag the handle, then keeps your chosen
  **ratio** across window/tile resizes. (Resets to 50/50 on app restart; not yet persisted.)
- **Split "Logo & Appearance" into two tabs — "Logo" then "Appearance".** The single tab
  had grown large (logo source pickers, generators, position, dimensions, plus colours);
  it's now `_logo_tab` (everything logo-related + the logo-type help text) and
  `_appearance_tab` (separator, colours, key width). Tab order: Logo before Appearance.
- **Pokémon is now a logo Type — one source active at a time.** Added **Pokémon** to the
  Type dropdown. It's a UI-only pseudo-type (`_TYPE_ALIAS = {"pokemon": "file"}`): the model
  always stores fastfetch's real `file` type, and on reload it's surfaced back as "Pokémon"
  by detecting the `/opt/pokemon-colorscripts` source path (`_ui_logo_type`). The Pokémon
  picker row now greys out unless the Type is Pokémon, fixing the bug where Inline text left
  both the inline box *and* the Pokémon row clickable — exactly one logo source is active for
  any Type now.
- **Generator layout + Kiro button polish.** The "Text:" entry now sits on its **own
  row** above the Tool/variant/Generate controls (less cramped). The old "Insert Kiro
  figlet" button is now **tool-aware** — it reads "Insert Kiro `<tool>`" and generates
  "Kiro" with the currently selected tool (figlet/cowsay/botsay) instead of always
  inserting a pre-baked figlet. Removed the now-unused bundled `data/logo/kiro.txt` and
  `_insert_kiro_figlet`; `_generate_text` gained an optional text override.
- **Fun additions: Rainbow text, toilet tool, 🎲 Random logo.**
  - **Rainbow toggle** on the generator pipes figlet/cowsay/toilet output through `lolcat -f`,
    baking a rainbow colour gradient into the ASCII art. Greys out when `lolcat` isn't installed.
  - **toilet** added to the Tool dropdown and to Optional features (base repo). Its Font dropdown
    now lists toilet's **own `.tlf` fonts** (future, pagga, emboss, bigmono…) from
    `/usr/share/figlet/`, defaulting to `future` — previously it was wrongly fed figlet's
    `.flf` names from the `/fonts` subdir, which toilet couldn't find.
  - **🎲 Random** button next to the Type dropdown picks a random logo from whatever's available
    — a random built-in, a random Pokémon (1-in-8 shiny), or a random Kiro art piece.
- **cowsay & botsay text generators.** The inline-text generator gained a **Tool**
  dropdown — `figlet` / `cowsay` / `botsay`. The second dropdown adapts: figlet **Font**,
  cowsay **Cowfile** (51 installed, `default` first), and is hidden for botsay (no
  variants). One shared **Generate** button runs the selected tool into the inline box.
  Both were added to **Optional features** (they're in the base repo). Generalised the
  old figlet-only code: `_generate_figlet`→`_generate_text`, `_refresh_figlet_controls`→
  `_refresh_gen_controls`, `_apply_figlet`→`_apply_generated`, new `_gen_variants()` and
  `_cowfiles()`. Per-tool install state drives the greying + hint, live-refreshing on install.
- **Logo & Appearance tab now greys out rows that don't apply to the selected logo
  Type.** Previously all three logo-source rows (Built-in logo, Custom image) were
  clickable regardless of `logo.type`, which was confusing — e.g. with `Type: small`
  the Custom image / Choose file… row did nothing yet showed a stale path. Now the
  inapplicable rows are disabled (`set_sensitive(False)`): `builtin`/`small` enable
  only the Built-in logo row; `file`/`data`/`raw`/`sixel`/`kitty`/`chafa` enable only
  the Custom image row; `none` disables both source rows plus the width/height/padding
  spins. Chose disable over hide to keep the layout stable.
- **Human-friendly logo Type labels.** The Type dropdown now shows readable names —
  `builtin` → **Big ASCII**, `small` → **Small ASCII**, plus Text file / Inline text /
  Raw file / Sixel image / Kitty image / Chafa image / None — while still writing the
  raw fastfetch key to `logo.type`.
- **Bottom help text on the Logo & Appearance tab** explaining what each logo type does
  and which row (Built-in logo vs Custom image vs inline text) it reads from.
- **Inline-text logo support.** Added a multi-line `Gtk.TextView` row ("Inline text")
  for the `data` logo type, whose `logo.source` is the literal ASCII art stored in the
  config (not a file path). Previously `data` was unsupported in the GUI — the only
  widget wrote a file path.
- **Fixed `raw` mislabel/grouping.** Per fastfetch's own help, `raw` is an *image* file
  ("printed as raw binary string"), not text — relabeled "Raw file" → **Raw image** and
  moved it into the file-picker group with sixel/kitty/chafa. `data` moved out of the
  file-picker group into the new inline-text group.
- **Figlet generator on the inline-text row.** A "Figlet text:" entry sits above the
  inline art box — type any text, hit **Generate** (or Enter) and figlet renders it into
  the box, switching Type to Inline text. A **Font** dropdown (installed figlet fonts,
  `standard` first; `mini`/`mnemonic`/`ivrit` filtered out) controls the look/height, and figlet is run with `-w 1000` to
  overrule its 80-column default so wide text stays one block instead of wrapping into
  stacked blocks. An **"Insert Kiro figlet"** button still fills the box with the bundled
  Kiro banner (`data/logo/kiro.txt`). Generation runs `figlet` via `subprocess` in a
  daemon thread (never blocks the GUI); if figlet isn't installed it points the user to
  the Install & Enable tab.
- **Bundled-image dropdown.** New "Bundled image" row lists the image files shipped in
  `data/logo/` (scanned at runtime); selecting one sets `logo.source` to its path and,
  if not already an image type, switches Type to **Chafa** (renders in any terminal,
  including Alacritty, and respects PNG transparency). Sits alongside the existing
  file picker for the user's own images.
- **Removed the "Raw image" logo type.** fastfetch's `raw` dumps a file's raw bytes
  verbatim (only useful for pre-encoded terminal-image files; a normal PNG prints as
  garbage) — a footgun for this tool's users. Dropped from the Type dropdown and the
  greying sets; image logos are now Sixel/Kitty/Chafa only.
- **Cleaned up bundled logo assets — PNG-only, size-in-name ladder.** Removed all 8 JPG
  logos (no alpha → ugly white box; see transparency note). Renamed the colour K logo into
  a consistent width-labelled ladder: `logo-32/48/64/72/128/192/256/512/1024.png` (the old
  `favicon-*` names dropped, `logo.png`→`logo-1024.png`), and generated the missing 64/128/
  256 sizes from the 1024 master. The grey and mono variants got the **same ladder**
  (`logo-grey-32…1024.png`, `logo-mono-32…1024.png`). All are transparent. The
  bundled-image dropdown picks these up automatically (it scans the folder), so users
  can choose a logo style + size by name.
- **Bundled Kiro ASCII/ANSI art + "Kiro art" picker.** Generated terminal-art versions of
  the Kiro K logo with `chafa` into `data/ascii/` — `kiro-color-24.txt` / `kiro-color-40.txt`
  (truecolor half-block, reproducing the blue→green gradient); cursor hide/show codes
  stripped so they embed cleanly. Added a **Kiro
  art** logo Type + picker row (dropdown of the bundled art + Use), mirroring the Pokémon
  pseudo-type: maps to fastfetch `file`, exclusive greying, detected on reload by the
  `data/ascii` source path.
- **Pokémon logo picker.** When `pokemon-colorscripts` is installed (`/opt/pokemon-
  colorscripts/colorscripts/`), a "Pokémon" row appears with a searchable name dropdown
  (1329 entries), a **Size** dropdown (small/large) and a **Shiny** toggle. The **Use**
  button sets `logo.source` to the chosen colorscript and switches Type to **Text file**
  (the scripts are ANSI-coloured text). The row is hidden when the package isn't present
  and **live-refreshes** (shows + repopulates) once it's installed.
- **`pokemon-colorscripts-git` added to Optional features** with its own Install button.
  The real package lives in **chaotic-aur** (also cachyos) — both are pacman repos, so
  `sudo pacman -S` installs it when the repo is configured. New `install.package_in_repos()`
  pre-checks availability: if the package isn't in any configured repo, the row flashes
  "needs the chaotic-aur or cachyos repo" instead of launching a doomed install. The
  generic case (no hint) flashes "not available in your repos".
- **Graceful handling of missing optional deps on the Logo & Appearance tab.** If
  `figlet` isn't installed, the Figlet entry / Font dropdown / Generate button are
  greyed out with an inline hint pointing to the Install & Enable tab ("Insert Kiro
  figlet" stays enabled — it reads a bundled file). The figlet controls **live-refresh**
  the moment an install finishes — no app restart needed — and the Font dropdown
  repopulates from the now-present font dir (it ships with the `figlet` package). If
  `chafa` isn't installed, selecting the Chafa type shows a toast that it's needed for
  image logos.
- **Fixed stale logo source on Type switch.** Changing the Type dropdown left the old
  `logo.source` in place — e.g. switching from Pokémon to Big ASCII kept the pokemon path,
  producing an invalid `builtin` + pokemon-path config (fastfetch silently fell back to the
  auto logo). Now `_sync_source_for_type` re-points `source` at the new type's own picker
  (builtin/small → Built-in dropdown, Pokémon → pokemon path, Inline text → the text box,
  None → cleared); file/image types keep using their Custom/Bundled pickers. A suppress
  flag keeps Reload from clobbering the on-disk source.
- **"In use" indicator next to the Type dropdown** showing the logo currently saved in
  `config.jsonc` (e.g. "in use: Big ASCII — Adélie", "in use: Pokémon — pikachu") so you
  can see the active/default logo vs the one you're editing. Reads from disk via
  `_logo_summary` / `_refresh_current_logo_label`; updates on Apply and Reload.
- **Logo position dropdown.** New "Logo position" control writes `logo.position` —
  fastfetch supports **left** (default), **top**, **right**. There is no "bottom" in
  fastfetch, so it isn't offered. Greys out for Type `none` like the other logo
  dimension rows.
- **Transparency + terminal guidance.** Bottom help text now advises using a transparent
  **PNG** (not JPG) so the logo renders with no background box — JPG has no alpha channel
  and fills transparent areas with solid white — and adds a tip that real images
  (Sixel/Kitty/Raw) need a graphics-capable terminal (kitty, Ghostty, Konsole, WezTerm,
  foot); **Alacritty shows no images**, so use Chafa there.

- **Fixed over-wide window/left pane (notably on Plasma).** Long description labels —
  the Start/Presets intro, the Privacy note, the Logo & Appearance help text, and the
  figlet hint — were single long lines with no width cap. A wrapping GTK4 label still
  reports its full single-line width as its *natural* width, and the Notebook sizes to
  its widest tab, so the window (and the 50/50 split) opened far too wide. Capped these
  to `max_width_chars=60` so they wrap. The `_label()` helper gained `wrap`/`max_chars`
  params.

### Technical Details
- New helper `_apply_logo_type_state(window)` in `ff_gui.py` reads the current Type and
  toggles sensitivity on `window.logo_builtin_row`, `window.logo_file_row`, and
  `window.logo_dim_rows`. Called at the end of `_appearance_tab` build, from
  `_set_logo_type` on every Type change, and from `_reload_widgets` (a same-index
  `set_selected` won't fire `notify::selected`). `_BUILTIN_LOGO_TYPES` /
  `_FILE_LOGO_TYPES` drive the mapping. `set_sensitive` on the row `Box` cascades to its
  child widgets. Choosing a file via `_choose_logo_file` flips the Type dropdown, which
  fires `_set_logo_type` and re-applies the state automatically.
- Display labels live in `_LOGO_TYPE_LABELS`, a dict parallel to `_LOGO_TYPES`. The
  dropdown is built from `[_LOGO_TYPE_LABELS[t] for t in _LOGO_TYPES]`, preserving order
  so all existing index-based logic stays correct and the config value is unchanged.
- Inline text uses `_INLINE_LOGO_TYPES = {"data"}`; `_FILE_LOGO_TYPES` is now
  `{"file", "raw", "sixel", "kitty", "chafa"}`. New `_set_logo_inline(window, buffer)`
  writes the TextView buffer to `logo.source`; the buffer is populated at build and in
  `_reload_widgets` only when the active type is inline (cleared otherwise), so a file
  path never leaks into the text box.
- Bundled images: `_bundled_logo_images()` scans `cfg.BASE_DIR/data/logo/` for
  `_LOGO_IMG_EXTS` (png/jpg/jpeg/svg/gif/bmp). `_set_logo_bundled(window)` writes the
  absolute path to `logo.source` and defaults Type to `chafa` via `_IMAGE_LOGO_TYPES =
  {"sixel","kitty","chafa","raw"}`. `_insert_kiro_figlet(window)` reads the bundled
  `kiro.txt`. The bundled-image row greys out with the other image rows in
  `_apply_logo_type_state` and re-syncs in `_reload_widgets`.

### Files Modified
- `usr/share/fastfetch-tweak-tool/ff_gui.py`
- `usr/share/fastfetch-tweak-tool/ff_install.py` (new `package_in_repos()`)

## 2026.06.18

### What Changed
- **Curated per-module options** — the Modules tab options panel is no longer a bare
  free-form key/value editor. It now renders dedicated widgets in three sections: a
  **Common** block (key label/icon/color, format, output color) valid on every module, a
  **`<type>` options** block of high-value curated keys for cpu/gpu/disk/battery/localip/
  swap/wm/title, and an **Advanced (raw keys)** expander that keeps full free-form reach
  for anything uncurated. Bool keys are toggles, text keys are entries, color keys reuse
  the appearance color dropdown.
- **New Preset Gallery tab (real, transparent screenshots).** A second tab beside Start / Presets
  shows a real captured screenshot of each preset in a `FlowBox` grid, each cell a `Gtk.Picture`
  inside a fixed-size clipped frame (loaded via `GdkPixbuf.new_from_file_at_size`, the same
  approach as ATT's zsh-theme previews) with a **Load** button that reuses the shared
  `_load_preset_named` path. Presets without a captured image show a "no preview yet" placeholder,
  and a **Refresh** button re-scans the image folder. Built as a separate tab on purpose, to test
  alongside the existing dropdown. All 37 presets captured (6 top-level + 31 `examples/`).
  - Modelled on ATT: the images are **pre-captured**, not rendered live. An earlier attempt that
    parsed fastfetch's ANSI output into Pango thumbnails was dropped — it couldn't show logos and
    didn't look like the real thing.
  - **Transparent PNGs** — the terminal background (`#111217`) is keyed out to transparency, so a
    preview sits directly on the GTK theme background (no black "card" rectangle) and adapts to
    any theme, matching the look of a transparent terminal over the wallpaper.
  - **Fixed-size clipped cells** — each image lives in a `_THUMB_W`×`_THUMB_H` frame with
    `overflow: hidden`, so cells can't bleed into each other (fixed an overlap bug).
  - **Capture tooling** — `tools/capture-preset-previews.sh` (run **inside a clean VirtualBox VM**)
    scrubs privacy-sensitive modules from each preset, opens it in alacritty, grabs the window with
    `maim`/`xdotool`, trims + keys out the background with imagemagick, and writes
    `images/preset_previews/<name>.png`.
  - **Privacy scrub (critical)** — fastfetch renders real system info, and several presets
    (`all`, `ci`, `archey`, …) embed the machine's **public IP + geolocation**; a VM does not hide
    this because NAT shares the host's real WAN IP. The capture script now strips `publicip`,
    `localip`, `dns`, `wifi`, and `weather` modules (string-aware JSONC parse) **before** rendering,
    so no committed screenshot can leak network/location data.
- **Start / Presets intro now mentions the auto-backup.** The onboarding text reassures users
  that before every Apply the current config is saved to `config.jsonc.ftt-bak`, which the
  Restore backup button can roll back to — surfacing behaviour that was already happening
  silently in `write_config`.
- **Dropped "(not yet applied)" from load notifications.** Loading a preset / Kiro default now just
  says "Loaded preset: X" — loading is obviously not saving, and the config is only written on Apply.
- **Live preview background set to `#343844`.** The VTE preview no longer renders on hard black —
  it paints a fixed `#343844` background (matching the app surface) with the foreground from the GTK
  theme (`window_fg_color`, on realize). (Transparency was tried first but dropped in favour of a
  fixed colour.)
- **Preset Gallery logo filter (All / Normal / Small).** Grouped toggle buttons on the gallery
  filter the grid by logo kind, modelled on the alacritty-tweak-tool tone filter (`set_group` +
  `FlowBox.set_filter_func`/`invalidate_filter`). "Small" matches presets whose `logo.type` is
  `small` (16 of 37); "Normal" is the rest (21); "All" shows everything. The status line reports
  the normal/small split.
- **Live preview now renders in colour.** The VTE preview ran `fastfetch -c <cfg>` with no
  `--pipe` flag; fastfetch auto-detected the pty as non-colour (like a pipe) and emitted
  monochrome output, so the preview didn't match the colourful gallery thumbnails. Added
  `--pipe false` to force colours/decorations (verified: 18 → 165 ANSI escapes).
- **Fixed crash when loading a preset whose section is `null`.** Loading certain presets (e.g.
  `examples/4`, which has `"logo": null`) raised `AttributeError: 'NoneType' object has no
  attribute 'get'` in `_reload_widgets` — `model.get("logo", {})` returns the `None` value when
  the key is present-but-null (the `{}` default only applies when the key is absent). Added
  `_normalize_model()` (drops null top-level keys, guarantees `modules` is a list) applied at
  every model-load point, and hardened the nested reads to `(model.get(k) or {})`. Verified across
  all 37 presets + synthetic null-section models. This path is shared by the gallery and the
  Start/Presets dropdown, so both are fixed.
- **Split-pane no longer collapses the live preview.** The divider between the editor and
  the preview could be dragged fully to the right, shrinking the preview to zero width and
  hiding it entirely. Both Paned children now have `shrink` disabled so each pane's minimum
  size request is honoured (preview floored at 420px, notebook at 360px) — the handle can
  no longer drag a pane out of existence.
- **Bug fixes from the v1 hands-on review:**
  - Drag-and-drop could never land a module in the **last** slot — added a drop-only
    sentinel row at the bottom of the modules list that inserts at the end.
  - After a reorder, the per-module options panel kept stale row indices and could write
    to the wrong module — the panel is now cleared on drop.
  - Reload / Load-Preset / Restore left the logo and color dropdowns showing their old
    selection while the model changed underneath — they are now re-synced from the freshly
    loaded model.
  - The free-form Advanced path now treats a typed `null`/`none` as "drop the key".
- **Tab reorder — presets-first onboarding flow.** The old combined "Presets & Raw" tab is
  split: a new **Start / Presets** tab is now the **first** tab (load an example preset or
  the Kiro default, watch the live preview, then tweak), and the raw JSONC editor moves to
  its own **Raw** tab at the **end**. New order: Start / Presets → Modules → Logo &
  Appearance → Install & Enable → Raw.
- **Load preset / Kiro default now repaint the live preview immediately** — no separate
  "Refresh preview" click needed for the pick-an-example flow. (The manual Refresh preview
  button stays for Modules/Appearance edits, which don't auto-refresh.)
- **Natural sort for catalogs** — preset / logo / module dropdowns now order embedded numbers
  numerically (`examples/2 … examples/9, examples/10, examples/11 …`) instead of the old
  lexicographic order (`examples/1, examples/10, examples/11, examples/2 …`).
- **Public IP privacy guard** — the live preview now **masks any `publicip` module by default**,
  showing a `(hidden — click 'Show public IP')` placeholder instead of fetching/printing the
  real address. A **Show public IP** toggle appears in the preview header only when a publicip
  module is present; revealing requires confirming a dialog that warns about screen-sharing /
  recording. The opt-in is session-only (hidden again on next launch). The saved config is never
  altered — the guard is preview-display only.
- **50/50 resizable preview split** — the window is now a `Gtk.Paned` with a visible drag handle
  between the settings notebook and the live-preview pane (previously the preview was a fixed
  pane that could be pushed off-screen with no resize affordance). It opens centred at 50/50 and
  re-centres on window/tile resize until you drag the handle, after which your chosen split is
  respected.
- **Optional features show install state** — each Optional-features row (chafa, imagemagick,
  lolcat, ddcutil) now shows a bold **installed** indicator when the package is present. Pressing
  **Install** on an already-installed package flashes a transient orange **already installed**
  message on that row for 3 seconds (instead of launching pacman). The indicators refresh after
  any package operation.
- **Same guard on the Fastfetch Install/Remove buttons** — clicking **Install** when fastfetch is
  already installed flashes orange **already installed**, and **Remove** when it is not installed
  flashes orange **not installed**, both for 3 seconds, with no pacman launch. The transient-flash
  helper is now shared by the Fastfetch row and the optional-feature rows. The Fastfetch row also
  shows the same bold **installed** indicator (next to its buttons) as the optional rows; the
  old redundant left-aligned "Installed / Not installed" text was removed in favour of it.
- **Add-module picker hides modules you already have** — the "Add module" dropdown now lists only
  module types not already in the list, so you can't accidentally add a duplicate `cpu`/`os`/etc.
  Repeatable types (`break`, `custom`, `command`) always stay available. The dropdown refreshes
  live on add/remove and on reload/preset/restore.

- **Content header with title, fastfetch version & Quit** — mirroring alacritty-tweak-tool, the
  window body now has a top header: the app title on the left, the installed fastfetch version
  shortened to **major.minor** (e.g. `fastfetch v2.64` from `2.64.2-44-debug`) and a **Quit**
  button on the right. The bottom status bar no longer repeats the version (now just the
  notification area, starting at "Ready").

- **lolcat switch follows shell-startup off** — turning off "Run fastfetch on shell startup" now
  also switches off "Pipe through lolcat" (and greys it out), since the pipe is meaningless without
  the startup line. Re-enabling startup leaves lolcat off until you turn it back on.

### Technical Details
- New `ff_options.py` — a pure-data schema (no GTK), mirroring the `ff_logos.py` catalog
  style: `UNIVERSAL` keys plus a `MODULE_OPTIONS` table of `(key, kind, label)` tuples
  (`kind` ∈ `bool`/`text`/`color`), verified against `fastfetch --gen-config-full`.
  Object-valued keys (`percent`, `separator.*`) are deliberately left to the Advanced
  editor to avoid a nested sub-editor in v1. `curated_keys(type)` filters which keys the
  Advanced expander still shows.
- `_show_module_options` rewritten to render the three sections; `_color_combo` was
  factored out of `_color_row` so the appearance tab and the curated panel share one
  color widget. Curated edits go through `_set_option_value` (a presence-aware setter that
  rebuilds the list only when a key is added/removed, preserving focus for value edits) and
  the existing `_del_option` downgrade-to-string, keeping the string↔object round-trip intact.
- Verified non-interactively: engine read→write→read round-trip on a copy of the real
  config (model stable, `config.jsonc.ftt-bak` written, distinct from ATT's backup);
  curated `cpu` string ↔ `{type,temp}` ↔ string round-trip; and a GTK smoke test that
  builds the window, selects modules, and toggles a curated Switch ON/OFF (string→object
  upgrade and object→string downgrade both survive the mid-signal list rebuild).

### Files Modified
- `usr/share/fastfetch-tweak-tool/ff_options.py` (new)
- `usr/share/fastfetch-tweak-tool/ff_gui.py` (curated options + tab split + preset auto-preview
  + public-IP guard + Paned 50/50 layout)
- `usr/share/fastfetch-tweak-tool/ff_config.py` (natural sort for catalogs)
- `usr/share/fastfetch-tweak-tool/ff_install.py` (package_installed helper)
- `CHANGELOG.md`

## 2026.06.17

### What Changed
- Initial build of the standalone **fastfetch-tweak-tool** GTK4 application — a dedicated,
  much deeper successor to the single fastfetch tab in archlinux-tweak-tool. Full v1:
  config engine, four-tab GUI, live preview, install/enable wiring.
- **Modules tab** — show/hide, **drag-and-drop reorder** (grip handle per row), and
  per-module key/value options.
- **Logo & Appearance tab** — built-in logo browser (500+), custom image logos, logo
  size/padding, separator, key/title/output colors, key width.
- **Install & Enable tab** — install/remove fastfetch (smart fastfetch-git vs fastfetch
  pick), shell-startup toggle, lolcat pipe, optional-dependency installers.
- **Presets & Raw tab** — load bundled presets / Kiro default, restore backup, and a
  comment-preserving raw JSONC editor with validate-on-save.
- **Live preview** — embedded VTE renders real fastfetch output; falls back to a
  "preview in terminal" button when vte4 is absent.
- **Root guard** — the launcher and Python entry both refuse to run as root, so the
  config is always written to the invoking user's `~/.config/fastfetch`.

### Technical Details
- Mirrors the alacritty-tweak-tool architecture: `Gtk.Application` + HeaderBar + Notebook,
  shared `log.py`, `att.css`, prefs-on-close, optional VTE preview.
- Config engine **owns** `config.jsonc`: a string-aware stripper removes `//` and `/* */`
  comments + trailing commas (without touching `https://` inside strings), parses to a
  structured model (`logo`/`display`/`modules`, each module a string or object), and
  writes back valid indented JSON. Backs up to `config.jsonc.ftt-bak` before every write
  — a distinct name from ATT's `config.jsonc-bak` so the tools coexist.
- Catalogs (modules/logos/presets) are read from `fastfetch --list-* autocompletion` and
  cached in `ff_logos.py`.
- Searchable logo/preset dropdowns set a `Gtk.PropertyExpression` on `StringObject.string`;
  `enable_search` alone does not filter without an expression.
- Preview file lives in `~/.cache/fastfetch-tweak-tool/preview.jsonc` (per-user, never /tmp).
- Install/shell-startup logic adapted to stand alone from ATT's `fastfetch.py`; pacman runs
  in a detected terminal (Popen in a daemon thread), never via in-app sudo/pkexec.
- KIRO repo conventions: `up.sh`/`setup.sh`/`common/` copied from alacritty-tweak-tool;
  intended for nemesis_repo as `fastfetch-tweak-tool` (same `usr/`-tree packaging).

### Files Modified
- New repo at `/home/erik/KIRO/fastfetch-tweak-tool`: scaffold + metadata (README,
  CHANGELOG, CLAUDE.md, LICENSE, up.sh, setup.sh, common/, .flake8, .gitignore, .ignore,
  .vscode, kiro.jpg), launcher `usr/bin/fastfetch-tweak-tool`, desktop entry, bundled
  `data/fastfetch/config.jsonc`, and modules `fastfetch-tweak-tool.py`, `ff_config.py`,
  `ff_gui.py`, `ff_install.py`, `ff_logos.py`, `log.py`, `att.css`.
