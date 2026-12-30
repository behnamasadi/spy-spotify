# spytify-linux

Records Spotify into tagged audio files on Linux, splitting automatically on
track changes, skipping adverts, and embedding cover art.

```bash
./spytify.py                 # launch Spotify, play Liked Songs, record to ~/Music/Spytify
./spytify.py -n 40           # stop after 40 tracks
./spytify.py -f flac         # lossless
```

One command does everything: it starts Spotify if it isn't running, routes it
onto a silent virtual cable, pins its volume, starts your Liked Songs, skips
songs you already have, and records the rest. If Spotify is already playing,
it leaves it alone and records whatever plays. Ctrl-C stops; a song cut off
part-way is discarded rather than saved incomplete.

## Requirements

No Python packages, no pip, no build step. Everything below ships with a
standard PipeWire desktop:

- `pw-record`, `pw-dump`, `pw-cli`, `pw-metadata` (pipewire)
- `wpctl` (wireplumber)
- `busctl` (systemd)
- `ffmpeg` and `ffprobe`
- Python 3.8+

## Not interfering with anything else

By default Spotify is routed into its own virtual sound card — a null sink
named `SpytifyCable` — so it makes **no sound on your speakers at all** and
cannot clash with YouTube, calls, or anything else you are listening to. Your
master volume is never touched. Measured live, mid-recording:

```
spotify:output_FL  ->  SpytifyCable:playback_FL           (recorded, inaudible)
Brave:output_FL    ->  alsa_output.pci-...:playback_FL    (YouTube, normal)
```

The cable is created at startup and destroyed on exit, handing Spotify back to
your normal output. A stale cable left by a killed run is cleaned up on the
next start. Pass `--speakers` if you would rather hear Spotify.

Recording is independent of all of this, because the recorder is wired
directly to Spotify's stream:

```
spytify-linux:input_FL  <=  spotify:output_FL
spytify-linux:input_FR  <=  spotify:output_FR
```

Those are its only two inputs, so nothing else can leak in — not "quietly",
but structurally. The reverse also holds: recording does not disturb your
playback, and you can pause, seek or change the volume of anything else
freely.

## Volume

**Only Spotify's own volume slider affects the recording.** It scales the
stream before the recorder taps it, so a slider at 40% records at 40% —
measured as a 24 dB loss, because PipeWire volume is cubic and 0.4 becomes
0.064 of full scale.

The tool pins it to 100% at startup and at every track change, then restores
your setting on exit (`--no-force-volume` to opt out). It must be set through
MPRIS: setting the PipeWire node volume with `wpctl` appears to work but
Spotify re-applies its own value when playback resumes.

Your master volume, muting your speakers, and every other application's volume
have no effect on the recording whatsoever.

### Loudness

With Spotify's *Normalize volume* setting on (the default), songs arrive at
about -14 LUFS, which sounds quiet next to most music files. Recordings are
therefore boosted by 5 dB with a peak limiter. MP3, FLAC and Opus peaks stayed
below 0 dBFS in testing; `m4a` reached +0.7 dBFS on one song. Songs end up
roughly 1 to 5 dB louder, depending on how much headroom their peaks leave.

The boost assumes that setting is on. If you turn it off, pass `--gain 0`, or
already-loud songs will be squashed by the limiter.

## Recipes

### Record a set number of tracks and stop

```bash
./spytify.py -n 40
```

Start it, then play in Spotify. It records each track, skips adverts, and
exits by itself after 40 saved tracks. Adverts and tracks you already own do
not count toward the total.

### Start at a particular song and work down a list

```bash
./spytify.py --start-at "We Have All the Time in the World" -n 40
```

This is the reliable way to record a playlist from a known point. The tool
sits idle, recording nothing, until a track whose title contains that text
starts playing; from then on it records normally and counts to 40.

Matching is case-insensitive and a substring, so `We Have All The Time In The
World - Remastered 2019` and `... (From "On Her Majesty's Secret Service")`
both match.

Launch it first, then click the song in Spotify — the order does not matter,
it will wait either way.

**Why the anchor is needed:** Spotify's D-Bus interface reports
`HasTrackList = false` and implements neither the MPRIS `TrackList` nor the
`Playlists` interface. No local program can enumerate your playlist, see its
order, or tell which song is "first" or "most recently added". The tool only
ever sees the track that is playing right now. `--start-at` is how you tell it
where your list begins; everything after that follows your own play order.

### Long unattended runs

```bash
./spytify.py --start-at "First Song" -n 40 --min-duration 45
```

`--min-duration 45` throws away anything shorter than 45 seconds, which keeps
advert fragments and accidental skips out of the library. Expect roughly
3.5 minutes per track: 40 tracks takes about 2.5 to 3 hours. You can keep
using the machine normally throughout.

### Fill in missing year and genre afterwards

