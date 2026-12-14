# Note

Markdown notes with checklists, stored in a private GitHub repository and usable from the iPhone and the computer, also without a connection.

- **Tags** are kept in each note's front matter (`tags: ["Casa", "Spesa"]`, as in Obsidian), so a note can have several. Notes already kept in a folder count the folder as a tag; changing their tags moves them out of the folder.
- **Pages view**: choosing a tag shows its notes as page previews. On the computer the tags stay on the left; on the phone tags → pages → note are three screens.
- **Colours**: a note's colour is kept in its own file, in a front matter line (`color: "#fff3a3"`). The exact colour is used in both themes; the text is black or white, whichever contrasts more.
- **Offline**: the page and a copy of the notes stay on the device; changes made without a connection are sent when it comes back. If the same note changed elsewhere meanwhile, the page asks which version to keep.

- **Import / export**: one note as `.md` (note menu), the notes of a tag or a selection as a `.zip`, or the **whole archive** (⋮ in the tags bar): notes, trash, custom order and app settings, described by `.note-app.json` — never the token. Import `.md`/`.txt` files, a `.zip` from other apps (e.g. an Obsidian vault), or a whole archive, which is restored after a confirmation. On the phone exports open the share sheet (Save to Files, AirDrop…).

- **Selection & trash**: select several notes (Ctrl/⌘+click, Shift+click, long press on the phone, or ⋮ → Select notes) to move them to the trash, add tags, change colour or export them. The trash is the hidden `.trash/` folder of the notes repository: it never empties by itself; notes can be restored to where they were or deleted for good.

- **Favourites**: the star in a note (stored as `favorite: true` in its front matter); the Favourites section sits under All notes.

- **Order**: alphabetical or custom (⋮ in the pages view). Drag pages with the mouse, or ⋮ → Reorder the notes on the phone. The custom order is kept in `.notes-order.json` in the notes repository, so it is the same on every device.

Setup: open the page, enter the notes repository (`owner/name`) and a fine-grained token with *Contents: Read and write* on that repository only. The token is kept only on the device.

On the iPhone: Share → *Add to Home Screen* (Safari, or Chrome on iOS 16.4+).
