# Kiddy.theme

A trimmed, hybrid wallpaper-only NextUI theme:

- **36 wallpapers kept as-is** from
  [Art Book NextUI](../ArtBookNextUI.theme/) by Timothy Bueno (based on Art Book Next
  for ES-DE by Anthony Caccese) — CC-BY-NC-SA, see
  `../ArtBookNextUI.theme/README.md` for full credits/license: 35 emulator system
  wallpapers, plus `Collections.png` (Collections menu screen). Lives in
  `Wallpapers/SystemWallpapers/`, matched by the `(TAG)` in each filename.
- **2 custom wallpapers**, matched by exact name in the same folder (no tag
  collision risk since these are single global entries, not multiple same-tagged
  shortcuts): `Recently Played.png` and `Tools.png` (this one replaces Art Book
  NextUI's original — swapped 2026-08-19).

Nothing else from Art Book NextUI is included — no icons, fonts, overlays, boot logo,
or accent colors.

## What's NOT included

`Root.png` and `Root-Media.png` from the source theme are deliberately left out — no
custom art was provided for the main root screen in this pass.

## Install (bulk wallpaper part)

The device actually has **Aesthetics** (redria7,
`github.com/redria7/nextui-aesthetics`) installed via Pak Store, not Leviathanium's
Theme Manager — different tool, similar idea.

1. Copy this folder to `.userdata/shared/Aesthetics/Themes/Kiddy/` on the device
   (folder name only, no `.theme` suffix needed by this tool).
2. Launch **Aesthetics** from Tools → find "Kiddy" → apply (fully, or just the
   Wallpapers component).

This part is confirmed working (checksummed on-device 2026-08-19): it fills in
`Roms/<Name> (TAG)/.media/bg.png` for every system tag, `Tools/tg5040/.media/bg.png`,
`Collections/.media/bg.png` (SD card root, **not** under `Roms/`), and
`Recently Played/.media/bg.png` (also SD card root — a virtual folder Aesthetics
creates if missing).

## `ShortcutWallpapers/` — NOT auto-applied, install these by hand

`ShortcutWallpapers/Music.png`, `Parental.png`, `Battery.png`, `Gift.png` are
backgrounds for paks pinned to the main menu via the **Shortcuts pak**
(`../../nextui-shortcuts-pak/`) — `Gift.png` matches the "Gift Code" shortcut.
These are **not** part of any bulk-theme-tool folder convention — do not put them
in `SystemWallpapers/`. Copy each one by hand to the real shortcut folder's
`.media/bg.png`, e.g.:

```sh
adb push ShortcutWallpapers/Music.png    "/mnt/SDCARD/Roms/<real folder>/.media/bg.png"
adb push ShortcutWallpapers/Parental.png "/mnt/SDCARD/Roms/<real folder>/.media/bg.png"
adb push ShortcutWallpapers/Battery.png  "/mnt/SDCARD/Roms/<real folder>/.media/bg.png"
adb push ShortcutWallpapers/Gift.png     "/mnt/SDCARD/Roms/<real folder>/.media/bg.png"
```

Find `<real folder>` with `adb shell "ls /mnt/SDCARD/Roms"` — it will be
`Roms/<Name> (SHORTCUT)`, possibly prefixed depending on the shortcut's sort
position (`0) ` for Top, an invisible U+FEFF character for Bottom, nothing for
Alphabetical).

### Why this can't be automated through a theme tool (lesson learned)

First attempt named these files `<Name> (SHORTCUT).png` in `SystemWallpapers/`,
betting that bulk-apply would fall back to constructing
`Roms/<Name> (SHORTCUT)/.media/bg.png` for an unrecognized tag. **This broke in
practice**: the Shortcuts pak hardcodes the tag `(SHORTCUT)` for *every* tool
shortcut, so all four files (now including Gift Code) share one tag. Aesthetics'
bulk-apply matches/writes by tag, not full name — it silently wrote a single
winning image (confirmed via `md5sum`: Battery's bytes) into all shortcut folders,
clobbering Music Player's and Parental's art. Renaming shortcuts to "Alphabetical" sort (to fix the
folder-name-prefix mismatch) would **not** have fixed this — the tag collision is
structural, not a naming issue. Individual `.pak` folders inside `Tools/` are also
a distinct `ENTRY_PAK` type in NextUI (`nextui/workspace/all/nextui/nextui.c`,
`enum EntryType`), not covered by the generic folder-background mechanism at all —
Shortcuts-pak pinning (which creates a real `ENTRY_DIR`) is the only way to give a
Tool pak a background, and per-shortcut art has to be placed directly, one file at
a time.

## Applying this theme on another device

1. **Install Aesthetics** on the target device — via Pak Store (`Tools/tg5040/Pak
   Store.pak` → search "Aesthetics"), or manually by unzipping a release into
   `Tools/tg5040/Aesthetics.pak/`.
2. **Copy `Kiddy.theme/` onto the SD card** as
   `.userdata/shared/Aesthetics/Themes/Kiddy/` — either with the device connected
   over `adb` (`adb push Kiddy.theme /mnt/SDCARD/.userdata/shared/Aesthetics/Themes/Kiddy`),
   or by ejecting the SD card and copying the folder from a computer.
3. **Apply the bulk part**: launch Aesthetics from Tools, select "Kiddy", apply.
   This alone covers all 38 files in `Wallpapers/SystemWallpapers/` — every
   emulator system that exists in that device's `Roms/` folder, plus Tools,
   Collections, and Recently Played.
4. **For the 4 shortcut wallpapers**, on the new device:
   a. Install the **Shortcuts pak** if not already present.
   b. Create the four Tool Shortcuts (Music Player, Parental, Battery, Gift Code)
      — sort position doesn't matter for this manual method.
   c. Find each shortcut's real folder name: `adb shell "ls /mnt/SDCARD/Roms"`.
   d. Push each image by hand as shown in the section above — don't rely on
      Aesthetics/any bulk tool for these, see "lesson learned" below for why.

No `adb`/computer available on-device? Use the **Files** tool pak (already on the
device, `Tools/tg5040/Files.pak`) to copy and rename `.media/bg.png` files directly
on the handheld instead of steps 2 and 4d.

See [[Theming-et-polices]] and [[Paks]] in `docs/` for the full mechanism writeup.
