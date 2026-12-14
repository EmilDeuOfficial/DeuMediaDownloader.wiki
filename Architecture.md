# Architecture

This page is aimed at developers working on or extending the project. It describes
version v7.1, where the interface is written in HTML, CSS and JavaScript and shown in a
pywebview window, while the Python package `backend/` keeps all download and recording
logic.

---

## Overview

```
+---------------------------------+        +-------------------------------+
| frontend/  (HTML, CSS, JS)      |        | Python                        |
|  views, components, state       | -----> | api.py      window.pywebview  |
|  i18n, settings schema          |  calls |             .api methods      |
|                                 | <----- | events.py   evaluate_js       |
|  window.__bridge.emit(...)      | events | services.py per-service logic |
+---------------------------------+        | downloader.py yt-dlp, Spotify |
        rendered by WebView2               | record.py   Spotify recording |
                                           +-------------------------------+
                                           (all modules in backend/)
```

The page calls methods of the Python `Api` object. Every call returns
`{"ok": true, "data": ...}` or `{"ok": false, "error": ..., "title": ..., "kind": ...}`.
Python pushes progress, status and log events the other way through
`window.__bridge.emit(name, payload)`.

---

## Modules

```
DeuMediaDownloader/
├── main.py                 Entry point, dependency check, creates the pywebview window
├── backend/                Python package with all backend modules
│   ├── api.py              Object exposed to JavaScript (window.pywebview.api)
│   ├── events.py           Pushes events from Python threads to the page
│   ├── services.py         Per-service runtimes: resolve URL, queue tasks, forward updates
│   ├── downloader.py       Spotify API, yt-dlp logic, task managers for all three sources
│   ├── record.py           Spotify recording pipeline: play, record, encode, tag
│   ├── recorder.py         Per-process audio capture (WASAPI process loopback)
│   ├── spotify_session.py  Hidden Spotify player window, login, playback state
│   ├── login_page.py       Page the browser shows after the Spotify login
│   ├── errors.py           Short, translated versions of download errors for the queue
│   ├── converter.py        FFmpeg discovery, metadata and cover embedding via mutagen
│   ├── clipboard.py        Windows clipboard access for the Paste button
│   └── config.py           Version, formats, translations, configuration I/O
├── build.py                Fully automated build: PyInstaller plus Inno Setup
├── installer.iss           Inno Setup script
├── DeuMediaDownloader.spec PyInstaller spec
├── frontend/               The interface (see below)
├── img/                    Windows icon and its SVG source
└── tools/                  Smoke test, mock data generator, icon helpers
```

Inside `backend/` the modules import each other relatively (`from .config import T`);
`main.py`, `tools/` and tests import them as `backend.<module>`.

Dependency direction:

```
main.py -> api.py -> services.py -> downloader.py -> converter.py
              |            |      \-> record.py -> recorder.py
              |            |              \-> spotify_session.py -> login_page.py
              |            |              |               |
              +------------+--------------+---------------+---> config.py
              +---> events.py
```

`config.py` has no internal project dependencies and is therefore the bottom layer.

---

## main.py

1. **Dependency check**: uses `importlib.util.find_spec` to verify that `webview`,
   `spotipy`, `yt_dlp`, `mutagen` and `requests` are available. If something is missing, a
   message box shows the matching `pip install` command. The check is skipped when
   `sys.frozen` is set, that is, inside the compiled EXE.
2. **FFmpeg check**: the result is passed on as `ffmpeg_ok`.
3. **Window**: `create_app()` builds the `Emitter`, the `Api` and a frameless pywebview
   window (720 by 330 pixels for the launcher). Rounded corners on Windows 11 are requested
   through `DwmSetWindowAttribute`.
4. `webview.start(http_server=True)` serves the `frontend/` folder over a local HTTP
   server, which the JavaScript ES modules need. WebView2 runs with pywebview's default
   private (temporary) profile on purpose: a persistent profile would keep an HTTP cache of
   the app's own files across runs, so an update could show the old interface.
5. `WEBVIEW2_ADDITIONAL_BROWSER_ARGUMENTS` gets `--autoplay-policy=no-user-gesture-required`,
   because the hidden Spotify player has no user click that would allow audio.

