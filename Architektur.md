# Architektur

Diese Seite richtet sich an Entwickler, die am Projekt arbeiten oder es erweitern möchten.

---

## Module

```
DeuMediaDownloader/
├── main.py          Einstiegspunkt, Abhängigkeitsprüfung, Launcher-Schleife
├── ui.py            Launcher, drei Downloader-Fenster, Dialoge, Widgets
├── downloader.py    Spotify-API, yt-dlp-Logik, Task-Manager für alle drei Quellen
├── converter.py     FFmpeg-Suche, Metadaten- und Cover-Einbettung via mutagen
├── config.py        Version, Formate, Farben, Übersetzungen, Konfigurations-I/O
├── assets.py        SVG-zu-Icon-Rendering für die Plattform-Logos
├── build.py         Vollautomatischer Build: PyInstaller plus Inno Setup
├── installer.iss    Inno-Setup-Skript
├── img/
│   ├── app.ico      Windows-Icon
│   └── app-icon.svg Quell-Icon
└── tools/
    └── svg_to_ico.py  SVG nach ICO konvertieren
```

Abhängigkeitsrichtung:

```
main.py  ->  ui.py  ->  downloader.py  ->  converter.py
               |             |                  |
               +-------------+------------------+---> config.py
               |
               +---> assets.py
```

`config.py` hat keine projektinternen Abhängigkeiten und ist damit die unterste Schicht.

---

## main.py

Drei Aufgaben:

1. **Abhängigkeitsprüfung**: Prüft per `importlib.util.find_spec`, ob `customtkinter`,
   `spotipy`, `yt_dlp`, `mutagen` und `requests` verfügbar sind. Fehlt etwas, erscheint
   ein Tkinter-Dialog mit dem passenden `pip install`-Befehl. Die Prüfung wird
   übersprungen, wenn `sys.frozen` gesetzt ist, also in der kompilierten EXE.
2. **FFmpeg-Prüfung**: Das Ergebnis wird als `ffmpeg_available` an alle Fenster gereicht.
3. **Launcher-Schleife**:

```python
while True:
    choice = LauncherApp().run()
    if not choice:
        break
    went_back = <PassenderDownloader>(...).run()
    if not went_back:
        break
```

Jeder Downloader gibt zurück, ob er über den Zurück-Pfeil verlassen wurde. Nur dann
erscheint der Launcher erneut.

---

## downloader.py

Der Kern. Drei parallele, absichtlich getrennte Pfade für Spotify, YouTube und TikTok.

### Gemeinsame Bausteine

| Element | Zweck |
|---|---|
| `DownloadStatus` | Enum: QUEUED, SEARCHING, DOWNLOADING, CONVERTING, EMBEDDING, DONE, ERROR |
| `_sanitize()` | Windows-taugliche Dateinamen, Pipe und Doppelpunkt werden zu Unicode-Zwillingen |
| `_apply_template()` | Namensschema anwenden, leere Klammern und Trennzeichen entfernen |
| `_ffmpeg_opts()` | Setzt `ffmpeg_location` für yt-dlp, falls FFmpeg gefunden wurde |
| `_RATE_MAP` | Zuordnung der Limit-Bezeichner (1M, 5M, 10M, 50M) zu Byte-Werten |

### Task-Datenklassen

| Klasse | Felder (Auszug) |
|---|---|
| `TrackInfo` | `track_id`, `title`, `artist`, `album`, `cover_url`, `duration_ms`, `year` |
| `DownloadTask` | `task_id`, `track`, `output_dir`, `format_name`, `status`, `progress`, Callbacks |
| `YouTubeTask` | `task_id`, `url`, `title`, `output_dir`, `format_name`, `status`, `progress`, Callbacks |
| `TikTokTask` | wie `YouTubeTask` |

Jede Task trägt drei optionale Callbacks: `on_progress`, `on_status` und `on_done`.
Die Oberfläche hängt sich dort ein und leitet die Aufrufe über `root.after(0, ...)` in
den Tk-Thread um.

### Der Manager

Alle drei Manager (`SpotifyDownloadManager`, `YouTubeDownloadManager`,
`TikTokDownloadManager`) folgen demselben Muster:

