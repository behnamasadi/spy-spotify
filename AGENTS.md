# Agent notes

Setup and usage: README.md. The whole program is `spytify.py` (standard library only).

- Spotify login is interactive: ask the user, never handle their password.
- A run is real time (minutes per song): start it in the background.
- Stop with SIGINT or SIGTERM, not SIGKILL.
- Verify a test file:
  `ffmpeg -nostats -i FILE -map 0:a -af ebur128=peak=true -f null -`
  (peak should be at or below 0 dBFS).
- Headless and cloud machines are untested.
