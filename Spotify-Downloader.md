# Spotify Downloader

Downloads single tracks, complete playlists and albums. Metadata comes from the official
Spotify Web API. The audio comes from one of two sources, chosen with the switch at the top:

- **YouTube download** (default, described on this page): the best matching YouTube source,
  a few seconds per song.
- **Spotify recording**: the original Spotify stream, recorded in real time with a Premium
  account. See [[Spotify Recording|Spotify-Recording]].

---

## Prerequisite

Enter your Client ID and Client Secret once, see [[Getting Started|Getting-Started]].
Without credentials the downloader still works for YouTube URLs, but Spotify URLs show
the "API Credentials Required" message.

---

## Interface

```
+------------------------------------------------------------------+
| <- DeuMediaDownloader                          [gear] [_][#][X]  |
+------------------------------------------------------------------+
| [YouTube download | Spotify recording]  short explanation        |
+------------------------------------------------------------------+
| Spotify URL  [.........................] [Paste] [Clear]         |
+------------------------------------------------------------------+
| Format [MP3]  Quality [320 kbps]                                 |
| Save to [..............] [Browse]                   [Download]   |
+------------------------------------------------------------------+
| Download Queue  (3 items)                        [Clear Done]    |
|   Title - Artist  MP3       [========--] Downloading  [||] [x]   |
+------------------------------------------------------------------+
| Log                                                    [Clear]   |
+------------------------------------------------------------------+
```

The window is drawn without a system frame and has its own title bar. It can be dragged,
resized at its edges, minimized and maximized. Size and position are stored in
`sp_win_geo` and restored on the next start.

Pick a **Format** and a **Quality** in the two dropdowns (see
[[Formats and Quality|Formats-and-Quality]]). For the lossless formats FLAC, AIFF and WAV
the quality dropdown is greyed out, there is only "Lossless".

Every queue entry shows the file extension next to its name, a status text, a progress bar
and two buttons: pause (or resume) and cancel.

---

## Supported URLs

| Type | Pattern |
|---|---|
| Track | `https://open.spotify.com/track/{id}` or `spotify:track:{id}` |
| Playlist | `https://open.spotify.com/playlist/{id}` or `spotify:playlist:{id}` |
| Album | `https://open.spotify.com/album/{id}` or `spotify:album:{id}` |
| YouTube | Also recognized and handled through the YouTube path |

Playlists and albums are paged through completely, past the API page limit of 100 entries.
Podcast episodes inside playlists are skipped.

### Playlists you don't own

Spotify's Web API rejects requests for the track list of a playlist you don't own with a
403 error, unless the app has been granted "Extended Quota Mode" - something Spotify no
longer approves for small, personal apps. This affects every playlist that isn't yours,
including public ones created by someone else or by Spotify itself.

As of v6.2 the app works around this automatically: on a 403 it falls back to reading the
playlist's public embed page (`open.spotify.com/embed/playlist/...`), which exposes the
same track list without that restriction, and then fetches each track's full metadata
individually. This has one limitation the official API doesn't have: the embed page only
exposes roughly the first 100 tracks of the playlist, so very large playlists you don't own
are truncated. Playlists you own are unaffected and always read in full through the normal
API.

---

## How a download runs

1. **Resolve the URL**
   The app detects track, playlist or album and fetches for every entry: title, artists
   (all of them, comma separated), album, cover URL, duration in milliseconds and release
   year.

2. **Fill the queue**
   Each entry becomes its own `DownloadTask` with its own UUID.

3. **Already present?**
   If "Skip Existing Files" is enabled and the target file already exists, the entry is
   marked as done immediately.

4. **Searching**
   Five YouTube results for `Artist - Title` are queried and the one whose duration is
   closest to the Spotify duration wins. This noticeably reduces wrong matches such as
   live versions, remixes or videos with long intros. If the search returns nothing (this
   happens for tracks with several artists), each artist is tried on its own. If nothing is
   found at all, the entry fails with "No YouTube match".

5. **Downloading**
   yt-dlp downloads using `bestaudio/best` into a private work folder next to the output
   folder. The progress bar covers 0 to 80 percent here.

6. **Converting**
   FFmpeg converts to the selected format and bitrate through the `FFmpegExtractAudio`
   postprocessor (AIFF through the `FFmpegVideoConvertor`). With "Normalize Audio" enabled
   the `loudnorm` filter is applied as well. Progress 80 to 90 percent.

7. **Embedding metadata**
   mutagen writes title, artist, album and year. With "Embed Cover Art" enabled the album
   artwork is fetched via `requests` and embedded too. Progress 90 to 100 percent.

8. **Done**
   If "Open Folder When Done" is enabled and every queue entry has finished or failed,
   the output folder opens in Explorer.

---

## Why YouTube as the audio source?

The Spotify API only provides metadata, never audio data. The app therefore takes the
metadata from Spotify and the audio track from YouTube Music. This has one practical
consequence: the source delivers at most around 256 kbps AAC or Opus. The lossless formats
(FLAC, AIFF, WAV) are available, but they only wrap that lossy audio in a lossless
container, they do not sound better than a 320 kbps MP3. See
[[Formats and Quality|Formats-and-Quality]].

The Spotify downloader saves audio only. To save a music video, use the
[[YouTube Downloader|YouTube-Downloader]] in **Video** mode.

---

## Status values

| Status | Meaning |
|---|---|
| Queued | Waiting for a free worker |
| Searching | Finding the matching YouTube result |
| Downloading | yt-dlp is fetching the audio |
| Converting | FFmpeg is converting to the target format |
| Embedding | mutagen is writing tags and cover art |
| Done | The file is in the output folder |
| Paused | Paused by you, the partial file is kept and resuming continues from it |
| Cancelled | Cancelled by you, the partial files are removed |
| Error | A short reason is shown in the queue, the complete message is in the log and in the tooltip |

---

## Spotify downloader settings

Gear icon in the top right, "Settings" tab (a link to the [[Spotify API Setup|Spotify-API-Setup]]
tutorial is at the top of the dialog):

| Option | Default | Effect |
|---|---|---|
| Client ID | empty | Spotify API credentials |
| Client Secret | empty | Spotify API credentials |
| Spotify Account | - | Log in and out for [[Spotify Recording|Spotify-Recording]], shows the account name and, if Spotify reports it, Premium or Free |
| Concurrent Downloads | 2 | Number of parallel workers |
| Filename | `{artist} - {title}` | Naming scheme, see [[Filename Templates|Filename-Templates]] |
| Skip Existing Files | on | Do not re-download tracks that already exist |
| Embed Cover Art | on | Write the album artwork into the audio file |
| Normalize Audio | off | `loudnorm` filter for consistent volume |
| Open Folder When Done | on | Open Explorer once everything has finished |

A second tab "Uninstall" holds the actions described in [[Installation]].

The full reference of all keys is in [[Settings]].

---

## Practical tips

- **Large playlists**: raise concurrent downloads to 3 or 4. Much higher values give
  little benefit because YouTube throttles beyond a certain rate.
- **Resuming**: use the pause and resume buttons of an entry. If the app was closed in the
  meantime, simply queue the same URL again. With "Skip Existing Files" enabled, finished
  tracks are skipped.
- **Wrong match**: if the duration comparison still picks the wrong video, download that
  track individually through the [[YouTube Downloader|YouTube-Downloader]] using the
  specific video URL.
- **Special characters**: the pipe and colon characters are replaced by visually identical
  Unicode lookalikes so Windows accepts the filename. The characters `\ / * ? " < >` are
  removed.
