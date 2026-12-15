---
title: News Panel
taxonomy:
    category: docs
---

## News panel

Available from replication-manager 4.0.5.

At the top of the cluster list, the dashboard shows a **News** panel: cards with the latest
Signal18 blog posts and announcements. A red pill gives the number of cards you have not read
yet. Click the panel header to open or close it; **Mark all read** clears the pill. A card is
also marked read when you open its link. What you have read is remembered by your browser, per
card.

### Where the news come from

The panel never makes replication-manager or your browser call the Internet:

- a default panel is **shipped inside replication-manager** and refreshed at each release;
- a **registered instance** may receive a newer panel with the plugins and the licence it
  already receives through its pull repository (`news.json`). The newer of the two is shown.

Images are embedded in the panel itself, so the browser loads nothing from outside. Links open
in a new tab.

A delivered panel that is not valid (too large, broken, an image or a link that is not
allowed) is ignored: the panel shown before stays, and the instance state **GINF006**
(information) says why.

### Turning it off

| Setting | Default | Description |
| --- | --- | --- |
| `news` | `true` | Show the News panel on the cluster list. |

An instance setting: the local admin switches it in **Settings** (global) → **HTTP & API** →
**News**, or through the global settings API:

```
POST /api/clusters/settings/actions/switch/news
```

It can also be set in the configuration file (`news = false`), where it cannot be changed
from the dashboard. Off: no panel, no pill, and `GET /api/news` answers an empty object.

### API

`GET /api/news` (any signed-in user) returns the panel shown:

```json
{
  "version": 1,
  "generated": "2026-12-15T00:00:00Z",
  "source": "embedded",
  "panel": {
    "title": "Signal18 news",
    "cards": [
      {"id": "blog-...", "kind": "blog", "title": "...", "text": "...",
       "image": "data:image/webp;base64,...", "link": "https://www.signal18.io/blog/...",
       "date": "2026-12-11", "cta": "Read the post"}
    ]
  }
}
```

`source` is `embedded` (shipped in the binary) or `delivered` (received in the pull
repository). Cards outside their optional `from` / `until` days are left out.
