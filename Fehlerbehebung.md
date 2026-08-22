# Fehlerbehebung

Typische Probleme und wie sie sich lösen lassen. Die genaue Fehlermeldung steht immer
im Protokollbereich unten im Fenster.

---

## Spotify

### "Keine Spotify-API-Zugangsdaten"

Client ID und Client Secret fehlen. Einrichtung siehe [[Erste Schritte|Erste-Schritte]].

### "Spotify-Authentifizierungsfehler"

Mögliche Ursachen:

| Ursache | Lösung |
|---|---|
| Client ID oder Secret vertippt | Werte erneut aus dem Dashboard kopieren |
| Redirect-URI stimmt nicht | Im Dashboard exakt `http://127.0.0.1:8888/callback` eintragen |
| Token-Cache beschädigt | `%USERPROFILE%\.spotify_downloader\.spotify_token_cache` löschen |
| App im Dashboard gelöscht | Neue App anlegen und neue Zugangsdaten hinterlegen |

Häufigster Fall ist die Redirect-URI. `localhost` statt `127.0.0.1` funktioniert nicht,
ein fehlender oder zusätzlicher Schrägstrich ebenfalls nicht.

### Der Browser öffnet sich immer wieder

Der Token-Cache lässt sich nicht schreiben. Prüfen, ob
`%USERPROFILE%\.spotify_downloader\` existiert und beschreibbar ist. Ordner notfalls
löschen, die App legt ihn neu an.

### Falscher Titel heruntergeladen

Die App wählt aus fünf YouTube-Treffern den mit der ähnlichsten Laufzeit. Bei Remixen,
Live-Versionen oder Coverversionen mit fast identischer Laufzeit kann das danebengehen.
Lösung: den gewünschten Titel über den [[YouTube Downloader|YouTube-Downloader]] mit der
konkreten Video-URL laden.

### "Fehler beim Laden der URL"

| Ursache | Lösung |
|---|---|
| Playlist ist privat und gehört nicht dir | Playlist auf öffentlich stellen oder eine andere verwenden |
| URL unvollständig kopiert | Vollständige URL einfügen |
| Regionssperre | Titel ist in deiner Region nicht verfügbar |

---

## YouTube

### "Video unavailable"

Das Video ist privat, gelöscht, altersbeschränkt oder regional gesperrt. Bei
altersbeschränkten Videos hilft die App nicht weiter, sie bringt keine Anmeldung mit.

### Playlist lädt nur ein Video

Die URL enthielt `watch?v=` zusammen mit `list=`. Das ist bewusst so, siehe
[[YouTube Downloader|YouTube-Downloader]]. Für die ganze Playlist die reine
`playlist?list=`-URL verwenden.

### "Sign in to confirm you are not a bot"

YouTube drosselt die IP-Adresse. Mögliche Maßnahmen:

- Parallele Downloads auf 1 reduzieren
- Geschwindigkeitsbegrenzung auf 5 MB/s setzen
- Einige Minuten warten
- yt-dlp aktualisieren: `pip install -U yt-dlp`

### Untertitel fehlen in der Datei

| Prüfpunkt | Erklärung |
|---|---|
| FFmpeg vorhanden? | Ohne FFmpeg keine Einbettung |
| Bietet das Video Untertitel an? | Automatisch erzeugte Untertitel sind nicht immer verfügbar |
| Sprachcode korrekt? | `de` und `en`, nicht `deutsch` oder `german` |
| Videomodus? | In Audiodateien ist Untertitel-Einbettung nur eingeschränkt sinnvoll |

### SponsorBlock schneidet nichts heraus

Für das Video existieren keine Community-Einträge in der SponsorBlock-Datenbank.
Das ist bei kleineren Kanälen normal.

---

## TikTok

### "Unable to extract"

TikTok ändert regelmäßig seine Seitenstruktur. Meist hilft ein Update von yt-dlp:

```bash
pip install -U yt-dlp
```

Bei der installierten EXE ist ein Update der App abzuwarten, da yt-dlp dort eingebettet ist.

### Kryptische Dateinamen

TikTok liefert häufig keine brauchbaren Titel. Die App baut den Namen dann aus dem
Uploadernamen und dem Uploaddatum oder der Video-ID. Details siehe
[[TikTok Downloader|TikTok-Downloader]].

### Profil lädt nicht alle Videos

TikTok begrenzt, wie viele Einträge sich ohne Anmeldung auslesen lassen. Ein vollständiger
Profil-Download ist deshalb nicht garantiert.

---

## FFmpeg

### FFmpeg wird nicht gefunden

Beim Start erscheint in der Konsole die Warnung, dass die Audiokonvertierung eingeschränkt ist.
Ohne FFmpeg lädt die App nur das Rohformat der Quelle, meist WebM oder M4A. Formatauswahl,
Thumbnails, Untertitel und Normalisierung sind dann wirkungslos.

Lösung:

```bash
winget install yt-dlp.FFmpeg
```

Danach die App neu starten. Wo die App überall sucht, steht in [[Installation]].

### Nach der winget-Installation immer noch nicht gefunden

Ein neues Terminal öffnen, damit die aktualisierte `PATH`-Variable greift. Die App
durchsucht zusätzlich das winget-Paketverzeichnis, findet die Installation also in
der Regel auch ohne `PATH`-Eintrag.

---

## Dateien und Ordner

### Datei erscheint nicht im Zielordner

| Prüfpunkt | Erklärung |
|---|---|
| Status im Protokoll | Steht dort ein Fehler? |
| Schreibrechte | Ordner unter `C:\Program Files` sind ohne Adminrechte gesperrt |
| Bereits vorhanden | Existierende Dateien werden übersprungen und sofort als fertig markiert |
| Andere Endung | Ohne FFmpeg entsteht das Rohformat, also etwa `.webm` statt `.mp3` |

### Zeichen fehlen im Dateinamen

Windows verbietet bestimmte Zeichen. `\ / * ? " < >` werden entfernt, Pipe und
Doppelpunkt werden durch optisch identische Unicode-Zeichen ersetzt. Details in
[[Dateinamen-Templates]].

