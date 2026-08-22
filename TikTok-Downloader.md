# TikTok-Downloader

Lädt einzelne TikTok-Videos sowie ganze Profile, Hashtags und Sounds. Wahlweise als
Video oder nur als Tonspur. Keine Zugangsdaten nötig.

---

## Oberfläche

Aufbau wie beim [[YouTube Downloader|YouTube-Downloader]], mit dem Umschalter
zwischen Audio und Video. Voreinstellung ist hier allerdings **Video**, weil TikTok
in erster Linie eine Videoplattform ist.

Akzentfarbe ist das TikTok-Pink `#EE1D52`. Fenstergeometrie in `tt_win_geo`,
Voreinstellung 820 mal 720 Pixel.

---

## Unterstützte URLs

| Typ | Beispiel | Ergebnis |
|---|---|---|
| Einzelvideo | `https://www.tiktok.com/@name/video/1234567890` | Ein Eintrag |
| Profil | `https://www.tiktok.com/@name` | Alle Videos des Profils |
| Hashtag | `https://www.tiktok.com/tag/beispiel` | Videos zum Hashtag |
| Sound | `https://www.tiktok.com/music/titel-1234567890` | Videos mit diesem Sound |

Die Unterscheidung passiert so: Enthält die URL `/tag/`, `/music/` oder ein `/@` ohne
`/video/`, wird sie als Sammlung behandelt und flach ausgelesen. Alles andere ist ein
Einzelvideo.

> Profile, Hashtags und Sounds können sehr viele Einträge liefern. Vor dem Start
> prüfen, wie viele Videos in der Warteschlange landen.

---

## Titelerkennung

TikTok liefert oft keinen brauchbaren Titel, sondern Platzhalter wie `TikTok video #1234567890`
oder schlicht die Video-ID. Die App baut deshalb selbst einen sinnvollen Namen:

1. Die Videobeschreibung, gekürzt auf 80 Zeichen, sofern sie kein Platzhalter ist
2. Andernfalls das Titelfeld, ebenfalls auf 80 Zeichen gekürzt und ebenfalls nur,
   wenn es kein Platzhalter ist
3. Andernfalls das Uploaddatum im Format `JJJJ-MM-TT`
4. Als letzte Rückfallebene die ersten 20 Zeichen der Video-ID

Ist ein Uploader bekannt, wird ihm der Text als `Uploader - Text` vorangestellt. Genau
dieses `" - "` nutzt das Namensschema anschließend, um Künstler und Titel zu trennen,
siehe [[Dateinamen-Templates]].

---

## Video-Modus

Dieselben Formate wie beim YouTube-Downloader: MP4 in 1080p, 720p, 480p und 360p sowie
MKV (Best) und WebM (Best).

TikTok liefert Videos in der Regel als MP4 mit H.264 und einer Höhe von 1024 bis 1080
Pixeln im Hochformat. Die Auflösungsstufen wirken deshalb als Obergrenze: Wer 360p wählt,
bekommt eine kleinere Datei, wer 1080p wählt, bekommt schlicht die beste verfügbare Fassung.

Wasserzeichen hängen davon ab, was die Plattform ausliefert. Die App entfernt keine
Wasserzeichen.

---

## Audio-Modus

Extrahiert die Tonspur und wandelt sie in das gewählte Audioformat. Praktisch, um einen
Sound aus einem Video zu sichern.

Ist "Thumbnail einbetten" aktiv, wird das Videocover als Bild in die Audiodatei geschrieben.

Da TikTok-Ton meist verlustbehaftet und niedrig aufgelöst vorliegt, ist eine hohe Zielbitrate
hier wenig sinnvoll. `MP3 (192 kbps)` oder `MP3 (256 kbps)` reichen aus.

---

## Einstellungen des TikTok-Downloaders

| Abschnitt | Option | Voreinstellung |
|---|---|---|
| Downloads | Parallele Downloads | 2 |
| Dateiname | Namensschema | `{title}` |
| Medienverarbeitung | Thumbnail einbetten | an |
| Netzwerk | Geschwindigkeitsbegrenzung | Kein Limit |
| Netzwerk | Ordner nach Fertigstellung öffnen | an |

Es gibt hier bewusst keine Untertitel- und keine SponsorBlock-Option, beides ist für
TikTok ohne Nutzen.

Dazu der Abschnitt "Deinstallation & Bereinigung", identisch zu den anderen Fenstern.

---

## Besonderheiten

- **Übersprungene Dateien**: Existiert die Zieldatei bereits, wird der Eintrag sofort als
  fertig markiert.
- **Kurzlinks**: `vm.tiktok.com`-Links werden von yt-dlp aufgelöst, solange `tiktok.com`
  im Link enthalten ist.
- **Private Inhalte**: Videos, die eine Anmeldung erfordern, können nicht geladen werden.
  Im Protokoll erscheint dann eine Extraktionsfehlermeldung.
- **Regionssperren**: Regional gesperrte Videos schlagen ebenfalls fehl. Die App bringt
  keine Umgehung mit.
