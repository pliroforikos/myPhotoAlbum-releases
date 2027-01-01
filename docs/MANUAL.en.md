# 📘 PhotoAlbum Creator Pro — User Manual

[Ελληνικά](./MANUAL.md) &bull; **English**

**Version:** 1.5.1 &bull; **Author:** [Leon Prokopis (plarg.gr)](https://plarg.gr)

Welcome to the manual of **PhotoAlbum Creator Pro**, a local (offline) Windows application for creating photo albums.

---

## Contents
1. [Installing and updating](#1-installing-and-updating)
2. [The application window](#2-the-application-window)
3. [Albums and designs](#3-albums-and-designs)
4. [Photos](#4-photos)
5. [Pages and spreads](#5-pages-and-spreads)
6. [Templates and Smart Album](#6-templates-and-smart-album)
7. [Frames and pictures on the page](#7-frames-and-pictures-on-the-page)
8. [Several pictures together](#8-several-pictures-together)
9. [Text, drawings and spelling](#9-text-drawings-and-spelling)
10. [Editing a photo](#10-editing-a-photo)
11. [Rulers, guides and margins](#11-rulers-guides-and-margins)
12. [Export: PDF, JPG, HEIC](#12-export-pdf-jpg-heic)
13. [Settings](#13-settings)
14. [Keyboard shortcuts](#14-keyboard-shortcuts)

---

## 1. Installing and updating

Download **one** of the two files from the [download page](https://github.com/pliroforikos/myPhotoAlbum-releases/releases/latest):

* **`PhotoAlbumCreator-Portable.exe`**: runs with a double click, without installation, also from a USB stick.
* **`PhotoAlbumCreator-Setup.exe`**: installs for the current user, without administrator rights, with shortcuts on the desktop and in the Start menu. Uninstall from Windows Settings → Apps.

The files are not digitally signed. If a SmartScreen warning appears, choose **"More info" → "Run anyway"**.

**Updates:** the application checks for a newer version and shows an **"Update now"** button. You can also check by hand from "About". Nothing of yours is sent.

The application works without internet; a connection is needed only for updates.

**Language:** the setup program and the application are in Greek when the Windows display language is Greek, and in English otherwise. In the application you can change this in Settings → General → **Application language**.

---

## 2. The application window

| Area | What it holds |
| :--- | :--- |
| **Title bar** | Album title (click to rename), file name, Save, Undo, Redo, zoom, full screen, Settings, About |
| **Tabs** | Album, Insert, Page, View, and the **Export** button on the right |
| **Left** | Photo library |
| **Centre** | The page or the spread |
| **Bottom** | Strip of page thumbnails |

**The tabs:**

* **Album:** new and open album, designs (new, open, save, save as, recent), album size, spelling.
* **Insert:** photos, empty frames, title and text, line art, paste.
* **Page:** new, duplicate, delete, lock, Smart Auto-Layout, templates, background.
* **View:** single page or spread, zoom, rulers, guides, snap, margins, light or dark theme, hide menu.
* **Selection tab:** appears when you select something (**Picture**, **Empty frame**, **Text**, **Drawing** or **Images**) and holds all the tools for it.

`Ctrl + F1` switches the menu between tabs only and tabs with tools. For more room, the View tab also has **"Hide menu"**.

---

## 3. Albums and designs

* An **album** is your photos and their folder.
* A **design** is one layout of those photos, saved in an `.album` file. An album can have many.

### New album
**Album → New Album** (`Ctrl + N`):

1. **Name** of the album.
2. **Working folder**, by default `Pictures\PhotoAlbums\<Name>`.
3. **Page size:** A4 landscape or portrait, A5 landscape or portrait, square 15×15, 20×20, 21×21 or 30×30 cm, 30×20, 20×30, Letter landscape.
4. **Number of pages:** 8, 12, 16, 24, 32 or 48. You can add as many as you like later.
5. **Bleed** and **safe margin**.

The folder gets the subfolders `thumbnails/` (500px thumbnails), `photos/` and `exports/`.

> ⚠️ **Keep your original photos.** The application does not copy them into the album folder. Full-resolution export reads them from where they were when you added them.

### Opening and saving
* **Open album** (`Ctrl + O`): choose its folder, and the design you worked on last opens.
* **Open design:** opens a specific `.album` file. It also opens with a double click or by dragging it onto the window.
* **New design:** the same photos, empty pages.
* **Save** (`Ctrl + S`) and **Save as…** (`Ctrl + Shift + S`).
* Your work is also kept by autosave, and the application asks before closing with changes that were not written to a file.

### Moving to another computer
The `.album` file holds thumbnails, not the original photos. Take the photos along too. Those not found when the design opens are listed in a notice with a **"Find in folder…"** button.

### Changing the size
**Album → Size.** When the shape of the page changes, choose **"Keep proportions"** or **"Fill the page"**. The change applies to all pages and is undone with `Ctrl + Z`.

---

## 4. Photos

### Adding
**Insert → Add**, the button in the photo library, or drag files onto the library.

* **RAW** files are accepted too (NEF, CR2, CR3, ORF, ARW, RW2, RAF, PEF, DNG and others), using the JPEG that the camera stores inside the file.
* HEIC files cannot be imported.
* A photo that is already there is not added again.

### Placing on the page
* Click the **+** on the thumbnail (it goes to the page or into the selected frame), or
* drag the photo onto a frame.

### Organising
* **Filters:** All, Unused, In use, Duplicates.
* **Sort:** by Date, Orientation, Name or Size, ascending or descending.
* **Search** by name.
* **Select:** click, `Ctrl` / `Shift` + click, `Ctrl + A`.
* **Delete** the selected photos, **Remove duplicates**, and **Delete all except placed**. Photos used on a page stay.
* The library can also open in a **separate window**, for example on a second screen.

### Print resolution
Each thumbnail shows whether the photo is good enough for printing when printed whole, as large as it fits on **one page** of the album:

| Badge | DPI | Meaning |
| :--- | :--- | :--- |
| ✓ green | 240 and above | excellent |
| ~ orange | 150–239 | acceptable |
| ! red | below 150 | low |

Hover over the badge to see the pixels, the DPI and the largest size that prints well. The **"Hide low resolution"** button hides the red ones without deleting them.

A red photo can still come out well in a small frame. The other way round, a green one spread over two pages may not be enough.

### Duplicates
The **"Duplicates"** filter shows the photos placed more than once. The page buttons take you to the page and select the frame.

---

## 5. Pages and spreads

* **Single page or spread:** from the View tab or above the page. A spread shows two facing pages with the spine.
* **Turning pages:** the arrows at the sides, `Alt + ←` / `Alt + →`, or `PageUp` / `PageDown` when nothing is selected.
* **New, Duplicate, Delete, Lock:** the Page tab or the icons in the page strip.
* **Moving pages:** drag a page in the strip to a new position. With `Ctrl` / `Shift` + click you move or delete several at once. The cover, the back cover and locked pages do not move.
* **Mouse wheel** over the strip scrolls it left and right.
* **Background colour:** **Page → Colour** (colours, gradients, RGB / CMYK / Hex palette). It applies to the current or the selected pages; **"To all pages"** applies it to the whole album.
* **Page lock:** protects against additions, moves and deletion.

### A photo across the spine
In the Spread view, drag or enlarge a photo frame over the spine: it continues on the facing page.

* It remains **one** photo; you move and adjust it from either of the two pages.
* If you push it completely across, it moves to that page.
* Export divides the photo between the two pages.
* This works for photo frames, not for text or drawings.

> ⚠️ Keep faces away from the spine: they may disappear in the binding. If you reorder pages and the frame's page ends up on the other side of the spread, the part that sticks out is cut off.

### A picture as background
1. Click a photo in the library.
2. **Page → Picture:** "On this page" or "Across the spread (2 pages)".

You can also right-click a photo on the page and choose "Set as page background" or "Set as spread background"; the photo then leaves its frame.

In the same menu you adjust **Right / left**, **Up / down**, **Zoom** and **Opacity**, or press **Remove**. The picture always fills the space; when you move it and there is no slack, it is enlarged as much as needed and the overflow is cropped.

On a spread the left page gets the left half and the right page the right half, and the adjustments change both. The centre falls on the spine: move the picture so that faces are not hidden. If you move one of the two pages elsewhere, it takes its own half with it. The cover and the back cover take only single-page backgrounds.

---

## 6. Templates and Smart Album

### Template library
**Page → All Templates.** Categories: Facing Spreads (2 Pages), Covers, Inner Pages, Photo Layouts, Scrapbook Polaroids, Canva & Redokun Collages, Journal / Story, Closing / Final Pages, Back Covers.

* **As Empty Frames (Placeholders):** creates the frames for you to fill.
* **Auto-Fill with Photos:** places available photos according to their orientation.
* **Save page as template:** your own layout becomes a template. The **"Folder"** button opens the templates folder.

The Page tab also has four quick templates (1 to 4 photos).

Among the facing spreads, **"Spread Layout 01–98"** hold from 1 to 30 photos, several with a photo across the spine. Those that leave one page empty are applied by hand and are not used by Smart Album.

### Smart Album (Smart Auto-Layout)
Builds the whole album from the templates of the library:

1. It **studies** your photos (orientation, dates, colours, resolution) and the album size, and suggests a style.
2. It **asks** for the style, the number of pages or the density, whether to keep chronological order, whether each day starts on a new page, spreads, captions, cover and back cover, and (if the album already has photos) whether to fill in or start from scratch.
3. It **shows a preview** before creating. Undo with `Ctrl + Z`.

---

## 7. Frames and pictures on the page

### Empty frames
* **Add:** Insert → Landscape (4:3), Portrait (3:4), Square (1:1).
* **Fill:** drag a photo onto it, or select it and click **+** on a photo.
* **Swap:** drag a photo by its swap handle to another frame.

### Move, resize, rotate
Drag the frame, resize it by its handles, rotate it by the top handle (360°) or with the ±90° buttons. Drag an item to the other page of the spread, or onto a thumbnail in the strip, to change its page.

### The photo inside the frame
* **Fill (Cover)** or **Fit**.
* **Move / Zoom** (double click): drag the image, zoom with the mouse wheel, finish with `Enter` or `Esc`.
* **Photo Proportions:** the frame takes the proportions of the photo.
* **Empty** (`Delete`): the photo goes, the frame stays.
* The resolution indicator shows the print quality: 240 DPI and above is excellent, 150–240 acceptable, below 150 low.

### Appearance
* **Style:** Plain, Shadow, Polaroid (with caption), Rounded, Circle / Oval, Vintage, Matting, Stamp.
* **Effects:** corners, shadow, border and its colour, opacity. What does not apply to the style is disabled.
* **Filter:** colour filters with adjustable strength. They do not alter the photo.
* **Copy style / Paste style:** with or without the size.

### Arranging
* **Order:** Forward, Front, Backward, Back (`PageUp` / `PageDown`).
* **Page centre:** horizontally or vertically.
* **Lock item** (`Ctrl + L`): it cannot be moved or deleted until unlocked.
* **Copy, Cut, Duplicate, Delete frame.**

Most of these are also on the **right-click** menu, together with moving to the previous or next page.

---

## 8. Several pictures together

Select with `Ctrl` / `Shift` + click, or everything on the page with `Ctrl + A`.

* **Align:** left, centre, right, top, middle, bottom.
* **Size:** as the widest, narrowest, tallest, shortest, or the average.
* Style, effects, filter and fit apply to all of them, as one undo step.
* **Same style on all:** the others take the appearance of the picture the tools are showing.

---

## 9. Text, drawings and spelling

### Text
**Insert → Title** or **Text**. You can set the font (those installed on your computer that include Greek), size, colour, bold, italic, underline, uppercase, shadow, horizontal and vertical alignment, line spacing, letter spacing, background and opacity.

Text that you or a template have put on a page is part of the album: changing the application language does not translate it.

### Line art
**Insert → Line art.** Categories: Botanical & Plants, Travel & Adventure, Cities & Landmarks (Rome, Florence & Tuscany, Paris, Budapest, Palermo & Sicily), Frames & Decorations, Symbols & Sparkles. Many come in a geometric and a freehand version. You can change the colour and the opacity.

### Spelling
**Album → Spelling:** checks all texts and captions in Greek and English, with suggestions, correction across the whole album and adding words to the dictionary. It runs locally.

---

## 10. Editing a photo

Open it with **Edit** (Picture tab), with a double click in the library, or from the right-click menu; it opens in its own window.

* **Horizon:** the frame stays still and the photo turns. Auto-crop of corners, rotation by ±90° and flipping.
* **Perspective:** corrects converging lines.
* **Cropping:** free or with locked proportions.
* **Tones:** brightness, contrast, saturation, exposure, colour temperature, filters.

The original photo does not change. A new copy is created, which goes into the same frame or, when the editor was opened from the library, replaces the photo throughout the album.

---

## 11. Rulers, guides and margins

* **Rulers** (`Ctrl + R`) in mm. Drag from the side ruler for a vertical guide, from the top ruler for a horizontal one.
* **Guides** (`Ctrl + H` show / hide). Drag to move, drop on the ruler to delete, double click for an exact value.
* **Guide manager** (`Ctrl + J`): positions in **mm or cm**, several values at once, and preset guides (page edges, cut lines, thirds, golden ratio, centre, quarters, fifths, safe margins). With **"All pages"** they are added to new pages too.
* **Snap:** frames snap to the guides; hold `Alt` to stop them snapping.
* **Margins:** shows the bleed and the safe margin.

Guides are not printed.

---

## 12. Export: PDF, JPG, HEIC

Press **Export**, on the right of the row of tabs.

| Format | Result |
| :--- | :--- |
| **PDF** | The whole album in one file, downloaded to your computer |
| **JPG** | One picture per page |
| **HEIC** | One picture per page, usually smaller than JPG |

**Resolution:** **300 DPI** for printing or **150 DPI** for screen and sharing.

**JPG and HEIC only:**
* **Compression:** quality 40–100%. A lower value gives smaller files.
* **All pages** or only the current one.
* **Folder:** the files are named `page1`, `page2` … `pageN`, where the number is the position of the page in the album. If they already exist, the application asks before replacing them.

**HEIC** needs an HEVC encoder on the computer (usually in the graphics card); otherwise the option is disabled. To view these files in Windows you may need the HEIF and HEVC extensions.

---

## 13. Settings

The **Settings** icon at the top right:

* **General:** application language, spell check while typing.
* **Appearance:** colours of the top area, the work area and the side panels.
* **Rulers & Guides:** rulers and snapping.
* **Photo library:** font size on the thumbnails.

---

## 14. Keyboard shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Ctrl + N` | New album |
| `Ctrl + O` | Open album (folder) |
| `Ctrl + S` / `Ctrl + Shift + S` | Save / Save as |
| `Ctrl + Z` | Undo |
| `Ctrl + Y` or `Ctrl + Shift + Z` | Redo |
| `Ctrl + C` / `Ctrl + X` / `Ctrl + V` | Copy / Cut / Paste |
| `Ctrl + D` | Duplicate |
| `Ctrl + A` | Select all pictures on the page |
| `Ctrl + L` | Lock / unlock item |
| `Delete` / `Backspace` | Delete (on a photo: empties the frame) |
| `PageUp` / `PageDown` | With a selection: item order. Without: turn pages |
| `Alt + ←` / `Alt + →` | Previous / next page |
| `Ctrl + 0` | Fit the page to the screen |
| `Ctrl` + mouse wheel | Zoom |
| `Ctrl + R` / `Ctrl + H` / `Ctrl + J` | Rulers / Guides / Guide manager |
| `Ctrl + F1` | Show / hide the menu tools |
| `Esc` | Deselect, or finish moving a photo |

---

## 📄 Support and contact

The version, the terms of free use and the disclaimer are under the **"About"** button, at the top right of the application.

* **Website:** [https://plarg.gr](https://plarg.gr)
* **Contact:** [https://plarg.gr/contact/](https://plarg.gr/contact/)
