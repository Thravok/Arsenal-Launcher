# Appearance themes

Arsenal’s launcher chrome is two independent settings: an **icon theme** and a **widget theme**. Instance pictures in the instance grid are a third system (`IconList` / `IconsDir`) and are not covered here.

Settings live in `arsenal.cfg` (with `polymc.cfg` and `multimc.cfg` as migration fallbacks). Paths below are relative to the data directory, which is the process working directory before `ThemeManager` is constructed (`--dir`, `ARSENAL_DATA_DIR`, or the portable `UserData` / `portable.txt` layout on Windows and Linux).

## Icon themes

The designated set is **Lucide** (`IconTheme` defaults to `lucide`). Built-in ids, in load order:

`lucide`, `pe_colored`, `pe_light`, `pe_dark`, `pe_blue`, `breeze_light`, `breeze_dark`, `OSX`, `iOS`, `flat`, `flat_white`, `multimc`.

Each pack is a Qt resource under `:/icons/<id>/`, compiled from `launcher/CMakeLists.txt` (`qt_add_resources`) and initialized again in `main` with `Q_INIT_RESOURCE`. `ThemeManager` prepends `:/icons` to `QIcon::themeSearchPaths()` and appends the user folder. Without `:/icons`, `QIcon::fromTheme` never sees the bundled packs.

`IconTheme::load` reads `<path>/index.theme` and keeps the theme only when `[Icon Theme]` `Name` is non-null. A failed built-in pack is skipped and logged as `[Theme] Couldn't load built-in icon theme`. Duplicate ids are rejected.

Legacy packs set `Inherits=multimc`. Lucide’s `index.theme` does **not**, so a missing Lucide name does not fall through to MultiMC PNGs.

### Two lookup paths

Toolbar and home actions call `Application::getThemedIcon`. That path:

1. Returns the branding SVG for the name `logo` (`:/` + `Launcher_SVGFileName`), not a Lucide file.
2. Tints `currentColor` to `QPalette::WindowText` and rasterizes at 24px (`ThemedSvgIcon::fromResource`).
3. Searches the active theme, then `lucide` when that is a different theme, then `flat`, `pe_colored`, and `multimc` (`themeCandidates` drops duplicates).
4. For each theme, tries `scalable/<name>.svg`, then `scalable/instances/<name>.svg`, then PNGs at 32, 24, 48, 128, 16, and 50 (including an `instances/` sibling).
5. If nothing matches, calls `QIcon::fromTheme`. It does not use `IconList`. `IconList::getIcon` substitutes the `grass` icon for an unknown key.

`QIcon::fromTheme` (dialogs, status icons, and much of the rest of the UI) does not run that tint or that fallback list. A Lucide SVG uses `stroke="currentColor"`. New chrome that must follow the palette should call `getThemedIcon`.

Lucide is also a smaller set than the inherited packs. `AppearancePage::icon()` uses `QIcon::fromTheme("appearance")`, and `launcher/resources/lucide/` has no `appearance.svg` and no `Inherits`. On the default theme that sidebar icon is empty. The same name exists under `flat` and `multimc`, so `getThemedIcon("appearance")` would find it.

Changing the icon theme emits `globalSettingsApplied`. `MainWindow::globalSettingsClosed` repaints actions that already baked a pixmap. Call sites that queried `QIcon::fromTheme` once at dialog construction do not refresh until they are created again.

### Adding a Lucide icon

```xml
<!-- launcher/resources/lucide/lucide.qrc -->
<file>scalable/example.svg</file>
```

Put the SVG at `launcher/resources/lucide/scalable/example.svg` with `stroke="currentColor"` (see `scalable/new.svg`). The freedesktop name is the filename without `.svg`. Instance-list icons still belong under the MultiMC instance folders or `IconsDir`, not only under `scalable/instances/`.

### One-time migration

On startup, if neither `ArsenalLucideIconsMigrated` nor the legacy `HackerMCLucideIconsMigrated` is true, `IconTheme` is forced to `lucide` and `ArsenalLucideIconsMigrated` is set. That overwrites a Prism/MultiMC icon choice once.

After the flag is set, a saved id is kept when `isValidIconTheme` is true. An empty or unknown id is rewritten to `lucide` both here and again in `applyCurrentlySelectedTheme`. The setup wizard does the same when icons are invalid. A valid non-Lucide choice survives later launches.

### User icon themes

`ThemeManager` creates `<data>/iconthemes` and loads each subdirectory whose `index.theme` has a `Name`. The directory name is the id stored in `IconTheme`. Settings → Appearance **Open Folder** opens that folder. **Reload All** calls `refresh()` (drops and reloads the lists) and does not by itself reapply the current theme. The combo preview looks for `scalable/settings.svg` in the theme path. Lucide has that file; a pack without it still appears, with an empty preview icon.

