# Syntax

## Lines and nesting

One line is one element. An element contains the lines indented under it: two spaces per level (a tab counts as four). A line that starts with `//` is a comment.

```
column gap=12
  text "First"
  card
    text "Inside the card"
```

## What a line looks like

```
tag  "text"  word  key=value  key="a value"  -> action
```

- A word in quotes is text. Inside the quotes, `{name}` is replaced by the value called `name`. Write `\{` to get a real brace.
- `key=value` is a **setting** (see [Settings](Settings)). Use quotes when the value has spaces: `pad="10 18"`.
- Everything after `->` is the action of a link or button. **Settings must come before the arrow.**

```
link "Read more" size=20 bold=yes -> /post.sf?id=3
button "Add" round=pill -> count += 1
```

## Values inside text

Anything in braces is an [expression](Expressions): numbers, text, yes/no, lists, tables, `+ - * /`, comparisons, `and`, `or`, `not`.

```
text "{price * qty} euros for {qty} items"
text "{posts.length} posts, newest: {posts[0].title}"
```

A mistake shows a warning sign in the text and is listed with its line number (the terminal browser prints the list). The page still draws.

## Files

A page is a file ending in `.sf`, served with the type `text/sf`. `use theme.sf` at the top loads a shared theme and components from the same site. Pages in the older `.lw` format keep working next to `.sf` pages. The front page of a site is `index.sf` (or `index.lw`).
