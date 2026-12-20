# Troubleshooting

| What you see | Why, and what to do |
|---|---|
| *the SolidCraft Flatpak sees only the Documents folder* after **Folder** | The Flatpak build of SolidCraft can open designs only inside `Documents`: choose a folder there. |
| No **Folder** button next to Download | The plugin installed in SolidCraft is older than 26.12.10: run `setup-solidcraft` again and install the new plugin ([Installation](Installation), steps 3 and 4). |
| Upload's **Run** is greyed out, *permissions not granted: file* | The plugin was installed without file access or the outbox folder: remove it and install again ([Installation](Installation), step 4). |
| *permission denied: read entry may not use the host import write-file* | A plugin older than 0.9.1 in a newer SolidCraft, which no longer lets read-only commands write files: update the companion to 0.9.1 or later, run `setup-solidcraft` again and install the new plugin ([Installation](Installation), steps 3 and 4). |
| *Preview: … permission denied* in a command's dialog | Only with a plugin before 26.12.18, which had a **Preview** box: SolidCraft previews a command with its **Preview** box ticked; a preview runs without the plugin's folder and command-group grants, so this is expected. **Run** works; untick **Preview** to hide the message. |
| The companion says *… master is not installed* or *SolidCraft could not read … .sc* | A companion older than 0.9.2 ran the SolidCraft Flatpak's default branch. Update the companion; it now uses the installed branch, or `solidcraft-cli` on PATH, and prints which one. |
| Can't find the commands | In current SolidCraft they are buttons on the **Model** ribbon, in the **Plugins** group at its right end, not a Plugins menu. |
| Run works, but nothing happens in the browser | The companion is not running: no EasyPDM icon in the system tray. Start `./easypdm-companion` ([Installation](Installation), step 5). |
| The companion says *Not logged in* | [Installation](Installation), step 2 again. |
| A download is saved but does not open | [Installation](Installation), step 6. |
| *this design belongs to an item that is not on http://…* | The design was uploaded to another EasyPDM server, or its item was deleted there. `easypdm-companion status` says which server the companion is signed in to. |
| The browser tab does not come to the front | The companion normally brings it forward; when the desktop does not allow it, the request still waits in the EasyPDM tab already open — switch to it. |

Requests are files: every action leaves `<id>.request.json` in the outbox and, once handled,
`<id>.result.json` beside it with what happened.

Drawings (SolidCraft 0.66 or later): the companion writes the EasyPDM templates into
`Documents/EasyPDM/SolidCraft` when it starts. If they are missing, run
`easypdm-companion templates`; it says so when the SolidCraft it finds is older than 0.66. See
[Drawings](Drawings).
