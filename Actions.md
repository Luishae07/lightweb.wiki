# Actions

Everything after the arrow of a button is an action. Several actions are separated by `then` or a semicolon, and run in order.

```
button "Send" -> send /api/comment {id: id, text: draft} -> comments then draft = ""
```

| Action | Does |
|---|---|
| `name = expr`, `name += expr` | change a value; the page redraws. Also `-=` `*=` `/=` |
| `go /address` | go to a page. In quotes it is an expression: `go "/post.sf?id=" + id` |
| `back` | go back one page |
| `fetch /path -> name` | load JSON from the site's own server into a value |
| `send /path {k: v} -> name` | ask the server with those pairs in the address, and keep the answer if you give a name |
| `toggle name` | flip a yes/no value |

## Examples

```
button "Add one" -> count += 1
button "Reset" -> count = 0
button "Next page" -> page += 1 then fetch /api/list?page={page} -> items
button "Menu" -> toggle open
button "Search" -> go "/results.sf?q=" + urlencode(box)
```

A `link` only goes to an address. For anything more, use a button with `go`.
