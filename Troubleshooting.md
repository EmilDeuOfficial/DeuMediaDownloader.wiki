# Troubleshooting

Common problems and how to solve them. The queue only shows a short reason for a
failed entry (see the table below). The complete error message is always in the log panel
at the bottom of the window, and hovering over the failed entry shows it as a tooltip.

---

## What the short error texts mean

| Text in the queue | Meaning |
|---|---|
| Video unavailable | The video is deleted or not available |
| Private video | The video is private |
| Sign-in required | YouTube asks for a login or a bot check, see "Sign in to confirm you are not a bot" below |
| Blocked in your region | The video is region-locked |
| HTTP error 403 | The server refused the download (or another HTTP code); try again later |
| Network error | No connection, a timeout or a DNS problem |
| No YouTube match | The Spotify downloader found no matching YouTube video for the track |
| File not found | The download finished without producing a file |
| FFmpeg missing | FFmpeg is needed for this format but was not found, see [[Installation]] |
| Cannot write file | No permission or no space in the output folder |
| Folder not found | The output folder does not exist or is not reachable |
| File in use | Another program has the target file open, close it and try again |
| TikTok cookie problem | See [[TikTok Cookies|TikTok-Cookies]] |
| Unknown error | See the complete message in the log |

---

## Spotify

### "No Spotify API credentials"

Client ID and Client Secret are missing. Setup is described in
[[Getting Started|Getting-Started]].

### "Spotify auth error"

Possible causes:

| Cause | Fix |
|---|---|
| Typo in Client ID or Secret | Copy the values from the dashboard again |
| Redirect URI does not match | Enter exactly `http://127.0.0.1:8888/callback` in the dashboard |
| Token cache corrupted or stale | Delete `%USERPROFILE%\.spotify_downloader\.spotify_token_cache_<client_id>` |
| App deleted in the dashboard | Create a new app and enter the new credentials |

The most common case is the redirect URI. `localhost` instead of `127.0.0.1` does not
work, and neither does a missing or extra trailing slash.

### "http status: 403 ... Forbidden" when fetching a playlist

The playlist isn't yours. Spotify's API blocks reading the track list of playlists you
don't own for apps without Extended Quota Mode, which Spotify no longer grants to personal
apps. As of v6.2 the app falls back to the playlist's public embed page automatically, so
this should no longer surface as an error - if it does, the playlist may be private (not
just "not yours"), in which case there is no workaround. See "Playlists you don't own" in
[[Spotify Downloader|Spotify-Downloader]] for how the fallback works and its one limitation
(very large foreign playlists are capped at roughly 100 tracks).

### "Spotify does not know this Client ID"

The app with this Client ID does not exist at Spotify. Either it was deleted in the dashboard
or the ID was not copied completely. Open the
[Spotify dashboard](https://developer.spotify.com/dashboard), create a new app if yours is gone,
and enter its Client ID and Client Secret in the settings. See
[[Spotify API Setup|Spotify-API-Setup]].

Before v7.5 the same problem was shown as `invalid_client: Failed to get client`.

### "The Client Secret does not match the Client ID"

Copy the Client Secret from the dashboard again (**View client secret**), from the same app as
the Client ID.

### "invalid_client" when logging in (before v7.5)

With "Failed to get client", see "Spotify does not know this Client ID" above. Otherwise the
cached refresh token may belong to a different Client ID than the one currently entered in
Settings, for example after switching to a new Spotify app. As of v6.0 the token cache
file name includes the Client ID, so this self-heals on the next login attempt. If you still
see it, delete `%USERPROFILE%\.spotify_downloader\.spotify_token_cache_<client_id>` for the
Client ID shown in Settings and try again.

### The browser keeps opening again

The token cache cannot be written. Check that `%USERPROFILE%\.spotify_downloader\` exists
and is writable. If in doubt delete the folder, the app recreates it.

### The wrong track was downloaded

The app picks the result with the most similar duration out of five YouTube matches. For
remixes, live versions or covers with nearly identical duration this can go wrong. Fix:
download that track through the [[YouTube Downloader|YouTube-Downloader]] with the
specific video URL.

### "No YouTube match"

The Spotify downloader could not find a YouTube video for the track, not even when each
artist was tried on its own. Download it through the [[YouTube Downloader|YouTube-Downloader]]
with the URL of the video you want.

### "Error resolving URL"

| Cause | Fix |
|---|---|
| The playlist is private and not yours | There is no workaround, only public or your own playlists can be read |
| URL copied incompletely | Paste the full URL |
| Region lock | The track is not available in your region |

---

## Spotify recording

### "Not logged in to Spotify"

Open the Spotify settings and click **Log in** under **Spotify Account**, or click **Record**
and accept the login offer.

### "Spotify Premium is required"

The recording mode only works with a Premium account. Use the YouTube download mode with a
free account.

If you have Premium and still see this or "Free account" in the settings, update to v7.5 or
newer. Spotify no longer tells newer developer apps the kind of account, and older versions took
the missing answer for a free account.

### "Port 8888 is in use"

The login waits for Spotify on `http://127.0.0.1:8888/callback`. Another program (or a
second login attempt) uses that port. Close it and try again.

