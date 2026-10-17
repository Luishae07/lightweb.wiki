# State and data

## Values

A value starts with `state`. Whenever a value changes, the page is drawn again, so the page always shows the current values.

```
state count = 0
state items = []
state user = {}
computed total = price * qty
```

- `state name = expression` sets a starting value. `[]` is an empty list and `{}` an empty table.
- `computed name = expression` is worked out again on every drawing.
- `state`, `computed`, `fetch` and the `document_` lines belong directly under `page`, not inside a column.

## Loading data

`fetch` asks the site's own server for JSON and keeps the answer in a value. Objects become tables (`item.title`), arrays become lists.

```
fetch /api/posts -> posts
fetch /api/post?id={id} -> post
```

`fetch` lines that do not need each other's answers run at the same time. A line that uses an earlier answer waits for it.

## The address

Parameters in the address are values on the page: `blog.nerd/post.sf?id=3` gives the page a value called `id` (and `query.id`). A `state` of the same name does not replace it.

## Inputs

`input name "hint"` is a text box. What is typed is the value called `name`, and the page redraws as you type.

```
input draft "Write something"
text "You wrote {draft.length} characters"
```

In the window browser, Enter in a box presses the first button below it.

## Loops and conditions

```
for p in posts
  text "{p.title}"

if user.admin
  button "Delete" -> send /api/delete {id: id}
else if user.name
  text "Hello {user.name}"
else
  text "Please log in"
```