```python
class XDownloadManager:
    def __init__(self, max_workers=2, ffmpeg_ok=True):
        self._pending = queue.Queue()
        threading.Thread(target=self._dispatch_loop, daemon=True).start()

    def submit(self, task):
        self._pending.put(task)

    def _dispatch_loop(self):
        while True:
            task = self._pending.get()
            # warten, bis ein Slot frei ist
            # dann einen eigenen Thread fuer die Task starten
```

Ein Dispatcher-Thread nimmt Tasks aus einer Queue und startet pro Task einen eigenen
Daemon-Thread, sobald ein Slot frei ist. Ein Zähler unter Lock begrenzt die Parallelität,
die Warteschleife pollt alle 200 Millisekunden.

`DownloadManager` ist ein Alias auf `SpotifyDownloadManager` und existiert nur aus
Kompatibilitätsgründen.

### Spotify-Pfad

`SpotifyClient` kapselt spotipy. Bemerkenswert:

- `parse_url()` erkennt sechs Muster: die drei Web-URLs für Track, Playlist und Album
  sowie die entsprechenden `spotify:`-URIs.
- `get_playlist_tracks()` blättert über `sp.next()` bis zum Ende und überspringt
  Podcast-Episoden sowie Einträge ohne ID.
- `get_album_tracks()` holt Cover und Jahr einmal aus dem Album und hängt sie an
  jeden Track, weil `album_tracks()` diese Felder nicht mitliefert.

`_find_best_youtube_match()` ist das Herzstück der Trefferqualität: fünf Suchergebnisse
abfragen, das mit der geringsten Laufzeitabweichung zur Spotify-Laufzeit zurückgeben.
Fehlt die Laufzeit, wird das erste Ergebnis genommen. Liefert die Suche nichts, gibt es
einen Rückfall auf eine einfache Einzelsuche.

### Fortschrittsmodell

Alle drei Pfade verwenden dieselbe Aufteilung:

| Phase | Anteil |
|---|---|
| Download | 0 bis 80 Prozent |
| Konvertierung | 85 Prozent |
| Metadaten | 90 Prozent |
| Fertig | 100 Prozent |

Der Download-Anteil kommt aus dem yt-dlp-Progress-Hook, der Rest wird an den
Phasenübergängen fest gesetzt.

### Fehlerbehandlung

Jede `download_*`-Funktion umschließt den gesamten Ablauf mit einem `try/except`. Im
Fehlerfall wird der Status auf `ERROR` gesetzt, die Meldung in `error_msg` abgelegt und
`on_done` trotzdem aufgerufen, damit die Oberfläche den Eintrag nicht als hängend führt.
Ein Fehler in einer Task beeinflusst andere Tasks nicht.

Findet sich die erwartete Zieldatei nach dem Download nicht, wird per Glob nach dem
Dateinamen mit beliebiger Endung gesucht, bevor ein `FileNotFoundError` ausgelöst wird.
Das fängt Fälle ab, in denen der Postprozessor eine andere Endung erzeugt hat.

---

## ui.py

Mit Abstand die größte Datei. Aufbau:

| Bereich | Klassen |
|---|---|
| Hilfsfunktionen | `_fix_scroll_ghosting`, `_bring_to_front`, `_center_geometry`, `_apply_win11_rounded`, `_apply_taskbar_button` |
| Gemeinsame Widgets | `CustomDropdown` |
| Spotify | `SettingsDialog`, `QueueItemWidget`, `DeuMediaDownloaderApp` |
| YouTube | `YouTubeSettingsDialog`, `YouTubeQueueItemWidget`, `YouTubeDownloaderApp` |
| TikTok | `TikTokSettingsDialog`, `TikTokQueueItemWidget`, `TikTokDownloaderApp` |
| Launcher | `LauncherApp` |

### Rahmenlose Fenster

Alle Fenster nutzen `overrideredirect(True)` und zeichnen ihre Titelleiste selbst.
Daraus folgen mehrere Windows-spezifische Eingriffe über `ctypes`:

- `_apply_win11_rounded()` setzt das DWM-Attribut für die Eckenrundung.
- `_apply_taskbar_button()` sorgt dafür, dass das Fenster trotz `overrideredirect`
  einen Eintrag in der Taskleiste bekommt.
- `_bring_to_front()` holt das Fenster beim Start in den Vordergrund.
- Ziehen, Minimieren und Maximieren sind über eigene Handler auf der Titelleiste gelöst.