---

## api.py

The class `Api` is the only thing the page can call. All internal attributes are private
so pywebview does not expose them. The `_safe` decorator turns every result or exception
into the `{ok, data}` or `{ok: false, error}` envelope.

| Group | Methods |
|---|---|
| Startup | `bootstrap` (strings, config, format lists, running tasks) |
| Configuration | `save_config`, `save_settings` |
| Downloads | `submit`, `pause_task`, `resume_task`, `cancel_task`, `clear_done` |
| System | `pick_folder`, `pick_file`, `paste`, `open_folder`, `open_url` |
| Window | `minimize`, `toggle_maximize`, `get_rect`, `resize_to`, `close`, `set_view`, `save_geometry` |
| Spotify recording | `record_status`, `record_login`, `record_cancel_login`, `record_logout` |
| Cleanup | `clear_data`, `uninstall_ffmpeg`, `uninstall_app` |

Because the window is frameless, resizing is done by JavaScript edge handles that call
`get_rect` and `resize_to`. Window sizes are `LAUNCHER_SIZE` (720 by 330), `TOOL_DEFAULT_SIZE`
(820 by 720) and `TOOL_MIN_SIZE` (700 by 600); positions are stored under `sp_win_geo`,
`yt_win_geo`, `tt_win_geo` and `launcher_pos`.

---

## events.py

`Emitter.emit(name, payload)` serializes the payload and runs
`window.__bridge.emit(...)` with `evaluate_js`. Progress events are throttled to about ten
per second per task so a fast download does not flood the page. Events that arrive before
the page has started listening are buffered.

Events used by the page: `task_added`, `task_status`, `task_progress`, `log`,
`resolve_done`, `resolve_error`.

---

## services.py

A `ServiceSpec` describes one downloader (Spotify, YouTube, TikTok): its configuration key
prefix, how to resolve a URL into entries, how to build a task and how to name it in the
queue. A `ServiceRuntime` runs the spec:

- `submit()` validates the input and resolves the URL in a background thread, creates one
  task per entry and hands it to the manager.
- Task callbacks are forwarded as events. `serialize_task()` builds the payload the queue
  shows: id, name, format, file extension, status, label, progress and error.
- `pause()`, `resume()` and `cancel()` set the task's `stop` flag and re-queue or finish
  it, see below.
- When everything is finished and "Open Folder When Done" is on, the output folder opens.
- For a failed task the full error goes to the log, to the tooltip and to stderr; the
  queue label uses `errors.short_error()`.

---

## downloader.py

The core. Three parallel and deliberately separate paths for Spotify, YouTube and TikTok.

### Shared building blocks

| Element | Purpose |
|---|---|
| `DownloadStatus` | Enum: QUEUED, SEARCHING, DOWNLOADING, CONVERTING, EMBEDDING, DONE, ERROR, PAUSED, CANCELLED |
| `_sanitize()` | Windows-safe filenames, pipe and colon become Unicode lookalikes |
| `_apply_template()` | Applies the naming scheme, removes empty brackets and separators |
| `_ffmpeg_opts()` | Sets `ffmpeg_location` for yt-dlp when FFmpeg was found |
| `_RATE_MAP` | Maps the limit labels (1M, 5M, 10M, 50M) to byte values |
| `_audio_postprocessor()` | Builds the yt-dlp postprocessor for an audio format: `FFmpegExtractAudio` (codec `vorbis` for OGG) or `FFmpegVideoConvertor` for AIFF |
| `_merge_opts()` | Sets `merge_output_format` so a video ends up in the container that was picked |
| `_THUMBNAIL_EMBED_EXTS` | Extensions yt-dlp's `EmbedThumbnail` postprocessor supports; embedding is skipped otherwise instead of raising (WAV and AIFF are the practical cases) |
| `_tiktok_cookie_opts()` | Builds the yt-dlp `cookiefile`/`cookiesfrombrowser` option from `tt_cookies_file` / `tt_cookies_browser`; the file takes priority when both are set |
| `_friendly_tiktok_error()` | Rewrites known raw yt-dlp error strings (DPAPI decrypt failure, browser cookie database not found) into translated, actionable messages via `T()` |

### Task data classes

