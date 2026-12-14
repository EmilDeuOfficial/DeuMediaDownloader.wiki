# Settings

All settings live in a single JSON file:

```
%USERPROFILE%\.spotify_downloader\config.json
```

The same folder also holds:

| File | Contents |
|---|---|
| `config.json` | All settings |
| `language` | `de` or `en`, written by the installer and by the language setting |
| `.spotify_token_cache_<client_id>` | OAuth token from Spotify, one file per Client ID |
| `.spotify_record_token_<client_id>` | Login of the Spotify recording mode (removed by **Log out**) |

The token cache file name is suffixed with the Client ID (as of v6.0). Switching to a
different Client ID therefore always starts a fresh login instead of trying to reuse a
refresh token that belongs to another client, which Spotify rejects with `invalid_client`.
An old `.spotify_token_cache` file without a suffix may still be lying around from before
v6.0; it is unused and can be deleted.

On load, saved values are layered on top of the defaults. New keys from a new version
therefore get their default value automatically without invalidating the existing
configuration. If the file is corrupted, the app falls back to the defaults instead of
crashing.

The format keys hold one flat name that combines format and quality, for example
`MP3 (320 kbps)`, `FLAC (Lossless)`, `MP4 (2160p)` or `MKV (Best)`. The interface shows it
as two dropdowns. A saved name that no longer exists (for example `MP3 (128 kbps)` from an
older version) is replaced by the default.

---

## General

| Key | Default | Meaning |
|---|---|---|
| `launcher_pos` | empty | Remembered position of the launcher window |

Each downloader has its own output folder key (`output_dir`, `yt_output_dir`,
`tt_output_dir`, see below). Before v6.1 there was a single shared `output_dir` used by
all three; picking a folder in one window silently changed it for the other two as well.
As of v6.1 they are independent, and the two new keys default to their own subfolder
under `%USERPROFILE%\Music`.

---

## Spotify

| Key | Default | Meaning |
|---|---|---|
| `spotify_client_id` | empty | Client ID from the Spotify dashboard |
| `spotify_client_secret` | empty | Client Secret from the Spotify dashboard |
| `output_dir` | `%USERPROFILE%\Music\Spotify Downloads` | Output folder |
| `default_format` | `MP3 (320 kbps)` | Last selected audio format and quality |
| `concurrent_downloads` | `2` | Number of parallel downloads |
| `sp_skip_existing` | `true` | Skip files that already exist |
| `sp_embed_cover` | `true` | Embed album artwork into the audio file |
| `sp_normalize` | `false` | `loudnorm` filter for consistent volume |
| `sp_open_folder` | `true` | Open the output folder when everything is finished |
| `sp_filename_template` | `{artist} - {title}` | Naming scheme |
| `sp_win_geo` | empty | Window size and position |
| `sp_mode` | `download` | Active mode: `download` (YouTube match) or `record` ([[Spotify Recording|Spotify-Recording]]) |
| `sp_rec_format` | `FLAC (Lossless)` | Last selected format and quality for recordings |

The **Spotify Account** section at the top of the Spotify settings dialog shows the account
name, the kind of account if Spotify reports it, and the **Log in** / **Log out** button for
the recording mode.
It has no key in `config.json`; the login is stored in `.spotify_record_token_<client_id>`.

---

## YouTube

| Key | Default | Meaning |
|---|---|---|
| `yt_output_dir` | `%USERPROFILE%\Music\YouTube Downloads` | Output folder |
| `yt_media_type` | `Audio` | Last selected mode, `Audio` or `Video` |
| `yt_format_audio` | `MP3 (320 kbps)` | Last selected audio format and quality |
| `yt_format_video` | `MP4 (1080p)` | Last selected video format and quality |
| `yt_concurrent` | `2` | Number of parallel downloads |
| `yt_embed_thumbnail` | `true` | Embed the video thumbnail as cover art |
| `yt_write_subtitles` | `false` | Download and embed subtitles |
| `yt_subtitle_langs` | `en` | Languages, comma separated |
| `yt_sponsorblock` | `false` | Remove sponsor and self-promotion segments |
| `yt_rate_limit` | empty | `1M`, `5M`, `10M`, `50M` or empty for no limit |
| `yt_open_folder` | `true` | Open the output folder when everything is finished |
| `yt_filename_template` | `{title}` | Naming scheme |
| `yt_win_geo` | empty | Window size and position |

