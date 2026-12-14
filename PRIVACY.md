# PlayMode privacy policy

**Last updated:** 13 December 2026

**Applies to:** PlayMode 0.1.0 and later versions, until this page says otherwise. Anything that only applies from
version 0.2.0 on is marked as such.

PlayMode is a Windows tray app. When you switch to play mode it closes or freezes the apps and services you chose,
and when you switch back it brings back what was running. It is published by ralphk-86 on GitHub. This page explains
what PlayMode looks at on your PC, what it saves, what it sends over the internet, how long things are kept, and how
to turn things off or delete them.

## The short version

- PlayMode has no account, no telemetry, no analytics, no ads and no crash reporting. It does not send anything about
  you, your PC, your apps or your settings to the maintainer or to anyone else.
- Everything it saves stays on your PC, in plain text files you can open, edit and delete.
- The only network traffic PlayMode starts itself is: checking GitHub for a new version (you can turn this off),
  downloading an update when you click *Install now*, and, only if your profile stops Proton VPN's services, a quick
  check that your internet connection still works.

## What PlayMode looks at on your PC

To suggest a profile, and to switch modes, PlayMode reads:

- **Running programs:** their names, file paths, process IDs, Windows session and memory use.
- **Visible windows and their titles:** to tell which programs have a window open, and to find a window that an app
  pops up when it is started again, so PlayMode can close or hide it as your rule says.
- **Programs that start with Windows:** the "Run" entries in the registry (for your account and for all users) and
  the Startup folders, including where their shortcuts point and whether each entry is turned on.
- **Windows services:** their names, display names, whether they are running, and which program file they run.
- **Installed programs:** the description stored in a program's file, its app ID, and whether apps from PlayMode's
  built-in catalog are installed (it checks whether known files exist).
