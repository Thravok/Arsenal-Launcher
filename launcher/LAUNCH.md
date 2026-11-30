# Launch accounts and modes

`Application::launch` starts a `LaunchController`. The controller picks one account, then one of `LaunchMode::Normal`, `Offline`, or `Demo`, then builds an `AuthSession`. The instance console records the result as `Launched instance in online mode`, `offline mode`, or `demo mode`.

Online mode also probes `login.microsoftonline.com`, `session.minecraft.net`, `textures.minecraft.net`, and `api.mojang.com` before the game starts.

A launch is refused, with only a debug line, while `Application` is installing an update.

## Call path

1. `Application::launch` stores the requested mode (default `Normal`), an optional account, an optional offline name, and an optional join target.
2. `LaunchController::login` calls `decideAccount`, then `decideLaunchMode` until the result is continue or abort.
3. `launchInstance` writes the session onto the instance launch task.

Passing an account into `Application::launch` skips instance-pin lookup. Worlds, servers, the instance window, and the instance context menu do not pass one, so the pin applies.

## Which account

Instance settings (no global override), both registered in `MinecraftInstance`:

| Key | Default | Meaning |
| --- | --- | --- |
| `UseAccountForInstance` | `false` | When true, this instance does not follow the global default. |
| `InstanceAccountId` | empty | `profileId()` of the pinned account. |

`LaunchAccountUtils::accountForLaunch` is the only lookup the main window and the controller share:

- Pin off: the global default from `AccountList`.
- Pin on: the first account whose `profileId()` equals `InstanceAccountId`. A missing or empty id returns null, and the global default stays unused. Substituting it used to launch a Microsoft account on an instance pinned to The Altening, and the reverse.

The main window writes the pair from the instance account menu (`applyInstanceAccountOverride` / `clearInstanceAccountOverride`) and from instance settings (`MinecraftSettingsWidget`, “Use an account for this instance”). “Use global default” clears the pin and resets `InstanceAccountId`.

If the controller still has no account and at least one account is valid, it opens `ProfileSelectDialog`. Choosing “use as global default” there updates the default account only. It does not write the instance pin. If the account list is empty, the controller offers Manage Accounts and, on No, continues with no account (demo).

## Which mode

`decideLaunchMode` sets `m_actualLaunchMode`. `m_wantedLaunchMode` is what the caller asked for.

| Situation | Actual mode |
| --- | --- |
| No account, or the caller asked for `Demo` | `Demo` |
| Account type `Offline` | `Offline` if any stored account `ownsMinecraft()`, otherwise `Demo` |
| Selected account does not own Minecraft | `Demo` |
| State `Online` and the caller asked for `Normal` | `Normal` |
| Any other surviving state (`Offline`, or `Online` when the caller asked for `Offline`) | `Offline` |

`ownsMinecraft()` is false for `AccountType::Offline` even though creation marks the entitlement true. Offline mode therefore depends on some **other** account owning the game. The offline account’s own token is `"0"` (`"offline"` in saved JSON is rewritten to `"0"` on load). The controller does not refresh a different account to decide this, and it does not abort if another account fails to refresh.

Demo and a non-offline account forced into `Offline` replace the session with `access_token` `"0"` and `session` `"-"`. Demo also sets a version-3 UUID from `OfflinePlayer:<name>` via `MinecraftAccount::uuidFromUsername`. An offline **account** keeps the name and UUID already stored on it; `MakeOffline` is not called.

If the caller passed `offlineName`, that name is used and the dialog is skipped. Otherwise `ChooseOfflineNameDialog` runs. The last accepted name is `LastOfflinePlayerName`. Cancelling aborts.

A Microsoft account with no profile id, in `Normal` mode, must finish `ProfileSetupDialog` first. The Altening skips that dialog.

After a failed refresh the controller offers to reauthenticate. **Yes** replaces the account only for `AccountType::MSA`, through `MSALoginDialog`, then `decideAccount` runs again. Yes on any other type aborts. No aborts.

## Refresh before Normal launch

Refresh runs when the account that owns Minecraft is `Unchecked` or `Errored`, when The Altening is `Expired`, or when the caller asked for `Normal` and the state is `Offline` or `shouldRefresh()` is true. The wait is a `ProgressDialog` whose button says Abort.

`shouldRefresh()`:

- Returns false while `isInUse()` is true. Refreshing a session the game is already using invalidates that session.
- The Altening: true whenever `yggdrasilToken.extra["userName"]` (the daily alt token) is non-empty. A Normal launch then re-authenticates. The 12-hour Microsoft window is not used.
- Microsoft: false when validity is `None`; true when validity is `Assumed`; otherwise true when the access token expires within 12 hours. A missing `notAfter` is treated as 24 hours after `issueInstant`.

The Altening refresh calls `http://authserver.thealtening.com/authenticate` with the stored alt token. It does not call Yggdrasil `/refresh`. The password sent is `theAlteningPendingPassword` if one is waiting, otherwise the literal `anything`. A hard failure clears the access token and keeps the alt token so the next launch can try again. If the alt token itself is missing, refresh fails hard and the account stays expired.

`fillSession` sets `authlib_injector_base_url` to `thealtening://local` for The Altening. `typeString()` for that account is `mojang`, which is what the game receives as the user type.

## What the main window blocks

`LaunchAccountUtils::blocksLaunch` disables the main-window Launch action and the instance action-panel Launch button. It is stricter than the controller:

| State | Main window | Controller, if something else calls `Application::launch` |
| --- | --- | --- |
| No account | Blocked | Profile picker, or demo if the list is empty |
| `Expired` Microsoft (or any non-Altening) | Blocked | Reauth prompt. Not refreshed automatically |
| `Expired` The Altening that still has an alt token | Allowed | Refresh, then `Normal` if that succeeds |
| `Disabled`, `Gone` | Blocked | Reauth prompt |
| `Unchecked`, `Errored`, `Offline`, `Working`, `Online` | Allowed | Refresh when the rules above say so |

The block reason strings are `launchBlockReason`. The instance account menu disables actions for blocked accounts. “Use global default” stays enabled and only gains a tooltip when the default itself is blocked.

`blocksLaunch` applies to the main-window Launch action and the action-panel button. These entry points call `Application::launch` directly, then still run `decideAccount` / `decideLaunchMode`:

- Double-click when `EditInstanceOnDoubleClick` is false
- Instance window Launch
- Instance context menu: Launch, Launch Offline, Launch Demo
- Play from the worlds page or the servers page (`LaunchMode::Normal` plus a `MinecraftTarget`)

## Pitfalls

- A pinned id that no longer exists must stay null. Falling back to the global default launches the wrong account.
- Do not read another account’s online state when the selected account is `AccountType::Offline`. That used to start `Normal` with token `"0"`, or abort launch because a different account failed to refresh.
- The Altening “Expired” with an alt token still present is a stale access token, not a dead account. Blocking it in the UI skips the recovery refresh.
- An explicit Offline or Demo request stays offline or demo even when the Microsoft account is `Online`. Offline does not re-auth The Altening unless the state is `Unchecked`, `Errored`, or `Expired`.
- A second launch of an in-use account does not refresh. The existing access token is reused.
- The console line is the check. `online` is `LaunchMode::Normal`. `offline` and `demo` both launch with access token `"0"`.
