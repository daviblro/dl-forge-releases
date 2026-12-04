<p align="center">
  <img src="icon.png" width="96" alt="DLForge icon">
</p>

<h1 align="center">DLForge: a yt-dlp GUI for Windows</h1>

<p align="center">
  Free desktop app to download video and audio (MP4, MP3) from YouTube and the
  <a href="https://github.com/yt-dlp/yt-dlp/blob/master/supportedsites.md">other sites yt-dlp supports</a>,
  with a download queue, a music-tag editor, synced lyrics and a searchable media library.
</p>

<p align="center">
  <a href="https://github.com/daviblro/dl-forge-releases/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/daviblro/dl-forge-releases?label=download"></a>
  <a href="https://github.com/daviblro/dl-forge-releases/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/daviblro/dl-forge-releases/total"></a>
  <img alt="Platform: Windows 10/11 x64" src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011%20x64-0078D6">
</p>

## Download

**[Download the latest DLForge for Windows](https://github.com/daviblro/dl-forge-releases/releases/latest)**

- `DLForge-Setup-<version>-x64.exe`: installer, per-user, no admin rights needed.
- `DLForge-<version>-win-x64.zip`: portable version, unzip and run.
- `SHA256SUMS.txt`: checksums to verify the files.

The app updates itself from this repository. Builds are not code-signed, so Windows SmartScreen shows a warning on first run (*More info › Run anyway*).

**Requirements:** Windows 10 or 11 (64-bit) and [ffmpeg](https://ffmpeg.org/download.html) for merging, audio extraction (MP3) and tags. yt-dlp itself is downloaded and checksum-verified by DLForge on first start.

## Features

- **Download queue**: paste a link, see progress per download, pause / resume / cancel, full log per download. Playlists and channels become one download per video.
- **Audio only / MP3** in one click, a **format and quality picker**, and **time-range cropping** (download just part of a video).
- **Metadata editor before downloading**: title, artist, album, genre, year and file name, with bulk edit, undo / redo and Windows file-name checks. Tags and **cover art** are written into the file.
- **Synced lyrics** (LRC) for your music from lrclib.net or the video's own subtitles, for each download or a whole music folder; review and edit them per song.
- **Media library**: full-text search with operators, favorites, tags, categories, folders, bulk rename and retitle, and tile / list / details views. Open an existing folder such as `D:\Music` and manage it like a file system.
- **Subscriptions**: follow YouTube channels and playlists and download only new videos on a schedule.
- **Transfer to phone or USB drive**: copies only what is new, never deletes anything on the device.
- **Convert, trim and repair** files with ffmpeg (always into a new file).
- **Profiles** for different download settings, picked automatically by URL.
- Library PIN lock, backup / restore, tray icon, notifications, built-in yt-dlp terminal.
- No ads, no telemetry, no account.

## FAQ

**Is DLForge free?** Yes. No ads, no premium tier, no data collection.

**Which sites does it support?** Everything [yt-dlp supports](https://github.com/yt-dlp/yt-dlp/blob/master/supportedsites.md): YouTube, YouTube Music, Vimeo, SoundCloud, Bandcamp and more than a thousand others.

**Can it download a whole YouTube playlist or channel as MP3?** Yes. Each video becomes its own download, with tags you can check and edit before it starts.

**Where are my settings and library stored?** In `%APPDATA%\DLForge`. Uninstalling does not remove them.

**Is it on macOS or Linux?** No, Windows only.

## Reporting a problem

[Open an issue](https://github.com/daviblro/dl-forge-releases/issues) with your DLForge version, the link (if public) and the log of the failed download.

---

DLForge is an independent project and is not affiliated with yt-dlp, YouTube or Google. Download only content you have the right to download.
