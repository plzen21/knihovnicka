# Plzeňská bitcoinová knihovnička

Website: list of books in the Plzeň bitcoin community lending shelf.

## How to change the book list
1. Open `books.js` in this repository on GitHub.
2. Click the pencil icon (Edit).
3. Change a line, for example set `status: "lent"` when a book is borrowed and back to `"free"` when it returns. Copy a line to add a new book.
4. Click **Commit changes**. The website updates by itself in about a minute.

## Files
- `books.js`: the book list (the only file you normally edit)
- `index.html`: the page design
- `prezentace/`: community presentations, one folder each (e.g. `prezentace/bitcoin-2026/`)

## Presentations
Each presentation is a self-contained `index.html` in its own folder under `prezentace/`, linked from the Presentations section of `index.html`.

`prezentace/bitcoin-2026/`: keys ← → or space to move, F for fullscreen, A to switch animations on/off. To show the Forge Axe photo on its slide, upload an official image as `prezentace/bitcoin-2026/forge-axe.jpg`.

## Handing over
Add new maintainers in Settings → Collaborators, or move the repository to the community's GitHub organization (Settings → Transfer).

`prezentace/chystane-zmeny/`: talk for the February 2027 minikonference. Keys ← → or space, N speaker notes with sources, F fullscreen, S full script. On a phone in portrait the slides are stacked with notes.
