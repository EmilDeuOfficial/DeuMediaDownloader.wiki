# FAQ

---

### Can it download videos, or only music?

Both. YouTube and TikTok can save the video itself as MP4, MOV, AVI, MKV or WebM, up to 4K
(2160p). Switch **Type** to **Video**, then pick a format and a quality. Audio is available
as MP3, AAC, OGG Vorbis, FLAC, AIFF and WAV. Only the Spotify downloader is audio only,
because Spotify has no video. See [[Formats and Quality|Formats-and-Quality]].

### Is the app free?

Yes. The source code is public in the repository, there are no paid features and no ads.

### Do I need Spotify Premium?

Not for the normal mode. A free Spotify account is enough for the API credentials, and the
audio comes from YouTube Music. Only [[Spotify Recording|Spotify-Recording]], which records the
original Spotify stream, needs Premium (with a free account ads would be recorded too).

### Why do I need my own API credentials at all?

Spotify requires a client for every API call. Hardcoding credentials into a public
application would violate the terms of service and the rate limit would be exhausted
quickly. With your own credentials every user has their own quota.

### Are my credentials sent anywhere?

No. They are stored locally in `%USERPROFILE%\.spotify_downloader\config.json` and are only
sent to Spotify itself. The app has no server of its own.

### Why does the music come from YouTube instead of Spotify?

The Spotify Web API only serves metadata, never audio data. The protected audio stream is
not accessible through the official API. The default mode therefore combines Spotify metadata
with the best matching YouTube source. If you want the original Spotify audio, use
[[Spotify Recording|Spotify-Recording]].

### Why does a Spotify recording take as long as the song?

It records the stream while Spotify plays it, so it cannot be faster than the song. Programs
that advertise recording many times faster work around Spotify's copy protection instead of
recording; this app does not do that. The next song starts right after the previous one, and
you can keep using your PC meanwhile. For speed, use the YouTube download mode.

### Do the lossless formats (FLAC, AIFF, WAV) sound better than MP3?

No. The source is lossy (YouTube, at best about 256 kbps), so a lossless file is a lossless
container around lossy audio. It is larger but sounds the same as a 320 kbps MP3. The
formats are there for compatibility and archiving. The full reasoning is in
[[Formats and Quality|Formats-and-Quality]].

### Is the quality identical to Spotify's?

Not exactly. Spotify serves up to 320 kbps Ogg Vorbis, YouTube Music up to roughly
256 kbps AAC or Opus. For most tracks and on ordinary headphones the audible difference is
small.

### What happens on a duplicate download?

In the Spotify downloader the "Skip Existing Files" option applies, which is on by
default. In YouTube and TikTok an already existing target file is always skipped.

### Can I pause or cancel a download?

Yes, every queue entry has a pause (or resume) button and a cancel button. Pausing keeps
the partial file and resuming continues from it. Cancelling removes the partial files. The
buttons are greyed out while FFmpeg converts or tags the file.

### How many downloads run at the same time?

Two per downloader by default, configurable in the respective settings. Much higher values
give little benefit because the platforms throttle beyond a certain rate.

### Are downloads resumed after a crash?

No, the queue is not persistent. After a restart simply queue the same URL again, already
finished tracks are skipped.

### Can I use Spotify, YouTube and TikTok at the same time?

Not in one window, exactly one downloader is open at a time, but downloads keep running
while you look at the log or queue. You can also start the app multiple times.

### Does the app run on macOS or Linux?

The Python code is mostly platform independent, but several areas are Windows specific:
the winget calls for FFmpeg, `os.startfile()` for opening the output folder, the clipboard
access and the window tweaks through `ctypes`, and the Microsoft Edge WebView2 Runtime that
draws the interface. Only Windows 10 and 11 are tested and supported.

### Where do files end up by default?

Each downloader has its own folder under `%USERPROFILE%\Music`: `Spotify Downloads`,
`YouTube Downloads` and `TikTok Downloads`. Before v6.1 they shared one folder; as of
v6.1 each has its own, and "Browse" only changes the one for the window you're in.

### How do I change the language afterwards?

Open the settings of any downloader (gear icon), pick German or English under **Language** at
the top and click **Save**. No restart is needed. Before v7.5 the language could only be changed
in a file, see [[Settings]].

### Why does the installer ask for administrator rights?

Because it installs into `C:\Program Files` and sets up FFmpeg system-wide via winget.

### Does uninstalling also remove FFmpeg?

Yes. The uninstaller calls `winget uninstall yt-dlp.FFmpeg` and additionally deletes the
data folder `%USERPROFILE%\.spotify_downloader`. If you want to keep FFmpeg for other
programs, install it again afterwards.

### Can I define my own naming schemes?

The interface offers a fixed set of schemes. If you want a custom one, you can write the
value directly into `config.json`, valid placeholders are `{artist}`, `{title}`, `{album}`
and `{year}`. See [[Filename Templates|Filename-Templates]].

### Why do TikTok downloads sometimes fail while Spotify and YouTube work fine?

TikTok blocks most requests that don't come from a logged-in browser, more aggressively
than Spotify or YouTube do. Set up Browser Cookies or a Cookie File under the TikTok
downloader's settings. See [[TikTok Downloader|TikTok-Downloader]] and, if you're still
stuck, [[Troubleshooting]].

### Is this legal?

That depends on the content and on your country. The application is intended for personal
use with content you have the right to download. Respect the terms of service of Spotify,
YouTube and TikTok as well as applicable copyright law.

### How do I report a bug?

Through the [issues page](https://github.com/EmilDeuOfficial/DeuMediaDownloader/issues).
The useful details to include are listed at the end of [[Troubleshooting]].
