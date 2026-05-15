# MBS Plugin Script Search — Streamlined View

A modified `search.html` for the MBS FileMaker Plugin's Script Search window. Adds a compact table view (Line + Script Step), collapsible per-script headers, draggable column widths, and quoted-phrase search. Includes a toggle to flip back to the original card layout, with the choice remembered between sessions.

![Comparison of the original card layout and the new compact table view, with the toggle highlighted in the actions menu](docs/comparison.png)

## Installation (macOS)

1. Locate your FileMaker Extensions folder. Default path for FileMaker Pro 22:

       ~/Library/Application Support/FileMaker/FileMaker Pro/22.0/Extensions/

   For other FileMaker Pro versions, replace `22.0` with the version you have installed.

2. Download `search.html` from this repo and drop it into the Extensions folder, **next to `MBS.fmplugin`** (not inside the plugin bundle).

3. Restart FileMaker Pro.

The MBS plugin will pick up `search.html` from this location and use it instead of the default copy bundled inside the plugin. The original file inside the plugin is left untouched.

## Reverting

Delete `search.html` from the Extensions folder. The plugin will fall back to its built-in copy.

## Using the new view

- Toggle between the new table view and the original card view: open the actions menu (the `⋮` button at the top-right of the search window) and check or uncheck **"Compact table view"**. Your choice is saved.
- Wrap a search in double quotes (`"like this"`) to search for the contiguous phrase instead of individual words.
- Click the `>` caret next to a script name to collapse or expand its results.
- Drag the divider line in the table header to resize the Line column.

## Notes

- Because `search.html` lives next to the plugin rather than inside it, MBS plugin updates no longer overwrite it. Updating the plugin should be safe.
- Quoted-phrase search works in the default search mode. In fuzzy/tolerant mode the underlying tokenizer may still split the phrase.
- Windows users: the Extensions folder is in a different location (something like `C:\Users\<you>\AppData\Local\FileMaker\Extensions\`). Drop `search.html` there, next to `MBS.fmplugin`. Not tested.

## Disclaimer

The original `search.html` is part of the MBS FileMaker Plugin by Christian Schmitz / Monkeybread Software. This is a personal modification, not affiliated with or endorsed by MBS. Use at your own risk; always keep a backup of the original file.
