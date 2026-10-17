# Example code

Complete pages you can copy. Save one as `index.sf` (or any `name.sf`) in the folder you serve with [lwserve](lwserve), or try them on the live site `sfadocs.nerd`. Every example is a whole page: the lines under `page` that start with `state`, `computed`, `fetch` or `document_` go first, then the layout.

## 1. Hello

```
page "Hello"
  document_description_crawl = "My first Light.web page"

  column gap=16
    h1 "Hello from my site"
    text "It works."
    link "About" -> /about.sf
```

## 2. A counter

Values redraw the page by themselves when they change.

```
page "Counter"
  state count = 0

  column gap=14
    text "You clicked {count} times" size=big
    row gap=10
      button "Add one" -> count += 1
      button "Add ten" -> count += 10
      button "Reset" -> count = 0
    progress value={count} max=50
```

## 3. A greeting

A text box fills a value; `if` shows one thing or another.

```
page "Greeting"
  state who = ""

  column gap=12
    input who "Type your name"
    if who
      text "Hello {who}!" size=big
    else
      text "Type something above." color=dim
```

## 4. Show and hide

```
page "Details"
  state open = no

  column gap=12
    button "Show or hide the details" -> toggle open
    if open
      card
        text "Here are the details."
```

## 5. A calculator

`computed` is worked out again every time something changes.

```
page "Converter"
  state celsius = ""
  computed fahrenheit = celsius.number * 9 / 5 + 32

  column gap=12
    h2 "Celsius to Fahrenheit"
    input celsius "Degrees Celsius"
    text "{round(fahrenheit)} °F" size=big
```

## 6. A grid of cards from a list

```
page "Menu"
  column gap=12
    h2 "Drinks"
    grid cols=3 gap=12
      for drink in ["Tea", "Coffee", "Water", "Juice", "Milk", "Cocoa"]
        card
          text "{drink}" bold=yes
          button "Order" -> go "/order.sf?item=" + urlencode(drink)
```

The `order.sf` page then has a value called `item` (see [State and data](State-and-data)).

## 7. A header bar

`justify=between` pushes the first and last child to the two ends.

```
page "Header"
  column gap=16
    row justify=between align=center pad="12 16" bg=card round=12
      text "My site" bold=yes size=big
      row gap=16
        link "Home" -> /
        link "About" -> /about.sf
    h1 "Welcome"
```

## 8. A component with a slot

```
component panel(title)
  card gap=6
    h3 "{title}"
    slot

page "Panels"
  column gap=14
    panel "News"
      text "Something happened."
    panel "Weather"
      text "Sunny, and a little windy."
```

## 9. A shared theme

`theme.sf`, loaded by every page of the site:

```
theme
  color bg     = #fafaf7 dark=#14161a
  color ink    = #1b1a17 dark=#e8e9ec
  color accent = #c96a00 dark=#ffb347
  color card   = #f0efe9 dark=#1d2026
  font headline = serif
  width 720
```

Any page that wants it starts with `use theme.sf`:

```
use theme.sf

page "Styled page"
  column gap=16
    h1 "Uses the shared look"
    text "Colours come from theme.sf." color=accent
```

## 10. A blog (data from the site's server)

The page asks the server for JSON with `fetch`. This one expects `/api/posts` to answer a list like
`[{"id": 1, "title": "Hello", "date": "17 Oct 2026", "minutes": 2, "summary": "..."}]`.

`index.sf`:

```
use theme.sf

page "My Blog"
  document_description_crawl = "A small blog about weather balloons"
  document_keywords = "weather, balloons"
  document_kind = "blog"
  state posts = []
  fetch /api/posts -> posts

  column gap=22
    h1 "My Blog"
    text "{posts.length} posts" color=dim size=small
    for post in posts
      card
        link "{post.title}" size=26 bold=yes -> /post.sf?id={post.id}
        text "{post.date} · {post.minutes} min read" color=dim size=small
        text "{post.summary}"
```

`post.sf` (the address `post.sf?id=3` gives the page a value called `id`):

```
use theme.sf

page "{post.title}"
  document_description_crawl = "{post.summary}"
  document_kind = "article"
  state post = {}
  fetch /api/post?id={id} -> post

  column gap=18
    link "All posts" -> /
    h1 "{post.title}"
    text "{post.date}" color=dim size=small
    text "{post.body}"
```

## 11. A guestbook (sending data)

`send` asks the server with the pairs in the address and keeps the answer, here the updated list.

```
page "Guestbook"
  state entries = []
  state name = ""
  state message = ""
  fetch /api/entries -> entries

  column gap=12
    h1 "Guestbook"
    for e in entries
      card gap=4
        text "{e.name}" bold=yes size=small
        text "{e.message}"
    input name "Your name"
    input message "Write a message"
    button "Sign" -> send /api/sign {name: name, message: message} -> entries then message = ""
```

Your server decides what `/api/sign` does with `name` and `message`.

## 12. A search page

The address `results.sf?q=weather` gives the page a value called `q`.

```
page "Search"
  state q = ""
  state box = q
  state data = {}
  fetch /api/search?q={urlencode(q)} -> data

  column gap=14
    row gap=10 align=center
      input box "Search" grow=1
      button "Go" -> go "/results.sf?q=" + urlencode(box)
    text "{data.total} results" color=dim size=small
    for r in data.results
      card gap=4
        link "{r.title}" size=20 bold=yes -> {r.addr}
        text "{r.description}"
```

## 13. A page that lists itself in search.cool

```
page "Recipes"
  document_description_crawl = "Simple recipes with five ingredients or fewer"
  document_keywords = "recipes, cooking, easy"
  document_license = "open"
  document_kind = "recipes"

  column gap=14
    h1 "Recipes"
    text "Pancakes, soup and more."
```

See [Crawler fields](Crawler-fields).
