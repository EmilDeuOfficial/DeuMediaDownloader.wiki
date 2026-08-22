# Erste Schritte

Nach der Installation startet die App mit dem **Launcher**. Dort wählst du aus, welchen
Downloader du öffnen möchtest.

---

## Der Launcher

Ein Fenster mit 720 mal 360 Pixeln und drei Karten:

| Karte | Beschreibung | Farbe |
|---|---|---|
| Spotify | Tracks, Playlisten und Alben | Grün `#1DB954` |
| YouTube | Videos und Playlisten | Rot `#CC2222` |
| TikTok | Videos und Audio | Pink `#EE1D52` |

Die Fensterposition wird gemerkt (`launcher_pos` in der Konfiguration). Schließt du einen
Downloader über den Zurück-Pfeil, landest du wieder im Launcher. Schließt du ihn über das
Kreuz, beendet sich die App komplett.

---

## Spotify-API-Zugangsdaten einrichten

Der YouTube- und der TikTok-Downloader funktionieren sofort. Der **Spotify-Downloader**
braucht einmalig eigene API-Zugangsdaten, weil die App über die offizielle Spotify-Web-API
Titel, Künstler, Album, Jahr, Laufzeit und Cover ausliest.

### Schritt 1: App im Spotify-Dashboard anlegen

1. [developer.spotify.com/dashboard](https://developer.spotify.com/dashboard) öffnen und
   mit dem normalen Spotify-Konto anmelden. Ein kostenloses Konto genügt.
2. **Create app** anklicken.
3. Name und Beschreibung sind frei wählbar, zum Beispiel `DeuMediaDownloader`.
4. Als **Redirect URI** exakt eintragen:

```
http://127.0.0.1:8888/callback
```

5. Die Web-API als API auswählen, Bedingungen bestätigen, speichern.
6. In den App-Einstellungen **Client ID** und **Client Secret** kopieren.

> Die Redirect-URI muss zeichengenau stimmen. Die App verwendet
> `http://127.0.0.1:8888/callback`, nicht `localhost`.

### Schritt 2: Zugangsdaten in der App hinterlegen

1. Spotify-Downloader öffnen.
2. Oben rechts auf das Zahnrad klicken.
3. Client ID und Client Secret einfügen.
4. **Speichern**.

Im Protokoll erscheint danach "Spotify-Client initialisiert". Die Einstellungen enthalten
zusätzlich einen Knopf, der das Developer-Dashboard direkt öffnet, und ein Feld, aus dem
sich die Redirect-URI kopieren lässt.

### Schritt 3: Autorisierung im Browser

Beim ersten Zugriff öffnet sich der Browser mit der Spotify-Anmeldung. Nach der Bestätigung
wird ein Token nach `%USERPROFILE%\.spotify_downloader\.spotify_token_cache` geschrieben und
danach wiederverwendet. Der Scope beschränkt sich auf
`playlist-read-private playlist-read-collaborative`, also lesenden Zugriff auf deine Playlisten.

---

## Erster Download

Am Beispiel Spotify:

1. In Spotify einen Track, ein Album oder eine Playlist mit Rechtsklick kopieren,
   "Link teilen" beziehungsweise "Link kopieren".
2. Im Downloader auf **Einfügen** klicken oder die URL manuell einsetzen.
3. Format wählen, zum Beispiel `MP3 (320 kbps)`. Siehe [[Formate und Qualität|Formate-und-Qualitaet]].
4. Zielordner über **Durchsuchen** setzen. Voreinstellung ist
   `%USERPROFILE%\Music\Spotify Downloads`.
5. **Herunterladen** klicken.

Danach passiert Folgendes:

```
URL auflösen  ->  Warteschlange füllen  ->  pro Track:
    Suchen        passendes YouTube-Ergebnis nach Laufzeit finden
    Laden         Audio über yt-dlp herunterladen
    Konvertieren  FFmpeg wandelt in das gewählte Format
    Einbetten     mutagen schreibt Titel, Künstler, Album, Jahr und Cover
    Fertig
```

Die Warteschlange zeigt pro Eintrag einen Fortschrittsbalken und den aktuellen Status,
das Protokoll darunter alle Meldungen. Mit **Erledigte leeren** räumst du fertige Einträge weg.

---

## Unterstützte URL-Formen

| Downloader | Beispiele |
|---|---|
| Spotify | `https://open.spotify.com/track/...`, `/playlist/...`, `/album/...` sowie `spotify:track:...` |
| Spotify (Bonus) | YouTube-URLs werden im Spotify-Fenster ebenfalls akzeptiert |
| YouTube | `https://www.youtube.com/watch?v=...`, `https://youtu.be/...`, `.../playlist?list=...` |
| TikTok | `https://www.tiktok.com/@name/video/...`, `/@name`, `/tag/...`, `/music/...` |

---

Weiter mit [[Spotify Downloader|Spotify-Downloader]], [[YouTube Downloader|YouTube-Downloader]]
oder [[TikTok Downloader|TikTok-Downloader]].