| Class | Fields (excerpt) |
|---|---|
| `TrackInfo` | `track_id`, `title`, `artist`, `album`, `cover_url`, `duration_ms`, `year` |
| `DownloadTask` | `task_id`, `track`, `output_dir`, `format_name`, `status`, `progress`, `stop`, `run_id`, callbacks |
| `YouTubeTask` | `task_id`, `url`, `title`, `output_dir`, `format_name`, `status`, `progress`, `stop`, `run_id`, callbacks |
| `TikTokTask` | same as `YouTubeTask` |

Every task carries three optional callbacks: `on_progress`, `on_status` and `on_done`.
`services.py` hooks into them and forwards the calls as events.

### The manager

All three managers (`SpotifyDownloadManager`, `YouTubeDownloadManager`,
`TikTokDownloadManager`) derive from `_TaskManager`:

```python
class _TaskManager:
    def __init__(self, max_workers=2, ffmpeg_ok=True): ...
    def submit(self, task): ...       # bumps task.run_id and queues (task, run_id)
    def _dispatch_loop(self): ...     # waits for a free slot, starts one thread per task
    def _run(self, task): ...         # implemented by the subclass
```

A dispatcher thread pulls tasks from a queue and starts one daemon thread per task as soon
as a slot frees up. A counter under a lock caps the concurrency, the wait loop polls every
200 milliseconds. Every `submit` gets a new `run_id`, so an older queue entry of the same
task (for example from before a pause) is recognized as stale and skipped, as is an entry
of a task that was paused or cancelled while it waited.

### Pause, resume and cancel

The user action sets `task.stop` to `"pause"` or `"cancel"`. The yt-dlp progress hook
calls `_check_stop()`, which raises `TaskInterrupted` (a subclass of yt-dlp's
`DownloadCancelled`, so yt-dlp aborts at once without trying other formats).

| Action | Effect |
|---|---|
| Pause | The task keeps its work folder with the `.part` file and its progress. It shows "Paused" |
| Resume | The task is queued again and yt-dlp continues from the `.part` file. If YouTube answers HTTP 416, `_run_ydl` deletes the partial files and starts over once |
| Cancel | The work folder is deleted, the entry shows "Cancelled" |

Pause and cancel are available while a task is queued, searching or downloading. While
FFmpeg converts or tags the file, the buttons are disabled.

### Work folder

Every download writes into its own hidden folder next to the output folder, named
`.dmd-<first 8 characters of the task id>`. `_publish_result()` moves the finished file
into the output folder and removes the work folder; `remove_partial_files()` removes it
after a cancel or an error. Without this, the same song queued in two formats at the same
time would share one temporary file (`Song.webm`) and one of the tasks would fail with
`WinError 32`.

### Spotify path

`SpotifyClient` wraps spotipy. Worth noting:

- The OAuth token cache path is suffixed with the Client ID
  (`.spotify_token_cache_<client_id>`). A refresh token is only valid for the client it was
  issued to; reusing a cache across a Client ID change made Spotify reject the refresh with
  `invalid_client`. Scoping the file name means a credential change can never hit a stale
  cache again, it just starts a fresh login.
- `parse_url()` recognizes six patterns: the three web URLs for track, playlist and album
  plus the corresponding `spotify:` URIs.
