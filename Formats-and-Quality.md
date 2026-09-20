# Formats and Quality

DeuMediaDownloader saves **audio** and **video**. In every downloader you pick a **Format**
first and then a **Quality**; the quality list changes with the format. This page explains
what each entry means and when it makes sense.

All formats are generated from two small tables in `config.py` (`_AUDIO_SPEC` and
`_VIDEO_SPEC`). Nothing below 129 kbps for audio and nothing below 360p for video is
offered.

---

## Audio formats

| Format | Extension | Qualities | Codec | When it makes sense |
|---|---|---|---|---|
| MP3 | `.mp3` | 320 / 256 / 192 kbps | libmp3lame | Plays everywhere, the default is 320 kbps |
| AAC | `.m4a` | 256 / 192 kbps | aac | Apple devices and iTunes, better than MP3 at the same bitrate |
| OGG Vorbis | `.ogg` | 320 / 256 / 192 kbps | libvorbis | Free format with good quality |
| FLAC | `.flac` | Lossless | flac | Lossless archive copy with tags and cover art |
| AIFF | `.aiff` | Lossless | pcm_s16be | Uncompressed, for Apple software and DJ tools |
| WAV | `.wav` | Lossless | pcm_s16le | Editing and DAW software |

The three lossless formats have a single quality, "Lossless"; the quality dropdown is
greyed out for them.

### Lossless formats and the source quality

The Spotify downloader sources its audio from YouTube Music, and the YouTube and TikTok
downloaders take whatever the platform offers. That is a lossy source, at best roughly
256 kbps in AAC or Opus. Converting it to FLAC, AIFF or WAV does not bring back
information that was already discarded, the result is a lossless container around lossy
audio. The files are roughly two to five times larger than a 320 kbps MP3 and sound the same.
The lossless formats are there for compatibility (some programs need WAV or AIFF) and for
archiving, not for better sound.

---

## Video formats

Available in the YouTube and TikTok downloaders after switching the type to **Video**.

| Format | Extension | Qualities | Notes |
|---|---|---|---|
| MP4 | `.mp4` | 2160p (4K) / 1440p (2K) / 1080p / 720p / 480p / 360p | Plays everywhere. The video stream is whatever YouTube offers in MP4 (AV1 or H.264) |
| MOV | `.mov` | 2160p (4K) / 1440p (2K) / 1080p / 720p / 480p / 360p | MP4 source converted to MOV with FFmpeg (H.264 video, AAC audio) |
| AVI | `.avi` | 2160p (4K) / 1440p (2K) / 1080p / 720p / 480p / 360p | MP4 source converted to AVI with FFmpeg (Xvid video) |
| MKV | `.mkv` | Best / 2160p (4K) / 1440p (2K) / 1080p / 720p / 480p / 360p | Best available tracks in a Matroska container |
| WebM | `.webm` | Best / 2160p (4K) / 1440p (2K) / 1080p / 720p / 480p / 360p | VP9 and Opus, smaller files at comparable quality |

The resolution values are upper bounds. If the requested step does not exist for a video,
the next best one is used automatically, so a video that only exists in 1080p is saved in
1080p even when you pick 4K. **Best** takes the highest quality available.

### 2K and 4K

**1440p (2K)** and **2160p (4K)** are offered for every video format. Two things are good to
know:

- Above 1080p YouTube only has AV1 (in MP4) and VP9 (in WebM) streams, no H.264. The files
  are still MP4, MKV or WebM as you chose, but the video codec inside is AV1 or VP9, which
  some older players and editors cannot decode without an extension.
- The files are large. A 3.5 minute music video is about 125 MB in 1440p and about 245 MB
  in 2160p. MOV and AVI have to be re-encoded after the download, so 4K in those two
  formats takes a long time; MP4, MKV and WebM only repackage the tracks.

TikTok videos are at most 1080p, so the higher steps give the same file there.

MOV and AVI are converted after the download. Converting means re-encoding the video, so
these two take noticeably longer than MP4, MKV or WebM, which only repackage the tracks.

---

## What happens technically

### Audio

1. yt-dlp downloads with the selector `bestaudio/best`, so the best available audio track.
2. The `FFmpegExtractAudio` postprocessor converts to the target codec. For OGG Vorbis the
   codec name yt-dlp uses is `vorbis`. `preferredquality` sets the bitrate, for the
   lossless formats it is omitted.
3. AIFF is not supported by yt-dlp's audio extractor, so the `FFmpegVideoConvertor`
   postprocessor writes it instead.
4. Optionally further postprocessors follow: `EmbedThumbnail`, `FFmpegEmbedSubtitle`,
   `SponsorBlock` plus `ModifyChapters`.
5. In the Spotify downloader, mutagen then writes the tags from the Spotify API.

Without FFmpeg, step 2 is skipped and the file stays in its source format.

### Video

yt-dlp downloads the video and audio tracks separately in the best matching versions and
FFmpeg merges them into the chosen container (`merge_output_format`). For MP4, MKV and WebM
no re-encoding takes place. MOV and AVI are merged as MP4 first and then converted.

Every download runs in its own hidden work folder next to the output folder
(`.dmd-<id>`). The finished file is moved into the output folder at the end and the work
folder is removed, also after a cancel or an error. That is what allows the same title to
be downloaded in two formats at the same time.

---

## Metadata per format

`converter.embed_metadata()` picks the right tagger based on the file extension. It is used
by the Spotify downloader:

| Extension | Library | Tag system | Cover art |
|---|---|---|---|
| `.mp3` | `mutagen.id3` | ID3v2.3 (TIT2, TPE1, TALB, TDRC) | APIC frame |
| `.flac` | `mutagen.flac` | Vorbis comments | FLAC Picture |
| `.ogg` | `mutagen.oggvorbis` | Vorbis comments | Base64 encoded `metadata_block_picture` |
| `.m4a` | `mutagen.mp4` | iTunes atoms (`©nam`, `©ART`, `©alb`, `©day`) | `covr` |
| `.wav` | `mutagen.wave` | ID3 inside the WAV container | APIC frame |
| `.aiff` | `mutagen.aiff` | ID3 inside the AIFF container | APIC frame |

All cover art is embedded as JPEG. If embedding fails, the file is kept and the download
still counts as successful, the error is silently ignored.

For YouTube and TikTok audio downloads, the thumbnail is embedded as cover art for MP3,
FLAC, OGG and M4A. Formats yt-dlp cannot embed a thumbnail into (WAV, AIFF) are skipped
instead of failing. Video downloads do not get an embedded thumbnail.

---

## Recommendations

| Use case | Recommendation |
|---|---|
| Music for phone and car | MP3 (256 kbps) |
| Music library on a computer | MP3 (320 kbps) or AAC (256 kbps) |
| iPhone, iPad, Apple Music | AAC (256 kbps) |
| Editing, DAW, sampling | WAV or AIFF (Lossless) |
| Lossless archive with tags | FLAC (Lossless) |
| Video for sharing and phones | MP4 (1080p) |
| Video for editing software | MOV (1080p) |
| Video with tight storage | MP4 (360p) or MP4 (480p) |
| Video in 4K | MKV (2160p) or MP4 (2160p) |
| Video for archiving | MKV (Best) |
