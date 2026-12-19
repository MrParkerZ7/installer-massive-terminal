# Massive Terminal: the user's guide

What the app does, as of version 0.1.0. The download and install steps are in the [README](README.md).

- [The window and its terminals](#the-window-and-its-terminals)
- [Groups](#groups)
- [Sending a command to many terminals](#sending-a-command-to-many-terminals)
- [The marks](#the-marks)
- [The sidebar](#the-sidebar)
- [Themes](#themes)
- [What comes back at the next start](#what-comes-back-at-the-next-start)
- [Closing](#closing)
- [What the app keeps](#what-the-app-keeps)

## The window and its terminals

- **The first start** opens one terminal, in Git Bash, in your home folder. After that the window opens what was open
  when it last closed.
- **The grid** arranges itself by the number of terminals: 1, 2×1, 2×2, 3×2, 3×3, 4×3, 4×4, 5×4 for 20, and five
  columns with more rows above that. A terminal is never narrower than 40 characters (fewer columns are used then) nor
  lower than 8 lines (the grid then scrolls).
- **Each terminal's header** shows its name, its shell, its folder (whole on hover), its state, and buttons to
  interrupt, restart, maximise, move and close it. The terminal with the keyboard has a coloured border.
- **New terminal** (Ctrl+Shift+T, or the button at the top of the sidebar) asks for the shell and the folder, starting
  from the last ones used. A new terminal always goes to *Ungrouped*.
- **Shells.** Git Bash (from Git for Windows), Windows PowerShell, PowerShell 7 when it is on `PATH`, and Command
  Prompt. Only the shells found when the app starts are offered. Your prompt, aliases and `PATH` stay as they are (what
  differs is under [The marks](#the-marks)).
- **Maximise** (Ctrl+Shift+Enter) shows one terminal over the grid; the others keep running.
- **Pasting several lines** into a shell that would run them line by line shows the lines first and asks.
- **Find** (Ctrl+Shift+F) searches the terminal's text: Enter for the next match, Shift+Enter for the one before, Esc
  closes.
- **Text size**: Ctrl+plus, Ctrl+minus, Ctrl+0, for all terminals.
- **Links.** Clicking an `http` or `https` address in a terminal opens your browser.
- Each terminal keeps 10,000 lines of text to scroll back through.

### Keys

| Key | Does |
|---|---|
| Ctrl+Shift+T / Ctrl+Shift+W | new terminal / close this one |
| Ctrl+Shift+arrow | the next terminal that way; past the edge the sidebar is on is the sidebar, below the last row the command bar |
| Ctrl+Shift+Enter | maximise, or back to the grid |
| Ctrl+Shift+F | find in this terminal |
| Ctrl+Shift+C / Ctrl+Shift+V | copy the selection / paste |
| Ctrl+plus, Ctrl+minus, Ctrl+0 | text size (8 to 32, 13 at first) |
| the menu key or Shift+F10 on a terminal's row in the sidebar | *Move to…* another group |

Every other key goes to the shell. Tab belongs to the shell too: to reach the buttons, go to the sidebar with
Ctrl+Shift+arrow and Tab from there.

## Groups

A group is a named set of terminals, each with a name, a shell, a folder and, if you like, a command to run at the
start.

- **Make one** with **New group** at the foot of the sidebar, or open the terminals you want and use **Save open
  terminals as a group…**, which keeps them running in the new group.
- **Open** (▶ beside a closed group) starts all its terminals, each in its folder, a few at a time. A start command is
  typed once the shell is ready, and the shell stays when the command ends. When opening would make more than 20
  terminals open in the window, the app asks first.
- **Interrupt all**, **Restart all** and **Close all**, over the grid, act on the group shown only. Restart all and Close
  all ask first when a terminal is busy.
- **Edit**, **Duplicate** and **Delete** change a group. A change to an open group applies to terminals started after
  it. Deleting a group closes its terminals and never touches the folders.
- **Several groups can be open** at once. Those you are not looking at keep running and lose no output.
- **Move a running terminal** to another group, or out to *Ungrouped*, by dragging its header (or its row in the
  sidebar) onto that entry, or with **Move to…** in its header. It keeps running as it is, and its row in the saved
  group goes with it. Taking a group's last terminal asks first, since the group is deleted with the move.
- A folder or a shell that is not there makes that one terminal fail, with the reason shown; the rest open.
- Groups are saved as you change them, with the version before kept as a backup. A start command is saved as plain
  text, so do not put a password in one.

## Sending a command to many terminals

The **command bar** under the grid sends what you write to the terminals of the group on screen (or of *Ungrouped*),
never to another group's.

- **Enter** sends the text and an Enter key. **Shift+Enter** adds a line. **Up** and **Down** bring back the last 50
  commands sent to that group.
- **Ticks.** Each terminal's header has a tick box. Once one is ticked, only ticked terminals get the text, their
  borders show it, and the bar says how many (`3 of 6`, *Send to 3*). With every tick off nothing is sent until you
  press **All**.
- **After sending**, the bar names the terminals that were already running something (they got the text too, as if you
  had typed it) and those left out because they had ended. A terminal still starting gets the text once it has started.
- **A full-screen program** such as `vim` or `less` in a chosen terminal is named first, and you choose to send to it,
  skip it or cancel.
- **Type in all** copies each key and paste in one terminal to all the others: to answer a password prompt or a `y/n`
  question in all of them at once. Their borders turn red. It goes off with its button, with Esc twice, when you change
  group, ticks or terminals, maximise one, or leave the app.
- Nothing written in the bar or typed this way is saved by the app.

## The marks

Each terminal's header, and its row in the sidebar, say what it is doing:

| Mark | Means |
|---|---|
| ❯ Idle | at a prompt |
| ▶ Running 2m 05s | a command is running, for this long |
| ✖ Command failed (3) | at a prompt; the last command ended with this code. The terminal works as ever |
| ◆ Attention | it rang or sent a notification while you were not looking at it |
| ● Live | its shell says nothing about what it does |
| ◌ Starting · ■ Ended (0) · ▲ Failed | the shell is starting, has ended, or did not start |

- Under each entry of the sidebar are its counts, worst first; click one to go to the first such terminal.
- A terminal that asks for attention while the app is behind other windows flashes its taskbar button.
- **What it cannot see.** A program that asks a question without ringing, as most `y/n` and password prompts do, shows
  only *Running*.
- **How it knows.** The app has each shell print marks that are never shown, after your own settings have loaded: Git
  Bash starts from a file of the app's that loads your own profile first, PowerShell gets an addition after your
  profile, and Command Prompt a mark in its `PROMPT`. To start your shells untouched, add `"shellMarks": false` to
  `%APPDATA%\massive-terminal\settings.json`; they then show *Live*.
- **What differs because of the marks:**
  - Command Prompt never shows *Command failed*, and a batch log you redirect to a file holds the marks' bytes. Typing
    `prompt …` or `@echo off` at its prompt makes it show *Running* until you restart it; a `PROMPT` set in your
    environment is kept, with the marks around it.
  - Git Bash is not a login shell: `logout` says so (use `exit`) and `~/.bash_logout` is not run. After `exec bash` the
    terminal shows *Running* until you restart it.
  - PowerShell starts without its copyright lines.
- **Interrupt** sends Ctrl+C: the command stops and the shell stays. **Restart** ends the shell and starts the same one
  in the same folder.

## The sidebar

- It lists **Ungrouped** first, then the groups, each with its number of terminals and *open* or *closed*.
- **Each entry's arrow** shows or hides the list of its terminals, so several groups can be listed at once. Until you
  press an entry's arrow, it lists its terminals only while it is the one shown; after that it stays as you left it,
  also at the next start.
- **Any side.** *Sidebar position* (beside *Hide*) puts it on the **Left**, **Right**, **Top** or **Bottom**. Moving it
  restarts no terminal.
- **Any size.** Drag its inner edge: 160 to 480 pixels wide at a side, 1 to 6 lines at the top or the bottom.
  Double-click the edge for the starting size.
- **At the top or the bottom** it is a bar of tabs that wrap onto its lines and scroll past them.
- **Hide** folds it to a thin strip that keeps *Show* and *New terminal*.

## Themes

**Theme**, at the top of the sidebar, picks **Follow Windows** (at first), **Dark** or **Light**. A pick re-colours the
window and every terminal at once; each keeps its text and its size. A *Dark* or *Light* pick holds when Windows changes
its own setting.

## What comes back at the next start

What was open when the app closed is open again:

- the same groups with the same terminals in the same order, and the terminals in *Ungrouped*;
- the group you were looking at, with the same terminal in focus, maximised if it was;
- the ticks of each group;
- the window at its size and place.

It is saved as it changes, so it comes back after a crash or a power cut too.

The shells are new ones, and **a group's start commands run again**, as **Open** runs them: a command that does harm
when run twice runs again too. The terminals' text and what you typed are not kept.

To start clean, close the terminals before you quit. When the app cannot get that far, delete
`%APPDATA%\massive-terminal\session.json`.

## Closing

- **Closing a terminal**, restarting it or quitting the app ends the shell and what it started in that terminal, a
  running server included, and a PowerShell background job too.
- **Quitting asks first** when a terminal is still running something.
- **Not ended:** a program that left the terminal (one started with `start`, or a Windows service), and a job put in
  the background with `&` in a shell you then left with `exit` (quitting the app does end that one).
- **One copy at a time.** Starting the app again, installed or portable, brings the open window to the front.

## What the app keeps

Everything is in `%APPDATA%\massive-terminal`:

| File | Holds |
|---|---|
| `groups.json` (and `groups.json.bak`, the version before) | your groups: names, and each terminal's name, shell, folder and start command |
| `settings.json` | the theme, the text size, the sidebar's side, size and lists, the last shell and folder used |
| `session.json` | what was open, for the next start |
| `window.json` | the window's size and place |

Never kept: the terminals' text, what you type into a terminal or the command bar, and the commands sent from the bar.
A damaged file is kept beside a new one, and the app says so.
