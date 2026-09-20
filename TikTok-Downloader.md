# TikTok Downloader

Downloads individual TikTok videos as well as entire profiles, hashtags and sounds.
Either as video or as audio only. No account of your own is required to use the app, but
TikTok now blocks most requests that don't look like they come from a logged-in browser -
see [Authentication](#authentication) below if downloads fail.

---

## Interface

The layout matches the [[YouTube Downloader|YouTube-Downloader]], including the **Type**
toggle between audio and video and the two dropdowns for **Format** and **Quality**. The
default here is **Video**, since TikTok is primarily a video platform.

The accent color is the TikTok pink. Window geometry lives in `tt_win_geo`, defaulting to
820 by 720 pixels.

---

## Supported URLs

| Type | Example | Result |
|---|---|---|
| Single video | `https://www.tiktok.com/@name/video/1234567890` | One entry |
| Profile | `https://www.tiktok.com/@name` | All videos of that profile |
| Hashtag | `https://www.tiktok.com/tag/example` | Videos for that hashtag |
| Sound | `https://www.tiktok.com/music/title-1234567890` | Videos using that sound |

The distinction works like this: if the URL contains `/tag/`, `/music/` or an `/@` without
`/video/`, it is treated as a collection and read flat. Everything else is a single video.

> Profiles, hashtags and sounds can produce a very large number of entries. Check how many
> videos end up in the queue before starting.

---

## Authentication

TikTok increasingly blocks requests that don't come from a real, logged-in browser session.
The two symptoms are:

| Error | Meaning |
|---|---|
| `Unexpected response from webpage request` | TikTok served a bot-check page instead of the real one |
| A profile, hashtag or sound returns far fewer entries than it should | TikTok limited how much an anonymous request can see |

Two independent things fix this, both under the TikTok downloader's settings (gear icon),
"Authentication" section. A step-by-step tutorial is on the [[TikTok Cookies|TikTok-Cookies]] page.
The options are:

### Browser Cookies

Reads the TikTok login cookies straight out of an installed browser's cookie store and
sends them along with every request, so it looks like you.

| Browser | Works on Windows? |
|---|---|
| Firefox | Yes, recommended |
| Chrome | No - blocked by Chrome's own cookie encryption, see below |
| Edge | No, same underlying issue as Chrome |
| Brave, Opera, Vivaldi | Untested, likely blocked the same way if Chromium-based |

Chrome (and Edge) introduced an OS-level cookie encryption scheme that yt-dlp cannot
decrypt on Windows. This shows up as `ERROR: Failed to decrypt with DPAPI`, and there is no
fix on yt-dlp's side or ours (tracked upstream at
[yt-dlp#10927](https://github.com/yt-dlp/yt-dlp/issues/10927)). Pick Firefox instead if you
have it installed. If the selected browser isn't installed at all, or has no saved TikTok
login, you get `could not find ... cookies database` instead - pick a different browser or
use a cookie file.

### Cookie File

A manually exported `cookies.txt` file (Netscape format). This works regardless of which
browser you use, including Chrome and Edge, because nothing needs to be decrypted - the
file is already plain text. Export one with a browser extension such as "Get cookies.txt
LOCALLY" while logged into TikTok, then select the file in Settings. When set, it takes
priority over Browser Cookies.

This is the reliable fallback whenever Browser Cookies doesn't work for your setup.

### If it still doesn't work with either option

As of v1.6.3, TikTok extraction additionally needs the `curl_cffi` package so yt-dlp can
impersonate a real browser's TLS fingerprint - without it, every TikTok request is blocked
regardless of cookies, with the same `Unexpected response from webpage request` error. This
is bundled in the installer from v1.6.3 onward. If you run the app from source, make sure
`pip install -r requirements.txt` has actually installed it
(`pip show curl_cffi`) - it is easy to have a stale virtual environment that predates this
requirement.

---

## Title detection

TikTok often provides no usable title, only placeholders such as `TikTok video #1234567890`
or just the video ID. The app therefore builds a sensible name itself:

1. The video description, truncated to 80 characters, if it is not a placeholder
2. Otherwise the title field, also truncated to 80 characters and also only if it is not a
   placeholder
3. Otherwise the upload date in `YYYY-MM-DD` format
4. As a last resort the first 20 characters of the video ID

If an uploader is known, it is prefixed as `Uploader - Text`. That exact `" - "` is what
the naming scheme later uses to split artist and title, see
[[Filename Templates|Filename-Templates]].

---

## Video mode

The same formats as in the YouTube downloader: MP4, MOV, AVI, MKV and WebM, with the
same quality steps (see [[Formats and Quality|Formats-and-Quality]]).

TikTok generally delivers videos as MP4 with H.264 at a height of 1024 to 1080 pixels in
portrait orientation. The resolution steps therefore act as upper bounds: picking 360p
gives you a smaller file, picking 1080p, 2K or 4K simply gives you the best available
version, which is at most 1080p.

Watermarks depend on what the platform serves. The app does not remove watermarks.

---

## Audio mode

Extracts the audio track and converts it to the selected audio format. Handy for saving a
sound from a video.

With "Embed Thumbnail" enabled, the video cover is written into the audio file as an image
(MP3, FLAC, OGG and M4A).

Since TikTok audio is usually lossy and low resolution to begin with, a high target bitrate
or a lossless format makes little sense here. `MP3 (192 kbps)` or `MP3 (256 kbps)` is
plenty.

---

## TikTok downloader settings

| Section | Option | Default |
|---|---|---|
| Downloads | Parallel Downloads | 2 |
| Media Processing | Embed Thumbnail | on |
| Media Processing | Open Folder When Done | on |
| Network | Speed Limit | No limit |
| Authentication | Browser Cookies | Don't use cookies |
| Authentication | Cookie File | empty |
| Filename | Naming scheme | `{title}` |

There is deliberately no subtitle and no SponsorBlock option here, neither is of any use
for TikTok. See [Authentication](#authentication) above for the two cookie options.

Plus the "Uninstall" tab, identical to the other windows.

---

## Notable behavior

- **Skipped files**: if the target file already exists, the entry is marked as done
  immediately.
- **Own output folder**: this window remembers its own output folder
  (`tt_output_dir`), independently from the Spotify and YouTube windows.
- **Short links**: `vm.tiktok.com` links are resolved by yt-dlp as long as `tiktok.com`
  is part of the link.
- **Private content**: videos that require a login still cannot be downloaded even with
  Browser Cookies or a Cookie File configured - those only make anonymous requests look
  like a logged-in browser, they don't grant access to content your account can't see.
- **Region locks**: region-locked videos fail as well. The app does not include any way
  around this.
