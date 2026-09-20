# YouTube Downloader

Downloads single videos and complete playlists, either as **video** (MP4, MOV, AVI, MKV,
WebM, up to 4K) or as **audio** (MP3, AAC, OGG, FLAC, AIFF, WAV). No credentials required, this
downloader works out of the box.

---

## Interface

Compared to the Spotify window there is an extra **Type** toggle in the options panel:

```
Type  [ Audio ][ Video ]   Format [MP3]   Quality [320 kbps]
Save to [.......................]   [Browse]   [Download]
```

The toggle decides which formats appear in the **Format** dropdown, audio or video. The
**Quality** dropdown next to it lists the steps of the selected format. Both types remember
their last selected format and quality separately (`yt_format_audio` and `yt_format_video`),
so switching between audio and video does not lose either choice.

Below the options panel are the download queue and the log. Every queue entry shows its
name, the file extension, the status, a progress bar and buttons to pause, resume or
cancel it.

Window size and position are stored in `yt_win_geo`.

---

## Supported URLs

| Type | Example | Behavior |
|---|---|---|
| Single video | `https://www.youtube.com/watch?v=ID` | One entry |
| Short link | `https://youtu.be/ID` | One entry |
| Playlist | `https://www.youtube.com/playlist?list=ID` | All videos are queued |
| Video inside a playlist | `.../watch?v=ID&list=...` | Only that one video |

The last case is deliberate: if the URL contains both `watch?v=` and `list=`, the app
strips the `list` and `index` parameters and downloads only the intended video. To get
the whole playlist, use the plain `playlist?list=` URL.

---

## Video mode

Set the type to **Video**, then pick a format and a quality.

| Format | Qualities | yt-dlp selector (shortened, `H` is the chosen height) |
|---|---|---|
| MP4 | 2160p (4K), 1440p (2K), 1080p, 720p, 480p, 360p | `bestvideo[height<=H][ext=mp4]+bestaudio[ext=m4a]` |
| MOV | 2160p (4K), 1440p (2K), 1080p, 720p, 480p, 360p | same as MP4, then converted to MOV |
| AVI | 2160p (4K), 1440p (2K), 1080p, 720p, 480p, 360p | same as MP4, then converted to AVI |
| MKV | Best, 2160p (4K), 1440p (2K), 1080p, 720p, 480p, 360p | `bestvideo[height<=H]+bestaudio/best` |
| WebM | Best, 2160p (4K), 1440p (2K), 1080p, 720p, 480p, 360p | `bestvideo[height<=H][ext=webm]+bestaudio[ext=webm]` |

The heights are upper bounds. If a video only offers 720p, the 1080p choice also yields
720p. Every selector has a fallback chain in case the preferred combination does not
exist. **Best** takes the highest quality available.

For **1440p (2K)** and **2160p (4K)** YouTube only offers AV1 and VP9 streams, so the
files have those codecs inside the container you picked. They are large (about 245 MB for a
3.5 minute video in 4K) and MOV and AVI take very long at these sizes because they are
re-encoded. See [[Formats and Quality|Formats-and-Quality]].

The video and audio tracks are merged into the container you picked. MOV and AVI are
re-encoded with FFmpeg after the download and therefore take longer than the other
formats. Details are in [[Formats and Quality|Formats-and-Quality]].

---

## Audio mode

Set the type to **Audio**. `bestaudio/best` is downloaded and then converted with FFmpeg to
the selected format: MP3, AAC or OGG Vorbis with 192 to 320 kbps, or lossless FLAC, AIFF
or WAV, see [[Formats and Quality|Formats-and-Quality]].

With "Embed Thumbnail" enabled the video thumbnail is fetched and written into the audio
file as cover art (MP3, FLAC, OGG and M4A).

---

## Extra features

### SponsorBlock

With the option enabled, segments of these categories are removed automatically:

| Category | What it covers |
|---|---|
| `sponsor` | Paid advertising |
| `selfpromo` | The channel promoting itself |
| `interaction` | Calls to subscribe, like and hit the bell |
| `intro` | Intro animation without content |
| `outro` | End cards and closing credits |

The data comes from the SponsorBlock community database. Videos without entries are left
untouched. Technically the `SponsorBlock` and `ModifyChapters` postprocessors are used, so
the segments are genuinely cut out of the file.

### Subtitles

With "Download & Embed Subtitles" enabled, yt-dlp fetches subtitles in the languages given
under "Languages" and embeds them via `FFmpegEmbedSubtitle`. The language field accepts a
comma separated list, for example `de, en`. When the option is off, the field is greyed out.

The embedding step needs FFmpeg. For audio formats subtitle embedding is of limited use,
the option targets video mode.

### Speed limit

| Selection | Value |
|---|---|
| No limit | no throttling |
| 1 MB/s | 1,048,576 bytes per second |
| 5 MB/s | 5,242,880 bytes per second |
| 10 MB/s | 10,485,760 bytes per second |
| 50 MB/s | 52,428,800 bytes per second |

Useful when you are working or streaming at the same time and the download should not
consume the whole connection. The limit applies per download, so with two parallel
downloads the total is twice the value.

---

## YouTube downloader settings

Gear icon in the top right:

| Section | Option | Default |
|---|---|---|
| Downloads | Parallel Downloads | 2 |
| Media Processing | Embed Thumbnail | on |
| Media Processing | Skip Sponsors (SponsorBlock) | off |
| Media Processing | Open Folder When Done | on |
| Subtitles | Download & Embed Subtitles | off |
| Subtitles | Languages | `en` |
| Network | Speed Limit | No limit |
| Filename | Naming scheme | `{title}` |

Plus the "Uninstall" tab, identical to the Spotify window.

---

## Notable behavior

- **Skipped files**: if the target file already exists, the entry is marked as done
  immediately. Unlike Spotify, this cannot be turned off here.
- **Same title, several formats**: the same video can be queued as MP3 and as MP4 at the
  same time, every download uses its own work folder.
- **Own output folder**: this window remembers its own output folder (`yt_output_dir`),
  independently from the Spotify and TikTok windows.
- **Playlist resolution**: playlists are read flat (`extract_flat`), which is fast even for
  several hundred videos. yt-dlp fetches the full information only at download time.
- **Artist detection**: if the video title contains `" - "`, the part before it is treated
  as the artist and the part after it as the title. This makes schemes such as
  `{artist} - {title}` usable on YouTube too.
