# Formate und Qualität

Alle Formate sind zentral in `config.py` definiert. Diese Seite erklärt, was die einzelnen
Einträge bedeuten und wann welcher sinnvoll ist.

---

## Audioformate

| Auswahl | Endung | Codec | Bitrate | Wann sinnvoll |
|---|---|---|---|---|
| MP3 (128 kbps) | `.mp3` | libmp3lame | 128k | Sprache, Podcasts, wenig Speicher |
| MP3 (192 kbps) | `.mp3` | libmp3lame | 192k | Guter Kompromiss für unterwegs |
| MP3 (256 kbps) | `.mp3` | libmp3lame | 256k | Voreinstellung, für die meisten Fälle passend |
| MP3 (320 kbps) | `.mp3` | libmp3lame | 320k | Maximum für MP3, größte Dateien |
| AAC (256 kbps) | `.m4a` | aac | 256k | Apple-Geräte, iTunes, bessere Qualität als MP3 bei gleicher Bitrate |
| OGG Vorbis (320 kbps) | `.ogg` | libvorbis | 320k | Freies Format, gute Qualität |
| WAV (Lossless) | `.wav` | pcm_s16le | unkomprimiert | Weiterverarbeitung in Schnitt- und DAW-Software |

---

## Videoformate

| Auswahl | Endung | Auflösung | Bemerkung |
|---|---|---|---|
| MP4 (1080p) | `.mp4` | bis 1080p | Voreinstellung, überall abspielbar |
| MP4 (720p) | `.mp4` | bis 720p | Halbe Dateigröße gegenüber 1080p |
| MP4 (480p) | `.mp4` | bis 480p | Für kleine Bildschirme und knappen Speicher |
| MP4 (360p) | `.mp4` | bis 360p | Kleinste Variante |
| MKV (Best) | `.mkv` | maximal verfügbar | Beste Spuren, auch 1440p und 2160p |
| WebM (Best) | `.webm` | maximal verfügbar | VP9 und Opus, kleiner bei gleicher Qualität |

Die Auflösungsangaben sind Obergrenzen. Existiert die gewünschte Stufe nicht, greift
automatisch die nächstbeste.

---

## Warum es kein FLAC gibt

Der Spotify-Downloader bezieht die Audiodaten aus YouTube Music. Das ist eine
verlustbehaftete Quelle mit maximal etwa 256 kbps in AAC oder Opus. Eine Umwandlung nach
FLAC würde diese verlorene Information nicht zurückholen, sondern lediglich ein
verlustbehaftetes Signal verlustfrei verpacken. Das Ergebnis wäre drei- bis viermal so groß
wie die Quelle und klanglich identisch zu einer guten MP3-Datei.

Der Kommentar in `config.py` sagt dazu:

> Source is YouTube Music (max ~256 kbps AAC/Opus), lossless formats are intentionally excluded

WAV ist aus demselben Grund kein Qualitätsgewinn, steht aber zur Verfügung, weil manche
Programme WAV als Eingabeformat verlangen.

---

## Was passiert technisch

### Audio

1. yt-dlp lädt mit dem Selektor `bestaudio/best`, also die beste verfügbare Tonspur.
2. Der Postprozessor `FFmpegExtractAudio` wandelt in den Zielcodec.
3. `preferredquality` setzt die Zielbitrate. Bei WAV entfällt der Wert, weil PCM
   keine Bitrate im üblichen Sinn hat.
4. Optional folgen weitere Postprozessoren: `EmbedThumbnail`, `FFmpegEmbedSubtitle`,
   `SponsorBlock` plus `ModifyChapters`.
5. Beim Spotify-Downloader schreibt anschließend mutagen die Tags aus der Spotify-API.

Ohne FFmpeg entfällt Schritt 2 und die Datei bleibt im Quellformat.

### Video

yt-dlp lädt Video- und Audiospur getrennt in der bestmöglichen passenden Fassung und
FFmpeg mischt sie in den Zielcontainer. Es findet keine Neucodierung statt, die Spuren
werden nur umgepackt. Deshalb geht der Video-Download in der Regel deutlich schneller
als die Audio-Konvertierung.

---

## Metadaten je Format

`converter.embed_metadata()` wählt anhand der Dateiendung den passenden Tagger:

| Endung | Bibliothek | Tag-System | Cover |
|---|---|---|---|
| `.mp3` | `mutagen.id3` | ID3v2.3 (TIT2, TPE1, TALB, TDRC) | APIC-Frame |
| `.flac` | `mutagen.flac` | Vorbis Comments | FLAC Picture |
| `.ogg` | `mutagen.oggvorbis` | Vorbis Comments | Base64-kodierter `metadata_block_picture` |
| `.m4a` | `mutagen.mp4` | iTunes-Atome (`©nam`, `©ART`, `©alb`, `©day`) | `covr` |
| `.wav` | `mutagen.wave` | ID3 im WAV-Container | APIC-Frame |

Alle Cover werden als JPEG eingebettet. Schlägt das Einbetten fehl, bleibt die Datei
erhalten und der Download gilt trotzdem als erfolgreich, der Fehler wird stillschweigend
übergangen.

---

## Empfehlungen

| Anwendungsfall | Empfehlung |
|---|---|
| Musik für Handy und Auto | MP3 (256 kbps) |
| Musiksammlung am Rechner | MP3 (320 kbps) oder AAC (256 kbps) |
| iPhone, iPad, Apple Music | AAC (256 kbps) |
| Podcasts und Hörbücher | MP3 (128 kbps) |
| Schnitt, DAW, Sampling | WAV (Lossless) |
| Video zum Archivieren | MKV (Best) |
| Video zum Weitergeben | MP4 (1080p) |
| Video für knappen Speicher | MP4 (480p) |
