# Getting Started

After installation the app opens with the **launcher**, where you pick which downloader
you want to use.

---

## The launcher

A small frameless window (720 by 330 pixels) with three cards, one per service:

| Card | Description |
|---|---|
| Spotify | Tracks, playlists and albums (audio) |
| YouTube | Videos and playlists, as video or as audio |
| TikTok | Videos and audio |

Click a card to open that downloader. The launcher window position is remembered
(`launcher_pos` in the configuration). If you leave a downloader through the back arrow you
return to the launcher. If you close it with the X the app exits completely.

The downloader window can be moved by its title bar, resized at the edges and maximized
with the maximize button. Size and position are remembered per downloader.

---

## Setting up Spotify API credentials

The YouTube and TikTok downloaders work right away. The **Spotify downloader** needs your
own API credentials once, because the app reads title, artist, album, year, duration and
cover art through the official Spotify Web API.

A step-by-step version with all details is on the [[Spotify API Setup|Spotify-API-Setup]]
page (also linked from the app's settings).

### Step 1: Create an app in the Spotify dashboard

1. Open [developer.spotify.com/dashboard](https://developer.spotify.com/dashboard) and
   sign in with your regular Spotify account. A free account is enough.
2. Click **Create app**.
3. Name and description are up to you, for example `DeuMediaDownloader`.
4. Enter this exact **Redirect URI**:

```
http://127.0.0.1:8888/callback
```

5. Select the Web API, accept the terms and save.
6. Copy **Client ID** and **Client Secret** from the app settings.

> The redirect URI has to match character for character. The app uses
> `http://127.0.0.1:8888/callback`, not `localhost`.

### Step 2: Enter the credentials in the app

1. Open the Spotify downloader.
2. Click the gear icon in the top right.
3. Paste Client ID and Client Secret.
4. Click **Save**.

The log then shows "Spotify client initialised". The settings also contain a button that
opens the developer dashboard directly and a field from which the redirect URI can be
copied.

### Step 3: Authorization in the browser

On first access your browser opens the Spotify login. After you confirm, a token is
written to `%USERPROFILE%\.spotify_downloader\.spotify_token_cache_<client_id>` and reused
from then on. The scope is limited to `playlist-read-private playlist-read-collaborative`,
so read access to your playlists only.

---

## Your first download

Using Spotify as the example:

1. In Spotify, right-click a track, album or playlist and copy the link.
2. Click **Paste** in the downloader or insert the URL manually.
3. Choose a **Format** (for example MP3) and a **Quality** (for example 320 kbps). The quality
   list changes with the format, see [[Formats and Quality|Formats-and-Quality]].
4. Set an output folder with **Browse**. The default is
   `%USERPROFILE%\Music\Spotify Downloads`.
5. Click **Download**.

What happens next:

```
Resolve URL  ->  fill the queue  ->  for each track:
    Searching     find the best matching YouTube result by duration
    Downloading   fetch the audio via yt-dlp
    Converting    FFmpeg converts to the selected format
    Embedding     mutagen writes title, artist, album, year and cover art
    Done
```

The queue shows a progress bar and the current status for each entry. Every entry has a
pause (or resume) button and a cancel button, and a small label with the file extension
next to the name. The log panel below shows all messages. **Clear Done** removes finished
entries.

### Downloading a video

YouTube and TikTok can save the video itself, not only the sound:

1. Open the YouTube or TikTok downloader and paste the video URL.
2. Switch **Type** to **Video**.
3. Pick a format (MP4 plays everywhere) and a quality (up to 4K).
4. Click **Download**.

---

## Supported URL forms

| Downloader | Examples |
|---|---|
| Spotify | `https://open.spotify.com/track/...`, `/playlist/...`, `/album/...` and `spotify:track:...` |
| Spotify (bonus) | YouTube URLs are also accepted in the Spotify window |
| YouTube | `https://www.youtube.com/watch?v=...`, `https://youtu.be/...`, `.../playlist?list=...` |
| TikTok | `https://www.tiktok.com/@name/video/...`, `/@name`, `/tag/...`, `/music/...` |

---

Continue with [[Spotify Downloader|Spotify-Downloader]], [[YouTube Downloader|YouTube-Downloader]]
or [[TikTok Downloader|TikTok-Downloader]].