```ini
[Icon Theme]
Name=Example
Comment=Optional
Directories=scalable

[scalable]
Size=48
Type=Scalable
MinSize=16
MaxSize=256
```

## Widget themes

`ApplicationTheme` selects an `ITheme`. Built-ins:

| Id | What it applies |
| --- | --- |
| `dark` | Qt Fusion, palette from `ThemeTokens::dark()`, stylesheet `:/themes/arsenal.qss` |
| `bright` | Same, with `ThemeTokens::bright()` |
| `system` | Style object name captured at startup. On the first apply, native styles (`windows11`, `windowsvista`, `macos`, `system`, `windows`) only install `HintOverrideProxyStyle` and return |
| other `QStyleFactory` keys | `SystemTheme` with that style’s standard palette and an empty stylesheet. `windows11` is omitted unless `QSysInfo::productVersion()` is `11` |

An empty `ApplicationTheme` uses the captured system style name. The setup wizard, when the saved id is invalid, writes `dark` or `bright` from `QGuiApplication::styleHints()->colorScheme()`.

`ITheme::apply` clears the application stylesheet, installs the Qt style, sets the palette, then sets the stylesheet. Dark and Bright palettes come from `ThemeTokens::toPalette` (including disabled colors faded by `fadeAmount`). Glass colors are stylesheet-only; they are not palette roles.

### Stylesheet tokens

`launcher/resources/themes/arsenal.qss` is shared. Qt stylesheets have no variables, so `ThemeTokens::substitute` rewrites placeholders:

- `@name@` → `#rrggbb` (`QColor::name(HexRgb)`, alpha dropped)
- `@nameRgba@` → `rgba(r, g, b, a)` — required for any translucent fill
- `@radius@`, `@spacing@`, `@controlHeight@`, `@sidebarRowHeight@` → integers

Dark glass fills are opaque (`glassWell` / `glassFill` / `glassElevated` alpha 255). `glassHighlight` is the exception (alpha 180). Bright glass and the bright window color use alpha below 255. Both themes use accent `#c41e3a`.

A custom theme that pastes `arsenal.qss` without running `substitute` leaves the `@…@` placeholders in place. Extend tokens in `ThemeTokens` and the QSS together.

### User widget themes

`<data>/themes` is created at startup. Each subdirectory is loaded as one of:

- `theme.json` present — `CustomTheme` whose id is the directory name. The starting palette and log colors are Dark’s. Required JSON fields: `name`, `widgets` (a Qt style name, passed to `QStyleFactory`). Optional `qssFilePath` (default `themeStyle.css`), `colors` (palette role names such as `Window`, `WindowText`, plus `fadeColor` / `fadeAmount`), and `logColors`. A missing stylesheet file leaves the sheet empty; it does not keep Dark’s `arsenal.qss`.
- otherwise — every `*.qss` and `*.css` file in that directory. The id is the filename. The palette and the fallback sheet are Dark’s; a read failure keeps Dark’s sheet.

`themes/<id>/resources` is registered as the Qt search path `theme` when that directory exists. Duplicate ids are not added. Settings → Appearance **Open Folder** and **Reload All** behave the same way as for icon themes. These ids are not `dark` or `bright`, so they do not enable macOS vibrancy (below).

## macOS window chrome

`ThemeManager.mm` runs only for widget theme ids `dark` and `bright`. Other themes call `enableWindowVibrancyOnMac(false)` and keep a solid window.

When vibrancy is on:

- Only top-level `QMainWindow`s get `WA_TranslucentBackground`, `WA_NoSystemBackground`, and a backdrop. Dialogs stay solid so stacked windows do not composite through each other.
- The backdrop is an `NSVisualEffectView` with identifier `arsenal.window.vibrancy`, material `UnderWindowBackground`, blending `BehindWindow`. It is a **sibling** of the content view, inserted `NSWindowBelow`. A child of the content view paints over Qt’s layer and hides widgets. Views with that identifier that are not visual-effect views are removed (leftovers from earlier glass experiments).
- The titlebar stays a normal dragging titlebar: `NSWindowStyleMaskFullSizeContentView` is cleared, the title stays visible, `movableByWindowBackground` is off, and the window stays opaque with `backgroundColor` set from the palette window color. The titlebar is tinted transparent against that color.
- Aqua vs dark appearance follows `QPalette::Window` lightness `< 0.5` at apply time.
- `NSWindowDidChangeOcclusionStateNotification` reapplies the titlebar tint and, when vibrancy is enabled, the backdrop, including for windows that open later.

Linux and Windows titlebar and vibrancy calls are empty.