- `get_playlist_tracks()` pages through with `sp.next()` until the end and skips podcast
  episodes as well as entries without an ID. On a 403 (Spotify rejects reading tracks of a
  playlist the authenticated user doesn't own for apps without Extended Quota Mode) it
  falls back to `_get_playlist_tracks_via_embed()`, which scrapes the playlist's public
  embed page (`open.spotify.com/embed/playlist/<id>`) for the `__NEXT_DATA__` track list
  and then fetches each track's full metadata individually via `sp.track()` - the batch
  `sp.tracks()` endpoint is blocked by the same restriction, only the singular one isn't.
  The embed page caps out at roughly 100 tracks, which the fallback inherits as a limit.
- `get_album_tracks()` fetches cover art and year once from the album and attaches them to
  every track, because `album_tracks()` does not include those fields.

`_find_best_youtube_match()` is the heart of match quality. It tries the queries from
`_search_queries()` in order: first `Artist - Title` with all artists, then each artist
alone (YouTube often finds nothing for a joined string such as `HARDX, NX!ZE - ELECTROSOULS`).
For every query it takes the top five results and `_pick_by_duration()` returns the one
with the smallest difference from the Spotify duration. If no query finds anything, a
`LookupError` ("No YouTube match found for: ...") is raised instead of handing yt-dlp an
empty search.

### Progress model

All three paths use the same split:

| Phase | Share |
|---|---|
| Download | 0 to 80 percent |
| Conversion | 85 percent |
| Metadata | 90 percent |
| Done | 100 percent |

The download share comes from the yt-dlp progress hook, the rest is set at the phase
transitions.

### Error handling

Every `download_*` function wraps the whole flow in a `try/except`. On failure the work
folder is removed, the status is set to `ERROR`, the message is stored in `error_msg`, and
`on_done` is still called so the UI does not treat the entry as hanging. An error in one
task does not affect other tasks.

If the expected target file is not in the work folder after the download, the biggest file
that is not a leftover (`.part`, thumbnail) is taken instead. Only when there is none does
the task fail with "Downloaded file not found."

---

## Spotify recording

Four modules implement [[Spotify Recording|Spotify-Recording]]. `services.py` registers it as
a fourth service, `spotify_record`, which shares the Spotify view (the switch in the view
picks which service a submit goes to). Its `ServiceSpec` has `can_pause=False` and a
`precheck` that stops a submit early when the user is not logged in or Spotify reports a free account.

### spotify_session.py

`SpotifySession` owns the hidden player window and the login.

- **Login**: `login()` starts a small HTTP server on `127.0.0.1:8888`, opens Spotify's
  authorize URL in the default browser and waits for the redirect to `/callback`. The code
  is exchanged by spotipy's `SpotifyOAuth`; the token is cached in
  `.spotify_record_token_<client_id>`, independent of the browser. `cancel_login()` ends the
  wait. `status()` returns name and Premium flag (`/v1/me`); the flag is `None` when Spotify
  does not report the kind of account.
- **Player**: `ensure_ready()` opens `frontend/recorder.html` in a pywebview window. Spotify's
  SDK only plays in a *visible* page, so the window is shown but made fully transparent,
  click-through, without taskbar button and without taking the focus (layered window with
  alpha 0, `WS_EX_TOOLWINDOW`, `WS_EX_NOACTIVATE`, `SW_SHOWNOACTIVATE`).
- **Playback**: `play(track_id)` sets the player volume to `RECORD_VOLUME` (0.001) and starts
  the track on the SDK device through the Web API. The page reports the player state; the
  session derives `played` and `ended` from it (pause at the end, player inactive, or a
  different track).

### recorder.py

`ProcessRecorder` captures the audio of one process tree with WASAPI process loopback (the
`proc-tap` package) into a raw float32 file and tracks the peak level. `find_browser_pid()`
finds the WebView2 browser process by the user data folder pywebview started it with.

### record.py

`record_spotify_track()` is the worker of `SpotifyRecordManager` (one recording at a time).
It records until the track ends (with fallbacks for a position that stops at the end), then
hands the rest to a background thread so the next track can start: FFmpeg amplifies the
capture to a peak of about -1.5 dBFS, cuts the silence before the first sound and after the
track, adds one second of silence at both ends and encodes to the chosen format; mutagen
writes the tags.

### login_page.py

Renders the self-contained page the browser shows after the login (success or "Login
cancelled"), in the app's colours.

---

## errors.py

`short_error(message)` turns a raw error into a few translated words for the queue, for
example "Video unavailable", "HTTP error 403", "File in use" or "Cannot write file". The
rules are regular expressions checked in a fixed order (a private video is checked before
"sign in", because YouTube's private-video text contains both). Unknown errors fall back to
the first line without yt-dlp's `ERROR: [youtube] id:` prefix, cut at 45 characters. The
complete message always stays in the log.

---

## converter.py

Two areas of responsibility.

**Finding FFmpeg**: `find_ffmpeg()` searches the `PATH`, the winget package directory and
three common installation paths. It returns the full path to `ffmpeg.exe` or `None`.

**Writing metadata**: `embed_metadata()` dispatches by file extension to six specialized
functions for MP3, FLAC, OGG, M4A, WAV and AIFF. The format differences are substantial,
ID3 frames versus Vorbis comments versus iTunes atoms, hence the separate implementations.
`fetch_cover()` downloads the cover image via `requests` with a 10 second timeout and
returns `None` on any error.

---

## config.py

Pure data layer without much logic:

| Area | Contents |
|---|---|
| `APP_VERSION` | The single place for the version number |
| `_AUDIO_SPEC`, `_VIDEO_SPEC` | Two small tables the format lists are generated from |
| `AUDIO_FORMATS`, `VIDEO_FORMATS` | One flat entry per combination (`"MP3 (320 kbps)"`) including yt-dlp selectors; these names are what is stored in the configuration |
| `AUDIO_GROUPS`, `VIDEO_GROUPS` | The same data grouped by format for the two dropdowns |
| `STRINGS` | Translations for `en` and `de` |
| `WIKI_PAGES` | Links to the tutorial pages in this wiki |
| `DEFAULT_CONFIG` | Defaults for every key |
| `load_config()`, `save_config()` | JSON I/O with a merge over the defaults |
| `T(key)` | Translation function with a fallback to English |

A new quality step is one number in a spec table. A new configuration key is only ever
added to `DEFAULT_CONFIG`, the merge in `load_config()` handles migration of existing
installations by itself.

---

## frontend/

Vanilla ES modules, no framework and no build step.

| File or folder | Purpose |
|---|---|
| `index.html`, `css/` | Page shell and styles (`base.css`, `components.css`, `views.css`, `settings.css`, `motion.css`) |
| `css/motion.css`, `js/motion.js` | All animations in one place, plus helpers to replay an animation and to animate an element out before removing it |
| `recorder.html` | Hidden player page for the Spotify recording (Web Playback SDK) |
| `js/main.js` | Entry point: bootstrap, navigation between launcher and downloaders |
| `js/bridge.js` | Calls to the Python `Api` and the incoming event channel |
| `js/mock-bridge.js`, `mock/` | Simulated backend for working on the interface without Python |
| `js/store.js`, `js/state.js` | Small observable state |
| `js/i18n.js` | `T(key)` on the JavaScript side |
| `js/dom.js` | `h()` element builder that only ever sets `textContent`, never `innerHTML` |
| `js/services.js` | Per-service accent colors, icons and config keys |
| `js/settings-schema.js` | Declarative description of the three settings dialogs |
| `js/formats.js` | Logic behind the format and quality dropdowns |
| `js/task-actions.js` | Which pause, resume and cancel buttons a status shows |
| `js/views/` | `launcher.js` and `tool-view.js` (shared by all three downloaders) |
| `js/components/` | Titlebar, dropdown, queue item, log panel, modal, settings dialog, resize handles |
| `tests/` | Unit tests for the pure logic (`node --test`) |

Every text that comes from Python or from a downloaded title is set as a text node, so a
video title can never inject markup.

To work on the interface without Python:

```bash
python -m http.server --directory frontend
```

and open `index.html?mock=1` (add `&lang=de` for German). A simulated backend answers the
API calls.

---

## Tests

```bash
node --test frontend/tests/*.test.mjs     # frontend unit tests
python tools/smoke_test.py                # drive the real window (no downloads)
```

`tools/smoke_test.py` starts the real pywebview window with an isolated configuration and
checks navigation, settings and the format dropdowns through `evaluate_js`.

---

## Adding a new platform

The existing pattern can be reused for a fourth source like this:

1. In `backend/downloader.py`: add `is_x_url()`, `XTask`, `extract_x_entries()`,
   `download_x_task()` and `XDownloadManager` following the TikTok example.
2. In `backend/services.py`: add a `ServiceSpec` and register it in `build_runtimes()`.
3. In `backend/config.py`: add keys with their own prefix to `DEFAULT_CONFIG` and translations to
   `STRINGS` for both languages.
4. In `frontend/`: add the service to `js/services.js`, its settings to
   `js/settings-schema.js`, a card to `js/views/launcher.js` and an icon to `img/`.

Then run the build process from [[Build and Release|Build-and-Release]].
