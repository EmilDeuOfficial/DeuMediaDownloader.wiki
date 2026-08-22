# Dateinamen-Templates

Jeder Downloader hat ein eigenes Namensschema. Es wird in den jeweiligen Einstellungen
im Abschnitt "Dateiname" gesetzt.

---

## Verfügbare Schemata

### Spotify

| Schema | Beispielergebnis |
|---|---|
| `{artist} - {title}` | `Daft Punk - Get Lucky.mp3` |
| `{title} - {artist}` | `Get Lucky - Daft Punk.mp3` |
| `{title}` | `Get Lucky.mp3` |
| `{artist} - {title} ({year})` | `Daft Punk - Get Lucky (2013).mp3` |
| `{title} [{album}]` | `Get Lucky [Random Access Memories].mp3` |

Voreinstellung: `{artist} - {title}`

### YouTube und TikTok

| Schema | Beispielergebnis |
|---|---|
| `{title}` | `Mein Videotitel.mp4` |
| `{artist} - {title}` | `Kanalname - Mein Videotitel.mp4` |
| `{title} - {artist}` | `Mein Videotitel - Kanalname.mp4` |

Voreinstellung jeweils: `{title}`

---

## Platzhalter

| Platzhalter | Spotify | YouTube und TikTok |
|---|---|---|
| `{artist}` | Alle Künstler des Tracks, kommagetrennt | Teil vor dem ersten `" - "` im Titel |
| `{title}` | Titel des Tracks | Teil nach dem ersten `" - "`, sonst der ganze Titel |
| `{album}` | Albumname | leer |
| `{year}` | Erscheinungsjahr, vierstellig | leer |

Bei YouTube und TikTok gibt es keine echten Metadatenfelder für Künstler und Album. Die App
zerlegt deshalb den Videotitel am ersten `" - "`. Aus `Rick Astley - Never Gonna Give You Up`
wird `{artist}` gleich `Rick Astley` und `{title}` gleich `Never Gonna Give You Up`. Fehlt
das Trennzeichen, bleibt `{artist}` leer und der gesamte Titel landet in `{title}`.

Bei TikTok wird der Uploadername vorangestellt, sofern bekannt, sodass `{artist}` dort in
der Regel den Kanalnamen enthält.

---

## Aufräumen leerer Platzhalter

Sind Felder leer, entstehen sonst hässliche Reste. Die App bereinigt das automatisch:

| Fall | Ergebnis |
|---|---|
| Leeres `()`-Paar | Wird entfernt |
| Leeres `[]`-Paar | Wird entfernt |
| Doppelte Leerzeichen | Werden zu einem zusammengezogen |
| Führende und schließende `-`, `_` und Leerzeichen | Werden abgeschnitten |

Beispiel: `{artist} - {title} ({year})` ergibt bei einem YouTube-Video ohne erkennbaren
Künstler und ohne Jahr nicht ` -  Titel ()`, sondern schlicht `Titel`.

Enthält ein Schema einen unbekannten Platzhalter, greift eine Rückfallebene und es wird
nur der Titel verwendet. Bleibt danach nichts übrig, heißt die Datei `track`.

---

## Zeichenbehandlung unter Windows

Windows verbietet in Dateinamen `\ / : * ? " < > |`. Die App geht damit unterschiedlich um:

| Zeichen | Behandlung | Grund |
|---|---|---|
| `\ / * ? " < >` | Werden ersatzlos entfernt | Kein sinnvoller Ersatz vorhanden |
| `\|` | Wird zu `｜` (U+FF5C) | Optisch identisch, aber erlaubt |
| `:` | Wird zu `꞉` (U+A789) | Optisch identisch, aber erlaubt |

Dadurch bleibt bei Titeln wie `Song: The Sequel` oder `A \| B` die Lesbarkeit erhalten,
statt dass Zeichen einfach verschwinden. Diese Behandlung kam mit Version 1.5.3.

Anschließend werden mehrfache Leerzeichen zusammengezogen und der Name getrimmt.

---

## Kollisionen

Die App hängt keine laufende Nummer an. Zwei unterschiedliche Titel, die nach der
Bereinigung denselben Namen ergeben, würden dieselbe Datei betreffen.

- Beim Spotify-Downloader greift dann "Vorhandene Dateien überspringen", falls aktiv,
  und der zweite Titel wird übersprungen.
- Bei YouTube und TikTok wird eine bereits vorhandene Zieldatei immer übersprungen.

Wer Namenskollisionen vermeiden möchte, wählt ein Schema mit mehr Unterscheidungsmerkmalen,
also zum Beispiel `{artist} - {title} ({year})` statt `{title}`.

---

## Wo das gespeichert wird

| Schlüssel in der Konfiguration | Downloader |
|---|---|
| `sp_filename_template` | Spotify |
| `yt_filename_template` | YouTube |
| `tt_filename_template` | TikTok |

Siehe [[Einstellungen]].
