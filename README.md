<p align="center">
  <img src="media/archsurv_logo.png" alt="ArchSurv logo" width="180">
</p>

# AS4CAD

**AS4CAD** is an open source AutoLISP port of the [ArchSurv4QGIS (AS4QGIS)](https://github.com/l453rp0mm35/ArchSurv4QGIS) **Synthesis** workflow, bringing automated archaeological feature drawing directly into AutoCAD and BricsCAD.

It reads the same delimited-text exports and the same ArchSurv point-ID scheme as AS4QGIS Synthesis, and builds a fully classified drawing: points as styled, attributed block symbols; lines and polygons as true 3D geometry; posthole buffers as generated circles; everything carrying the same attribute set AS4QGIS would produce, stored both as Xdata and as visible/editable block attributes.

> AS4CAD covers the **Synthesis** side of the AS4QGIS suite (point data → classified drawing). `AS4TAGFROMLAYER` additionally covers the same ground as AS4QGIS's **Psyche** - adding the same attribute structure to pre-existing line/polygon geometry - though it derives the ID/code from the object's layer name rather than a point measurement.
>
> `AS4TABLE` goes one step beyond: it links the excavation database's table (a CSV) to the drawing's layers, so layers can be filtered, colored and renamed by what the table says about them.

### See it work

[![AS4CAD on YouTube – click to play](https://img.youtube.com/vi/YgyCNkdud3U/maxresdefault.jpg)](https://www.youtube.com/watch?v=YgyCNkdud3U)

---

## What is ArchSurv?

ArchSurv works on the basis of point data exported as delimited text from a surveying device. It processes pointID-strings such as `0001A03001`:

- feature `0001`
- line container / point property `A`
- shape type `03`
- sequence number `001`

Depending on the entered shape type, Synthesis (and AS4CAD) classifies each measurement into one of four output categories: **polygons**, **polylines**, **pointdata**, **vertices**.

### Shape type spectrum

| Category | Codes |
|---|---|
| feature | `01` heights, `02` polyline, `03` polygon, `33` closed polyline (rendered as a line, not a polygon) |
| sample | `51` sample point, `52` sample polyline, `53` sample polygon |
| posthole | `06` / `61` buffered point measurement |
| finds | `71` find point, `72` find polyline, `73` find polygon |
| 3D markers | `81` 3D marker point (e.g. photogrammetry target) |
| trench | `91` fixed point, `92` trench polyline, `93` trench polygon |
| section nails | `00` section nail point |

### ArchSurv-Code guide

A point_ID follows the scheme `XXXXYZZ001`, entered into the point ID field of the surveying device:

| Segment | Length | Meaning |
|---|---|---|
| `XXXX` | 4 to 6 digits | feature number (up to 999,999 features) |
| `Y` | 1 letter | line container (separates multiple lines/polygons of the same feature) or point property; upper or lower case |
| `ZZ` | 2 digits | shape type |
| `001` | 3 to 6 digits | sequence number, starting at 1 for every new line; for finds and samples the find/sample number |

The classic ID has 10 characters (4 + 1 + 2 + 3) and stays the normal case. Longer IDs are new in AS4CAD 1.3.8 – see the next section.

### Longer IDs: more features, more points, more finds (new in 1.3.8)

Until 1.3.7 the ID had exactly 10 characters, which meant at most 9,999 features per project and at most 999 points per line – and at most 999 finds or samples per feature and letter. AS4CAD 1.3.8 reads longer IDs too. It no longer counts characters from the left; instead it uses the **letter as an anchor**:

- everything **before** the letter is the feature number – 4, 5 or 6 digits,
- the letter is followed by the 2-digit shape type,
- everything **after** the shape type is the sequence number – 3, 4, 5 or 6 digits.

| point_ID | Feature | Letter | Shape type | Sequence | Meaning |
|---|---|---|---|---|---|
| `0037A03005` | 37 | A | 03 | 5 | classic 10-character ID, unchanged |
| `10462A02001` | 10462 | A | 02 | 1 | 1st point of a polyline of feature 10,462 |
| `104620A03015` | 104620 | A | 03 | 15 | polygon of a 6-digit feature |
| `0009E71078453` | 9 | E | 71 | 78453 | find no. 78,453 from feature 9, silex |
| `0037A021204` | 37 | A | 02 | 1204 | 1,204th point of a very long line |
| `123456E71123456` | 123456 | E | 71 | 123456 | the longest possible ID (15 characters) |

**What this makes possible, in theory:**

- **999,999 features** (stratigraphic units) per project instead of 9,999 – useful for long-running sites and for numbering systems that put the year or the site number in front of the unit number.
- **999,999 points per line or polygon** instead of 999.
- **999,999 finds or samples per feature and letter** instead of 999 – e.g. continuous find numbering across a whole excavation under one feature (`0000E71…`).

**Good to know:**

- All existing 10-character IDs keep exactly the same meaning. Old and long IDs can be mixed in one file.
- Leading zeros of the feature number do not matter: `0041A01001` and `000041A01001` both belong to feature `0041`.
- Fewer than 4 digits before the letter, fewer than 3 after the shape type, or more than 6 on either side is not an ArchSurv ID and is skipped (for example `0010A0201`).
- Mixed lengths are allowed but may be typing errors. AS4IMPORT therefore looks at all IDs of a file first and reports every length that differs from the most common one, with the number of points and up to three examples – the points are imported anyway:
  ```
  --- point_ID length: most IDs in this file have 4+3 digits (feature + sequence number). Also found (imported - check for typing errors): ---
  5+3 digits: 8 point(s), e.g. 10462A02001, 10462A02002, 10462A02003 ...
  4+6 digits: 1 point(s), e.g. 0009E71078453
  ```
- **Instrument limits:** a Leica GSI16 file holds 16 characters per value, so even the longest ID (15 characters) fits. GSI8 does not even hold the classic 10 characters – always export GSI16. Whether an instrument counts on from `0001A03999` to `0001A031000` by itself depends on the instrument; check yours before relying on it.

### Point properties

Sample, posthole and find point measurements can carry an additional property in the 5th character of the string.

- **sample** (`51`): `A` = undeclared, `B` = brick-sample, `C` = c14-sample, `D` = dendro-sample, `E`-`J` = soil sample variants, `K`-`Z` = excav.specif.meth.1-16
- **posthole** (`61`/`06`): `A` = 1 cm diameter ... `Z` = 26 cm diameter
- **finds** (`71`): `A` = undeclared, `B` = metal, `C` = coin, `D` = stone object, `E` = silex, `F` = iron, `G` = glass, `H` = homo, `I` = animal bones, `J`-`O` = further material categories, `P`-`Y` = excav.specif.cat.1-10, `Z` = misc

AS4CAD resolves this table automatically and stores the result in the `f_ma/s_me` (Xdata) / `F_MA_S_ME` (block attribute) field, exactly as AS4QGIS does.

### Example codes

| point_ID | Meaning |
|---|---|
| `0037A03005` | 5th point of a polygon around feature 37 |
| `0037A02027` | 27th point of a polyline within feature 37 |
| `0037B02003` | 3rd point of a *second* polyline within feature 37 |
| `0123C51056` | 56th sample of the excavation, a C14 sample from feature 123 |
| `0061D61003` | 3rd posthole measurement of feature 61, 4 cm diameter |
| `0467E71537` | 537th find, from feature 467, material "silex" |
| `0404A81008` | 8th 3D marker of feature 404 |
| `0000A91027` | Fixed point 27 (pseudo-feature `0000`/`9999` recommended for fixed points, trench boundaries, unstratified finds) |
| `0738A33002` | 2nd point of a closed polyline (rendered as a line, not filed as a polygon) |
| `10462A02001` | 1st point of a polyline of feature 10462 (long ID, see above) |
| `0009E71078453` | find no. 78453 from feature 9, silex (long ID, see above) |

### Best practices for field data collection

- Give every line its own container letter. If the same ArchSurv string is measured again anyway – for example a second upper edge of the same wall, measured as `0001A02001`, `0001A02002` … again – AS4CAD does not join the two: it draws a separate line and gives it the next free container letter (`0001A02` → `0001C02` if `B` is already used).
- Closed lines (`03`) should describe the *largest* extent of a feature; upper, receding edges should be measured as open polylines (`02`) instead.
- Find/sample lines (`72`/`73`/`52`/`53`) should be supplemented with a point measurement (`71`/`51`) within the same line.
- Plughole measurements (`61`) use a single central point; group them by diameter letter for survey efficiency.
- Excavation boundaries (`92`/`93`) are ideally measured under feature `0000` or `9999`, with the trench name in the code field.
- Use `33` for a closed line that should render as a polyline rather than a polygon.
- **AS4CAD-specific:** section nail measurements (`00`) sharing the same feature+container are connected into a polyline automatically, in addition to receiving their own point symbol.

### Input file format

What `AS4IMPORT` actually expects, in a nutshell:

- **5 columns, in this exact order:** `point_ID, x, y, z, code`. A 4-column line (no `code`) is also accepted - `code` is then `---`.
- **No header row needed.** A header row isn't rejected either - it just doesn't match any valid `point_ID` pattern, so it is skipped like any other invalid line (counted in the skip summary, not an error).
- **Delimiter:** auto-detected - tab, semicolon, pipe (`|`) or comma, whichever splits the line into more than one field first. No need to configure this on export; export in whatever your total station/GNSS receiver already produces.
- **`point_ID`:** either an ArchSurv code (10 characters or longer, see [ArchSurv-code guide](#archsurv-code-guide) above) or a free-form numeric station ID (digits plus `.`/`-`/`_`, e.g. `1.2` or `ST-04`).
- **`x`/`y`/`z`:** plain numbers, decimal point or comma both work - a comma is explicitly converted before parsing rather than left to the OS/CAD locale, which would otherwise risk silently truncating the value at the comma.
- **`code`:** free text, no length limit. Spaces are removed and an empty code becomes `---`, exactly as in AS4QGIS Synthesis (`V F` → `VF`).
- Fields **may be individually wrapped in double-quotes** (e.g. `"0001A03001"`); AS4CAD strips one matching pair per field before parsing.
- File extension doesn't matter functionally - `.csv`, `.txt`, `.asc` or anything else all parse identically as long as the columns above are right.
- **Discarded measurements (optional):** a file named like the input file plus `_void` – `day12_void.csv` next to `day12.csv` – lists lines that should be left out, for example a mis-measurement. Each line in it is an exact copy of a line of the input file and cancels one occurrence of it. The input file itself stays untouched. The file is written by hand (or by any other tool).

Example line (tab-delimited, no header):

```
0037A03005	-54355.252	363976.921	203.577	VF
```

Two files AS4IMPORT reads as they are – a comma-separated export without header, and a tab-separated `.ASC` with a header line (`Messungen`, skipped automatically):

<p align="center">
  <img src="media/input_example_csv.png" alt="Comma-separated input file" width="45%">
  &nbsp;
  <img src="media/input_example_asc.png" alt="Tab-separated input file with header line" width="45%">
</p>

---

## Converting raw total station data (AS4RAW)

Many instruments cannot export a plain `point_ID,x,y,z,code` table: they write Leica GSI, Sokkia SDR, Nikon RAW, Carlson RW5 or their own text layout, drop the leading zeros of point IDs or keep codes on separate lines. **[AS4RAW](https://github.com/l453rp0mm35/AS4RAW)** reads these files and writes the point list AS4IMPORT needs.

In CAD, load `AS4RAW.lsp` next to `AS4CAD.lsp` and type `AS4RAW`: pick the raw file, and AS4RAW imports the points straight through AS4IMPORT – or saves the CSV wherever you choose, or both. The AS4RAW desktop program and QGIS tool write the same CSV, also for several files at once.

For long IDs (see above) use **AS4RAW 1.1.0 or later** – older versions only recognise 10-character IDs. Together with AS4CAD 1.3.8, AS4RAW's import names the raw file as `originfile`, and a `_void.csv` next to the raw file is applied. With AS4CAD 1.3.9 and AS4RAW 1.1.1, the output `Reimport` replaces what an earlier import of the same raw file drew (see [`AS4REIMPORT`](#as4reimport)), and one UNDO reverts an import from AS4RAW.

## Installation

AS4CAD is a single file, `AS4CAD.lsp`. No installer, no dependencies beyond a LISP-capable CAD application.

### AutoCAD

1. Type `APPLOAD` on the command line.
2. Click the folder icon next to **Startup Suite**, then the **+** button, and select `AS4CAD.lsp`.
3. Close the dialogs. AS4CAD now loads automatically every time AutoCAD starts, in every drawing.

| 1. `APPLOAD` | 2. **Load** – or **Startup Suite → Contents…** | 3. **+** adds `AS4CAD.lsp` to the Startup Suite |
|---|---|---|
| ![Typing APPLOAD](media/install_appload_1.jpg) | ![The APPLOAD dialog](media/install_appload_2.jpg) | ![Adding AS4CAD.lsp to the Startup Suite](media/install_appload_3.jpg) |

*(AutoCAD for Mac, German interface – the dialog looks alike on Windows.)*

If you only want it for the current session, use `APPLOAD` → **Load** instead of adding it to the Startup Suite.

If AutoCAD's security settings block the file with an "untrusted location" warning, add the folder containing `AS4CAD.lsp` to **Options → System → Security Options → Trusted Locations** (only add folders you control).

### BricsCAD

1. Type `APPLOAD` on the command line - BricsCAD uses the same command name.
2. Click **Add application file**, select `AS4CAD.lsp`.
3. Tick the **Autoload** checkbox in its row.
4. Close the dialog. The choice is stored in `appload.dfs` and applied on every future startup.

![AS4CAD in BricsCAD after an import](media/bricscad_import.png)
*The same import in BricsCAD.*

Alternatively, place `(load "path/to/AS4CAD.lsp")` in an `on_start.lsp` (once per session) or `on_doc_load.lsp` (once per drawing) file, located in a folder that is on BricsCAD's support file search path (`SRCHPATH`).

### Compatibility

AS4CAD uses only standard AutoLISP and core Visual LISP functions - no ActiveX/COM (`vlax-`/`vla-`), no Express Tools, no DCL dialogs - and creates geometry through plain DXF group codes only. It should run on AutoCAD 2004 and newer (true color and lineweight support), and on any reasonably current BricsCAD version, on Windows and macOS alike. It has not been tested across the full version range; if you rely on a specific older version, verify there first. Version 1.3.9 was tested with AutoCAD 2027 on Windows and on Mac; in BricsCAD, the new commands of 1.3.9 have not been tested yet.

`AS4TABLE`'s Isolate step uses the built-in `ISOLATEOBJECTS` / `UNISOLATEOBJECTS` commands; where they do not exist it switches the other layers off instead.

---

## Quick start

1. Load `AS4CAD.lsp` (see above).
2. Save your drawing at least once, so project-level settings have somewhere to live (see [Settings & persistence](#settings--persistence)).
3. Optionally run `AS4SETTINGS` to configure the drawing to your liking - or just skip this and use the factory defaults.
4. Run `AS4IMPORT`, select your delimited text file (`.csv`/`.txt`/`.asc`, any of tab/semicolon/comma as separator, auto-detected).
5. Review the command-line summary (features imported per shape type, skipped/invalid lines, renamed lines, unusual ID lengths, feature layer count).
6. Use `AS4ZOOM`/`AS4SELECTXDATA` any time afterward to jump straight to a feature by its ID or code, or `AS4SELECTLAYER` by layer name.
7. Optionally, run `AS4XPORT` at any point to export the data back out for QGIS or any other GIS tool.
8. Optionally, run `AS4TABLE` to link your excavation database's table (CSV) to the layers - see [`AS4TABLE`](#as4table).

| Type `AS4…` – all commands at hand | `AS4IMPORT` – pick the file |
|---|---|
| ![AS4 commands in the command line](media/quickstart_1_command.jpg) | ![Choosing the input file](media/quickstart_2_file.jpg) |
| **The result** – every feature on its own layer | **In 3D** – lines and polygons carry their measured heights |
| ![Imported excavation plan](media/quickstart_3_plan.jpg) | ![The same plan in a 3D view](media/quickstart_4_3d.jpg) |

**Close up** – feature numbers, vertices and polygons:

![Detail with feature labels and vertices](media/quickstart_5_detail.jpg)

---

## Commands

Run `AS4INFO` at any time for a command-line reference of every command below: it lists them all with a letter, then prints a short usage/effect description for whichever letter you type.

| Command | What it does |
|---|---|
| [`AS4IMPORT`](#as4import) | reads an ArchSurv text file and builds the classified drawing |
| [`AS4REIMPORT`](#as4reimport) | imports a corrected text file again and replaces what that file drew before |
| [`AS4SETTINGS`](#as4settings) | layer structure, symbols, text, vector styles, export defaults |
| [`AS4STATUS`](#as4status) | prints the version and all current settings |
| [`AS4XPORT`](#as4xport) | exports point symbols (CSV) or points and lines/polygons (GeoJSON) |
| [`AS4TAGFROMLAYER`](#as4tagfromlayer) | tags lines drawn by hand with AS4QGIS attributes, read from the layer name |
| [`AS4ZOOM` / `AS4SELECTXDATA` / `AS4SELECTLAYER`](#as4zoom--as4selectxdata--as4selectlayer) | find objects by ID, code or layer name; type, click or press Enter |
| [`AS4XDATA`](#as4xdata) | click an object to see its AS4 data (ID, code, geom_ID, maxH/minH, originfile …) |
| [`AS4OPTIHATCH`](#as4optihatch) | one hatch for the lines of a feature, also when they are a mix of open and closed lines |
| [`AS4TABLE`](#as4table) | links a table (CSV) to the layers: filter, color, rename, look up |
| [`AS4NET`](#as4net) | reference survey grid and coordinate labels |
| `AS4INFO` | lists all commands with a short description |

### `AS4IMPORT`

Reads an ArchSurv delimited text file and builds the classified drawing.

- **Delimiter auto-detection:** tries tab, then semicolon, then pipe (`|`), then comma; repeated delimiter runs (used by some devices purely for column alignment) are collapsed so they don't shift columns; every field is trimmed, including a single matching pair of surrounding double-quotes if the source file quotes its fields (e.g. `"0001A03001"` is read as `0001A03001`).
- **File picker:** `.csv`, `.txt` and `.asc` are the allowed file formats, selectable in the file picker.
- **Columns:** `point_ID, x, y, z, code`. A 4-column line (no `code`) is accepted and gets the code `---`.
- **point_ID classification:**
  - A valid ArchSurv code (10 characters, or longer – see [Longer IDs](#longer-ids-more-features-more-points-more-finds-new-in-138)) is parsed and classified per the shape type table above. The container letter may be lower case.
  - If a point_ID is not a valid ArchSurv code, but consists only of digits plus at least one of `.` `-` `_`, it is treated as a **station point** (e.g. a total-station backsight/orientation coordinate) and gets its own symbol automatically.
  - Anything else (wrong length, unrecognized shape type code, too few columns) is skipped. The summary at the end lists the skipped IDs on one line – each ID once, with a count if it occurs more often (e.g. `PP36 4x, 0010A0201`).
- **Posthole geometry (`61`/`06`):** generates a 32-vertex circular polygon centered on the measured point; diameter from the container letter (`A` = 1 cm ... `Z` = 26 cm). The measured centre also gets a height symbol, as in AS4QGIS.
- **Elevations per feature:** `maxH`/`minH` of every line, polygon and posthole are those of the **whole feature** (all measurements with the same feature number), exactly as in AS4QGIS Synthesis – not of the single line.
- **The same line measured twice:** if the same feature+container+shape-type combination is measured again (the sequence number starts over, e.g. a second upper edge of the same wall), AS4CAD draws a separate line or polygon instead of one geometry that jumps between the two point sets. The first line keeps its name; every further one gets the **next free container letter** (`0001A02` → `0001C02` if `0001B02` exists), so every line and polygon has its own `geom_ID`. Names already in the drawing (from an earlier import) count as taken. The summary lists how many were renamed, with a few examples. There are 26 letters per feature and shape type. If all are taken, the line is still drawn and keeps its original name – so that name then occurs twice – and the summary lists these names.
- **Small geometries:** a polygon with only 2 points is drawn as an open line; a line or polygon with a single point is not drawn (its vertex marker stays) and is counted in the summary.
- **Discarded measurements:** lines listed in `NAME_void.csv` next to the input file are left out (see [Input file format](#input-file-format)).
- **Length check:** IDs whose length differs from the file's usual one are reported (see [Longer IDs](#longer-ids-more-features-more-points-more-finds-new-in-138)).
- Ends with `ZOOM Extents` and a full command-line summary.
- **One UNDO** reverts the whole import, including the layers it created.

![AS4IMPORT summary on the command line, and feature layers named with a layer name template](media/import_summary.png)
*The summary after an import: void file applied, skipped IDs on one line, unusual ID lengths, renamed lines. On the right, feature layers named with a [layer name template](#layerstructure).*

### `AS4REIMPORT`

A file turned out to contain a mistake after the import (wrong code, wrong point number, a point to remove)? Correct it, run `AS4REIMPORT`, select it.

- **Replaced:** every object from a file with the **same name** – lines, polygons, postholes, symbols, vertex markers, ID labels. The folder doesn't matter.
- **Kept:** objects from other files, also on shared layers. Layers left empty are removed, so a corrected code leaves no empty layer behind.
- **Check:** if the drawing and the file have the same features, the objects are replaced without a question. Features missing from the file are listed (up to 10), and you are asked once (default `No`).
- Changes made by hand to the replaced objects are lost. **One UNDO** reverts the whole reimport.
- **Raw survey files:** run [AS4RAW](#converting-raw-total-station-data-as4raw) with the corrected file, output `Reimport`.

Unlike UNDO, `AS4REIMPORT` still works days later, after other imports and edits, and it replaces exactly one file.

Drawings imported with 1.3.8 or older: vertex markers are found by position, ID labels by feature number. Where another file uses the same spot or number, they are left in place.

### `AS4SETTINGS`

The entry point for configuring AS4CAD - a menu with six steps. Type the first letter shown to jump to that step, as many times as needed, in any order, until `X`/eXit:

```
AS4CAD settings [Layerstructure/Vector/Symbol/Text/Export/Default/eXit] <eXit>:
```

![The AS4SETTINGS menu](media/settings_menu.png)

#### Layerstructure

Controls where geometry ends up, layer-wise. Asks:

1. **Which field names the per-feature layer** - `IDnum` (plain ID, e.g. `4`), `IDstr` (padded, e.g. `0004`), `IDnumCode`/`IDstrCode` (ID+code), `CodeIDnum`/`CodeIDstr` (code+ID), or **`Template`** (new in 1.3.8) for a name of your own:
   - The template is a list of parts joined by a separator (`_`, `-`, `.`, space …): `ID` = feature number (`193`), `IDstr` = feature number with 4 digits (`0193`), `Code` = the code, `*text*` = fixed text.
   - Example: `*202616*_ID_Code_*RZ*` gives layers like `202616_193_VF_RZ` – the same naming the excavation database or AS4TABLE uses.
   - The template is saved with the other settings. `AS4TAGFROMLAYER` reads such layer names back.
   - Enter keeps the current choice; if that is `Template`, the template is asked anyway (Enter keeps it, too).
2. For each of six point categories (heights, samples, finds, 3D markers, section nails, fixed points), one of a set of placement modes:

| Mode | Effect | Example (heights, feature `193`, `IDnum` selected) |
|---|---|---|
| A | own layer, category-prefixed | `as4_heights_193` |
| B | own layer, category-suffixed | `193_heights` |
| C | shares the feature's own layer | `193` (or whatever field #1 produced) |
| D | one collective layer for the whole category | `as4_heights` |
| E *(samples/finds only)* | one layer per individual measurement | `as4_find-37_193` (running number `37`) |
| T | a layer name template of its own for this category (new in 1.3.9) | `193_heights` with the template `ID_PointType` |

Defaults: heights = C, samples/finds/3D-markers/section-nails = B, fixed points = D.

**Mode T** asks for a template, with the same syntax as the feature layer template above and two more parts:

- `PointType` = the category word, the same as in mode B: `heights`, `sample`, `find`, `3D-marker`, `section`, `fixed`
- `Nr` = the running number of the measurement (one layer per measurement, like mode E)
- `Code` = the code of the point's own measurement; an empty code is `---`

Examples for a find of feature `193`, code `FU`, running number `5`: `ID_PointType` → `193_find` (the same as mode B), `ID_Code_PointType` → `193_FU_find`, `*S*_IDstr_Nr` → `S_0193_5`. Every category has its own template; a template without `ID` or `IDstr` is refused. Enter at the mode question keeps the current mode; if it is `T`, the template is asked anyway. `AS4STATUS` shows the templates in use.

Trench boundaries (`92`/`93`) always go to a fixed `as4_trench_<code>` layer regardless of this setting, since they are excavation-wide rather than per-feature.

#### Symbol

Vertex marker radius, point symbol scale, and - for the five customizable symbol types (**fixed point**, **station**, **sample**, **find**, **3D marker**) - shape, center marker and colors:

- **Shape:** A = Circle, B = Triangle, C = Square, D = Hexagon
- **Center marker:** A = Crosshair, B = X, C = Dot, D = Circle
- **Colors:** ACI number (1-255) for the outer shape and, separately, for the center marker

Height points and section nails are not covered here - their designs (apex-at-coordinate inverted triangle; crossing-point-at-coordinate X with a vertical shaft) are purpose-built and don't fit the generic "shape + centered marker" model.

**Factory defaults:**

| Type | Shape | Marker | Shape color | Marker color |
|---|---|---|---|---|
| Fixed point | Circle | Crosshair | red | dark grey |
| Station | Circle | Crosshair | yellow | dark grey |
| Sample | Circle | X | brown (true color) | white |
| Find | Circle | X | light blue (true color) | white |
| 3D marker | Circle | X | magenta | white |

#### Text

Label text height and ACI color for all seven labelled symbol types (fixed point, station, sample, find, height, 3D marker, section nail). Height defaults to a smaller size (0.04) to match its deliberately small symbol; all others default to 0.08. Text colors default to matching each symbol's own shape color.

#### Vector

Color (ACI, `0` = ByLayer/no override) and lineweight (mm, `0` = ByLayer/no override) for the five line/polygon groups:

| Group | Shape types | Default color | Default lineweight |
|---|---|---|---|
| Standard | `02` `03` `61` `06` | ByLayer | 0.25 mm |
| Sample | `52` `53` | brown (true color) | ByLayer |
| Find | `72` `73` | light blue (true color) | ByLayer |
| Trench | `92` `93` | dark grey | 0.20 mm |
| Section nail | `00` | ByLayer | ByLayer |

Entering `0` clears an override back to ByLayer - new geometry on that layer then simply takes on the layer's own assigned color/lineweight. Turns on lineweight display (`LWDISPLAY`) automatically, since AutoCAD/BricsCAD hide lineweights in Model Space by default and the change would otherwise be invisible.

#### Export

Default output format for `AS4XPORT`'s Csv step (`Raw`/`Schema`) and default EPSG code for its GeoJson step, so neither has to be typed on every export - still overridable per run.

#### Default

Resets every Layerstructure/Symbol/Text/Vector/Export setting to its factory default, described above.

### `AS4STATUS`

Prints the AS4CAD version and every current setting to the command line.

![AS4STATUS and AS4INFO on the command line](media/status_info.png)
*`AS4STATUS` (top) and `AS4INFO` with the description of `AS4IMPORT` (bottom).*

### `AS4XPORT`

The entry point for exporting - a menu with two steps:

```
AS4CAD export [Csv/GeoJson/eXit] <eXit>:
```

#### Csv

Writes point symbols back out as a CSV file.

- **Format:** `Raw` (`point_ID,x,y,z,code`, no header, directly re-importable by `AS4IMPORT`) or `Schema` (the full 22-column AS4QGIS `pointdata` set, with header). Default comes from `AS4SETTINGS`' Export step.
- **Selection:** pick objects first to export only those; press Enter with nothing selected to export every point symbol in the drawing instead.
- **Reads actual block attribute values**, not a fresh recomputation from point_ID - so any manual correction made in the Properties palette after import is reflected in the export.
- Line/polygon vertex markers (`as4_vertices`) and the survey-grid blocks (`AS4_GridCross`) are always excluded - only true point-data symbols (fixed/station/sample/find/height/3D-marker/section-nail) are written out.
- `maxH`/`minH` are aggregated across whatever was exported in that run - if you export a partial selection, the range reflects the selection, not necessarily the whole feature.

#### GeoJson

Exports point symbols **and** lines/polygons together in a single GeoJSON file - geometry and the full AS4QGIS attribute set in one, ready to open directly in QGIS.

- **Auto-tags untagged lines first** (the same logic as `AS4TAGFROMLAYER`, run automatically) so lines/polygons drawn or traced without going through `AS4IMPORT` are included rather than silently dropped.
- **Points** carry an 18-field `pointdata` schema - the same 22 columns as the Csv Schema export, minus `x`/`y`/`z` (already in the feature's `geometry`) and `of_epsg` (stated once for the whole file, see EPSG below). **Lines/polygons** carry the 11 fields AS4QGIS itself produces for those geometry types plus **`geom_ID`**, which is unique for every line and polygon (checked for the whole drawing right before the export, see [`AS4TAGFROMLAYER`](#as4tagfromlayer)).
- `maxH`/`minH` are computed per feature over everything exported, line and polygon vertices included.
- Polygons are closed rings (first point duplicated at the end, as GeoJSON requires).
- **Mirror polygons to polylines:** asked before the EPSG prompt, defaulting to `No`. When set to `Yes`, every polygon feature (shape types `03`/`53`/`61`/`06`/`73`/`93`) is written twice: once as its normal `Polygon` geometry, and once more as an additional, still-closed `LineString` feature with the same attributes. Shape type `33` is not affected - it is already exported as a `LineString` in this system, not a `Polygon`.
- **EPSG:** asks each run, defaulting to whatever `AS4SETTINGS`' Export step has stored; embedded as a `crs` member (`urn:ogc:def:crs:EPSG::<code>`).
- **QGIS loads a mixed-geometry GeoJSON as separate Point/LineString/Polygon layers automatically** - if you have AS4QGIS's own `.qml` style files, they can be applied directly to the matching layer (their rule filters key on `shptype`, which matches this export's field names exactly).
![A GeoJSON export opened in QGIS, with the attributes of one polygon](media/geojson_in_qgis.png)
*A GeoJSON export in QGIS: polygons styled by code, and the attributes of one polygon – including `maxH`/`minH` of the whole feature and its `geom_ID`.*

- **qgis2threejs tip:** 3D rendering of non-planar polygons (varying Z per vertex, e.g. a real wall outline) can fail to show elevation correctly when the source is GeoJSON, even though the same geometry renders fine from a Shapefile. This appears to be a GeoJSON-driver/triangulation interaction, not a data problem - if you hit it, use QGIS's "Export → Save Features As" to convert the polygon layer to a Shapefile first.

### `AS4TAGFROMLAYER`

Bulk-tags untagged `POLYLINE` entities (lines drawn manually, or traced over a photogrammetry mesh/orthophoto) with AS4QGIS attributes, parsed from their **layer name** instead of a point_ID - e.g. a layer named `193_VF` or `VF_193` is parsed as ID `193`, code `VF`, matching whichever `AS4SETTINGS` Layerstructure field convention is in use. With a layer name template (e.g. `*202616*_ID_Code_*RZ*`) the layer `202616_193_VF_RZ` is read as ID `193`, code `VF`.

- Closed polylines become shape type `03` (polygon); open ones become `02` (polyline).
- Each tagged line gets container letter `A`, or the next free letter if that `geom_ID` is already used anywhere in the drawing.
- maxH/minH are those of the whole feature over all lines tagged in the run; the code is cleaned like on import (no spaces, empty → `---`).
- **Unique names for the whole drawing:** at the end, AS4TAGFROMLAYER checks every line and polygon in the drawing. If two share a `geom_ID` (copied lines, merged drawings) the older one keeps it and the newer one gets the next free letter; names from before 1.3.8 such as `0001A02_2` are converted. The command line lists how many were renamed. This check also runs automatically before every GeoJson export.
- `originfile` is set to `"manual"`, marking these objects as not originating from an imported file.
- Shows a dry-run summary (including any layer names it couldn't parse) before asking for confirmation.
- Layers already prefixed `as4_` are excluded from candidates, since those are AS4CAD's own managed layers.

### `AS4ZOOM` / `AS4SELECTXDATA` / `AS4SELECTLAYER`

Locate objects two different ways: by feature ID/code, or by layer name.

![AS4SELECTLAYER: all objects on layers matching *175* selected and zoomed to](media/as4selectlayer.png)
*`AS4SELECTLAYER` with `*175*`: 29 objects on the layers of feature 175, selected and zoomed to.*

**By ID/code** (`AS4ZOOM`, `AS4SELECTXDATA`) - matched directly against every object's own block attribute/Xdata, instead of hunting through layers, so it works regardless of the current `AS4SETTINGS` Layerstructure configuration and finds point symbols *and* lines/polygons alike.

- Enter a plain integer (e.g. `40`) to match by **ID**, or any other text (e.g. `VF`) to match by **code** (case-insensitive) - or a comma-separated mix of several (e.g. `4,12,VF,FUND`), matching anything satisfying *any* of them.
- The confirmation line reports a breakdown, e.g. `(3 point symbol(s), 1 line/polygon(s))`.
- The search itself is filtered to INSERT/POLYLINE entities before any attribute is read, and AS4CAD's own non-data blocks (`AS4_Vertex`, `AS4_GridCross`) are skipped before their attribute chain is ever walked - so a large `AS4NET` reference grid doesn't slow these commands down.

**By layer name** (`AS4ZOOM`, `AS4SELECTLAYER`) - matched against the layer name with wildcards, the same syntax as the Layer Panel's own "Search for Layer" box: `*` for any run of characters, `?` for exactly one (it also matches a space), and `,` to give several patterns at once (e.g. `*193*`, `AS4_*,*193*`). Finds every entity on a matching layer regardless of type - not just AS4CAD point/line data, also text labels, grid crosses, anything else on that layer.

**Click or Enter instead of typing** - all three commands share one prompt that takes typed text, a click on an object, or a plain Enter:

| | click an object | Enter (nothing typed) |
|---|---|---|
| `AS4SELECTLAYER` | selects everything on its layer | selects everything on the current layer |
| `AS4SELECTXDATA` | selects everything with its ID (its code if it has no ID) | selects all AS4CAD objects on the current layer |
| `AS4ZOOM` | zooms to everything with its ID (code, or layer if it has neither) | zooms to the current layer |

A space ends typed input at this prompt, so use `?` instead of a space in a layer name (e.g. `Layer?1`). `AS4ZOOM` and the typed input are otherwise unchanged: a term containing `*` or `?` is matched as a layer pattern, anything else as ID/code criteria. `AS4ZOOM` only zooms; `AS4SELECTXDATA`/`AS4SELECTLAYER` also select what they find.

### `AS4XDATA`

Lines and polygons keep their data only as Xdata, which the Properties palette doesn't show. `AS4XDATA` does: click objects one after another, Enter finishes.

```
3D polyline, closed, 12 vertices, layer 41
  ID: 41
  IDstring: 0041
  shptype: 03
  code: ---
  geom_ID: 0041A03
  ...
```

- Every value AS4CAD stored, with the same names as in the GeoJSON export and AS4QGIS. Symbols also show their position.
- Xdata of other applications appears under their name, e.g. `[AS4OPTIHATCH]`.
- `No AS4 data.` for objects drawn by hand.
- Objects selected beforehand are listed first (up to 5). Nothing in the drawing changes.

### `AS4OPTIHATCH`

One hatch for the selected lines of one or more features, even when they are a mix of open and closed lines that overlap and cross, where `HATCH` finds no boundary.

![AS4OPTIHATCH on a stone wall drawn as overlapping open and closed lines](media/as4optihatch_wall.png)

1. Select the lines (lines, polylines, 3D polylines, arcs, circles) by clicking, or with `AS4SELECTXDATA`/`AS4SELECTLAYER` first.
2. The current settings are shown in one line. Enter creates the hatch, `S` opens the settings.

How the outline is found:

- Lines are split at every intersection.
- Free line ends are bridged to the nearest line end or line within `Tol`. Only ends are bridged, never parallel lines, so a narrow opening stays open.
- All closed areas are united: the hatch follows the outer outline.
- Lines without a closed outline are skipped, or wrapped by a hull (`Fallback`). Open ends that remain are counted.
- Slivers are dropped (`Area`, `Width`).

The hatch is flat and lies behind the lines. One UNDO reverts a run.

**Layer:** lines on one layer → that layer + `_hatch` (`193_hatch`), in its color. Lines on several layers → the name is asked. The suggestion follows the [layer structure](#as4settings) and joins the IDs with `+`, without codes: `41+42+43_hatch`, `202616_41+42+43_hatch`. Characters not allowed in layer names become `-`.

**Settings** are stored in `as4cad_settings.dat` as lines starting with `OH-`, not in `AS4SETTINGS`. In the menu, each setting explains itself in one line.

| Setting | Default | |
|---|---|---|
| `Tol` | 0.05 | gap tolerance for bridging line ends |
| `Fallback` | Skip | open outlines: Skip, Convex or Concave hull (concavity 0–1, default 0.3) |
| `Z` | Zero | hatch height: Zero, Mean/Lowest/Highest of the outline, or a Value |
| `Output` | Hatch | Hatch, Outline (closed polylines) or Both |
| `Pattern` | Solid | Solid, or Lines (angle 45°, spacing 0.05) |
| `Layer` | Hatchlayer | Hatchlayer (see above), Same (layer of the longest line), Current |
| `Area` | 0.0001 | smaller areas are dropped |
| `Width` | 0.01 | narrower areas are dropped |
| `Selfclose` | Yes | a line whose ends are closer than `Tol` closes itself |
| `Reset` | | back to these defaults |

The hatch carries the feature IDs and its area as Xdata (APPID `AS4OPTIHATCH`). `AS4REIMPORT` doesn't delete it, `AS4SELECTXDATA` doesn't find it.

Method: the QGIS script [Feature Outlines from Lines](https://github.com/l453rp0mm35/Feature-Outlines-from-Lines.py) 1.1.0.

### `AS4TABLE`

Links an external table - typically a CSV exported from the excavation database - to the layers of the drawing, and lets you work with both together: filter the layers by any column, color them from a color column, rename them from the table, or look up the table row of any object.

The table is **not imported into the drawing**. AS4TABLE only remembers where the file is and reads it again every time a step runs, so overwriting the CSV with a newer export updates everything at once. AS4TABLE never writes into your CSV.

Save the drawing at least once before using it - the links are stored next to the drawing file.

![AS4TABLE coloring layers from an RGB column of the excavation database](media/as4table_rgb.png)
*`AS4TABLE` → RGB-via-column: the layers take their colors from a color column of the excavation database's table.*

#### How layers and table rows find each other

Both sides need a common **key** - normally the feature number. AS4TABLE reads it out of the layer name with a **layer name template**:

| Template | Layer name | Key |
|---|---|---|
| `ID_ID_*_*` | `202616_1_Vf_RZ` | `202616_1` |
| `*_ID_*_*` | `202616_1_Vf_RZ` | `1` |
| `-` (the whole name is the key) | `4` | `4` |

- The name is split at the separator found in the template (`_`, `-`, `.`, `/`, space, `|`, `:` or `;`).
- `ID` marks a part of the key; several `ID` parts are joined to one key (`202616` + `1`). `*` is any part. Any other text must be present in the layer name (wildcards allowed).
- The layer must have exactly as many parts as the template.
- Upper/lower case is ignored, and so are leading zeros: `04` equals `4`.
- Layers named `0` or `Defpoints` are never matched to a table row, and Rename never touches them.

The key column of the table is used as it is. If its values are built differently (for example `202616/1`), give it its own **table template** in the same syntax, so that it yields the same key. When the layer template also fits the first value of the key column, Link suggests it as the table template.

#### The menu

```
AS4CAD table [Link/Report/Columns/Filter/RGB-via-column/Name/Info/Back/Unlink/eXit] <eXit>:
```

Type the first letter (`L`, `R`, `C`, `F`, `G`, `N`, `I`, `B`, `U`, `X`), as often as needed, in any order. Several tables can be linked at the same time; steps that work with one table ask which one.

**Link** - pick the table (`.csv`, `.txt`, `.tsv`), name the key column and give the layer name template (and, if needed, the table template). The delimiter (tab, semicolon, comma, pipe), quoted cells (also across several lines) and UTF-8 files are recognized automatically. Characters beyond Latin-1 (for example Turkish letters) are shown as `\U+XXXX`, which CAD displays as the real character in text. Key column and templates are remembered for the next Link, also after Unlink. A short report follows right away.

**Report** - shows how well layers and rows match: layers with a row, layers without, rows without a layer, duplicate keys. Optionally writes the pairing as `as4cad_tablereport.csv`.

**Columns** - lists every column that holds data: number, name, filled rows, type (`number`, `category`, `text`, `color`, or `relation` if the cells list keys of other rows) and example values. The numbers are what Filter and Name refer to.

**Filter** - narrows the layers down column by column. Each criterion depends on the column's type:

| Column type | Question | Matches |
|---|---|---|
| `category` | numbers of the values, `*` = any value, `-` = empty | rows whose cell has one of the chosen values |
| `number` | `min,max` (either may stay empty) | rows within the range |
| `text` | words, comma-separated | rows whose cell contains any of the words |

After each criterion the list of criteria so far and the number of matching rows and layers is shown. Add another criterion to narrow the result further (all criteria must match), or press Enter to finish. Then:

- **Select** - selects the objects on the matching layers and zooms to them.
- **Zoom** - only zooms.
- **Isolate** - runs the program's own `ISOLATEOBJECTS` on the objects of the matching layers; everything else in the current space is hidden. `UNISOLATEOBJECTS` (or **Back**) shows it again, also after leaving `AS4TABLE`. Matching layers that are switched off are switched on first.
- **Offlayers** - switches every other layer off instead (for work in the Layer Properties Manager); **Back** restores them.

**RGB-via-column** - lists the columns whose cells all hold colors (`r,g,b`, `RGB(r,g,b)`, `#RRGGBB` or `0xRRGGBB`), lets you pick one, and colors each layer with the color of its row. An empty cell colors the layer white. To color by hand, use Filter > Isolate and the Layer Properties Manager.

**Name** - renames layers from the table.
- *Rename:* the columns are listed first. Describe the new name as parts joined with a separator: a number is a table column, `L1`, `L2`, ... are the parts of the old layer name, `*text*` is fixed text. Examples: `7` (value of column 7), `L1_L2_9`, `*test*_2_6`. Enter takes the key column. You get a preview of all renames and merges and confirm it before anything changes.
- Layers that would get the same name are **merged**: their objects are moved into one layer and the emptied layers are deleted.
- The **link follows the rename**: its layer template is adapted to the new names, so the table keeps working. If that is not possible you are told in the preview.
- Every run writes a log (`as4cad_layerrename_<timestamp>.csv`).
- *reVert:* pick a log, check the preview and confirm - the layers get their old names back, and the link its old settings. Merges cannot be reverted.

**Info** - click an object, press Enter (current layer) or type a key: shows the table row (all filled columns) and the layers that belong to it, with their object counts. A typed key also selects and zooms to those layers.

**Back** - undoes what Isolate, Offlayers and RGB-via-column changed: shows hidden objects, restores layer colors and visibility and the current layer.

**Unlink** - removes a link. The table file stays untouched.

#### Files next to the drawing

`AS4TABLE` keeps what it has to remember in the settings file next to the drawing, `as4cad_settings.dat` (see [Settings & persistence](#settings--persistence)), as lines starting with `TABLE-`:

| Lines | Content |
|---|---|
| `TABLE-LINK` | the links (table path - relative to the drawing if possible -, key column, templates) |
| `TABLE-DEFAULT` | the last key column and templates (also in `~/.as4cad_settings.dat` in your home directory) |
| `TABLE-STATE-…` | the original layer colors, visibility and current layer while a step has changed them; removed by Back |

Up to 1.3.8 these were separate files (`as4cad_tables.dat`, `as4cad_tabledefaults.dat`, `as4cad_tablestate.dat`). They are still read and are removed as soon as `AS4TABLE` writes the same records into the settings file.

Only on request, `AS4TABLE` writes two more files next to the drawing:

| File | Content |
|---|---|
| `as4cad_tablereport.csv` | the Report export |
| `as4cad_layerrename_<timestamp>.csv` | the log of a rename, read by reVert |

#### Good to know

- Layer renames and merges are done with the CAD's own `-RENAME` and `-PURGE`. A merge changes the drawing for good; **reVert** brings back renamed layers, not merged ones - save a copy first when you are unsure.
- AutoLISP cannot select layers in the Layer Properties Manager. Isolate and Offlayers are the replacement.
- Frozen layers are not switched on by Isolate.
- `AS4TABLE` is new in 1.3.7 and has only been tested on one project's data so far. Feedback and sample tables are welcome.

### `AS4NET`

The entry point for the reference survey grid - a menu with two steps:

```
AS4CAD survey grid [Grid/Label/eXit] <eXit>:
```

![A 10 m survey grid placed with AS4NET](media/as4net_grid.png)

- **Grid**: pick two corners of the area to cover, then a spacing in metres (e.g. `10` for a 10×10 m grid) and a Z elevation. Places a small cross at every grid intersection that falls on a round coordinate (a multiple of the spacing) within that window, on a dedicated `as4_survey-grid` layer.
- **Label**: select any points (grid crosses, or anything else with a usable insertion point - symbols, circles, plain AutoCAD points) and writes their coordinates next to them as two separate texts on `as4_txt_survey-grid` - `X=...` horizontal, `Y=...` rotated 90° - matching the conventional layout of printed survey grid coordinate labels.

---

## Settings & persistence

Every step of `AS4SETTINGS` writes its choices to a small settings file next to the current drawing (`as4cad_settings.dat`), loaded automatically the next time AS4CAD runs on a drawing from that same folder - so you only configure a project once, not once per session. Each step also offers to save the same choices as a **global default** (`~/.as4cad_settings.dat` in your home directory), used as the starting point for any project that doesn't have settings of its own yet.

The same file also holds what `AS4TABLE` remembers (lines starting with `TABLE-`, see [Files next to the drawing](#files-next-to-the-drawing)) and the settings of `AS4OPTIHATCH` (lines starting with `OH-`). AS4CAD rewrites only its own lines and keeps every other line, so other tools can store their settings in it as well - one settings file per folder instead of several.

If the drawing has never been saved, or the home directory can't be determined, saving at that level is silently skipped - the rest of the command still runs normally.

---

## What gets created

Every AS4CAD-managed layer starts with the prefix `as4_`, so they sort together and stay clearly separate from your own project layers:

- **`as4_vertices`** - a small marker (block reference) at every measured point that forms part of a line or polygon; it carries the point ID and the file name (`originfile`) as Xdata
- **`as4_station`**, **`as4_section-nails`**, **`as4_fixed-points`** - fixed layers for those symbol types (unless reassigned via `AS4SETTINGS`' Layerstructure step)
- **`as4_trench_<code>`** - trench boundary lines/polygons, grouped by the code field
- **`as4_survey-grid`** / **`as4_txt_survey-grid`** - reference grid crosses (`AS4NET`'s Grid step) and their coordinate labels (its Label step)
- **`as4_txt_*`** - one label layer per symbol type (`as4_txt_heights`, `as4_txt_samples`, `as4_txt_finds`, `as4_txt_3d-markers`, `as4_txt_section-nails`, `as4_txt_fixed-points`, `as4_txt_station`) plus `as4_txt_ID`, a single "ID" label placed once per feature layer (with the feature ID and the file name as Xdata, so that `AS4REIMPORT` can replace it)

The point symbols, as AS4IMPORT draws them (colors and sizes can be changed in `AS4SETTINGS`):

| Height point `01` | Find `71` | Sample `51` | Section nail `00` |
|:---:|:---:|:---:|:---:|
| ![Height point](media/symbol_height.png) | ![Find](media/symbol_find.png) | ![Sample](media/symbol_sample.png) | ![Section nail](media/symbol_section_nail.png) |
| **3D marker `81`** | **Fixed point `91`** | **Station** | **Posthole centre `61`/`06`** |
| ![3D marker](media/symbol_3d_marker.png) | ![Fixed point](media/symbol_fixed_point.png) | ![Station](media/symbol_station.png) | ![Height symbol in the centre of a posthole](media/symbol_posthole.png) |

Point symbols carry a visible **`LABEL`** attribute (running number, or a short prefixed label for fixed/sample/find/3D-marker/section-nail points) plus a set of invisible attributes (`ID`, `IDSTRING`, `CODE`, `SHPTYPE`, `SHPTYPE_N`, `POINT_PROP`, `CONTIN_NR`, `ID_CODE`, `CODE_ID`, `ORIGINFILE`, and `F_MA_S_ME` for samples/finds) - all visible and editable in the standard Properties palette under **Attributes**.

Lines and polygons use true 3D `POLYLINE` entities and carry the same attribute set as Xdata under the APPID `AS4QGIS` (`ID`, `IDstring`, `code`, `shptype`, `shptype_n`, `geom_ID`, `ID_code`, `code_ID`, `maxH`, `minH`, `originfile`) - block attributes only exist on block references, so this is Xdata-only for line/polygon geometry. [`AS4XDATA`](#as4xdata) shows it.

---

## About this project

### Origin of the point-ID scheme

The 10-character point-ID string predates AS4QGIS and AS4CAD. It has been in use since the 2010s across eastern Austria for spatial recording, via ArchServ, an aging CAD plugin written by R. Thoma. AS4QGIS and AS4CAD keep the same point-ID string so that field archaeologists do not have to learn a new coding scheme, and so that existing raw survey data stays usable with the current tools. The longer IDs of AS4CAD 1.3.8 extend it without changing the meaning of any existing ID.

### FOSS

Spatial recording is a routine, everyday task in archaeological fieldwork. It should be accessible to every colleague in the field, not reserved for those whose institution or firm can afford a proprietary software license - the quality of a survey's or excavation's results should not depend on that. AS4QGIS and AS4CAD are released under the MIT license; the source code is open specifically to encourage its distribution and independent further development.

### Implementation

AS4CAD reimplements the ArchSurv4QGIS Synthesis logic from scratch in AutoLISP - not a conversion of the original PyQGIS code, but a new implementation of the same point-ID scheme, shape-type spectrum, and attribute set, kept compatible with ArchSurv4QGIS output by design.

The code was written by Claude Sonnet 5 and, from version 1.3.8, Claude Opus 5.5 (Anthropic) through iterative, requirement-by-requirement dialogue with the author, an archaeologist and the domain expert behind every design decision in this tool - classification logic, symbol geometry, attribute handling, layer conventions. Disclosed here in the interest of methodological transparency, as archaeological tools generally should be.

### Related projects

Two other open source tools cover related ground:

- **[survey2gis](https://github.com/survey2gis)** ([survey-tools.org](https://www.survey-tools.org)) - also parses delimited survey text into GIS geometry.
- **[Tachy2GIS](https://tachygis.github.io)** (TachyGIS/T2G) - a live bridge for direct visualization of total-station measurements in QGIS.

---

## License

MIT - see `LICENSE`.