---

## Anwendung

### "Missing Dependencies" beim Start

Nur bei der manuellen Installation aus dem Quellcode. Der genannte `pip install`-Befehl
aus dem Dialog ausführen, dann neu starten.

Erscheint der Dialog bei der installierten EXE, ist das Build-Artefakt fehlerhaft. In dem
Fall die neueste Version von der Releases-Seite installieren.

### Die App startet nicht

1. Neueste Version von der [Releases-Seite](https://github.com/EmilDeuOfficial/DeuMediaDownloader/releases) installieren
2. Konfiguration zurücksetzen: `%USERPROFILE%\.spotify_downloader` löschen
3. Virenscanner prüfen, PyInstaller-EXEs werden gelegentlich fälschlich blockiert

### Fenster erscheint an falscher Stelle oder ist nicht sichtbar

Die App merkt sich Fensterpositionen. Wurde ein zweiter Monitor abgesteckt, kann das
Fenster außerhalb des sichtbaren Bereichs liegen. Lösung: die Schlüssel `sp_win_geo`,
`yt_win_geo`, `tt_win_geo` und `launcher_pos` in `config.json` löschen oder die
Konfiguration komplett zurücksetzen.

### Downloads sind sehr langsam

| Ursache | Lösung |
|---|---|
| Geschwindigkeitsbegrenzung aktiv | In den Einstellungen auf "Kein Limit" setzen |
| Zu viele parallele Downloads | Auf 2 oder 3 reduzieren, mehr führt zu Drosselung |
| Serverseitige Drosselung | yt-dlp aktualisieren, später erneut versuchen |

---

## Immer noch ein Problem?

Ein [Issue im Repository](https://github.com/EmilDeuOfficial/DeuMediaDownloader/issues)
eröffnen und dabei angeben:

- Version der App (steht im Fenstertitel des Spotify-Downloaders)
- Windows-Version
- Welcher Downloader und welches Format
- Der vollständige Text aus dem Protokollbereich
- Die verwendete URL, sofern es sich um öffentliche Inhalte handelt