Fenster starten mit Alpha 0, werden aufgebaut und erst dann sichtbar geschaltet.
Dadurch entsteht kein sichtbarer Aufbau der Widgets.

### Scroll-Ghosting

`_fix_scroll_ghosting()` behebt ein CustomTkinter-Problem, bei dem beim Scrollen
Widget-Reste stehen bleiben. Die Funktion hängt sich in `yscrollcommand` ein und erzwingt
über `InvalidateRect` und `UpdateWindow` ein Neuzeichnen. Die Historie dieses Fixes
umfasst mehrere Versionen zwischen v1.4.7 und v1.5.3.

### Threading-Regel

Netzwerk- und Dateizugriffe laufen ausnahmslos in Hintergrund-Threads. Jede Rückmeldung
an die Oberfläche geht über `self._root.after(0, lambda: ...)`. Diese Regel gilt
projektweit und darf nicht durchbrochen werden, sonst friert Tk ein oder stürzt ab.

---

## converter.py

Zwei Aufgabenbereiche.

**FFmpeg finden**: `find_ffmpeg()` durchsucht `PATH`, das winget-Paketverzeichnis und
drei übliche Installationspfade. Rückgabe ist der vollständige Pfad zur `ffmpeg.exe`
oder `None`.

**Metadaten schreiben**: `embed_metadata()` verteilt anhand der Dateiendung auf fünf
Spezialfunktionen für MP3, FLAC, OGG, M4A und WAV. Die Formatunterschiede sind erheblich,
etwa ID3-Frames gegenüber Vorbis Comments gegenüber iTunes-Atomen, deshalb die getrennten
Implementierungen. `fetch_cover()` lädt das Coverbild per `requests` mit 10 Sekunden
Timeout und gibt bei jedem Fehler `None` zurück.

---

## config.py

Reine Datenschicht ohne Logik:

| Bereich | Inhalt |
|---|---|
| `APP_VERSION` | Einzige Stelle für die Versionsnummer |
| `AUDIO_FORMATS`, `VIDEO_FORMATS` | Formatdefinitionen inklusive yt-dlp-Selektoren |
| `COLORS` | Farbpalette im GitHub-Dark-Stil mit Spotify-Grün als Akzent |
| `STRINGS` | Übersetzungen für `en` und `de` |
| `DEFAULT_CONFIG` | Voreinstellungen aller Schlüssel |
| `load_config()`, `save_config()` | JSON-I/O mit Merge über die Voreinstellungen |
| `T(key)` | Übersetzungsfunktion mit Rückfall auf Englisch |

Ein neuer Konfigurationsschlüssel wird ausschließlich in `DEFAULT_CONFIG` ergänzt, der
Merge in `load_config()` erledigt die Migration bestehender Installationen von selbst.

---

## assets.py

Rendert `img/app-icon.svg` zur Laufzeit in `CTkImage`-Objekte für die drei
Plattform-Logos. Enthält einen eigenen SVG-Pfad-Parser, der `translate`-Transformationen
auflöst und die Pfadbefehle skaliert, sowie `aggdraw` für kantenglättende Ausgabe.
`warmup_icons()` wird beim Launcher-Start in einem Hintergrund-Thread aufgerufen, damit
die per `lru_cache` zwischengespeicherten Icons beim Öffnen eines Downloaders bereits
vorliegen.

---

## Eine neue Plattform ergänzen

Das bestehende Muster lässt sich für eine vierte Quelle so übernehmen:

1. In `downloader.py`: `is_x_url()`, `XTask`, `extract_x_entries()`,
   `download_x_task()` und `XDownloadManager` nach dem Vorbild von TikTok anlegen.
2. In `config.py`: Schlüssel mit eigenem Präfix in `DEFAULT_CONFIG` ergänzen,
   Übersetzungen in `STRINGS` für beide Sprachen hinzufügen.
3. In `ui.py`: `XQueueItemWidget`, `XSettingsDialog` und `XDownloaderApp` anlegen,
   am einfachsten nach dem Vorbild der TikTok-Varianten.
4. In `assets.py`: Icon-Funktion ergänzen.
5. In `ui.py`: Vierte Karte in `LauncherApp._build_ui()` einhängen.
6. In `main.py`: Neuen Zweig in der Launcher-Schleife ergänzen.

Danach den Build-Prozess aus [[Build und Release|Build-und-Release]] durchlaufen.
