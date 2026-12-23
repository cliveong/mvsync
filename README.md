# mvsync

**Watch the music video for whatever you are listening to, in sync with your music.**

You keep playing music in Spotify (or another Windows media player) with the audio coming from your own speakers or headphones. mvsync finds the matching YouTube video, plays it in a separate mpv window with the video's sound muted, and keeps the picture lined up with your track.

It is meant for real music videos, which rarely match the album track exactly. An MV may have a long intro, a cut verse, a repeated scene, or a slightly different edit. mvsync lines up the audio once, then uses that map to skip the extra parts, hold a frame when the track runs longer, and nudge the playback speed so the video follows your music instead of slowly drifting.

Your music stays the master clock. No Spotify login, API key, browser extension, or YouTube account is needed: mvsync watches and controls playback through the Windows media controls (SMTC).

## What it does

* **Follows your player.** Start, pause, skip tracks, jump forward, or jump backward in your music player and the video follows.
* **Works with playlists.** When the song changes, mvsync finds the next video in the background so playback does not have to stop.
* **Learns each video's timing.** A full scan records one listen and builds a sync map. On a first listen without a map, the video plays roughly while mvsync records the track locally and fits the map in the background. The next listen uses the map for proper sync.
* **Handles awkward videos.** MVs with intros, cut scenes, track cuts, or different lengths can stay aligned instead of ending early or running ahead.
* **Keeps the audio you already have.** Only the YouTube video is downloaded. Your player still plays your own music at its normal quality.
* **Lets you choose the video.** If the automatic pick is the wrong upload, choose another search result or paste a specific YouTube link. The choice is remembered for next time.

## Requirements

* Windows 10 or 11, 64-bit
* Python 3.12 or newer
* A media player that appears in the Windows media controls (Spotify is the default; VLC, MusicBee, and similar players can also be picked)
* `yt-dlp`, installed yourself as described below

Per-process audio capture needs Windows build 20348 or newer. On older builds mvsync falls back to recording the whole output device.

## Setup

1. Install Python 3.12 from https://www.python.org/downloads/windows/.
2. Install `yt-dlp` yourself. Either run `winget install yt-dlp.yt-dlp`, or download `yt-dlp.exe` from https://github.com/yt-dlp/yt-dlp/releases and put it in the `tools/` folder. Setup does not download or bundle it. YouTube changes often, so update yt-dlp if video downloads start failing; mvsync warns when it looks out of date.
3. Run `setup.bat`. It creates `.venv`, installs the Python dependencies, and downloads mpv and ffmpeg into `tools/`.
4. Start a song in your media player. Run `run.bat` to open the main window. Pick your player in the Player row if it is not already selected, then press `Play`.

## Using the window

1. Press `Play` to start following your player. Press it again to stop.
2. The now-playing card refreshes every five seconds. Press `Refresh` to check immediately.
3. Press `Scan track` to record a proper full map for the current song.
4. Press `Choose video` to open the picker without stopping playback. It marks the video in use as `Current`; double-click a row to preview it, then press `Use this video` to switch immediately. You can also paste a YouTube link or video id in the picker's `Use a specific video` row. Press `Back` to return to the main window.
5. During playback: `q` quits, `r` resyncs, `[` and `]` trim the offset by 50 ms, and `p` toggles the player. The same controls are clickable chips in the main window, because the mpv video window takes focus.
6. The mpv window keeps its size and fullscreen state when the video changes. Drag its edges freely.

The older standalone rebuild window is still available with `run.bat fix`; it pauses and rewinds the track once while it records a new map. The console commands `run.bat play`, `run.bat scan`, and `run.bat doctor` work too, and `run.bat menu` opens the old console menu.

## Optional settings

The Player row saves its selection in `data/config.json`. You can also edit that file by hand:

* `player`: part of the player's app id to follow (Spotify by default)
* `player_exe`: optional path to the player executable for process capture
* `capture_mode`: `"process"` (default), `"spotify"` (old alias), or `"device"`
* `dev_log`: set to `true` to write debug logs under `data/logs/`
* `max_video_height`: highest YouTube video height to download (default 1440)
* `rtx_vsr`: set to `true` to opt into RTX Video Super Resolution (default off)
* `rtx_vsr_scale`: RTX VSR upscale factor (default 2.0)

RTX Video Super Resolution needs a D3D11 capable NVIDIA GPU and RTX Video enhancement enabled in the NVIDIA App. Leave it off on other GPUs.

## Files and cleanup

`data/` is generated and can be managed safely:

* `data/cache`: downloaded MV videos. Safe to delete; they download again when needed.
* `data/alignments`: saved sync maps. Deleting these loses sync until the next scan or first listen.
* `data/video_choices.json`: remembered video choices. Delete it to forget them.
* Recorded track audio is local, used only to fit a map, and deleted after a successful fit.

## Privacy and fair use

mvsync does not provide music, bypass DRM, or redistribute anything. The audio comes from the player you already use. Captured audio is used only to align the video and is deleted after a successful fit. Use your own accounts and follow the terms of the services you use.

## License

MIT. See `LICENSE`.
