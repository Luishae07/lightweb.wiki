# Crawler fields

Every page can say, in its own words, what it is. These lines belong at the top of the page, directly under `page`. Search engines and AI assistants read them first, so they do not have to guess from the page text.

```
page "Groundcheck"
  document_description_crawl = "Groundcheck is open software: live weather from real weather balloons"
  document_keywords = "weather, balloons, open source"
  document_license = "open"
  document_kind = "software"
```

| Line | Meaning |
|---|---|
| `document_description_crawl` | one or two sentences: what the page is |
| `document_keywords` | a comma separated list |
| `document_license` | for example `open` |
| `document_kind` | for example `software`, `article`, `blog`, `shop`, `documentation` |

The lines may use values: `document_description_crawl = "{post.summary}"` describes each article by its own summary. Pages without these lines still work.

## search.cool

`search.cool` (open it in the Light.web browser) is the search engine of Light.web. It lists **only** pages that have a `document_description_crawl` line. It visits every site the name service knows about every 20 minutes, loads each page the way a browser does, and shows your description under the result. Keywords and the kind help people find and filter pages.
