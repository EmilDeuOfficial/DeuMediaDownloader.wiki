# DeuMediaDownloader

DeuMediaDownloader is a Windows desktop application for downloading **music and videos**
from Spotify, YouTube and TikTok. Save audio as MP3, AAC, OGG, FLAC, AIFF or WAV, or save
the video itself as MP4, MOV, AVI, MKV or WebM. The interface is built with HTML, CSS and
JavaScript (shown through pywebview), the download core on yt-dlp, and conversion plus
metadata embedding on FFmpeg and mutagen.

Current version: **v7.1**

---

## What the app does

| Area | Description |
|---|---|
| Audio and video | Music as audio files, or complete videos in up to 4K (YouTube and TikTok) |
| Three downloaders | Spotify, YouTube and TikTok in one app, selected from a launcher |
| Spotify | Single tracks, complete playlists and albums via the official Spotify API (audio) |
| Spotify recording | Records the original Spotify stream instead of a YouTube match (Premium, real time) |
| YouTube | Single videos and playlists, as audio or as video |
| TikTok | Single videos, profiles, hashtags and sounds, as video or as audio |
| Audio formats | MP3, AAC, OGG Vorbis (192 to 320 kbps) and lossless FLAC, AIFF and WAV |
| Video formats | MP4, MOV, AVI (360p up to 4K), MKV and WebM (Best or 360p up to 4K) |
| Format and quality | Two separate dropdowns, the quality list follows the chosen format |
| Queue | Live progress per entry, pause, resume and cancel, log panel |
| Metadata | Title, artist, album, year and cover art are embedded in audio files |
| Parallel downloads | Configurable number of concurrent downloads per downloader |
| Filenames | Freely selectable naming schemes with placeholders |
| Bilingual | German and English, chosen during setup and changeable in the settings |
| Installer | Inno Setup installer that sets up FFmpeg and the WebView2 runtime when needed |
| Animations | Smooth, calm animations throughout the app (off when Windows reduces animations) |

---

## Wiki contents

### For users
- [[Installation]] - Installer, manual install, FFmpeg, WebView2
- [[Getting Started|Getting-Started]] - The launcher and your first download
- [[Spotify API Setup|Spotify-API-Setup]] - Step-by-step tutorial for the Spotify credentials
- [[Spotify Downloader|Spotify-Downloader]] - Tracks, playlists and albums
- [[Spotify Recording|Spotify-Recording]] - Record the original Spotify stream (Premium)
- [[YouTube Downloader|YouTube-Downloader]] - Videos and music, playlists, subtitles, SponsorBlock
- [[TikTok Downloader|TikTok-Downloader]] - Videos, profiles, hashtags and sounds
- [[TikTok Cookies|TikTok-Cookies]] - Step-by-step tutorial for the TikTok login cookies
- [[Instagram Cookies|Instagram-Cookies]] - Login cookies for Instagram profiles, reels and posts
- [[YouTube Cookies|YouTube-Cookies]] - Sign-in for age-restricted and members-only YouTube videos
- [[Formats and Quality|Formats-and-Quality]] - Which audio and video format makes sense when
- [[Filename Templates|Filename-Templates]] - Naming schemes and placeholders
- [[Settings]] - Complete reference of every option
- [[Troubleshooting]] - Common problems and fixes
- [[FAQ]] - Frequently asked questions

### For developers
- [[Architecture]] - Modules, data flow and classes
- [[Build and Release|Build-and-Release]] - PyInstaller, Inno Setup, GitHub release
- [[Changelog]] - Version history

---

## Quick start

1. Download the latest installer from the [Releases page](https://github.com/EmilDeuOfficial/DeuMediaDownloader/releases)
2. Run `DeuMediaDownloader_Setup.exe`, FFmpeg and the WebView2 runtime are installed along with it when missing
3. Start the app and pick a downloader
4. For Spotify, enter your API credentials once in the settings, see [[Spotify API Setup|Spotify-API-Setup]]
5. Paste a URL, choose **Audio** or **Video** (YouTube and TikTok), pick a format and a quality, set an output folder, download

---

## Technical overview

```
main.py         Entry point, dependency check, creates the pywebview window
backend/        Python backend
  api.py              Object the JavaScript side calls (window.pywebview.api)
  events.py           Pushes progress, status and log events to the page
  services.py         Per-service runtimes: resolve URL, queue tasks, pause, resume, cancel
  downloader.py       Spotify API, yt-dlp logic, task managers for all three sources
  record.py           Spotify recording: play, record, encode, tag
  recorder.py         Records the audio of the hidden Spotify player only
  spotify_session.py  Hidden Spotify player, login and playback state
  login_page.py       Page the browser shows after the Spotify login
  errors.py           Short, translated error texts for the queue
  converter.py        FFmpeg discovery and metadata embedding via mutagen
  clipboard.py        Windows clipboard access for the Paste button
  config.py           Version, formats, translations, configuration file
frontend/       HTML, CSS and JavaScript interface (vanilla ES modules)
build.py        Fully automated build: PyInstaller plus Inno Setup
```

Details in [[Architecture]].

---

## Legal notice

This application is intended for personal use with content you have the right to
download. Respect the terms of service of Spotify, YouTube and TikTok as well as
applicable copyright law.
