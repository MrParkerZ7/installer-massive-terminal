# Massive Terminal

**A Windows terminal app that runs and controls groups of terminals: save a set of shells once, open them all in
one click, see what each one is doing at a glance, and send one command to many of them.**

> ⬇️ **[Download the latest release](../../releases/latest)**

This repository is the download home of Massive Terminal. It holds this page, the user's guide
([SPEC.md](SPEC.md)) and the licences; each release under *Releases* holds the installer, the portable zip, their
checksums and the third-party notices. The source code is not public.

![A group of six terminals in the dark theme: three running, one whose last command failed, two idle, and a command typed for all six](screenshots/groups.png)

![One command typed in the bar under the grid, to be sent to the three ticked terminals of six](screenshots/send-to-many.png)

![The light theme, with the sidebar at the top as a bar of tabs](screenshots/light-sidebar-top.png)

---

## What it does

- **Many terminals in one window.** Git Bash, PowerShell and Command Prompt side by side in one grid that arranges
  itself: 20 at a time, and more.
- **Groups.** A group is a set of terminals saved once, each with a name, a shell, a folder and, if you like, a command
  to run at the start. One click opens the whole group. Groups you are not looking at keep running.
- **Each terminal's state at a glance.** Its header and the sidebar say whether it is at a prompt, running a command
  (and for how long), or whether its last command failed, without your opening it.
- **One command to many terminals.** The bar under the grid sends what you write to every terminal of the group on
  screen, or only to the ones you tick. *Type in all* copies each key you type in one terminal to the others, to answer
  a password prompt or a `y/n` question in all of them at once.
- **Move a running terminal** to another group by dragging it; it keeps running as it is.
- **What was open comes back** at the next start: the same groups and terminals, the group you were looking at, the
  window where it was.
- **Your prompt, aliases and `PATH` stay.** The app adds only the hidden marks it reads each shell's state from
  ([what differs](SPEC.md#the-marks)).
- **A sidebar of any size on any side**, a dark and a light theme, or follow Windows.

### Keys

| Key | Does |
|---|---|
| Ctrl+Shift+T / Ctrl+Shift+W | new terminal (shell and folder) / close this one |
| Ctrl+Shift+arrow | move to the terminal that way; past the edge the sidebar is on is the sidebar, below the last row the command bar |
| Ctrl+Shift+Enter | maximise this terminal, or back to the grid |
| Ctrl+Shift+F | find in this terminal |
| Ctrl+Shift+C / Ctrl+Shift+V | copy / paste (several lines into a shell that would run them are shown first) |
| Ctrl+plus, Ctrl+minus, Ctrl+0 | text size |

Every other key goes to the shell.

### What each terminal is doing

| Mark | Means |
|---|---|
| ❯ Idle | at a prompt |
| ▶ Running 2m 05s | a command is running, for this long |
| ✖ Command failed (3) | at a prompt; the last command ended with this code. The terminal works as ever |
| ◆ Attention | it rang or sent a notification while you were not looking at it |
| ● Live | its shell says nothing about what it does |
| ◌ Starting · ■ Ended (0) · ▲ Failed | the shell is starting, has ended, or did not start |

A program that asks a question without ringing, as most `y/n` and password prompts do, shows only *Running*.

The full guide to the window, groups, sending commands, the marks, the sidebar and what comes back at the next start
is in **[SPEC.md](SPEC.md)**.

---

## Download & install

Download one file from the **[latest release](../../releases/latest)**:

| System | Installer | Portable |
|---|---|---|
| **Windows 11** (x64) | `Massive-Terminal-Setup-0.1.0.exe` | `Massive-Terminal-0.1.0-win-x64.zip` |

Each release also has `SHA256SUMS.txt`, to check a download (below), and `THIRD-PARTY-NOTICES.txt`.

### Requirements

- Windows 11, x64.
- [Git for Windows](https://gitforwindows.org/), for its Git Bash. PowerShell and Command Prompt come with Windows, and
  the app offers only the shells it finds.

### Install

Run `Massive-Terminal-Setup-0.1.0.exe`. It installs in one click, for you alone, with no administrator rights, into
`%LOCALAPPDATA%\Programs\massive-terminal`, puts **Massive Terminal** in the Start menu and starts the app. Installing a
later version over it keeps your groups and settings.

> ⚠️ **Close the app yourself first when a terminal is busy.** If the app is running, the installer (and the
> uninstaller) asks to close it, and **OK** ends it at once, with everything running in its terminals, a server
> included, without the question the app itself asks.

### Portable

Extract `Massive-Terminal-0.1.0-win-x64.zip` into a folder of its own (its files are at the top of the zip, with no
folder around them), and run `massive-terminal.exe` from there. Nothing is installed.

The installed app and the portable one keep their data in the same folder, `%APPDATA%\massive-terminal`, and only one
copy runs at a time: starting a second one only shows the first.

### Uninstall

Windows Settings, *Apps*, *Installed apps*, **Massive Terminal 0.1.0**, *Uninstall* (the warning above applies). Your
groups, settings and what was open stay in `%APPDATA%\massive-terminal`; delete that folder too to remove them. The
portable app is removed by deleting its folder.

### Unsigned

The installer and the app are not signed. Windows may stop the installer, or the portable `massive-terminal.exe` the
first time it runs, with *Windows protected your PC*: choose **More info**, then **Run anyway**. Where Windows' *Smart
App Control* is on, it may refuse to run the program at all.

### Check a download

In PowerShell, in the folder you downloaded to:

```powershell
(Get-FileHash .\Massive-Terminal-Setup-0.1.0.exe -Algorithm SHA256).Hash -eq '<the hash on its line in SHA256SUMS.txt>'
```

`True` means the hash matches (PowerShell prints it in capitals and the file has it in small letters; `-eq` ignores
the case). That proves the file is the one this release published, unchanged on the way. It does not prove who built
it: the build is unsigned, and the checksums come from the same account as the files.

---

## What it keeps and sends

- **Everything it keeps is in one folder**, `%APPDATA%\massive-terminal`: your groups, your settings, what was open and
  the window's place. A start command is kept there as plain text, so do not put a password in one.
- **It does not keep** the terminals' text, or what you type into a terminal or the command bar. Git Bash and
  PowerShell keep their own history of what they ran, as they always do.
- **No account, no telemetry, no automatic update,** and its spell checker is off. A web address in a terminal opens
  your browser only when you click it. What runs in your terminals reaches the network as those programs do.

## Known issue

Thai text can be drawn wrongly while a line is being edited in a terminal; what the shell holds is right. It comes from
Windows' own console layer, which the app runs its shells on.

## Licence

Massive Terminal is under the MIT licence: [`LICENSE`](LICENSE). The open-source parts bundled in it, with their
versions, licences and licence texts, are in [`THIRD-PARTY-NOTICES.txt`](THIRD-PARTY-NOTICES.txt). Every copy of the
app carries both beside `massive-terminal.exe` (the licence as `LICENSE.txt`), with Electron's own
`LICENSE.electron.txt` and `LICENSES.chromium.html`.

## Report a problem

Open an issue in this repository's **[Issues](../../issues)**. A security problem goes through
**[Report a vulnerability](../../security/advisories/new)** (GitHub's private reporting), never an open issue.

## How a release is made

Each release is built on the maintainer's PC with `npm run dist:public`, checked there (the build's settings, a start
and a close, the licences, and that nothing personal is in what is published), and published here with GitHub's `gh`
command. There is no CI yet.
