# FAQ

---

### Ist die App kostenlos?

Ja. Der Quellcode liegt offen im Repository, es gibt keine Bezahlfunktionen und keine
Werbung.

### Brauche ich Spotify Premium?

Nein. Für die API-Zugangsdaten genügt ein kostenloses Spotify-Konto. Die Audiodaten
kommen ohnehin nicht von Spotify, sondern von YouTube Music.

### Warum brauche ich überhaupt eigene API-Zugangsdaten?

Spotify verlangt für jeden API-Zugriff einen Client. Zugangsdaten fest in eine
öffentliche Anwendung einzubauen wäre ein Verstoß gegen die Nutzungsbedingungen und
das Limit wäre nach kurzer Zeit erschöpft. Mit eigenen Zugangsdaten hat jeder Nutzer
sein eigenes Kontingent.

### Werden meine Zugangsdaten irgendwohin übertragen?

Nein. Sie liegen ausschließlich lokal in
`%USERPROFILE%\.spotify_downloader\config.json` und werden nur an Spotify selbst
geschickt. Die App hat keinen eigenen Server.

### Warum kommt die Musik von YouTube und nicht von Spotify?

Die Spotify-Web-API liefert ausschließlich Metadaten, keine Audiodaten. Der geschützte
Audiostream ist über die offizielle API nicht zugänglich. Die App kombiniert daher
Spotify-Metadaten mit der besten passenden YouTube-Quelle.

### Warum gibt es kein FLAC?

Weil die Quelle verlustbehaftet ist. Eine Umwandlung nach FLAC würde die Datei nur
vergrößern, ohne die Qualität zu verbessern. Ausführliche Begründung in
[[Formate und Qualität|Formate-und-Qualitaet]].

### Bleibt die Qualität gleich der Spotify-Qualität?

Nicht exakt. Spotify liefert bis zu 320 kbps Ogg Vorbis, YouTube Music bis etwa
256 kbps AAC beziehungsweise Opus. Der hörbare Unterschied ist bei den meisten Titeln
und über normale Kopfhörer gering.

### Was passiert bei einem doppelten Download?

Beim Spotify-Downloader greift die Option "Vorhandene Dateien überspringen", die
standardmäßig aktiv ist. Bei YouTube und TikTok wird eine bereits vorhandene Zieldatei
immer übersprungen.

### Kann ich einen laufenden Download abbrechen?

Einen einzelnen Eintrag nicht. Der Downloader lässt sich aber schließen, dann enden
alle Threads, da sie als Daemon-Threads laufen.

### Wie viele Downloads laufen gleichzeitig?

Standardmäßig zwei pro Downloader, einstellbar in den jeweiligen Einstellungen. Deutlich
höhere Werte bringen wenig, weil die Plattformen ab einer gewissen Rate drosseln.

### Werden Downloads bei einem Absturz fortgesetzt?

Nein, die Warteschlange ist nicht persistent. Nach einem Neustart einfach dieselbe URL
erneut einreihen, bereits fertige Titel werden übersprungen.

### Kann ich Spotify, YouTube und TikTok gleichzeitig nutzen?

Nicht in einer Sitzung, es ist immer genau ein Downloader-Fenster offen. Die App lässt
sich aber mehrfach starten.

### Läuft die App unter macOS oder Linux?

Der Python-Code ist überwiegend plattformunabhängig, aber mehrere Bereiche sind
windows-spezifisch: die winget-Aufrufe für FFmpeg, `os.startfile()` zum Öffnen des
Zielordners und die DWM- und Taskleisten-Eingriffe über `ctypes`. Getestet und
unterstützt ist ausschließlich Windows 10 und 11.

### Wo landen die Dateien standardmäßig?

In `%USERPROFILE%\Music\Spotify Downloads`. Der Ordner lässt sich pro Downloader über
"Durchsuchen" ändern und gilt anschließend für alle drei.

### Wie ändere ich die Sprache nachträglich?

Den Inhalt von `%USERPROFILE%\.spotify_downloader\language` auf `de` oder `en` setzen
und die App neu starten. Siehe [[Einstellungen]].

### Warum verlangt der Installer Administratorrechte?

Weil nach `C:\Program Files` installiert wird und FFmpeg systemweit per winget
eingerichtet wird.

### Entfernt die Deinstallation auch FFmpeg?

Ja. Der Uninstaller ruft `winget uninstall yt-dlp.FFmpeg` auf und löscht zusätzlich
den Datenordner `%USERPROFILE%\.spotify_downloader`. Wer FFmpeg für andere Programme
behalten möchte, installiert es danach erneut.

### Kann ich eigene Namensschemata definieren?

In der Oberfläche stehen die vorgegebenen Schemata zur Auswahl. Wer ein eigenes Schema
möchte, kann den Wert direkt in `config.json` eintragen, gültige Platzhalter sind
`{artist}`, `{title}`, `{album}` und `{year}`. Siehe [[Dateinamen-Templates]].

### Ist das legal?

Das hängt vom Inhalt und vom Land ab. Die Anwendung ist für den privaten Gebrauch mit
Inhalten gedacht, für die du die entsprechenden Rechte besitzt. Die Nutzungsbedingungen
von Spotify, YouTube und TikTok sowie das geltende Urheberrecht sind zu beachten.

### Wie melde ich einen Fehler?

Über die [Issues-Seite](https://github.com/EmilDeuOfficial/DeuMediaDownloader/issues).
Welche Angaben hilfreich sind, steht am Ende von [[Fehlerbehebung]].
