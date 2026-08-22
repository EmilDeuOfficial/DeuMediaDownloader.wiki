# YouTube-Downloader

Lädt Einzelvideos und komplette Playlisten, wahlweise als Audio oder als Video.
Keine Zugangsdaten nötig, der Downloader ist sofort einsatzbereit.

---

## Oberfläche

Gegenüber dem Spotify-Fenster gibt es eine zusätzliche Zeile mit einem Umschalter:

```
Typ  [ ♪ Audio ][ ▶ Video ]     Format [MP3 (256 kbps)]
Speichern in [...................] [Durchsuchen]      [Herunterladen]
```

Der Umschalter bestimmt, welche Formatliste im Dropdown erscheint. Beide Zustände merken
sich getrennt das zuletzt gewählte Format (`yt_format_audio` und `yt_format_video`), sodass
ein Wechsel zwischen Audio und Video die jeweilige Auswahl nicht verliert.

Fenstergröße und -position werden in `yt_win_geo` gespeichert.

---

## Unterstützte URLs

| Typ | Beispiel | Verhalten |
|---|---|---|
| Einzelvideo | `https://www.youtube.com/watch?v=ID` | Ein Eintrag |
| Kurzlink | `https://youtu.be/ID` | Ein Eintrag |
| Playlist | `https://www.youtube.com/playlist?list=ID` | Alle Videos werden eingereiht |
| Video in Playlist | `.../watch?v=ID&list=...` | Nur das eine Video |

Der letzte Fall ist bewusst so gelöst: Enthält die URL sowohl `watch?v=` als auch `list=`,
entfernt die App die Parameter `list` und `index` und lädt ausschließlich das gemeinte Video.
Wer die ganze Playlist möchte, verwendet die reine `playlist?list=`-URL.

---

## Audio-Modus

Es wird `bestaudio/best` geladen und anschließend per FFmpeg in das gewählte Format
umgewandelt. Zur Auswahl stehen MP3 in vier Bitraten, AAC, OGG Vorbis und WAV,
siehe [[Formate und Qualität|Formate-und-Qualitaet]].

Ist "Thumbnail einbetten" aktiv, wird das Videovorschaubild geladen und als Cover in die
Audiodatei geschrieben.

---

## Video-Modus

| Format | Auflösung | yt-dlp-Selektor (verkürzt) |
|---|---|---|
| MP4 (1080p) | bis 1080p | `bestvideo[height<=1080][ext=mp4]+bestaudio[ext=m4a]` |
| MP4 (720p) | bis 720p | `bestvideo[height<=720][ext=mp4]+bestaudio[ext=m4a]` |
| MP4 (480p) | bis 480p | `bestvideo[height<=480][ext=mp4]+bestaudio[ext=m4a]` |
| MP4 (360p) | bis 360p | `bestvideo[height<=360][ext=mp4]+bestaudio[ext=m4a]` |
| MKV (Best) | maximal verfügbar | `bestvideo+bestaudio/best` |
| WebM (Best) | maximal verfügbar | `bestvideo[ext=webm]+bestaudio[ext=webm]` |

Die Angaben sind Obergrenzen. Bietet ein Video nur 720p an, liefert auch die
1080p-Auswahl 720p. Jeder Selektor hat eine Rückfallkette, falls die bevorzugte
Kombination nicht existiert.

**MKV (Best)** nimmt schlicht das beste verfügbare Video plus die beste Tonspur,
also gegebenenfalls auch 1440p oder 2160p.

---

## Zusatzfunktionen

### SponsorBlock

Ist die Option aktiv, werden Segmente dieser Kategorien automatisch entfernt:

| Kategorie | Was das ist |
|---|---|
| `sponsor` | Bezahlte Werbung |
| `selfpromo` | Eigenwerbung des Kanals |
| `interaction` | Aufrufe zu Abo, Like und Glocke |
| `intro` | Intro-Animation ohne Inhalt |
| `outro` | Abspann und Endcards |

Die Daten stammen aus der SponsorBlock-Community-Datenbank. Für Videos ohne Einträge
passiert nichts. Technisch werden die Postprozessoren `SponsorBlock` und `ModifyChapters`
eingesetzt, die Segmente werden also wirklich aus der Datei geschnitten.

### Untertitel

Ist "Untertitel herunterladen & einbetten" aktiv, lädt yt-dlp die Untertitel in den unter
"Sprachen" angegebenen Sprachen und bettet sie über `FFmpegEmbedSubtitle` in die Datei ein.
Das Sprachfeld akzeptiert eine kommagetrennte Liste, zum Beispiel `de, en`. Ist die Option
aus, ist das Feld ausgegraut.

Der Einbettungsschritt braucht FFmpeg. Bei Audioformaten ist Untertitel-Einbettung nur
begrenzt sinnvoll, die Option zielt auf den Video-Modus.

### Geschwindigkeitsbegrenzung

| Auswahl | Wert |
|---|---|
| Kein Limit | keine Drosselung |
| 1 MB/s | 1.048.576 Byte pro Sekunde |
| 5 MB/s | 5.242.880 Byte pro Sekunde |
| 10 MB/s | 10.485.760 Byte pro Sekunde |
| 50 MB/s | 52.428.800 Byte pro Sekunde |

Nützlich, wenn parallel gearbeitet oder gestreamt wird und der Download nicht die ganze
Leitung belegen soll. Das Limit gilt pro Download, bei zwei parallelen Downloads also
doppelt.

---

## Einstellungen des YouTube-Downloaders

| Abschnitt | Option | Voreinstellung |
|---|---|---|
| Downloads | Parallele Downloads | 2 |
| Dateiname | Namensschema | `{title}` |
| Medienverarbeitung | Thumbnail einbetten | an |
| Medienverarbeitung | Werbung überspringen (SponsorBlock) | aus |
| Untertitel | Untertitel herunterladen & einbetten | aus |
| Untertitel | Sprachen | `en` |
| Netzwerk | Geschwindigkeitsbegrenzung | Kein Limit |
| Netzwerk | Ordner nach Fertigstellung öffnen | an |

Dazu der Abschnitt "Deinstallation & Bereinigung", identisch zum Spotify-Fenster.

---

## Besonderheiten

- **Übersprungene Dateien**: Existiert die Zieldatei bereits, wird der Eintrag sofort als
  fertig markiert. Anders als bei Spotify ist das hier nicht abschaltbar.
- **Playlist-Auflösung**: Playlisten werden flach ausgelesen (`extract_flat`), das geht
  schnell auch bei mehreren hundert Videos. Die vollständigen Informationen holt yt-dlp
  erst beim eigentlichen Download.
- **Künstlererkennung**: Enthält der Videotitel ein `" - "`, wird der Teil davor als
  Künstler und der Teil dahinter als Titel behandelt. Das macht Schemata wie
  `{artist} - {title}` auch bei YouTube nutzbar.
