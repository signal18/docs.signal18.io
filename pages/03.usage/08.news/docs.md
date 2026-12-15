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

### Sponsored cards

A card may be **sponsored** by another organisation. It always says so: the sponsor's name is
its badge, it is marked "Sponsored" and drawn with a dashed border. It is never shown as a
Signal18 card.

### What is counted

To tell sponsors and ourselves how often a card is seen, replication-manager counts **views**:
a view is a signed-in user seeing a card, with the panel open and the card on screen. It keeps,
per card and per day (UTC), the **number of distinct users** who saw it, for the last 35 days.

- Only numbers are kept and reported: never a user name, a login or an address. Users are told
  apart in memory, for the current day only, and forgotten the next day.
- The counts are written once a day in `news-views.json` at the root of the instance's
  configuration repository, which a registered instance already shares with Cloud18; an
  instance without a configuration repository keeps them to itself.
- Signal18 reports to a sponsor aggregates only (per card, engine, version and plan), without any instance, client or domain name; a figure resting on fewer than five instances is shown as "<5".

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
from the dashboard. Off: no panel, no pill, **no view counted**, and `GET /api/news` answers an
empty object.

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

`POST /api/news/views` with `{"cards": ["<card id>", ...]}` is what the dashboard sends when cards
are on screen (once per card per browser session); it answers `{"counted": N}`.

`source` is `embedded` (shipped in the binary) or `delivered` (received in the pull
repository). Cards outside their optional `from` / `until` days are left out.