- **WSL and Tailscale:** whether WSL is running and which distros are running (through `wsl.exe`), and whether
  Tailscale is connected (through Tailscale's own `tailscale status` command).
- **When you signed in to Windows:** to notice that you signed in again while still in play mode, so it can restore
  your apps.
- **Mouse acceleration (from 0.2.0):** Windows' "Enhance pointer precision" setting, only if a profile has the
  *Turn off mouse acceleration while playing* option switched on. It is off by default.

All of this stays on your PC. The scan only fills the lists in the settings window and the output of
`playmodectl scan`; the scan itself is not saved. PlayMode saves only what you put in a profile, and the short
records described below. The titles read from your windows are never saved or logged.

## What PlayMode saves, and where

`%APPDATA%` and `%LOCALAPPDATA%` are folders in your own Windows user profile (usually
`C:\Users\<you>\AppData\Roaming` and `C:\Users\<you>\AppData\Local`).

| File or setting | What is in it | When it is written | How long it is kept |
|---|---|---|---|
| `%APPDATA%\PlayMode\config.json` | Your profiles: their names, the apps in each (process names, file paths, how to start them again and with which options), the services to stop, your never-touch list and profile options. | When you save in the settings window (you can also edit it by hand). | Until you change or delete it. |
| `%APPDATA%\PlayMode\config.json.bak` | The previous version of `config.json`. | Each time you save in the settings window, replacing the last copy. | Until the next save, or until you delete it. |
| `%LOCALAPPDATA%\PlayMode\state.json` | The current mode and profile, when play mode started, the apps PlayMode closed or froze (name, file path, process IDs), whether Tailscale was connected, the report of the last switch, and from 0.2.0 your mouse acceleration values from before play mode. | At every switch. | The list of closed apps (and the saved mouse values) is kept only while you are in play mode, so they can come back even after a crash or reboot. Switching back to dev mode replaces the file with just the mode and the last report. |
| `%LOCALAPPDATA%\PlayMode\state.json.bad` | A copy of `state.json`. | Only if `state.json` could not be read, so the record of what to restore is not lost. | Until you delete it. |
| `%LOCALAPPDATA%\PlayMode\settings.json` | Tray choices: the profile you picked, whether automatic update checks are on, when the last check ran, and the newest version you were told about. | When one of these changes. | Until you delete it. |
| `%LOCALAPPDATA%\PlayMode\playmode.log` | A dated line for each thing PlayMode did: switches and which apps they affected, reports, errors (these can include file paths and Tailscale's own error messages), update checks and downloads. The tray app and `playmodectl` both write to it. | While PlayMode runs. | It has no size limit and is never trimmed: it is kept until you delete it. |
| `%TEMP%\PlayMode-update\` | The downloaded installer. | Only after you click *Install now* for an update. | Replaced at the next update. Otherwise kept until you or Windows clean up your temporary folder. |
| `PlayMode` value under `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` | The path to `PlayMode.exe`. | Only if you choose to start PlayMode with Windows. | Until you turn it off or uninstall. |
| Your user `Path` variable | The PlayMode folder, so `playmodectl` works in a terminal. | Only if you choose it at install. | Until you uninstall. |
| Windows mouse settings (from 0.2.0): `MouseSpeed`, `MouseThreshold1`, `MouseThreshold2` under `HKCU\Control Panel\Mouse` | Windows' own setting, not a PlayMode file. | Only if a profile turns the mouse option on: acceleration is turned off in play mode and your previous values are put back when you switch back. | Not applicable. |

**Only if you set up service control** (this asks for admin rights once):

| File or setting | What is in it | How long it is kept |
|---|---|---|
| `C:\Program Files\PlayMode\Helper` | The small helper program, and `services.json`: the list of services you approved. | Until you remove service control. |
| Two scheduled tasks, `\PlayMode\ServicesStop` and `\PlayMode\ServicesStart` | They run the helper when PlayMode asks. They have no schedule of their own. | Until you remove service control. |
| `C:\ProgramData\PlayMode\request.json` and `result.json` | The last request (which services to stop or start) and its result. | Replaced each time the helper runs, until you remove service control. |
| `C:\ProgramData\PlayMode\svc-state.json` | The services the helper stopped and should start again. | Deleted when the helper starts them again. |
| `C:\ProgramData\PlayMode\helper.log` | A dated line for setup (including your Windows account's security ID, a number Windows uses to identify the account, and the approved services), for each stop and start (which services worked and which failed), and for errors. | It has no size limit and is never trimmed: it is kept until you remove service control. |

During setup PlayMode also writes two short temporary files (the service list and the scheduled-task definition) to
a temporary folder and deletes them straight away.

## What PlayMode sends over the internet

### 1. Checking for updates (optional)

- **Where to:** `https://api.github.com/repos/ralphk-86/PlayMode/releases/latest` (GitHub).
- **When:** about a minute after the tray app starts, and after that at most once a day (it looks every hour whether
  a day has passed). Automatic checks never run in play mode or during a switch. A check also runs whenever you click
  *Updates → Check now* in the tray menu.
- **What is sent:** an ordinary HTTPS request with `PlayMode/<version>` as its user agent and a header asking for
  GitHub's JSON format. Nothing about your PC, your apps or your settings is sent.
- **How to turn it off:** tray menu → *Updates* → untick *Check for updates automatically*. A check you start by hand
  still runs. The `playmodectl` command line never checks for updates.

### 2. Downloading an update (only when you click *Install now*)

- **Where from:** this repository's own release files at `https://github.com/ralphk-86/PlayMode/releases/download/...`.
  GitHub then sends the file from its download server, `release-assets.githubusercontent.com`.
- **What is downloaded:** `SHA256SUMS.txt` and the installer for the new version. PlayMode runs the installer only if
  its checksum matches.
- **What is sent:** an ordinary HTTPS request with the same `PlayMode/<version>` user agent.
- A portable copy (the zip) never downloads updates; it opens the release page in your browser instead.

### 3. Web pages opened in your browser

These open in your normal web browser, only when you click them:

- *What's new*, or the update notice of a portable copy, opens the release page on github.com.
- If the .NET Desktop Runtime is missing, the installer offers to open Microsoft's download page
  (`dotnet.microsoft.com`).

### 4. Internet check after stopping Proton VPN

Only the service helper does this, and only right after it stopped a service whose name starts with `ProtonVPN`
(Proton VPN's kill switch can leave a PC offline). It waits two seconds, then opens a connection to `1.1.1.1` on
port 443 (Cloudflare) and, if that fails, to `8.8.8.8` on port 53 (Google), and closes it without sending any data.
If neither works, it runs Proton's own `ProtonVPN.RestoreInternet.exe` and checks once more. To avoid this, don't add
Proton VPN's services to a profile.

### 5. Tailscale and WSL

If a profile includes Tailscale, PlayMode runs Tailscale's own command-line tool (`tailscale status`, `tailscale down`
and `tailscale up`). PlayMode sends nothing itself: Tailscale talks to its own servers, under Tailscale's privacy
policy, just as when you connect or disconnect it yourself. For WSL, PlayMode runs `wsl.exe` on your PC, which needs
no network.

### Who sees these requests

Like any request on the internet, GitHub sees your IP address, the time and the user agent of the update check and
download, and Cloudflare or Google see the IP address of the internet check. Their own policies apply, for example
the [GitHub General Privacy Statement](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement).
The maintainer receives nothing from these requests, apart from the download count that GitHub shows publicly for
each release file.

## Your controls

- **Update checks:** turn the automatic check on or off under *Updates* in the tray menu.
- **Start with Windows:** turn it on or off in the tray menu.
- **Service control:** it is only set up if you choose to. `playmodectl remove-helper` removes the helper, its two
  scheduled tasks and `C:\ProgramData\PlayMode` (including `helper.log`). It asks for admin rights once.
- **Mouse acceleration (from 0.2.0):** off by default, set per profile in the settings window.
- **Your settings:** edit them in the settings window, or open `config.json` with *Open the settings file*.
- **Deleting your data by hand:** first switch back to dev mode (click the tray icon, or run `playmodectl off`),
  because `state.json` is PlayMode's record of what to bring back. Then quit PlayMode and delete
  `%APPDATA%\PlayMode`, `%LOCALAPPDATA%\PlayMode` and `%TEMP%\PlayMode-update`.

## Uninstalling

The uninstaller (*Settings → Apps → Installed apps → PlayMode → Uninstall*, or `winget uninstall ralphk-86.PlayMode`):

- switches you back to dev mode first if you are in play mode;
- removes service control if you set it up, which asks for admin rights once. If you say no there, service control
  stays: you can then delete the two scheduled tasks (Task Scheduler, folder *PlayMode*) and the folders
  `C:\Program Files\PlayMode` and `C:\ProgramData\PlayMode` as an administrator;
- removes the *Start with Windows* entry and the `Path` entry;
- if you have saved settings, asks *Also delete your PlayMode settings and profiles?*. Yes deletes
  `%APPDATA%\PlayMode` and `%LOCALAPPDATA%\PlayMode` (settings, state, tray choices and the log). No keeps them.

A silent uninstall (one that shows no windows, which is how winget normally uninstalls) does not ask, and keeps
both folders. The uninstaller never deletes `%TEMP%\PlayMode-update`. Delete anything left over by hand, as
described above.

For the portable zip: run `playmodectl off`, then `playmodectl remove-helper` if you set up service control, then
delete the PlayMode folder and the folders listed above.

## Changes to this policy

Changes are published by updating this file in the PlayMode repository. The date at the top shows the last change,
and every earlier version is in the file's history:
<https://github.com/ralphk-86/PlayMode/commits/main/PRIVACY.md>.

## Contact

Questions about this policy: [open an issue](https://github.com/ralphk-86/PlayMode/issues). To report a security
problem privately, follow [SECURITY.md](SECURITY.md).
