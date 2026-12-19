# AV Schematic Designer

A proprietary single-page tool for drawing AV line diagrams (schematics) for meeting rooms. It runs entirely in the browser from one file, `index.html`.

The live version of the tool is the Claude artifact **AV Line Diagram Generator**. This repository keeps a copy of its source.

## Running it

Open `index.html` in a modern browser. There is no build step and no server. Projects and the products you add are saved in the browser's local storage. When the page runs as the Claude artifact, added products are also kept in its shared product library, and any product saved only in the browser is copied back there when the page opens. On the GitHub copy, the page also reads `products.json` from this repository, so products listed there show on every device that opens the link. To update it, tap **Back up my products**, rename the file to `products.json` and upload it here in place of the old one. **Restore from backup** loads a backup file into one browser. The built-in assistant needs Claude and only works when the page runs as a Claude artifact; everything else works offline.

## Features

- **Product library** with a catalogue of real products and their named ports (inputs on the left, outputs on the right). Add, edit, duplicate or delete products and ports.
- **Drag-and-drop canvas**: place devices, drag them smoothly, and connect ports with cable lines. Only port pairs that form a supported cable type can be connected. Each cable has draggable bend handles to route it around other devices (Add bend and Remove bend change how many), paths can be reset, and the sheet supports zoom, undo and redo. **Page size** makes the sheet bigger for designs that do not fit.
- **Device tags** with a configurable tag prefix.
- **Title block**: tap the title block (or press T) to set the project name, client, project number, drawn by, checked by, drawing number prefix and issue date. Add revisions (letter, date, description, by); the newest shows in the title block and the last four print in a revision table beside it.
- **Cable lengths on the drawing**: a length typed in the cable schedule, or in the bar when a cable is selected, shows under that cable's label and in every export.
- **Cable bend snapping**: a dragged part of a cable snaps straight when it lines up with its port or the next run, pulls free if you keep dragging, and runs snapped level with a port stay level when the device moves.
- **Keyboard shortcuts**: Ctrl+Z undo, Ctrl+Y or Ctrl+Shift+Z redo, Ctrl+C / Ctrl+V copy and paste devices (across rooms), Ctrl+D duplicate, arrow keys to nudge (Shift for a full grid square), Delete, Escape, T for the title block and ? for the list.
- **Sample rooms**: huddle room, meeting room, training room, Lightware boardroom, full Neat and full Lightware designs.
- **Assistant**: describe a room (or read a floor plan) and it proposes a design using only catalogue products and valid connections, then draws it on the sheet or places the products only.
- **Bill of materials** and **cable schedule**, generated from the drawing.
- **Exports**: PNG, SVG (download or copy code), PDF, Excel workbook (diagram, bill of materials and cable schedule), cable schedule as CSV, and project save/open as JSON.

## Cable types

| Cable | Use |
|---|---|
| HDMI | Video between sources, extenders, switchers and displays |
| USB-C | USB-C to USB-C devices |
| USB A-C | USB-A host to USB-C device |
| USB B-A | USB-B device to USB-A host |
| USB A-A | USB-A hub uplinks |
| LAN | Network and HDBaseT / AV-over-IP links |
| Audio | Analogue audio |

## Brands in the catalogue

- Barco ClickShare
- Lumens
- MuxLab
- Neat
- Insta360
- Sennheiser
- Lightware

## Design rules

Room designs use only catalogue products and their port names, and only connect ports that form one of the cable types above. When a brief does not say, the designer asks whether to make a full Neat solution or a mixed-brand design.

## Copyright and licence

Copyright © 2026 Daniel Kong. All rights reserved.

This is **proprietary software, not open source**. The code is public only so the tool can be hosted and used. You may use the hosted page to draw your own diagrams, and the diagrams you make are yours. The tool is for the legitimate design and documentation of AV systems only and is not intended to be misused for any purpose; the page's **About, terms & acceptable use** link has the full wording. You may not copy, re-host, modify, redistribute, sell or rebrand the tool, extract its product catalogue or sample designs, or use any of it to train AI models without written permission. See [LICENSE](LICENSE) for the full terms and [NOTICE.md](NOTICE.md) for a summary and how to report misuse.

Product and brand names are trademarks of their respective owners and are used only to identify products.
