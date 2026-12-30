# Running spytify on a new machine

Linux with PipeWire only. No pip install; Python 3.8+ standard library.

## Needs

- Ubuntu/Debian: `sudo apt install pipewire pipewire-pulse pipewire-bin wireplumber ffmpeg`
  (`busctl` comes with systemd)
- Spotify desktop app (native, snap or Flatpak), logged in. Login is interactive:
  ask the user to do it, never handle their password.
- A graphical user session (Spotify needs a display) with a D-Bus session bus.
  No sound card should be needed, as Spotify plays into a virtual one
  (not tested on a headless or cloud machine).

## Steps

```bash
./spytify.py --check        # every line must say ok
./spytify.py -n 1           # one test track from Liked Songs
ffmpeg -hide_banner -nostats -i "<saved file>" -map 0:a -af ebur128=peak=true -f null -
./spytify.py                # the full run
```

Expected on the test file: it plays correctly, peak at or below 0 dBFS, and
loudness above -14 LUFS in most cases.

## Defaults

- Output `~/Music/Spytify`, MP3 320 kbps, `Album Artist/Album/NN - Title.mp3`.
  Flat files instead: `-o DIR --template "{tracknum} - {title}"`
- Loudness `--gain 5`, which assumes Spotify's "Normalize volume" is on (the
  default). If it is off, use `--gain 0`.
- Songs already in the output folder are skipped.

## While it runs

- Real time, about 3.5 minutes per track. Run it in the background or in tmux.
- Stop with Ctrl-C (SIGINT) or SIGTERM, not SIGKILL.
- Without `-n` it keeps running until stopped.

All options: `./spytify.py --help`. Details: `README.md`.
