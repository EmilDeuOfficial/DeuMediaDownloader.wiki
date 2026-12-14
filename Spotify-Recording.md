# Spotify Recording

Since v7.1 the Spotify downloader has two modes, chosen with the switch at the top of the
window:

| Mode | Source | Speed | Needs |
|---|---|---|---|
| **YouTube download** (default) | Best matching YouTube video | A few seconds per song | Spotify API credentials |
| **Spotify recording** | The original Spotify stream | Real time (a 3 minute song takes 3 minutes) | Spotify API credentials and **Spotify Premium** |

A short explanation of the active mode is shown next to the switch.

---

## How it works

1. The app opens an invisible Spotify player (Spotify's official Web Playback SDK) inside
   the app. It shows up in Spotify as the device **DeuMediaDownloader**.
2. For every track the player starts playback and the app records **only that player's
   audio** (Windows process loopback). Other sounds of your PC never end up in the file,
   and your system volume does not matter.
3. The player runs almost silent, so you do not hear the recording. The file is amplified
   back to a normal level afterwards.
4. When the track ends, the recording is cut to the track, one second of silence is added
   at the start and at the end (so the song can ring out), and it is converted to the chosen
   format. Title, artist, album, year and cover art are embedded as usual.

Converting and tagging run in the background, so the next track starts recording right
away.

---

## Setup

1. Set up the Spotify API credentials, see [[Spotify API Setup|Spotify-API-Setup]]. In the
   Spotify dashboard, tick **Web API** and **Web Playback SDK**.
2. In the app open the Spotify settings (gear icon). Under **Spotify Account** click
   **Log in**. The Spotify login opens in your normal browser; confirm the access. The
   browser then shows "Login complete" and you can close the tab.
3. The settings now show your account name and the kind of account. Spotify no longer reports
   it to newer developer apps; the settings then show **Logged in (Premium is needed for
   recording)**, which is fine with a Premium account. Recording does not work with a free
   account.

If you click **Record** without being logged in, the app offers the login right away.

The login is remembered. **Log out** in the same place removes it.

---

## Recording

1. Switch to **Spotify recording**
2. Paste a track, playlist or album URL
3. Pick a format and quality. **FLAC (Lossless)** is the default and recommended, it keeps
   the recording without a second lossy step
4. Click **Record**

The queue shows **Recording...** with a progress bar that follows the playback position.
A recording can be cancelled at any time, but not paused.

---

## Good to know

- **Real time**: a recording cannot be faster than the song, because it captures the stream
  while it plays. Tools that claim to "record" many times faster do not record at all; they
  work around Spotify's copy protection, which this app does not do. If speed matters more
  than the exact source, use **YouTube download**.
- **One track at a time**: a Spotify account plays one stream at a time.
- **Other devices**: starting a recording takes over playback on your account, so music on
  your phone or another PC stops meanwhile.
- **Quality**: the recording has the quality Spotify's web player streams, not more.
- **Windows 10 version 2004 or newer** is required for recording only one app's audio.
- **Terms of Service**: recording streams may violate Spotify's Terms of Service and can get
  an account blocked. Use it only with your own account and for personal copies.

Problems? See [[Troubleshooting#spotify-recording|Troubleshooting]].
