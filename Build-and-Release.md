# Build and Release

The complete path from a code change to a published release.

---

## Requirements on the build machine

| Tool | Purpose | Installation |
|---|---|---|
| Python 3.10+ | Runtime | python.org |
| PyInstaller | Create the EXE | `pip install pyinstaller` |
| Inno Setup 6 | Create the installer | `winget install JRSoftware.InnoSetup` |
| GitHub CLI | Publish the release | https://cli.github.com |

Inno Setup is expected at `%LOCALAPPDATA%\Programs\Inno Setup 6\ISCC.exe`.
`build.py` additionally checks the Program Files directories and the `PATH`, and offers to
install it via winget if it is missing.

---

## Process overview

```
Change code
    |
    v
Bump the version (backend/config.py, installer.iss, README badge)
    |
    v
Run the tests
    |
    v
PyInstaller  ->  dist/DeuMediaDownloader.exe
    |
    v
ISCC.exe installer.iss  ->  dist/DeuMediaDownloader_Setup.exe
    |
    v
git commit and git tag
    |
    v
git push origin master and git push origin --tags
    |
    v
gh release create  (installer only as the asset)
```

---

## Step 1: Bump the version

The version lives in three places that have to match:

```python
# backend/config.py
APP_VERSION = "1.7.1"
```

```
; installer.iss
#define MyAppVersion "1.7.1"
```

and the version badge at the top of `README.md` (which uses the short form, `v7.1`).

### Version names

Internally the version has three parts, `1.MINOR.PATCH`, because Windows and the installer
need that. Everywhere else, including the git tags, the leading `1.` is dropped:

| Where | Form | Example |
|---|---|---|
| `APP_VERSION`, `installer.iss` | `1.MINOR.PATCH` | `1.7.1` |
| Git tag | `vMINOR.PATCH` | `v7.1` |
| Release title | `DeuMediaDownloader vMINOR.PATCH` | `DeuMediaDownloader v7.1` |
| Release notes heading | `## DeuMediaDownloader vMINOR.PATCH - Subject` | `## DeuMediaDownloader v7.1 - Spotify recording` |
| README badge, wiki, changelog | `vMINOR.PATCH` | `v7.1` |

Scheme:

| Kind of change | Example |
|---|---|
| Bugfix or small adjustment | 1.7.1 becomes 1.7.2 (v7.1 becomes v7.2) |
| New feature or larger change | 1.7.1 becomes 1.8.0 (v7.1 becomes v8.0) |

`APP_VERSION` is what the backend reports to the interface; the installer version is what
Windows shows under Apps.

Run the tests before building:

```bash
node --test frontend/tests/*.test.mjs
python tools/smoke_test.py
```

---

## Step 2: Build the EXE

```bash
pyinstaller --clean DeuMediaDownloader.spec
```

Output: `dist/DeuMediaDownloader.exe`

The spec file `DeuMediaDownloader.spec` sets one file, no console window and the icon. It
bundles the `frontend/` folder and `img/app.ico`, collects everything of `webview`,
`yt_dlp`, `curl_cffi`, `spotipy` and `proctap` (they load code and data dynamically) and
excludes packages the app does not use (`tkinter`, `customtkinter`, `PIL`, `aggdraw`,
`pytest`, and `scipy`, which `proc-tap` only needs for features the recorder does not use).

Close a running `DeuMediaDownloader.exe` before building, Windows keeps the file locked and
the build fails with a permission error.

> Important: every runtime dependency has to actually be installed in the build
> environment (`pip install -r requirements.txt`) before running PyInstaller, or it
> silently isn't bundled. This has bitten the project twice: v5.11 shipped without
> `requests` and `mutagen`, and v6.3 shipped without `curl_cffi` for over two releases,
> which broke all TikTok downloads without any error at build time - PyInstaller only
> bundles what it can actually find, it does not warn about a package quietly missing
> from an optional/indirect import. Run `pip install -r requirements.txt` in the exact
> environment `pyinstaller` will run from right before building, and always test the
> built EXE on a machine without Python, not just that the build itself completed.

---

## Step 3: Build the installer

```bash
"/c/Users/emilo/AppData/Local/Programs/Inno Setup 6/ISCC.exe" installer.iss
```

Output: `dist/DeuMediaDownloader_Setup.exe`

What `installer.iss` takes care of:

| Area | Behavior |
|---|---|
| Target directory | `C:\Program Files\DeuMediaDownloader` |
| Privileges | Administrator required |
| Languages | English and German |
| Language file | Writes `de` or `en` to `%USERPROFILE%\.spotify_downloader\language` |
| WebView2 | Checks the registry, downloads and silently installs Microsoft's runtime when missing |
| FFmpeg | Checks with `where ffmpeg`, installs via winget when missing |
| Shortcuts | Start menu always, desktop optional |
| Compression | `lzma2/ultra64` with solid compression |
| Uninstall | Removes FFmpeg via winget and deletes the data folder |

The `AppId` is fixed and must not be changed, otherwise Windows will not recognize an
update as an update of the same application.

---

## Everything in one step

```bash
python build.py
```

The script cleans up old artifacts, runs PyInstaller, locates Inno Setup, installs it via
winget when needed and builds the installer. If a step fails, the script exits with the
corresponding exit code.

---

## Step 4: Commit and tag

```bash
git add .
git commit -m "fix: short description"
git tag -a "v7.2" -m "Release v7.2"
```

Prefix `fix:` for bugfixes, `feat:` for new features.

`dist/`, `build/`, `*.spec` and `__pycache__/` do not belong in the repository and are
listed in `.gitignore`.

---

## Step 5: Push

```bash
git push origin master
git push origin --tags
```

---

## Step 6: GitHub release

Only the installer is published as a release asset, never the portable EXE.

### Bugfix

```bash
gh release create "v7.2" "dist/DeuMediaDownloader_Setup.exe" --title "DeuMediaDownloader v7.2" --notes "## DeuMediaDownloader v7.2 - Bugfix

### Fix
- What was fixed

### Download
| File | Description |
|-------|-------------|
| DeuMediaDownloader_Setup.exe | Windows installer (recommended) |

### System requirements
- Windows 10 / 11
- Microsoft Edge WebView2 Runtime (set up by the installer if missing)
- FFmpeg (set up by the installer)"
```

### Feature

```bash
gh release create "v8.0" "dist/DeuMediaDownloader_Setup.exe" --title "DeuMediaDownloader v8.0" --notes "## DeuMediaDownloader v8.0 - Feature name

### New in this version
- What was added

### Download
| File | Description |
|-------|-------------|
| DeuMediaDownloader_Setup.exe | Windows installer (recommended) |

### System requirements
- Windows 10 / 11
- FFmpeg (set up by the installer)"
```

---

## When something goes wrong

| Failure | What to do |
|---|---|
| PyInstaller fails | Print the error, do not commit |
| Installer build fails | Print the error, optionally release the EXE only with a note |
| `git push` fails | Check credentials or the SSH key |
| `gh release` fails | Create the release manually through the GitHub web interface |

---

## Regenerating the icon

If `img/app-icon.svg` changes, `img/app.ico` has to be regenerated:

```bash
python tools/svg_to_ico.py
```
