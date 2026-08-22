# Build und Release

Der komplette Weg von der Codeänderung bis zum veröffentlichten Release.

---

## Voraussetzungen auf dem Build-System

| Werkzeug | Zweck | Installation |
|---|---|---|
| Python 3.10+ | Laufzeit | python.org |
| PyInstaller | EXE erzeugen | `pip install pyinstaller` |
| Inno Setup 6 | Installer erzeugen | `winget install JRSoftware.InnoSetup` |
| GitHub CLI | Release veröffentlichen | https://cli.github.com |

Inno Setup wird unter `%LOCALAPPDATA%\Programs\Inno Setup 6\ISCC.exe` erwartet.
`build.py` prüft zusätzlich die Programme-Verzeichnisse und den `PATH` und bietet bei
fehlender Installation an, sie per winget nachzuholen.

---

## Ablauf im Überblick

```
Code ändern
    |
    v
Version in config.py erhöhen
    |
    v
PyInstaller  ->  dist/DeuMediaDownloader.exe
    |
    v
ISCC.exe installer.iss  ->  dist/DeuMediaDownloader_Setup.exe
    |
    v
git commit und git tag
    |
    v
git push origin master und git push origin --tags
    |
    v
gh release create  (nur der Installer als Asset)
```

---

## Schritt 1: Version erhöhen

Einzige Stelle:

```python
# config.py
APP_VERSION = "1.5.11"
```

Schema:

| Änderungsart | Beispiel |
|---|---|
| Bugfix oder kleine Anpassung | 1.5.11 wird zu 1.5.12 |
| Neues Feature | 1.5.11 wird zu 1.6.0 |
| Breaking Change oder großes Rewrite | 1.5.11 wird zu 2.0.0 |

Die Versionsnummer erscheint automatisch im Fenstertitel des Spotify-Downloaders,
weil `STRINGS` sie direkt aus `APP_VERSION` einsetzt.

---

## Schritt 2: EXE bauen

```bash
pyinstaller --noconfirm --onefile --windowed --name "DeuMediaDownloader" --icon "img/app.ico" --add-data "img;img" main.py
```

Ergebnis: `dist/DeuMediaDownloader.exe`

| Schalter | Wirkung |
|---|---|
| `--onefile` | Alles in eine einzelne EXE packen |
| `--windowed` | Kein Konsolenfenster beim Start |
| `--icon` | Anwendungssymbol |
| `--add-data "img;img"` | Bilderordner mit einbetten |

> Wichtig: Alle Laufzeitabhängigkeiten müssen tatsächlich in der EXE landen. Genau das
> war der Fehler in v1.5.11, dort fehlten unter anderem `requests` und `mutagen`.
> Nach dem Build daher immer die gebaute EXE auf einem System ohne Python testen.

---

## Schritt 3: Installer bauen

```bash
"/c/Users/emilo/AppData/Local/Programs/Inno Setup 6/ISCC.exe" installer.iss
```

Ergebnis: `dist/DeuMediaDownloader_Setup.exe`

Was `installer.iss` erledigt:

| Bereich | Verhalten |
|---|---|
| Zielverzeichnis | `C:\Program Files\DeuMediaDownloader` |
| Rechte | Administrator erforderlich |
| Sprachen | Englisch und Deutsch |
| Sprachdatei | Schreibt `de` oder `en` nach `%USERPROFILE%\.spotify_downloader\language` |
| FFmpeg | Prüft mit `where ffmpeg`, installiert bei Bedarf per winget nach |
| Verknüpfungen | Startmenü immer, Desktop optional |
| Kompression | `lzma2/ultra64` mit Solid Compression |
| Deinstallation | Entfernt FFmpeg per winget und löscht den Datenordner |

Die `AppId` ist fest vergeben und darf nicht geändert werden, sonst erkennt Windows
ein Update nicht als Update derselben Anwendung.

---

## Alles in einem Schritt

```bash
python build.py
```

Das Skript räumt alte Artefakte weg, ruft PyInstaller auf, sucht Inno Setup,
installiert es bei Bedarf per winget nach und baut den Installer. Bricht ein Schritt
ab, endet das Skript mit dem entsprechenden Exit-Code.

---

## Schritt 4: Commit und Tag

```bash
git add .
git commit -m "fix: v1.5.12 - kurze Beschreibung"
git tag -a "v1.5.12" -m "Release v1.5.12"
```

Präfix `fix:` für Bugfixes, `feat:` für neue Features.

`dist/`, `build/`, `*.spec` und `__pycache__/` gehören nicht ins Repository und stehen
in `.gitignore`.

---

## Schritt 5: Pushen

```bash
git push origin master
git push origin --tags
```

---

## Schritt 6: GitHub Release

Als Release-Asset wird ausschließlich der Installer veröffentlicht, nie die portable EXE.

### Bugfix

```bash
gh release create "v1.5.12" "dist/DeuMediaDownloader_Setup.exe" --title "DeuMediaDownloader v1.5.12" --notes "## DeuMediaDownloader v1.5.12 - Bugfix

### Fix
- Was wurde behoben

### Download
| Datei | Beschreibung |
|-------|-------------|
| DeuMediaDownloader_Setup.exe | Windows-Installer (empfohlen) |

### Systemvoraussetzungen
- Windows 10 / 11
- FFmpeg (wird vom Installer eingerichtet)"
```

### Feature

```bash
gh release create "v1.6.0" "dist/DeuMediaDownloader_Setup.exe" --title "DeuMediaDownloader v1.6.0" --notes "## DeuMediaDownloader v1.6.0 - Feature-Name

### Neu in dieser Version
- Was wurde hinzugefügt

### Download
| Datei | Beschreibung |
|-------|-------------|
| DeuMediaDownloader_Setup.exe | Windows-Installer (empfohlen) |

### Systemvoraussetzungen
- Windows 10 / 11
- FFmpeg (wird vom Installer eingerichtet)"
```

---

## Wenn etwas schiefgeht

| Fehlerquelle | Vorgehen |
|---|---|
| PyInstaller schlägt fehl | Fehler ausgeben, keinen Commit durchführen |
| Installer-Build schlägt fehl | Fehler ausgeben, notfalls nur die EXE releasen mit Hinweis |
| `git push` schlägt fehl | Zugangsdaten beziehungsweise SSH-Key prüfen |
| `gh release` schlägt fehl | Release manuell über die GitHub-Weboberfläche anlegen |

---

## Icon neu erzeugen

Ändert sich `img/app-icon.svg`, muss `img/app.ico` neu erzeugt werden:

```bash
python tools/svg_to_ico.py
```
