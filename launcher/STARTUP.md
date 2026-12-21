# Startup, data directory, and CLI

`Application` chooses one data directory, becomes the only process for that directory and version, then loads settings, instances, and accounts. The command-line flags below are the public interface for shortcuts, imports, and isolated developer runs.

The installed man page (`arsenal(6)`) lists only a subset of these flags. Prefer this page and `arsenal --help` when they disagree.

## Data directory

Resolution order in the `Application` constructor:

1. `--dir` / `-d`. The help text says `.` means the current directory. The value is used as given; a relative path is resolved against the process working directory.
2. Otherwise `ARSENAL_DATA_DIR` (`BuildConfig.LAUNCHER_NAME` uppercased, plus `_DATA_DIR`).
3. Otherwise the platform default. On Linux, a Snap uses `$SNAP_USER_COMMON` as the data directory itself. Everywhere else the default is the parent of `QStandardPaths::AppDataLocation` after the organization and application names are both set to `Arsenal`. With the usual Qt locations and no `XDG_DATA_HOME` override:

| Platform | Default data directory |
| --- | --- |
| Linux | `~/.local/share/Arsenal` |
| macOS | `~/Library/Application Support/Arsenal` |
| Windows | `%APPDATA%\Arsenal` |

Portable layout is considered only when neither `--dir` nor `ARSENAL_DATA_DIR` is set, and never on macOS. An existing `UserData` directory under the install root wins. Otherwise `portable.txt` in that root stores data in the root itself. The install root is the directory that contains the binary on Windows, the parent of `bin/` on Linux, and the `.app` bundle on macOS.

The Linux portable wrapper (`launcher/Launcher.in`) adds `-d <install root>` when `portable.txt` exists in the **current working directory**. That makes the run look like an explicit `--dir`, so `Application::isPortable()` stays false even though the data lives next to the install.

The process then creates the directory if needed and `chdir`s into it. Failure to create or enter the directory is fatal. After that, relative paths such as `instances` and `logs/` are inside the data directory.

`--dir` wins over the environment variable. Use it for a throwaway tree:

```bash
# Linux / Windows build tree
./build/Debug/arsenal --dir /tmp/arsenal-dev

# macOS debug bundle (make run copies helper jars into Contents/MacOS/jars)
./build/Debug/Arsenal.app/Contents/MacOS/arsenal --dir /tmp/arsenal-dev
```

`make run` does not pass `--dir`, so it uses the normal data directory.

### What lives there

| Path | Role |
| --- | --- |
| `arsenal.cfg` | Main settings. Written under `Launcher_APP_BINARY_NAME` (`arsenal`) |
| `playtime.cfg` | Global playtime, separate from `arsenal.cfg` |
| `accounts.json` | Account list |
| `instances/` | Default `InstanceDir`. Extra roots come from `AdditionalInstanceDirs` |
| `logs/Arsenal-0.log` … `Arsenal-4.log` | Launcher log, rotated on each start. Older `Arsenal-N.log` files in the data root are moved into `logs/` once |
| `qtlogging.ini` | Optional Qt logging rules |
| `live.check` | Written only when `--alive` is set. Contents are the LocalPeer id |
| `cache/hackclients`, `cache/authlibinjector` | Arsenal download caches |
| `metacache` | HTTP metadata cache index file |

If `arsenal.cfg` is missing, the first existing fallback is copied to `arsenal.cfg`: `polymc.cfg`, then `multimc.cfg`. `prismlauncher.cfg` is not in that list.

`qtlogging.ini` is read from the data directory. When the process is not portable and neither `--dir` nor `ARSENAL_DATA_DIR` is set, a missing file is also sought next to the platform data location. The last fallback is `share/Arsenal/qtlogging.ini` on Linux and the install root elsewhere.

An instance path that contains `!` is logged as a Java problem. The same check runs again when the main window opens.

### Migration

Startup may offer to copy PolyMC data, then MultiMC data. MultiMC is considered only when the PolyMC check returns false. There is no automatic import from a Prism Launcher or HackerMC data directory.

The source folder is **not** relative to `--dir`. It is `QStandardPaths::AppDataLocation` plus `../../PolyMC` or `../../multimc`, which is the usual sibling of the default Arsenal data directory. The source must contain that launcher’s config file or `arsenal.cfg`. The destination is the data directory chosen above. Declining writes `PolyMC_nomigrate.txt` or `MultiMC_nomigrate.txt` in that destination and suppresses the prompt later.

If `arsenal.cfg` already exists in the destination, the dialog says the user must migrate by hand. Accepting that prompt does not copy files. A successful copy writes the nomigrate marker. Declining when `arsenal.cfg` is absent returns false, so the MultiMC prompt can still appear. The copied set is the config files, `logs/`, `accounts.json`, `accounts/`, `assets/`, `icons/`, `instances/`, `libraries/`, `mods/`, and `themes/`. Other files stay behind.

## Single instance

After the `chdir`, LocalPeer hashes the data directory plus `printableVersionString()`. A second process with the same pair forwards its command and exits:

