# Instance home

The main window replaces Prism’s `mainToolBar` and `instanceToolBar` with two widgets built in `MainWindow`: a chrome bar above the instance grid, and a fixed 340px `InstanceActionPanel` beside it. Both toolbars are removed from the `QMainWindow` and kept hidden (`enforceLegacyToolbarsHidden`). `ToolbarsLocked` is still saved; locking it does not bring those bars back.

Styles for the object names below live in `launcher/resources/themes/arsenal.qss`. Dynamic properties only take effect after `unpolish` / `polish`, which the panel does when it sets them.

## Chrome bar

`instanceChromeBar` holds Add Instance, the Folders menu, **Hide names**, and the global account button (`accountMenuButton`). **Hide names** writes `NameProtectMaskAccounts`.

The bar is visible when the menu bar is native (macOS) or when `MenuBarInsteadOfToolBar` is false. With that setting true on other platforms, the menu bar is shown and the chrome bar is hidden. The side panel stays either way. Alt still toggles the menu bar when it is not native and the setting is false.

The window context menu drops the main-toolbar toggle and adds the status-bar and lock-toolbars actions.

## Side panel modes

`InstanceActionPanel::setDetailMode` shows one of two pages:

| Mode | Widget | When |
| --- | --- | --- |
| Home | `instancePanelHome` | No instance selected |
| Detail | `instancePanelDetail` | `InstanceView` current index is a real instance |

`setDetailMode` returns immediately when the mode is already that value. Callers still have to push the header, chips, and account text.

`InstanceView::currentChanged` calls `instanceChanged`:

- A valid id selects that instance, switches to detail, and stores `SelectedInstance`.
- An invalid index clears `SelectedInstance`, then calls `selectionBad`.

`InstanceList::dataIsInvalid` calls `selectionBad` without clearing the setting. `selectionBad` paints the home page, then `setSelectedInstanceById` restores `SelectedInstance` when that id still exists. `setSelectedInstanceById` does nothing for a null id. After `instanceChanged` has already cleared the setting, the restore is a no-op.

Running, profiler, and current-row data changes are collapsed with `scheduleInstanceUiRefresh` (`QTimer::singleShot(0)`). If the selection is gone when that timer fires, the callback returns and does not rebuild the home page. `selectionBad` refreshes the home immediately.

## Home page

Shown only while nothing is selected. The widgets are still updated in the background in the cases below.

- **Brand.** `Application::getThemedIcon("logo")`, `LAUNCHER_DISPLAYNAME`, and the subtitle “Select a client, or add a new one.”
- **Recent.** Up to five instances whose `lastLaunchTime` is greater than 0, newest first. The meta line is the `net.minecraft` component version and, when `ShowGameTime` is on and total playtime is greater than 0, that duration (`ShowGameTimeWithoutDays` drops the day count). A click emits `recentInstanceRequested`, which selects that id.
- **Name Protect line.** Global settings only: “NameProtect on” or “NameProtect off”, the self alias when filtering is on and the alias is non-empty, and “names hidden” when account masking is on. It does not read `config/arsenal-nameprotect.json`.
- **Add.** Triggers `actionAddInstance` (same shortcut as the chrome button, `QKeySequence::New`).

`lastLaunchTime` is written in `BaseInstance::setMinecraftRunning(true)`, and only when `RecordGameTime` is true. `LauncherPartLaunch::proceed` is what flips that flag, after the game process is up and the launch script has been sent. Creating an instance, or failing before that point, does not add a recent row. Turning off `RecordGameTime` stops new timestamps; older ones remain.

The recent list and the Name Protect line refresh when the instance list changes and nothing is selected, on a language change with nothing selected, when **Hide names** toggles, and whenever global settings close (including while a detail page is showing).

## Detail page

| Control | Action |
| --- | --- |
| Icon (`instancePanelIconButton`) | `actionChangeInstIcon` |
| Name (`instancePanelName`) | `actionRenameInstance` |
| Edit (footer gear) | `actionEditInstance` |
| Launch (`launchPrimaryButton`) | `on_actionLaunchInstance_triggered` |
| Kill (`instancePanelKillButton`) | `on_actionKillInstance_triggered` |
| More | Group, instance folder, export, copy, delete, shortcut |

Launch uses `MenuButtonPopup`. Its menu is the same `QMenu` as `actionLaunchInstance`, rebuilt by `MinecraftInstance::populateLaunchMenu` (offline, demo, profilers). The button body and the menu arrow are different: the body runs the launch slot; the arrow only opens that menu.

Launch and Kill share one footer slot (`min-height` / `max-height` 40 in the stylesheet, matching `kFooterButtonHeight`). While the instance is running, Launch is hidden and Kill is shown. They are never both visible.

