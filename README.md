# games-data

Build output for [games.siena.codes](https://games.siena.codes): my game collection as a JSON feed and a shelf of line drawings, for displays and widgets. Every file here is generated; the source data lives in a private repo and the build replaces this folder wholesale.

- `games.json`: `generated`, `counts`, and `games`, one entry per copy owned, each with its `platform_label` and a `cover` path or null.
- `covers/<id>.jpg`: cover art per entry that has one, at most 300px, with a light cyan tint, scanlines and grain baked in.
- `index.html`: the shelf, with `y2k.css` and `y2k.js` from y2k-ui beside it.
