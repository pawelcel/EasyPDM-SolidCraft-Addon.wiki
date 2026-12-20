# EasyPDM for SolidCraft

EasyPDM in [SolidCraft](https://github.com/tangency-labs/solidcraft): **Upload**, **Download**,
**Folder**, **Report a problem**, **Log in** and **Log out** as buttons on the **Model** ribbon, in its **Plugins** group, to send the
design you work on to an [EasyPDM](https://github.com/pawelcel/EasyPDM) server and fetch designs
from it.

![SolidCraft's Model ribbon with EasyPDM's Upload, Download, Folder, Report a problem, Log in and Log out in its Plugins group](images/solidcraft-plugins-ribbon.png)

## How it works

SolidCraft plugins have no network access, so it takes two pieces. The **EasyPDM plugin** inside
SolidCraft only leaves each action as a small request in a folder, `Documents/EasyPDM/outbox`.
The **EasyPDM SolidCraft companion**, a small program running beside SolidCraft, picks the
requests up and does the talking to your EasyPDM server — upload, download, the browser for
picking items. Without the companion running, the menu entries do nothing visible.

## Pages

1. [Installation](Installation): unpack the companion, sign it in, install the plugin, the icon in the system tray at login
2. [Upload and Download](Upload-and-Download): the first upload, assemblies, new revisions, downloads
3. [Drawings](Drawings): EasyPDM's title block on SolidCraft drawings, filled in from the item, and the drawing PDF
4. [Troubleshooting](Troubleshooting): when a menu entry seems to do nothing

Needs SolidCraft 0.60 or later (drawings: 0.66) and an EasyPDM 0.9 server or later. How EasyPDM itself works
(projects, statuses, revisions, the BOM) is on the [EasyPDM wiki](https://github.com/pawelcel/EasyPDM/wiki).