### The browser shows "Login cancelled"

Spotify did not grant access, for example because **Cancel** was clicked. Try the login again
from the settings. If it keeps failing, check the Redirect URI in the dashboard, see
[[Spotify API Setup|Spotify-API-Setup]].

### "Spotify playback is not supported here" or "The Spotify player did not start"

The Spotify player could not start inside the app. Make sure the Microsoft Edge WebView2
Runtime is up to date and that **Web Playback SDK** is enabled for your app in the Spotify
dashboard.

### "Audio capture is not available"

Recording only one app's audio needs Windows 10 version 2004 or newer.

### "Nothing was recorded (silence)" or "The recording ended too early"

Playback was interrupted, for example because the song was started on another device during
the recording. Record the track again.

### I hear the song while recording

Update to v7.1 or newer, where the player runs silently.

---

## YouTube

### "Video unavailable"

The video is private, deleted, age-restricted or region-locked. For age-restricted videos
the app cannot help, it has no login support.

### A playlist only downloads one video

The URL contained `watch?v=` together with `list=`. That is intentional, see
[[YouTube Downloader|YouTube-Downloader]]. For the whole playlist use the plain
`playlist?list=` URL.

### "Sign in to confirm you are not a bot"

YouTube is throttling your IP address. Possible measures:

- Reduce parallel downloads to 1
- Set the speed limit to 5 MB/s
- Wait a few minutes
- Update yt-dlp: `pip install -U yt-dlp`

### The video is not in 4K

The quality is an upper bound. If the video was only uploaded in 1080p, that is what you
get, even when you pick 2160p (4K). The 1440p and 2160p steps also only exist for videos
that YouTube processed in that resolution.

### 4K or 2K video does not play, or plays without picture

Above 1080p YouTube only has AV1 and VP9 streams. Older players, and some editing
software, cannot decode AV1 without an extension. Use a current player such as VLC, or
convert the file. MP4 (1080p) and lower usually work everywhere.

### MOV or AVI takes very long

These two formats are converted (re-encoded) with FFmpeg after the download. At 1440p and
2160p that takes minutes. MP4, MKV and WebM only repackage the tracks and are much faster.

### Subtitles are missing from the file

| Check | Explanation |
|---|---|
| Is FFmpeg present? | No embedding without FFmpeg |
| Does the video offer subtitles? | Auto-generated subtitles are not always available |
| Is the language code correct? | Use `de` and `en`, not `german` or `deutsch` |
| Video mode? | Subtitle embedding in audio files is of limited use |

### SponsorBlock does not cut anything

There are no community entries for that video in the SponsorBlock database. This is normal
for smaller channels.

---

## TikTok

### "Unexpected response from webpage request" / "Unable to extract"

TikTok returned a bot-check page instead of the real one. Two different causes produce this
exact same message:

1. **Missing `curl_cffi`** (fixed in the installer as of v6.3). yt-dlp needs this package
   to impersonate a real browser's TLS fingerprint; without it, every TikTok request is
   blocked, with or without cookies. Update to the newest installer. Running from source,
   confirm it is actually installed with `pip show curl_cffi` - a virtual environment
   created before this was added to `requirements.txt` will not have it.
2. **No authentication configured or it's not accepted anymore.** Set up Browser Cookies or
   a Cookie File under the TikTok downloader's settings, "Authentication" section. Details
   and the difference between the two options are in
   [[TikTok Downloader|TikTok-Downloader]].

If both are in place and it still fails, TikTok changed something yt-dlp doesn't handle yet.
Updating yt-dlp helps for source installs (`pip install -U yt-dlp`); with the installed EXE
you have to wait for an app update, since yt-dlp is bundled there.

