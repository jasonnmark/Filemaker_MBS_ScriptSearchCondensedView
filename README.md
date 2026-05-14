# MBS Plugin Script Search — Streamlined View

A modified `search.html` for the MBS FileMaker Plugin's Script Search window. Adds a compact table view (Line + Script Step), collapsible per-script headers, draggable column widths, and quoted-phrase search. Includes a toggle to flip back to the original card layout, with the choice remembered between sessions.

![Comparison of the original card layout and the new compact table view, with the toggle highlighted in the actions menu](docs/comparison.png)

## Installation (macOS)

1. Locate the MBS plugin's `Resources` folder. Default path for FileMaker Pro 22:

       ~/Library/Application Support/FileMaker/FileMaker Pro/22.0/Extensions/MBS.fmplugin/Contents/Resources/

   For other FileMaker Pro versions, replace `22.0` with the version you have installed.

2. In that folder, rename the existing `search.html` to `search.original.html` so you can revert later.

3. Download `search.html` from this repo and drop it into the same folder.

4. Restart FileMaker Pro.

## Reverting

Delete the new `search.html` and rename `search.original.html` back to `search.html`.

## Using the new view

- Toggle between the new table view and the original card view: open the actions menu (the `⋮` button at the top-right of the search window) and check or uncheck **"Compact table view"**. Your choice is saved.
- Wrap a search in double quotes (`"like this"`) to search for the contiguous phrase instead of individual words.
- Click the `>` caret next to a script name to collapse or expand its results.
- Drag the divider line in the table header to resize the Line column.

## Notes

- When MBS releases a plugin update, the installer will overwrite `search.html`. Re-apply this file after each MBS update.
- Quoted-phrase search works in the default search mode. In fuzzy/tolerant mode the underlying tokenizer may still split the phrase.
- Windows users: the plugin folder is in a different location (something like `C:\Users\<you>\AppData\Local\FileMaker\Extensions\MBS.fmplugin\Contents\Resources\`). The file itself should still work; not tested.

## Disclaimer

The original `search.html` is part of the MBS FileMaker Plugin by Christian Schmitz / Monkeybread Software. This is a personal modification, not affiliated with or endorsed by MBS. Use at your own risk; always keep a backup of the original file.
