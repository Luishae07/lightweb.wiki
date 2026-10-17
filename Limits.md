# Limits

## Safe by design

- A page can only reach its own server, with `fetch` and `send`. It cannot read files or open other sites.
- Every expression has a step limit, and loops stop after 3000 items, so a page cannot run forever.
- Mistakes never stop a page. They show as a warning sign in the text.

## Not built yet

- Timers and animation, canvas drawing and charts.
- Tables, tabs, dialogs and tooltips.
- `on load` blocks, keyboard shortcuts and local storage.
- A converter from HTML and from the older `.lw` format.
- In the terminal browser a page is shown as plain reading-order text: rows and grids are flattened.