### "Failed to decrypt with DPAPI"

Chrome's (and Edge's) own cookie encryption cannot be read by yt-dlp on Windows. This is a
permanent, unfixed upstream issue, not specific to this app - see
[yt-dlp#10927](https://github.com/yt-dlp/yt-dlp/issues/10927). Switch Browser Cookies to
Firefox, or use a Cookie File instead. Both are explained in
[[TikTok Downloader|TikTok-Downloader]].

### "could not find ... cookies database"

The browser selected under Browser Cookies either isn't installed, or has no saved TikTok
login. Pick a different browser, or use a Cookie File.

### Cryptic filenames

TikTok often provides no usable titles. The app then builds the name from the uploader
name plus the upload date or the video ID. Details in
[[TikTok Downloader|TikTok-Downloader]].

### A profile does not download all videos

TikTok limits how much an anonymous request can see. Setting up Browser Cookies or a Cookie
File (see above) usually returns the full list; without either, a complete profile download
is not guaranteed.

---

## FFmpeg

### FFmpeg is not found

Without FFmpeg the app only downloads the raw source format, usually WebM or M4A. Format
selection, thumbnails, subtitles and normalization then have no effect, and entries can fail
with "FFmpeg missing".

Fix:

```bash
winget install yt-dlp.FFmpeg
```

Restart the app afterwards. Every location the app searches is listed in [[Installation]].

### Still not found after the winget install

Open a new terminal so the updated `PATH` takes effect. The app also searches the winget
package directory, so it usually finds the installation even without a `PATH` entry.

---

## Files and folders

### The file does not appear in the output folder

| Check | Explanation |
|---|---|
| Status in the log | Is there an error there? |
| Write permissions | Folders under `C:\Program Files` are blocked without admin rights |
| Already present | Existing files are skipped and marked as done immediately |
| Different extension | Without FFmpeg you get the raw format, so `.webm` instead of `.mp3` |

### "File in use" (WinError 32)

Another program (a player, an editor, an antivirus scan) has the target file open. Close it
and download again. Since v7.0 two downloads of the same title, for example as MP3 and as
WAV, no longer block each other: every download works in its own hidden folder
(`.dmd-<id>`) inside the output folder and moves the finished file out at the end. If you
find such a folder left over after a crash, it is safe to delete.

### Characters are missing from the filename

Windows forbids certain characters. `\ / * ? " < >` are removed, pipe and colon are
replaced with visually identical Unicode characters. Details in
[[Filename Templates|Filename-Templates]].

---

## Application

### The window stays blank or the app does not open

The interface is drawn by the Microsoft Edge WebView2 Runtime. It is preinstalled on
Windows 11 and installed by the setup on Windows 10, but if it is missing or broken, the
window cannot show anything. Install or repair it from
[developer.microsoft.com/microsoft-edge/webview2](https://developer.microsoft.com/microsoft-edge/webview2/)
and start the app again.

### "Missing Dependencies" on startup

This only happens with a manual install from source. Run the `pip install` command shown
in the dialog and restart.

If the dialog appears with the installed EXE, the build artifact is broken. In that case
install the newest version from the releases page.

### The app does not start

1. Install the newest version from the [Releases page](https://github.com/EmilDeuOfficial/DeuMediaDownloader/releases)
2. Reset the configuration: delete `%USERPROFILE%\.spotify_downloader`
3. Check your antivirus, PyInstaller EXEs are occasionally flagged by mistake

### The window appears in the wrong place or is not visible

The app remembers window positions. If a second monitor has been disconnected, the window
may sit outside the visible area. Fix: delete the keys `sp_win_geo`, `yt_win_geo`,
`tt_win_geo` and `launcher_pos` from `config.json`, or reset the configuration entirely.

### Downloads are very slow

| Cause | Fix |
|---|---|
| A speed limit is active | Set it to "No limit" in the settings |
| Too many parallel downloads | Reduce to 2 or 3, more leads to throttling |
| Server-side throttling | Update yt-dlp and try again later |

---

## Still stuck?

Open an [issue in the repository](https://github.com/EmilDeuOfficial/DeuMediaDownloader/issues)
and include:

- The app version (Windows Settings, Apps, DeuMediaDownloader)
- Your Windows version
- Which downloader and which format
- The full text from the log panel
- The URL you used, as long as it points to public content
