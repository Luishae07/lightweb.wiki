# Elements

## Containers

| Element | What it does |
|---|---|
| `column` | stacks children downwards. Also: `col`, `section`, `main`, `scroll`, `footer`, `list` |
| `center` | a column whose children are centred |
| `row` | puts children side by side. Also: `header`, `nav`. Add `wrap=yes` to break into lines |
| `grid cols=3` | equal columns, filled left to right |
| `stack` | children on top of each other |
| `card` | a framed, shadowed box with padding (also `box`) |

## Text

| Element | What it does |
|---|---|
| `text` | a paragraph (also `p`) |
| `h1` `h2` `h3` | headings in the headline font (also `heading level=2`, `title`) |
| `quote` | an indented, italic quote |
| `code` | a block of code, one quoted string per line: `code "line one" "line two"` |
| `item` | a list entry with a bullet |
| `badge` | a small pill label |

## Things you can use

| Element | What it does |
|---|---|
| `link "label" -> /address` | goes to another page |
| `button "label" -> action` | runs an [action](Actions) |
| `input name "hint"` | a text box that fills the value called `name` |
| `image "photo.png" caption="..."` | a picture from the same site |
| `audio "song.opus" "Play it"` | a play button |
| `progress 0.4` | a bar; or `progress value=40 max=100` |

## Spacing

| Element | What it does |
|---|---|
| `rule` | a thin line |
| `space 24` | empty room of that height |

## Control

| Element | What it does |
|---|---|
| `for x in list` | repeats its children for each item; `for x, i in list` also gives the number `i` |
| `if cond` | shows its children when the condition is true; `else if cond` and `else` follow it |
| `slot` | inside a [component](Components-and-themes): where the caller's children go |

## Example

```
for post in posts
  card
    link "{post.title}" size=24 -> /post.sf?id={post.id}
    text "{post.summary}"

if posts.length == 0
  text "Nothing here yet" color=dim
```