Launch is enabled only when an instance is selected, `canLaunch()` is true, it is not running, and `LaunchAccountUtils::blocksLaunch` is false for `accountForLaunch`. `canLaunch()` is “version is not broken and the instance is not running.” It does not look at accounts. A blocked account disables the button and sets its tooltip to `launchBlockReason`. The slot still checks `blocksLaunch` and shows “Launch blocked” if something invokes it anyway. Kill requires a running instance. `Application::launch` is called with no account argument, so the instance pin applies.

### Status chips

`buildInstanceStatusChips` appends, in order, skipping empty text:

| Chip | Tone property | When |
| --- | --- | --- |
| Minecraft version | `neutral` | `net.minecraft` component is non-empty |
| Playtime | `neutral` | `ShowGameTime` and total playtime > 0 |
| `Running` | `success` | `isRunning()` |
| `Crashed` | `danger` | not running, and `hasCrashed()` |
| `Broken` | `danger` | `hasVersionBroken()` |
| `Update` | `warning` | not broken, and `hasUpdateAvailable()` |

Labels are `instanceStatusChip`. The container hides when every chip was skipped. `arsenal.qss` styles `tone` values `success`, `danger`, and `warning`. `neutral` keeps the base rule. A new tone needs both the enum and a `[tone="…"]` rule.

The status-bar left label is `shortInstanceStatusLine`. It repeats version, playtime, running, crashed, and broken in one sentence, and it does not mention an available update.

### Launch account

The picker shows whatever `LaunchAccountUtils::accountForLaunch` returns for the selection. `launchBlocked` is set on `instanceAccountPicker`, `instanceAccountMeta`, and `instanceAccountCaption`. The stylesheet turns that border and those two labels danger-colored. A left click on the row opens the same menu as the arrow (`instanceAccountMenuButton`).

`repopulateInstanceAccountMenu` rebuilds the menu on `aboutToShow`:

1. Regular accounts, then a **The Altening** section when both kinds exist.
2. **Use global default**, checked when `UseAccountForInstance` is false. It stays enabled when the default account is blocked; the tooltip says so.
3. Manage Accounts.

Choosing an account sets `UseAccountForInstance` to true and `InstanceAccountId` to that `profileId()`. **Use global default** sets the flag false and resets `InstanceAccountId`. Accounts that `blocksLaunch` are disabled. The check mark is the pinned id, or the effective account when the pin is off.

Captions:

| Situation | Caption |
| --- | --- |
| Account present, launch blocked | `launchBlockReason` |
| Pin off | Follows the global default |
| Pin on and the account exists | Pinned to this instance only |
| Pin on and the account is gone | Pinned account was removed |
| No account at all | Add an account in Settings |

Which account actually launches, and online versus offline versus demo, is decided later in `LaunchController`. This panel only displays the account and gates its own Launch button.

## Grid play control

`ListViewDelegate` paints a 22px circle on the lower-right of the 64px icon (`playButtonRect`). It is drawn on hover or selection, and always while the instance is running (a red stop square instead of a play triangle). It is omitted when `canLaunch()` is false and the instance is not running, so a broken instance has no control.

Mouse press selects that card (`setCurrentIndex` plus `ClearAndSelect`), which updates `m_selectedInstance` before release. Release emits `playControlActivated` only when the pointer is still on that card and inside the button rect expanded by 2px, and only when `canLaunch()` or `isRunning()` is true. The handler ignores the index and uses `m_selectedInstance`: Kill if that instance is running, otherwise the launch slot.

The circle does not consult `blocksLaunch`. A card can show play while the panel Launch button is disabled. The click then hits the “Launch blocked” warning.

Double-click is separate (`instanceActivated`). `EditInstanceOnDoubleClick` opens the instance window when `canEdit()` is true. Otherwise it calls `Application::launch` directly and does not run the `blocksLaunch` check that the panel button uses.

A progress overlay (`ProgressValueRole` / `ProgressMaximumRole`) dims the card while `0 < value < maximum`. It does not replace the play control.

## Pitfalls

- Calling `setDetailMode(true)` again does not refresh chips or the account line.
- The recent list is not “newest instance” and not the current selection. It is `lastLaunchTime`, and that stamp is skipped when `RecordGameTime` is off or the game never reached `proceed()`.
- Do not enable the grid play control with the same predicate as the panel Launch button unless you also want it to hide for a blocked account. Today those checks differ on purpose: the grid only knows `canLaunch()` and `isRunning()`.
- Keep Launch and Kill mutually exclusive. The stylesheet sizes them as one primary slot.
- An invalid current index clears `SelectedInstance` before `selectionBad` runs, so that path cannot restore the previous id. Restoration is for `dataIsInvalid`.
- A queued UI refresh does not repair the home page if the selection was cleared before the timer fired.
