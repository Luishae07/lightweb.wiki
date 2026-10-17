# Components and themes

## Theme

A theme gives names to colours, fonts and sizes. Pages then say `color=accent` or `size=big`. A `dark=` colour is used in dark mode.

```
theme
  color accent = #1e56b8 dark=#3b6fd0
  font headline = serif
  size big = 28
  line 1.6
  width 780
```

Built-in colour names: `bg`, `ink`, `accent`, `dim`, `card`, `line`, `good`, `bad`. Built-in sizes: `small`, `base`, `big`, `huge`.

## Components

A component is written once and used like any element. Its parameters are values inside it, and `slot` marks where the caller's children go.

```
component panel(title)
  card
    h3 "{title}"
    slot

panel "News"
  text "Something happened."
```

## Sharing between pages

Put the theme and the components in a file such as `theme.sf` and start every page with `use theme.sf`. The file is loaded from the same site, and kept for a minute so the next page is quick.
