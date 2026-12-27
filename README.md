# ari6-hub

Single-file static referral and links hub hosted at https://ari6.netlify.app.

## Structure

- `index.html` — self-contained HTML, CSS, and vanilla JS page with:
  - Platform filter tabs: `All`, `Amazon` (`#amazon`), `AI & Dev` (`#ai`), and `Other` (`#other`)
  - Direct hash routing (`https://ari6.netlify.app/#amazon`, `#ai`, `#other`)
  - Live search input (`#q`) matching titles, descriptions, and `data-tags`
  - Auto-updating item counts on tabs and section headers
  - Paired `Copy Muse code OSF9C1` button under the Muse card (`.item-pair[data-item]`)
  - Pinned `YouTube @6arash6` card below the divider

## Adding a Link

Insert a new `<a class="card" ...>` inside the matching `<section class="cat-group" data-cat="amazon|ai|other">` (newest first). Tab and section counts update automatically.

```html
<a class="card" data-tags="amazon home example" href="https://www.amazon.de/s?k=example&tag=herrrobot-21">
  <div class="icon" style="background:linear-gradient(135deg,#06b6d4,#3b82f6)">🛍️</div>
  <div><b>Item name</b><span>As an Amazon Associate I earn from qualifying purchases.</span></div>
  <div class="arrow">›</div>
</a>
```

## Deploy

Deploy to Netlify site `ari6`:

```powershell
netlify deploy --prod --dir .
```
