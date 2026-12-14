# Changelog

Summary of the version history. Full release notes are on the
[Releases page](https://github.com/EmilDeuOfficial/DeuMediaDownloader/releases).

Version names: releases and git tags use the short form `vMINOR.PATCH` (v7.1). Only the
app and the installer keep the full form internally (`1.7.1`).

---

## v7.x - New interface, video up to 4K, Spotify recording

| Version | Change |
|---|---|
| v7.5 | Fix: Premium accounts were treated as Free and could not record, because Spotify no longer tells newer developer apps the kind of account. Spotify errors are explained in plain words with a button to the settings, and Client ID and secret are checked before the browser opens. A pasted link stays in the URL field until its entries are queued. The language (German or English) can be changed in the settings |
| v7.4.1 | YouTube sign-in for age-restricted and members-only videos: browser cookies or a cookie file in the YouTube settings (see [[YouTube Cookies|YouTube-Cookies]]), also used by the Spotify downloader. A short hint replaces yt-dlp's "Sign in to confirm your age" text |
| v7.4 | Much faster MOV and AVI conversion (H.264 is copied, anything else is re-encoded on the graphics card when there is one), the conversion is part of the progress bar with percent in the queue and can be cancelled. Click a finished entry to show it in Explorer, right click to copy its link |
| v7.3.1 | Fix: the in-app update no longer rolls back, the setup waits for the running app to exit |
| v7.3 | New downloaders for SoundCloud and Instagram (see [[Instagram Cookies|Instagram-Cookies]]). Playlists, sets, profiles and channels are listed first, so single entries can be picked before anything is queued. Links can be dropped onto a downloader window. New look for TikTok and Instagram |
| v7.2 | App updates from inside the app, yt-dlp updates itself in the background, Deno and yt-dlp-ejs for all YouTube formats, a log file. The Spotify client secret and the login tokens are stored encrypted (Windows DPAPI). Settings are saved atomically with a backup, downloads have timeouts and retries, and the uninstaller only removes FFmpeg and Deno when the setup installed them |
| v7.1 | New [[Spotify Recording|Spotify-Recording]] mode next to the YouTube download: records the original Spotify stream with a Premium account (silent player, only the player's audio, one second of silence at both ends). Spotify account (name, Premium or Free, log in and out) in the settings, login through the normal browser. Calm animations throughout the app. The download button sits right of the option rows, with a short explanation of the mode next to the switch. Fix: updates are no longer hidden behind an old browser cache. The Python code moved into a `backend/` package |
| v7.0 | The whole interface was rewritten in HTML, CSS and JavaScript (pywebview and the Edge WebView2 runtime), the Python backend stays. New: separate Format and Quality dropdowns, video up to 4K (2160p) and 2K (1440p), pause, resume and cancel for every download, FLAC and AIFF for audio, MOV and AVI for video, short error texts in the queue, the file extension next to each queue entry, tutorial pages in this wiki linked from the settings |

Fixes in the same release:

- Spotify tracks with several artists are found on YouTube (each artist is tried on its own)
- The same title in two formats at the same time no longer fails with "file in use" (every
  download has its own work folder)
- OGG Vorbis downloads work, MKV downloads are really saved as `.mkv`
- Resuming a paused YouTube download no longer fails with HTTP 416
- Cancelling removes the partial file and the thumbnail

The audio choices changed: MP3 and OGG start at 192 kbps and AAC at 192 kbps, nothing below
129 kbps is offered any more, and video starts at 360p. Formats saved by older versions
that no longer exist are replaced by the default.

---

## v6.x - Spotify and TikTok reliability

| Version | Change |
|---|---|
| v6.3 | TikTok downloads were missing the `curl_cffi` dependency yt-dlp needs to get past TikTok's bot detection; bundled in the build from here on |
| v6.2 | Playlists you don't own now fall back to Spotify's public embed page instead of failing with 403; added a Cookie File option for TikTok; clearer TikTok error messages instead of raw yt-dlp text |
| v6.1 | Fixed a crash when embedding a thumbnail into a format that doesn't support it (WAV); Spotify, YouTube and TikTok now each remember their own output folder instead of sharing one; fixed settings dropdowns closing immediately |
| v6.0 | Spotify token cache is now scoped per Client ID, fixing spurious `invalid_client` errors; updated yt-dlp to fix YouTube HTTP 403 errors; added a Browser Cookies option for TikTok |

> The root cause behind the TikTok "Unexpected response from webpage request" error took
> three releases to fully track down: v6.0 added cookie support assuming TikTok was
> blocking anonymous requests, v6.2 added a cookie file fallback and better error
> messages after Chrome/Edge turned out unable to supply cookies at all on Windows, and
> v6.3 finally found the actual cause - a missing dependency unrelated to cookies. All
> three pieces still matter: `curl_cffi` gets you past the bot check, cookies get you
> content that needs a login.

---

## v5.x - Polish, formats and rename

| Version | Change |
|---|---|
| v5.11 | Added missing dependencies to the build artifact (`requests`, `mutagen` and others) |
| v5.10 | The "Missing Dependencies" dialog wrongly appeared in the compiled EXE |
| v5.9 | Spotify downloads ignored the selected format and produced WebM instead of MP3 or WAV |
| v5.8 | App renamed from DeuDownloader to **DeuMediaDownloader** |
| v5.7 | "Open Folder When Done" for YouTube and TikTok as well |
| v5.6 | Speed limit in the YouTube settings now uses the window color instead of green |
| v5.5 | Filename setting as its own section in the YouTube and TikTok settings |
| v5.4 | Removed the FFmpeg status indicator from all downloaders |
| v5.3 | Pipe and colon are preserved as Unicode lookalikes in filenames |
| v5.2 | Fixed special characters in filenames and a truncated last character |
| v5.1 | Quality shown in parentheses for MP3 and AAC, video codec label removed |
| v5.0 | Quality values in parentheses for all formats |

---

## v4.x - Window behavior and rendering

| Version | Change |
|---|---|
| v4.8 | Download button text vertically centered |
| v4.7 | Fixed scroll ghosting in the settings |
| v4.6 | The settings window now also loads instantly |
| v4.5 | Window appears without visibly loading its elements |
| v4.4 | Window appears fully at once, alpha instead of `withdraw` |
| v4.3 | Window loads without a visible delay |
| v4.2 | Taskbar icon now matches the application icon |
| v4.1 | Window starts in the foreground and remembers its desktop position |
| v4.0 | Application icon rendered from the original SVG via aggdraw |

> Scroll ghosting took several attempts. Between v4.7 and v5.3 a `yview_scroll` patch,
> a `yview_moveto` patch, a widget prerender and finally the `yscrollcommand` hook with
> `InvalidateRect` and `UpdateWindow` were tried in sequence. Some version numbers were
> assigned twice along the way. The solution in effect today is the `yscrollcommand` hook.

---

## v3.x - Naming schemes and application icon

| Version | Change |
|---|---|
| v3.9 | Icon silhouette flood-filled, no more clipping in the taskbar |
| v3.8 | Application icon with a background, fully visible in the taskbar |
| v3.7 | Taskbar icon, queue filename via the scheme, icon padding |
| v3.6 | New application icon in yellow, download window symbol |
| v3.5 | New application icon from `app-icon.svg`, white on transparent, 256 by 256 |
| v3.4 | Fixed dropdown overhang, removed empty space at the bottom |
| v3.3 | Last dropdown entry pinned to a fixed height |
| v3.2 | Increased dropdown height, last entry no longer cut off |
| v3.1 | Reduced dropdown height |
| v3.0 | **Filename schemes in all three settings dialogs** |

---

## v2.x - Separating the downloaders and better matches

| Version | Change |
|---|---|
| v2.4 | **Spotify finds the best YouTube result by duration comparison** |
| v2.3 | Restored `YouTubeClient` |
| v2.2 | All three downloaders fully separated from each other |
| v2.1 | Corrected the Spotify search to a single-result search |
| v2.0 | TikTok settings, fixes for the queue, the dropdown and Spotify |

The duration analysis from v2.4 is still the most important building block for correct
matches in Spotify downloads.

---

## v1.x - TikTok

| Version | Change |
|---|---|
| v1.6 | Format dropdown in the respective window color |
| v1.5 | Consistent colors per downloader window |
| v1.4 | TikTok filename uses the upload date instead of the video ID |
| v1.3 | TikTok filename from the video caption instead of the video ID |
| v1.2 | Launcher cards no longer cut off, TikTok spacing corrected |
| v1.1 | Extended the TikTok icon SVG renderer for relative path commands |
| v1.0 | **TikTok downloader added** |

---

## v0.0 - Initial release

First version with the Spotify and YouTube downloaders, launcher, queue with progress
display, log panel, format selection, metadata embedding and an Inno Setup installer.

---

## Versioning scheme

| Kind of change | Example |
|---|---|
| Patch, meaning a bugfix or small adjustment | 1.5.11 becomes 1.5.12 |
| Minor, meaning a new feature | 1.5.11 becomes 1.6.0 |
| Major, meaning a breaking change | 1.5.11 becomes 2.0.0 |

Details on the release process are in [[Build and Release|Build-and-Release]].
