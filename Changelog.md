# Changelog

Zusammenfassung der Versionsgeschichte. Die vollständigen Release-Notes stehen auf der
[Releases-Seite](https://github.com/EmilDeuOfficial/DeuMediaDownloader/releases).

---

## v1.5.x - Feinschliff, Formate und Umbenennung

| Version | Änderung |
|---|---|
| v1.5.11 | Fehlende Abhängigkeiten im Build-Artefakt ergänzt (`requests`, `mutagen` und weitere) |
| v1.5.10 | Dialog "Missing Dependencies" erschien fälschlich in der kompilierten EXE |
| v1.5.9 | Spotify-Download ignorierte das gewählte Format und lieferte WebM statt MP3 oder WAV |
| v1.5.8 | App von DeuDownloader in **DeuMediaDownloader** umbenannt |
| v1.5.7 | "Ordner nach Fertigstellung öffnen" auch für YouTube und TikTok |
| v1.5.6 | Geschwindigkeitsbegrenzung in den YouTube-Einstellungen in Fensterfarbe statt Grün |
| v1.5.5 | Dateiname-Einstellung als eigener Abschnitt in den YouTube- und TikTok-Einstellungen |
| v1.5.4 | FFmpeg-Statusanzeige aus allen Downloadern entfernt |
| v1.5.3 | Pipe und Doppelpunkt bleiben als Unicode-Zwillinge im Dateinamen erhalten |
| v1.5.2 | Sonderzeichen in Dateinamen und abgeschnittenes letztes Zeichen behoben |
| v1.5.1 | Qualitätsangabe bei MP3 und AAC in Klammern, Video-Codec-Angabe entfernt |
| v1.5.0 | Qualitätsangaben in Klammern bei allen Formaten |

---

## v1.4.x - Fensterverhalten und Darstellung

| Version | Änderung |
|---|---|
| v1.4.8 | Text des Download-Knopfes vertikal zentriert |
| v1.4.7 | Scroll-Ghosting in den Einstellungen behoben |
| v1.4.6 | Einstellungsfenster lädt ebenfalls sofort |
| v1.4.5 | Fenster erscheint ohne sichtbares Laden der Elemente |
| v1.4.4 | Fenster erscheint sofort vollständig, Alpha statt `withdraw` |
| v1.4.3 | Fenster lädt ohne sichtbare Verzögerung |
| v1.4.2 | Taskleisten-Icon stimmt mit dem Anwendungssymbol überein |
| v1.4.1 | Fenster startet im Vordergrund und merkt sich die Desktop-Position |
| v1.4.0 | Anwendungssymbol über aggdraw aus der originalen SVG gerendert |

> Zum Scroll-Ghosting waren mehrere Anläufe nötig. Zwischen v1.4.7 und v1.5.3 wurden
> nacheinander ein `yview_scroll`-Patch, ein `yview_moveto`-Patch, ein Widget-Prerender
> und schließlich der `yscrollcommand`-Hook mit `InvalidateRect` und `UpdateWindow`
> versucht. Einige Versionsnummern wurden dabei doppelt vergeben. Die heute wirksame
> Lösung ist der `yscrollcommand`-Hook.

---

## v1.3.x - Namensschemata und Anwendungssymbol

| Version | Änderung |
|---|---|
| v1.3.9 | Icon-Silhouette per Flood-Fill gefüllt, kein Beschneiden in der Taskleiste |
| v1.3.8 | Anwendungssymbol mit Hintergrund, vollständig sichtbar in der Taskleiste |
| v1.3.7 | Taskleisten-Icon, Dateiname in der Warteschlange per Schema, Icon-Abstand |
| v1.3.6 | Neues Anwendungssymbol in Gelb, Download-Fenster-Symbol |
| v1.3.5 | Neues Anwendungssymbol aus `app-icon.svg`, weiß auf transparent, 256 mal 256 |
| v1.3.4 | Dropdown-Überhang korrigiert, Leerraum unten entfernt |
| v1.3.3 | Letzter Dropdown-Eintrag auf feste Höhe fixiert |
| v1.3.2 | Dropdown-Höhe erhöht, letzter Eintrag nicht mehr abgeschnitten |
| v1.3.1 | Dropdown-Höhe reduziert |
| v1.3.0 | **Dateiname-Schemata in allen drei Einstellungsdialogen** |

---

## v1.2.x - Trennung der Downloader und bessere Treffer

| Version | Änderung |
|---|---|
| v1.2.4 | **Spotify sucht das beste YouTube-Ergebnis per Laufzeitvergleich** |
| v1.2.3 | `YouTubeClient` wiederhergestellt |
| v1.2.2 | Alle drei Downloader vollständig voneinander getrennt |
| v1.2.1 | Spotify-Suche auf Einzelsuche korrigiert |
| v1.2.0 | TikTok-Einstellungen, Korrekturen an Warteschlange, Dropdown und Spotify |

Die Laufzeitanalyse aus v1.2.4 ist bis heute der wichtigste Baustein für korrekte
Treffer beim Spotify-Download.

---

## v1.1.x - TikTok

| Version | Änderung |
|---|---|
| v1.1.6 | Format-Dropdown in der jeweiligen Fensterfarbe |
| v1.1.5 | Einheitliche Farbgebung pro Downloader-Fenster |
| v1.1.4 | TikTok-Dateiname nutzt das Uploaddatum statt der Video-ID |
| v1.1.3 | TikTok-Dateiname aus der Videobeschreibung statt der Video-ID |
| v1.1.2 | Launcher-Karten nicht mehr abgeschnitten, TikTok-Abstand korrigiert |
| v1.1.1 | SVG-Renderer des TikTok-Icons für relative Pfadbefehle erweitert |
| v1.1.0 | **TikTok-Downloader hinzugefügt** |

---

## v1.0.0 - Erstveröffentlichung

Erste Fassung mit Spotify- und YouTube-Downloader, Launcher, Warteschlange mit
Fortschrittsanzeige, Protokollbereich, Formatauswahl, Metadaten-Einbettung und
Inno-Setup-Installer.

---

## Versionsschema

| Änderungsart | Beispiel |
|---|---|
| Patch, also Bugfix oder kleine Anpassung | 1.5.11 wird zu 1.5.12 |
| Minor, also neues Feature | 1.5.11 wird zu 1.6.0 |
| Major, also Breaking Change | 1.5.11 wird zu 2.0.0 |

Details zum Release-Prozess in [[Build und Release|Build-und-Release]].