- No `--launch`: `activate`, then one `import` message per URL.
- `--launch`: `launch` with the instance id and any `--server`, `--world`, `--profile`, or `--offline` values.

A failed forward prints `Unable to redirect command to already running instance` and exits 1. The peer id includes `printableVersionString()`, so a branch build (`1.0.2-develop`) and a tagged build (`1.0.2`) do not share the lock. A different data directory also starts a separate process.

While the first process is still starting, forwarded messages are ignored, except an `arsenal://` URL whose scheme matches the binary name (the Microsoft login callback).

## Command line

| Flag | Meaning |
| --- | --- |
| `-d`, `--dir` | Data directory |
| `-l`, `--launch` | Instance folder name or `uuid` from `instance.cfg` |
| `-s`, `--server` | Join address. Requires `--launch` |
| `-w`, `--world` | World name. Requires `--launch` |
| `-a`, `--profile` | Account `profileName()`. Requires `--launch` |
| `-o`, `--offline` | Offline launch with that player name. Requires `--launch` |
| `--show` | Open that instance’s window |
| `--show-window` | Keep the main window after `--launch` |
| `-I`, `--import` | Import a local path or URL. Repeatable |
| `--alive` | Write `live.check` after logging starts |
| positional args | Same as `--import` |

`--server`, `--world`, `--profile`, or `--offline` without `--launch` prints `--server, --profile and --offline can only be used in combination with --launch!` and exits 1. The message does not mention `--world`, but `--world` is rejected the same way.

`--launch` matches `BaseInstance::id()` (the instance folder name) or `uuid()` (Qt `Id128`, no braces). Shortcuts pass the uuid and may append `--world`, `--server`, and `--profile`.

`--profile` is an exact `profileName()` match, not the masked display name. A missing profile makes the first process `return` from `performMainStartupAction` without opening a window. `QuitOnLastWindowClosed` is false, so that process can stay alive with no UI. A forwarded launch logs `does not resolve to any account` and leaves the already running window alone.

An unknown `--launch` id falls through to `--show`, then to the main window. A known id starts `Application::launch`. Without `--show-window`, the main window stays closed. If that launch returns false and does not open an instance window, the process can likewise remain running with no window. Launching an instance that is already running opens its console page.

`--show` with an unknown id also falls through to the main window.

Import URLs are processed only on the path that reaches the main window. A successful `--launch` without `--show-window`, a successful `--show`, and a missing `--profile` all return before that point, so those invocations do not import. A local path that exists becomes a `file:` URL.

## Setup wizard

The wizard opens when any of these is true: `Language` is empty; Java is required because automatic download is not both compiled in and enabled, `IgnoreJavaWizard` is false, and either the hostname changed or `JavaPath` does not resolve; `PastebinURL` is still set; the widget or icon theme id is invalid; the Java downloader is compiled in, the automatic-Java question has never been asked, and both automatic download and automatic switch are off; or Microsoft login is available and no account is valid.

Invalid icons are rewritten to `lucide`. An invalid widget theme becomes `dark` or `bright` from the system color scheme. The login page is added only when `SupportsMSA` is on, which requires a non-empty Microsoft client id. Closing the wizard continues into `--launch`, `--show`, or the main window.

## URL handlers

Windows setup registers `curseforge://`, `arsenal://`, and `prismlauncher://` to `"arsenal.exe" "%1"`.

`MainWindow::processURLs` accepts:

- `curseforge://install?addonId=…&fileId=…`
- `arsenal://install?platform=curseforge&addonId=…&fileId=…`
- `prismlauncher://import?url=…` or `prismlauncher://import/…`, and the same paths on `arsenal://`
- any other `arsenal://` URL as the Microsoft OAuth callback (`arsenal://oauth/microsoft`)

The installed Linux desktop file is `program_info/org.arsenallauncher.Arsenal.desktop.in`. Its `Exec` line is only the binary name: no `%U`, and no `MimeType` line. Browser imports and `xdg-mime` scheme registration therefore do not get the URL from that desktop entry. Microsoft login already falls back to a localhost callback when the scheme handler is missing, the build is portable, or the binary is running from an AppImage mount (`/tmp/.mount_`). macOS always uses that localhost callback.

## Pitfalls

- Prism Launcher data is not migrated, and `prismlauncher.cfg` is not a settings fallback. Copy the tree or point `--dir` at it.
- `ARSENAL_DATA_DIR` is ignored when `--dir` is present. The portable wrapper’s `-d` also suppresses `isPortable()`.
- Two builds with different `printableVersionString()` values do not share the LocalPeer lock.
- `--profile` must be the real profile name. A bad name on a cold `--launch` can leave a windowless process.
- `--launch` or `--show` without the main window also skips `--import` URLs.
- PolyMC and MultiMC migration always looks beside the default Qt data location, even when the process is using `--dir`.
- Do not rely on `arsenal(6)` for `--server`, `--world`, `--offline`, `--import`, or `--show-window`.
- On Linux, do not assume the desktop file passes URLs through to the launcher.
