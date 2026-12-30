# spytify-linux

Records Spotify on Linux (PipeWire) into tagged MP3 files, one per song.

## Setup (once)

```bash
sudo apt install pipewire pipewire-pulse pipewire-bin wireplumber ffmpeg
```

Install the Spotify desktop app and log in. It needs a graphical session.

## Run

```bash
./spytify.py --check    # every line should say ok
./spytify.py -n 1       # one test song
./spytify.py            # record Liked Songs until Ctrl-C
```

No pip install. Files go to `~/Music/Spytify/Album Artist/Album/`.

## Good to know

- Record on an idle machine: heavy CPU load leaves silent gaps in songs.
- Recording is real time. Spotify plays silently into a virtual sound card.
- Songs already saved are skipped. Unfinished songs and adverts are not saved.
- Loudness is boosted 5 dB with a peak limiter. This assumes Spotify's
  "Normalize volume" is on (the default); if it is off, use `--gain 0`.
- Flat folder: `-o DIR --template "{tracknum} - {title}"`
- All options: `./spytify.py --help`
