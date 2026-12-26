# Origin

This project is a substantially modified fork of [Paul Cutler's Listenbrainz Widget](https://github.com/prcutler/listenbrainz-widget "Link to Paul Cutler's Listenbrainz widget repository"). This repository documents and maintains my version of the project.

# ListenBrainz Widgets

[Check out the landing page](https://yelof3.github.io/listenbrainz-widget/index.html) for the widgets here to see them in action.

## About

Two widgets hosted on GitHub Pages for your [ListenBrainz](https://listenbrainz.org) listening history:
a live **Now Playing** card you can embed on your site, and a shareable **Weekly Top 5 Albums**
image for social media. Both are single HTML files with no build step — set your username,
deploy to GitHub Pages, and you're done. A landing page (`index.html`) links to both.

Also check out Paul's [ListenBrainz Autoposter](https://github.com/prcutler/listenbrainz-autoposter) that automatically posts to Mastodon and / or BlueSky your weekly top listens.

---

## Now Playing Widget

`listenbrainz-now-playing.html` — an auto-refreshing card that shows your current or most
recent track, with album art and an animated equalizer. Designed to be embedded as an iframe
on any website.

### Setting your username

**Option A — hardcode it** (recommended for a personal widget)

Open `listenbrainz-now-playing.html` and find this line near the top of the `<script>` block:

```js
const DEFAULT_USERNAME = "";
```

Replace the empty string with your ListenBrainz username:

```js
const DEFAULT_USERNAME = "yourname";
```

**Option B — pass it in the URL**

Leave `DEFAULT_USERNAME` empty and append `?user=yourname` to the iframe `src`. Useful if you
want to reuse one hosted file for multiple profiles:

```html
<iframe src="https://yourusername.github.io/listenbrainz-widget/listenbrainz-now-playing.html?user=yourname" ...></iframe>
```

If both are set, the `?user=` URL parameter wins.

### Deploying to GitHub Pages

1. Push the files to a GitHub repository
2. Go to **Settings → Pages** in your repo
3. Under **Build and deployment**, set Source to **Deploy from a branch**
4. Set Branch to `main` and folder to `/ (root)`, then click **Save**
5. After ~1 minute your widgets will be live at `https://yourusername.github.io/your-repo-name/`

### Embedding the iframe

```html
<iframe
  src="https://yourusername.github.io/your-repo-name/listenbrainz-now-playing.html"
  width="460"
  height="110"
  style="border:none; border-radius:20px; overflow:hidden;"
  title="Now Playing on ListenBrainz"
  loading="lazy">
</iframe>
```

Sizing notes:
- The card is capped at 440px wide — 460px gives a little breathing room
- With the card background and footer content removed, this is shorter version of the original widget.
- Album artwork is set at 82x82px
- `border-radius` on the iframe clips the widget corners to match the card's rounded edges

### Cover art

The widget resolves album art from three sources, in order:

1. **Cover Art Archive** — ListenBrainz asynchronously maps each listen to a MusicBrainz release and stores the result in a `mbid_mapping` field. When that mapping is present the widget fetches the artwork directly from the [Cover Art Archive](https://coverartarchive.org/). This is the primary source and works for any music service.

2. **iTunes Search API** — When `mbid_mapping` is absent (the track is actively playing and hasn't been processed yet, or ListenBrainz couldn't match it), the widget searches the [iTunes Search API](https://developer.apple.com/library/archive/documentation/AudioVideo/Conceptual/iTuneSearchAPI/Searching.html) by artist, track name, and album. No API key is required. Names are cleaned of common suffixes such as "(Remastered)" before searching. If the first search finds nothing, it tries again with the title alone and then with the artist and album. A result is only used if the artist matches, along with either the track title or, in the final search, the album. The card renders immediately with a music note placeholder; the art swaps in once the search completes.

3. **MusicBrainz search** — If iTunes finds no match, the widget searches the [MusicBrainz API](https://musicbrainz.org/doc/MusicBrainz_API) and uses the first matching release that has art in the Cover Art Archive. MusicBrainz's public search is rate-limited and can return `503` errors, so requests are retried after a short pause.

If a lookup fails, the widget retries on the next refresh, up to 10 attempts per track. If no source returns art, the widget keeps the music note placeholder.

### How it works

* Polls the [ListenBrainz API](https://listenbrainz.org/api/) every 20 seconds
* Shows **Now Playing** with an animated equalizer if a track is active
* Falls back to **Last Played** with a timestamp if nothing is currently playing
* Only redraws the card when the track changes, so refreshes don't cause a visible flicker
* The card is not a link; nothing in the widget is clickable
* Polling pauses automatically when the tab or iframe is not visible

---

## Top 5 Albums

`top5.html` — generates a shareable **1200×1200 PNG** of your top 5 most-played albums,
complete with album cover art. Pick a time range from the dropdown, then click **Download PNG**.

### Generating an image

Once deployed (see [Deploying to GitHub Pages](#deploying-to-github-pages) above), open:

```
https://yourusername.github.io/your-repo-name/top5.html
```

Choose a time range from the dropdown (see [Choosing a time range](#choosing-a-time-range) below),
wait for your top 5 albums to load with their cover art, then click **Download PNG**. The image is
rendered at 2× resolution and ready to post to Instagram, Mastodon, Bluesky, and more.

### Choosing a time range

Use the dropdown to switch between **This week** (default), **Last week**, **This month**,
**This year**, and **All time**. The card heading and date range update to match, and the date
label is taken directly from the window ListenBrainz computed (its `from`/`to` timestamps).

These are ListenBrainz's own **calendar** ranges, not rolling windows — "This week" is the current
Monday-to-now week, "Last week" is the previous full Monday–Sunday week, and so on.

#### A note on the ListenBrainz date ranges

The [ListenBrainz statistics API](https://listenbrainz.readthedocs.io/en/latest/users/api/statistics.html)
has two limitations worth understanding, because they affect which dates the card shows:

1. **The ranges are fixed calendar periods, not rolling windows.** There is no "last 7 days" or
   "last 30 days" option. `week` means the previous completed Monday–Sunday week, `month` means the
   previous calendar month, etc. So selecting "Last week" will *not* give you the most recent seven
   days.

2. **The stats are batch-computed, roughly once a day, and lag behind real time.** A range only
   reflects data up to the last time ListenBrainz recalculated it, so today's listens (and sometimes
   yesterday's) won't appear yet.

As a concrete example, here is what the API actually returned on **June 9, 2026**:

| Dropdown option | API `range` | Window returned | Last updated |
|---|---|---|---|
| This week  | `this_week`  | Jun 1 – Jun 8  | Jun 3 |
| Last week  | `week`       | May 25 – Jun 1 | Jun 2 |
| This month | `this_month` | Jun 1 – now    | — |
| This year  | `this_year`  | Jan 1 – now    | — |
| All time   | `all_time`   | everything     | — |

The card always shows the *real* window via the API's `from`/`to` timestamps, so you can see exactly
which days each image covers. If you need a genuine up-to-the-minute, rolling 7-day total, that isn't
available from the statistics API — it would require computing the totals yourself from the raw
`/user/{name}/listens` endpoint.

### Username

The generator uses the same `DEFAULT_USERNAME` hardcode and `?user=yourname` URL override as the
Now Playing widget. It fetches data from the ListenBrainz statistics API and pre-loads all album
art before rendering so the exported PNG is crisp and complete.
