# Drawings

SolidCraft has drawings since 0.66. EasyPDM gives them the same title block as its FreeCAD and
SolidWorks sheets, and fills it in from the item: you never type a drawing number, a revision or
who approved it.

![A SolidCraft drawing on EasyPDM's A3 sheet, its title block filled in from EasyPDM](images/solidcraft-drawing.png)

## The templates

When the companion starts it writes three drawing templates into `Documents/EasyPDM/SolidCraft`:

- `EasyPDM A3.scdwgt`
- `EasyPDM A2.scdwgt`
- `EasyPDM A1.scdwgt`

Start a drawing from one of them. A new companion version writes them again by itself when the
layout changes; `easypdm-companion templates` writes them on demand.

## What fills the title block

![EasyPDM's title block on a SolidCraft drawing: drawn by, approved by, company, name with its translations, drawing number, revision, logo](images/solidcraft-title-block.png)

| Field | Comes from |
|---|---|
| Drawing number, revision, name | the EasyPDM item |
| Name in other languages | the item, when its project has more than one language |
| Company and logo | EasyPDM, Settings → Company |
| Drawn by, approved by, the dates | who sent the current revision for review and who released it |
| Material, mass, scale, sheet | SolidCraft itself, from the model and the sheet |

The companion fills it in on every **Upload** (in the copy it sends) and every **Download** (in
the design it saves), so an approval given in EasyPDM reaches the drawing the next time you
download the design. A new revision starts with *drawn by* and *approved by* empty, as on the
other sheets.

## The drawing as a PDF

Upload also sends the design's first drawing to EasyPDM as the item's drawing PDF. When the item is
sent for review and when it is released, the server writes the people and the dates into that
PDF — the same stamp the FreeCAD and SolidWorks drawings get — so the PDF in EasyPDM always shows
who approved it, even though a released item cannot be uploaded again.

## Things to know

- **Upload from the Design workspace.** EasyPDM's buttons are on the Model ribbon; SolidCraft does
  not let plugins put buttons on the Drawing workspace's ribbon. The drawing lives in the design,
  so switching back to Design and pressing Upload sends both.
- **Other title blocks are left alone.** A drawing on SolidCraft's own ISO 7200 block, or a block
  of your own, is not changed; it still reads the part number, owner and material from the design
  properties the companion writes, and goes up as a PDF without the stamp.
- Needs SolidCraft 0.66 or later. With an older
  SolidCraft, uploads and downloads work as before, without drawings.
