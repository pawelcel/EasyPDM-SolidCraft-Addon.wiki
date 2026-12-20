# Installation

## What you need

- **SolidCraft 0.60** or later (tested on 0.60.1 and 0.66.0); drawings need 0.66.
- An **EasyPDM 0.9** server, and your login to it in the browser.
- From the [latest EasyPDM for SolidCraft release](https://github.com/pawelcel/EasyPDM-SolidCraft-Addon/releases/latest):
  `EasyPDM_SolidCraft_Companion_win-x64_vX.zip` (Windows) or
  `EasyPDM_SolidCraft_Companion_linux-x64_vX.zip` (Linux). It holds the companion program and
  the plugin. Nothing else to install: no .NET, no Python.

## Step by step

### 1. Unpack the companion where it will stay

Unpack the zip into a folder it can stay in — autostart (step 5 below) remembers the program's place:

- **Windows:** e.g. `C:\Users\<you>\EasyPDM` — the program is `easypdm-companion.exe`.
- **Linux:** e.g. `~/.local/opt/easypdm-companion` — the program is `easypdm-companion`.

Open a terminal in that folder (Windows: PowerShell, *Open in Terminal* on the folder). The
commands below are written for Linux; on Windows type `.\easypdm-companion.exe` instead of
`./easypdm-companion`.

### 2. Sign the companion in to EasyPDM

```
./easypdm-companion login --server http://192.168.1.10:5000
```

with your server's address. Your browser opens EasyPDM and asks whether to let the companion sign
in, showing a code — the same one the terminal shows — and the address of the computer that
asked (in red when it is not this one). Click **Allow**.

![EasyPDM in the browser asking whether to let a program sign in](images/device-login.png)

### 3. Prepare the plugin for this computer

```
./easypdm-companion setup-solidcraft
```

It writes `Documents/EasyPDM/easypdm-solidcraft.zip`: the plugin with this computer's outbox
folder filled in, and creates that folder.

### 4. Install the plugin in SolidCraft

In SolidCraft: **Preferences** (the gear icon, top right) **→ Plugins → Install plugin…**, pick
`Documents/EasyPDM/easypdm-solidcraft.zip`.
The install dialog lists what the plugin asks for:

- tick **Reading and writing files**,
- for **“outbox”**, choose the folder `Documents/EasyPDM/outbox`,
- **Install**.

Without both, Upload's **Run** button stays off with *"permissions that have not been granted:
file"* — remove the plugin (Preferences → Plugins → **Remove**) and install it again.
Installed, it shows under Preferences → Plugins:

![SolidCraft Preferences → Plugins with the EasyPDM plugin installed and turned on](images/solidcraft-plugin-installed.png)

### 5. Let the companion start with your session

```
./easypdm-companion autostart
```

From now on its icon sits in the system tray whenever you log in to your computer, and it tells
you how each upload or download went in a desktop notification. Start it now without logging out
by double-clicking the program, or:

```
./easypdm-companion
```

The icon's menu shows what the companion is doing and how the last request ended, and has
**Download**, **Folder…**, **Log in…** / **Log out**, **Start with the computer** (autostart on
or off), **Show the log** and **Quit**. The log is `companion.log` in `%LOCALAPPDATA%\EasyPDM` on
Windows, `~/.local/state/EasyPDM` on Linux.

![The EasyPDM companion's menu in the system tray: status, last result, Download, Folder, Log out, Start with the computer, Show the log, Quit](images/companion-tray-menu.png)

(`./easypdm-companion watch` in a terminal does the same work and shows it line by line — handy
the first time. Only one of them serves the outbox at a time: quit the icon first.)

### 6. Let downloads open in SolidCraft

SolidCraft: **Preferences → Assistant**, section *Agents through MCP*, tick **Let AI agents
connect**. The companion opens a downloaded design through this local channel; it listens only on
this computer. Without it, downloads are saved but not opened.

![SolidCraft Preferences → Assistant, Let AI agents connect turned on](images/solidcraft-let-agents-connect.png)

Next: [the first upload](Upload-and-Download).
