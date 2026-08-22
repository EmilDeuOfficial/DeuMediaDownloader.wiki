# Einstellungen

Alle Einstellungen liegen in einer einzigen JSON-Datei:

```
%USERPROFILE%\.spotify_downloader\config.json
```

Daneben liegen in demselben Ordner:

| Datei | Inhalt |
|---|---|
| `config.json` | Alle Einstellungen |
| `language` | `de` oder `en`, wird vom Installer geschrieben |
| `.spotify_token_cache` | OAuth-Token von Spotify |

Beim Laden werden gespeicherte Werte über die Voreinstellungen gelegt. Neue Schlüssel
einer neuen Version erhalten dadurch automatisch ihren Standardwert, ohne dass die
bestehende Konfiguration ungültig wird. Ist die Datei beschädigt, fällt die App auf
die Voreinstellungen zurück, statt abzustürzen.

---

## Allgemein

| Schlüssel | Standard | Bedeutung |
|---|---|---|
| `output_dir` | `%USERPROFILE%\Music\Spotify Downloads` | Zielordner, gilt für alle drei Downloader |
| `launcher_pos` | leer | Gemerkte Position des Launcher-Fensters |

---

## Spotify

| Schlüssel | Standard | Bedeutung |
|---|---|---|
| `spotify_client_id` | leer | Client ID aus dem Spotify-Dashboard |
| `spotify_client_secret` | leer | Client Secret aus dem Spotify-Dashboard |
| `default_format` | `MP3 (256 kbps)` | Zuletzt gewähltes Audioformat |
| `concurrent_downloads` | `2` | Anzahl paralleler Downloads |
| `sp_skip_existing` | `true` | Bereits vorhandene Dateien überspringen |
| `sp_embed_cover` | `true` | Albumcover in die Audiodatei einbetten |
| `sp_normalize` | `false` | `loudnorm`-Filter für gleichmäßige Lautstärke |
| `sp_open_folder` | `true` | Zielordner öffnen, wenn alles fertig ist |
| `sp_filename_template` | `{artist} - {title}` | Namensschema |
| `sp_win_geo` | leer | Fenstergröße und -position |

---

## YouTube

| Schlüssel | Standard | Bedeutung |
|---|---|---|
| `yt_media_type` | `Audio` | Zuletzt gewählter Modus, `Audio` oder `Video` |
| `yt_format_audio` | `MP3 (256 kbps)` | Zuletzt gewähltes Audioformat |
| `yt_format_video` | `MP4 (1080p)` | Zuletzt gewähltes Videoformat |
| `yt_concurrent` | `2` | Anzahl paralleler Downloads |
| `yt_embed_thumbnail` | `true` | Videovorschaubild als Cover einbetten |
| `yt_write_subtitles` | `false` | Untertitel laden und einbetten |
| `yt_subtitle_langs` | `en` | Sprachen, kommagetrennt |
| `yt_sponsorblock` | `false` | Werbe- und Eigenwerbungssegmente entfernen |
| `yt_rate_limit` | leer | `1M`, `5M`, `10M`, `50M` oder leer für kein Limit |
| `yt_open_folder` | `true` | Zielordner öffnen, wenn alles fertig ist |
| `yt_filename_template` | `{title}` | Namensschema |
| `yt_win_geo` | leer | Fenstergröße und -position |

Der Schlüssel `yt_format` existiert noch aus älteren Versionen und wird nicht mehr
ausgewertet.

---

## TikTok

| Schlüssel | Standard | Bedeutung |
|---|---|---|
| `tt_media_type` | `Video` | Zuletzt gewählter Modus, `Audio` oder `Video` |
| `tt_format_audio` | `MP3 (256 kbps)` | Zuletzt gewähltes Audioformat |
| `tt_format_video` | `MP4 (1080p)` | Zuletzt gewähltes Videoformat |
| `tt_concurrent` | `2` | Anzahl paralleler Downloads |
| `tt_embed_thumbnail` | `true` | Videocover als Bild einbetten |
| `tt_rate_limit` | leer | `1M`, `5M`, `10M`, `50M` oder leer für kein Limit |
| `tt_open_folder` | `true` | Zielordner öffnen, wenn alles fertig ist |
| `tt_filename_template` | `{title}` | Namensschema |
| `tt_win_geo` | `820x720` | Fenstergröße und -position |

---

## Sprache

Die Sprache wird nicht in `config.json` gespeichert, sondern in einer eigenen Datei:

```
%USERPROFILE%\.spotify_downloader\language
```

Inhalt ist entweder `de` oder `en`. Der Installer schreibt die Datei anhand der gewählten
Setup-Sprache. Um die Sprache nachträglich zu ändern, genügt es, den Inhalt dieser Datei
zu ersetzen und die App neu zu starten:

```bash
echo de > "%USERPROFILE%\.spotify_downloader\language"
```

Enthält die Datei einen unbekannten Code oder fehlt sie, verwendet die App Englisch.
Fehlt eine einzelne Übersetzung, greift automatisch der englische Text.

---

## Beispieldatei

```json
{
  "spotify_client_id": "abc123...",
  "spotify_client_secret": "def456...",
  "output_dir": "C:\Users\Name\Music\Downloads",
  "default_format": "MP3 (320 kbps)",
  "concurrent_downloads": 3,
  "sp_skip_existing": true,
  "sp_embed_cover": true,
  "sp_normalize": false,
  "sp_open_folder": true,
  "sp_filename_template": "{artist} - {title}",
  "yt_media_type": "Video",
  "yt_format_audio": "MP3 (256 kbps)",
  "yt_format_video": "MP4 (1080p)",
  "yt_concurrent": 2,
  "yt_embed_thumbnail": true,
  "yt_write_subtitles": true,
  "yt_subtitle_langs": "de, en",
  "yt_sponsorblock": true,
  "yt_rate_limit": "10M",
  "yt_open_folder": true,
  "yt_filename_template": "{title}",
  "tt_media_type": "Video",
  "tt_format_video": "MP4 (1080p)",
  "tt_format_audio": "MP3 (256 kbps)",
  "tt_concurrent": 2,
  "tt_embed_thumbnail": true,
  "tt_rate_limit": "",
  "tt_open_folder": true,
  "tt_filename_template": "{title}"
}
```

---

## Zurücksetzen

In den Einstellungen jedes Downloaders gibt es im Abschnitt "Deinstallation & Bereinigung"
den Knopf **Konfigurationsdaten löschen**. Er entfernt den kompletten Ordner
`%USERPROFILE%\.spotify_downloader`, also auch die Zugangsdaten und den Token-Cache.

Alternativ den Ordner von Hand löschen. Beim nächsten Start legt die App ihn mit den
Voreinstellungen neu an.