The key `yt_format` is a leftover from older versions and is no longer evaluated.

---

## TikTok

| Key | Default | Meaning |
|---|---|---|
| `tt_output_dir` | `%USERPROFILE%\Music\TikTok Downloads` | Output folder |
| `tt_media_type` | `Video` | Last selected mode, `Audio` or `Video` |
| `tt_format_audio` | `MP3 (320 kbps)` | Last selected audio format and quality |
| `tt_format_video` | `MP4 (1080p)` | Last selected video format and quality |
| `tt_concurrent` | `2` | Number of parallel downloads |
| `tt_embed_thumbnail` | `true` | Embed the video cover as an image (skipped for formats yt-dlp can't embed into, e.g. WAV) |
| `tt_rate_limit` | empty | `1M`, `5M`, `10M`, `50M` or empty for no limit |
| `tt_open_folder` | `true` | Open the output folder when everything is finished |
| `tt_cookies_browser` | empty | Browser to read TikTok login cookies from: `chrome`, `edge`, `firefox`, `brave`, `opera`, `vivaldi`, or empty for none |
| `tt_cookies_file` | empty | Path to a manually exported cookies.txt file. Takes priority over `tt_cookies_browser` when set |
| `tt_filename_template` | `{title}` | Naming scheme |
| `tt_win_geo` | `820x720` | Window size and position |

See [[TikTok Downloader|TikTok-Downloader]] for when the two cookie options are needed and
the difference between them.

---

## Language

The language is not stored in `config.json` but in a separate file:

```
%USERPROFILE%\.spotify_downloader\language
```

Its content is either `de` or `en`. The installer writes it based on the selected setup
language.

As of v7.5 the language can be changed in the app: it is the first entry in the settings of
every downloader and applies to the whole app. After **Save** the window reloads in the new
language; the open downloader and a link in the URL field are kept. In older versions, replace
the content of the file and restart the app.

If the file contains an unknown code or is missing, the app uses English. If an individual
translation is missing, the English text is used automatically.

---

## Example file

```json
{
  "spotify_client_id": "abc123...",
  "spotify_client_secret": "def456...",
  "output_dir": "C:\\Users\\Name\\Music\\Downloads",
  "default_format": "MP3 (320 kbps)",
  "concurrent_downloads": 3,
  "sp_skip_existing": true,
  "sp_embed_cover": true,
  "sp_normalize": false,
  "sp_open_folder": true,
  "sp_filename_template": "{artist} - {title}",
  "yt_output_dir": "C:\\Users\\Name\\Music\\YouTube Downloads",
  "yt_media_type": "Video",
  "yt_format_audio": "MP3 (320 kbps)",
  "yt_format_video": "MP4 (1080p)",
  "yt_concurrent": 2,
  "yt_embed_thumbnail": true,
  "yt_write_subtitles": true,
  "yt_subtitle_langs": "de, en",
  "yt_sponsorblock": true,
  "yt_rate_limit": "10M",
  "yt_open_folder": true,
  "yt_filename_template": "{title}",
  "tt_output_dir": "C:\\Users\\Name\\Music\\TikTok Downloads",
  "tt_media_type": "Video",
  "tt_format_video": "MP4 (1080p)",
  "tt_format_audio": "MP3 (320 kbps)",
  "tt_concurrent": 2,
  "tt_embed_thumbnail": true,
  "tt_rate_limit": "",
  "tt_open_folder": true,
  "tt_cookies_browser": "firefox",
  "tt_cookies_file": "",
  "tt_filename_template": "{title}"
}
```

---

## Resetting

Every downloader's settings have a **Clear Config Data** button in the "Uninstall" tab. It removes the entire `%USERPROFILE%\.spotify_downloader` folder,
including credentials and the token cache.

Alternatively delete the folder by hand. On the next start the app recreates it with the
defaults.
