# SFAGHC and Light.web

**SFAGHC** ("super fast and good HTML clone") is the page language of **Light.web**, a small web of its own. One file describes what a page contains, how it is laid out, how it looks, and what happens when you click. There is no HTML, no CSS and no JavaScript, and nothing to close: an element contains the lines indented under it.

```
page "Hello"
  state count = 0

  column gap=16
    h1 "Clicked {count} times"
    button "Add one" -> count += 1
```

## Pages in this wiki

| Page | What it covers |
|---|---|
| [Syntax](Syntax) | lines, nesting, strings, values in braces, files |
| [Elements](Elements) | everything you can put on a page |
| [Settings](Settings) | colours, sizes, spacing, alignment, layout |
| [State and data](State-and-data) | values, loading data, inputs, loops and conditions |
| [Actions](Actions) | what buttons do |
| [Expressions](Expressions) | the small language inside `{braces}` |
| [Example code](Example-code) | complete pages to copy: counter, blog, guestbook, search and more |
| [Components and themes](Components-and-themes) | names for colours, reusable pieces, shared files |
| [Crawler fields](Crawler-fields) | `document_description_crawl` and friends |
| [Downloads](Downloads) | `download_hosted_file`: offer a file for download |
| [lwserve](lwserve) | run your own site, and `-bore` |
| [Troubleshooting](Troubleshooting) | error codes and common problems |
| [Limits](Limits) | what is safe, and what is not built yet |

## Quick start

1. Install the browser (Mac): `curl -fsSL https://raw.githubusercontent.com/Luishae07/lightweb/main/install-app.sh | sh`
2. Open it, press **Cmd+L**, and type `sfadocs.nerd` for the same documentation as live Light.web pages, or `blog.nerd` for an example site.
3. To run a site of your own, see [lwserve](lwserve).

Downloads: https://github.com/Luishae07/lightweb/releases/latest
