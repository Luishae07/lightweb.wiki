# Settings

A setting is written `key=value` after the element's text and **before** any arrow. Colour, font, size and weight are inherited by the elements inside.

## Look

| Setting | Meaning |
|---|---|
| `color` | text colour: a theme name (`accent`, `ink`, `bg`, `dim`, `card`, `line`, `good`, `bad`), `#rrggbb`, or `red`, `green`, `blue` ... |
| `bg` | background colour. `border` sets a border colour |
| `size` | a number, `1.2em`, or a name (`small`, `base`, `big`, `huge`) |
| `font` | `serif`, `sans`, `mono`, or a theme font such as `headline` |
| `bold` `italic` | `yes` or `no`. `weight=bold` works too |
| `line` | line height, for example `line=1.7` |
| `round` | corner radius, or `round=pill` |
| `shadow` | `yes` adds a soft shadow |
| `border-width` | thickness of the border |
| `underline` | `always` or `hover` (links use `hover`) |
| `uppercase` | `yes` writes the text in capitals |

## Spacing and size

| Setting | Meaning |
|---|---|
| `pad` | inside room: `pad=12`, `pad="10 18"` (up/down, left/right), `pad="4 8 4 8"` |
| `padx` `pady` | inside room on one axis |
| `gap` | room between children |
| `width` `height` | a number, or a percent such as `width=50%` |
| `max-width` `min-width` | limits |

## Layout

| Setting | Meaning |
|---|---|
| `align` | in a column: `left`, `center` or `right` for the children and their text. In a row: `top`, `center` or `bottom` |
| `valign` | in a row: `top`, `center`, `bottom` |
| `justify` | in a row, leftover room: `center`, `end`, `between`, `around` |
| `grow` | in a row, take a share of the free room (give a number for a bigger share) |
| `wrap` | `yes` lets a row break into lines |
| `cols` | columns of a grid |

## Example

```
row gap=12 align=center
  badge "new"
  text "Free software" bold=yes grow=1
  button "Get it" round=pill -> go /download.sf
```