```bash
./spytify.py --backfill ~/Music/Spytify
```

Safe to re-run; see [Backfilling](#backfilling).

### Listen to Spotify while recording

```bash
./spytify.py --speakers
```

By default you will hear nothing — Spotify is on the virtual cable. That is
deliberate, not a fault.

## Options

| Option | Meaning |
|---|---|
| `-o, --output DIR` | output directory (default `~/Music/Spytify`) |
| `-f, --format` | `mp3` `flac` `m4a` `ogg` `opus` `wav` (default `mp3`) |
| `-b, --bitrate` | kbps for lossy formats (default 320) |
| `-n, --max-tracks` | stop automatically after N tracks are saved |
| `--start-at TITLE` | ignore everything until a track whose title contains TITLE plays, then record from there |
| `--template` | path template; fields: `artist` `albumartist` `album` `title` `tracknum` `disc` |
| `--speakers` | hear Spotify on your normal output instead of the virtual cable |
| `--gain DB` | peak-limited loudness boost (default 5; `0` leaves the level untouched) |
| `--no-force-volume` | don't raise Spotify's volume to 100% |
| `--min-duration` | discard recordings shorter than N seconds (default 30) |
| `--max-lateness` | skip a track joined more than N seconds in (default 5) |
| `--keep-partial` | keep tracks even when joined part-way through |
| `--overwrite` | re-record tracks already on disk (default: skip them) |
| `--keep-ads` | record adverts too |
| `--no-art` | do not embed cover art |
| `--no-trim-silence` | keep the silent gap Spotify leaves at the end of a track |
| `--check` | check that this machine can record, then exit |
| `--backfill DIR` | don't record; fill in missing year/genre on existing files |
| `--no-enrich` | skip the MusicBrainz year/genre lookup |
| `--contact` | contact address for the MusicBrainz User-Agent (optional) |
| `--ascii` | strip accents from filenames |
| `--play URI` | what to start if Spotify isn't playing (default: Liked Songs), e.g. `spotify:playlist:...` |
| `--no-play` | never start or skip playback; just record what you play |
| `--no-launch` | don't start Spotify if it isn't running |
| `--player`, `--app` | override the MPRIS bus name / PipeWire stream match |

Default layout is `Album Artist/Album/NN - Title.ext`.

## How it works

1. `pw-dump` locates Spotify's `Stream/Output/Audio` node and reads its
   `object.serial`. `pw-record --target` wants the **serial**, not the node
   id — passing a node id does not error, it silently records your
   microphone instead.
2. `pw-record` streams raw s16le 48 kHz stereo into the process.
3. MPRIS is polled every 250 ms for the current track.
4. Audio is held in a 6-second buffer so a boundary can be cut at the exact
   sample where the new track began. MPRIS `Position` says how late the change
   was noticed, and those samples are moved onto the new track instead of
   being left on the end of the previous one — which is why recordings do not
   start with clipped intros (measured: 0.00 s leading silence).
5. Digital silence is trimmed from the end of each track. Spotify leaves a gap
   before whatever plays next, which otherwise lands in the file — measured at
   3.1 s on one song. Only the buffered tail is examined, so a genuinely quiet
   ending is never cut into.
6. `ffmpeg` encodes each track, writing `.part` first and renaming on success,
   so an interrupted run never leaves a half file that looks complete.

`ffmpeg` and `pw-record` are started with `start_new_session=True`. A terminal
sends Ctrl-C to the entire foreground process group, which would otherwise
kill `ffmpeg` mid-encode and destroy the final track.

Spotify tears down its PipeWire node whenever playback stops, so capture is
supervised and restarted automatically, and the cable routing is re-applied
each time (the node gets a new id). A pause mid-track continues the same file
rather than splitting it, and the paused seconds are not recorded.

## Tags written

| Tag | Source |
|---|---|
| title, artist, album, album artist | MPRIS |
| track number, disc number | MPRIS |
| comment | the Spotify track URL |
| cover art | `mpris:artUrl`, downloaded and embedded (640×640 JPEG) |
| date (year) | MusicBrainz |
| genre | MusicBrainz |

Spotify's MPRIS interface publishes no year and no genre, so those two are
looked up from MusicBrainz by album artist + album.

### MusicBrainz

No account, no API key and no registration — the web service answers anonymous
requests. It asks for a descriptive `User-Agent` and about one request per
second, both of which this tool honours. Results are cached per album.

Nothing personal is sent: the default User-Agent is just `spytify-linux/1.0`.
Pass `--contact you@example.com` if you would rather identify yourself, as
MusicBrainz prefers and which reduces throttling.

An account (free, at `musicbrainz.org/register`) is only needed to *edit* the
database, keep collections, or submit AcoustID fingerprints — not for lookups.

Practical notes, all found by testing against real recordings:

- Spotify album names carry suffixes MusicBrainz does not know. `By the Way
  (Deluxe Edition)` returns *nothing* while `By the Way` scores 100, so
  edition and soundtrack suffixes are stripped before searching. The stripping
  is conservative: `(What's the Story) Morning Glory?` is left alone.
- `Various Artists` is not an artist. Compilations are searched by album
  alone.
- If an album yields no genre, the artist's own MusicBrainz tags are used as a
  fallback. This matches by name, so it can occasionally attribute the wrong
  artist's genre.
- MusicBrainz answers `503` when throttling. Requests are retried with
  backoff and honour `Retry-After`; a throttled result is never cached, so the
  album is retried rather than blanked for the session. Bulk `--backfill` runs
  use a slower pace (3 s apart, longer backoff) because it throttles bursts
  much harder than the steady trickle of a recording session.
- Enrichment is best-effort and never blocks or fails a recording. Failures
  are counted and reported at the end of a run.

### Backfilling

`--backfill` repairs files already recorded, without re-recording them:

```bash
./spytify.py --backfill ~/Music/Spytify
```

It looks up only the files missing a year or genre and rewrites the tags with
`ffmpeg -c copy`. The audio is **bit-identical** afterwards (verified by
comparing the decoded stream's MD5) and artwork is preserved. Safe to re-run;
each pass retries whatever the last one could not resolve.

## Starting playback

Spotify ignores the generic Liked Songs URI (`spotify:collection:tracks`) and
plain `Play` right after launch. `OpenUri` with the account-specific
`spotify:user:<name>:collection` does start it; the name is read from
`autologin.canonical_username` in Spotify's `prefs` file. If that fails the
tool says so, and pressing play once in Spotify is enough.

Songs already on disk are skipped with `Next` instead of being played through
in real time (only when the tool is driving playback, i.e. not `--no-play`).

## Adverts

Free accounts get adverts between tracks. They are identified by their
`/com/spotify/ad/...` MPRIS trackid and skipped by default. In a 40-track run,
35 adverts were skipped correctly. Adverts can't be skipped on a free
account, only left unrecorded. Spotify occasionally freezes at the end of one;
the tool warns after 20 s without progress, and clicking play/pause in Spotify
gets it moving.

## What about the Spotify Web API?

Not used, and not needed — MPRIS already provides the playback and track data
this tool needs,, locally and without authentication.

This matters as of the February 2026 developer changes: a Development Mode app
now requires its *owner* to hold an active Spotify Premium subscription, is
limited to five authorised users, and loses access to a number of endpoints.
Reading playback state has never required Premium, but registering the app now
effectively does.

## Results from real runs

Two unattended 40-track runs, the second anchored with `--start-at`:

| | run 1 | run 2 |
|---|---|---|
| Wall time | 2 h 52 m | 2 h 52 m |
| Tracks recorded | 40 of 40 | 40 of 40 |
| Adverts skipped | 35 | 32 |
| Encode failures | 0 | 0 |
| Discarded as too short | 0 | 0 |
| Trailing silence trimmed | 34 | 33 |
| Core tags + artwork | 100% | 100% |

Across the resulting 82-file library: every file has title, artist, album,
album artist, track number and embedded cover art. Year and genre reached 47
of 82 after backfilling.

That gap is MusicBrainz coverage, not a failure of the tool. The remainder are
game soundtracks, "epic cover" and trailer-music channels, chiptune, and
regional releases (a Japanese compilation, an Italian Morricone pressing) that
the database does not carry. AcoustID fingerprinting, which identifies a track
by its audio rather than its name, would be the way to close it.

## Limitations

- Records in real time. There is no faster-than-playback rip.
- Requires PipeWire. On plain PulseAudio, `parec -d <sink>.monitor` works but
  captures the whole device rather than Spotify alone.
- Cover art is embedded for `mp3`, `flac` and `m4a` only.
- Year and genre depend on MusicBrainz having the album; obscure releases will
  be left without them.
- The artist-level genre fallback matches by name and can pick the wrong
  artist for common names.
- Briefly audible on resume: Spotify creates a new stream node when playback
  restarts, and there is a short window before the cable routing is re-applied.
- No GUI. `tkinter` is not in the system Python on Ubuntu, and the tool
  deliberately has no dependencies.
- **It cannot read your playlist.** Spotify exposes no MPRIS `TrackList` or
  `Playlists` interface (`HasTrackList = false`), so the tool cannot enumerate
  a list, know its order, or find the newest-added song. It sees only the
  currently playing track. Use `--start-at` to anchor a run, and let Spotify's
  own play order do the rest.
- Spotify does expose two non-standard D-Bus methods, `LoadContextUri` and
  `OpenUri`, which may allow starting a given playlist URI from the tool.
  These are untested here.

## Licence

MIT, see [LICENSE](LICENSE).
