# Kiddy.theme — deploy notes

See `README.md` for what the theme contains and how to install it. This file
covers a gotcha specific to pushing updates to an already-running device.

## Wallpaper updates need a NextUI process restart, not just a file push

`nextui.elf` caches the last-loaded folder background **in RAM**
(`folderBgPath` / `folderbgbmp`, globals in
`nextui/workspace/all/nextui/nextui.c`). It only reloads from disk when the
*path* of the selected folder differs from the previously loaded one — it
never compares file content or mtime (`nextui.c:3004-3020`). So:

- `adb push`-ing a new `bg.png` over an existing one is **not enough** if the
  device's NextUI process already rendered that folder's background at some
  point during its current run — the stale surface stays in memory
  indefinitely, even if you navigate away and back.
- The power button on this hardware **suspends** the device (process stays
  resident in RAM) rather than power-cycling it, so a sleep/wake cycle does
  **not** clear this cache either. Only a real reboot, or killing the process,
  does.

**Fix after pushing new wallpapers**: force the process to restart so it
re-reads from disk:

```sh
adb shell "ps | grep nextui"      # find the PID
adb shell "kill -9 <pid>"         # the system supervisor relaunches it
```

(A full reboot via the device's own menu works too, but killing the process
over adb is faster to verify from a connected computer.)

This same in-memory caching applies to every folder background path handled
by that code (`Roms/<Name> (TAG)/.media/bg.png`, `Tools/<platform>/.media/bg.png`,
`Collections/.media/bg.png`, `Recently Played/.media/bg.png`) — not just
per-system wallpapers.
