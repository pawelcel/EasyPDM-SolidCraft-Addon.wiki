# Upload and Download

## First upload

Open a design and click **Upload** in the **Plugins** group of the **Model** ribbon → **Run**. The browser opens EasyPDM with the form for a new item; save it there, and the companion
uploads the design. From then on the design knows its item, and SolidCraft's part number and
revision show EasyPDM's record name and revision; the next Upload goes straight to it.

## Every day

- **Upload** — the design goes up as `<record name>.<revision>.sc`, with a STEP, a preview (its
  background cut out, as FreeCAD's previews are), a light 3D model that EasyPDM 26.12.1 and later
  turn in the browser ([Turning the model in 3D](https://github.com/pawelcel/EasyPDM/wiki/Using-EasyPDM#turning-the-model-in-3d))
  and the mass. From version 26.12.24 the material goes too: the **Material** design property, or,
  when it is empty, the material of the bodies if they all have the same one. The bodies' material
  only fills an empty field in EasyPDM. A design that links other designs (Insert Design) is an assembly: each linked design
  goes up first as an item of its own, then the assembly with SolidCraft's quantities as its BOM.
  A released item gets a new revision only with a comment (the **Comment** field of the Upload
  form).
- **Download** — pick the item in the browser; it lands in the download folder (below), with
  its linked designs for an assembly, and opens in SolidCraft.
- **Folder** — chooses the download folder, once: type it or use **Browse…**, then **Run**. The
  companion keeps it, and every Download goes there without asking. Until one is chosen,
  downloads go to `Documents/EasyPDM/designs`. With the Flatpak build of SolidCraft the folder
  has to be inside `Documents`, the only folder that SolidCraft can see; a folder elsewhere is
  refused with that reason. If the chosen folder disappears (a removed or unmounted drive),
  Download says so before the browser opens; choose another with Folder.

  ![The Folder command's form in SolidCraft, with Browse…](images/solidcraft-folder.png)
- **Log in / Log out** — the same as [Installation](Installation), step 2, from SolidCraft.

Progress shows in the browser's transfer panel, file by file.

If a command seems to do nothing: [Troubleshooting](Troubleshooting).

## Report a problem

**Report a problem** opens the design's item in the browser with EasyPDM's report form on it: say what is
wrong and add a photo or a file. What happens next is in
[Report a problem](https://github.com/pawelcel/EasyPDM/wiki/Using-EasyPDM#report-a-problem) on the
EasyPDM wiki. Needs EasyPDM 26.12.18 and the 26.12.18 plugin and companion.
