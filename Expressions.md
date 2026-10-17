# Expressions

The small language inside `{braces}` and in actions is the same as AAFTS, the scripting language of Light.web. Inside a page, plain names are values (no `@` needed).

## Values

numbers (`3`, `2.5`), text (`"hello"`), yes/no (`yes`, `no`), nothing (`nothing`), lists (`[1, 2, 3]`) and tables (what `fetch` gives you for a JSON object).

## Operators

`+ - * / %`, comparisons `== != < <= > >=`, and `and`, `or`, `not`. `+` joins text, and adds an item to a list.

## Reading inside values

| Write | Gives |
|---|---|
| `post.title` | a field of a table |
| `posts[0]` | an item of a list (the first is 0) |
| `x.length` or `x.count` | how many items or characters |
| `x.upper` `x.lower` `x.trim` | text changes |
| `x.number` | text as a number (0 if it is not one) |
| `x.contains(y)` | whether text or a list contains `y` |
| `x.split(",")` | text cut into a list |

## Functions

`round(x)`, `floor(x)`, `ceiling(x)`, `abs(x)`, `min(a, b)`, `max(a, b)`, `random()`, `random(1, 6)`, `length(x)`, `text(x)`, `number(x)`, `list(a, b)`, `join(list, ", ")`, `urlencode(text)` (for putting text in an address).

## Limits

Every expression has a step limit, so a page cannot run forever.
