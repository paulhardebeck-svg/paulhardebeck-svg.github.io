# Paul Hardebeck · Portfolio

A single-page portfolio site. It's plain HTML and CSS with no build step, so it runs as-is on GitHub Pages.

## Status

All placeholders are filled in, and the page is ready to publish.

**Adding a new project later:** copy one `<article class="card project">…</article>` block in `index.html`, then change its text and its number. Use `data-type="pro"` for a blue professional header or `data-type="personal"` for an orange one.

**Finishing an in-progress certification:** see the comment above the certificate cards in `index.html`.

## Publish on GitHub Pages

1. On GitHub, create a **public** repository named exactly `<your-username>.github.io`.
2. Upload `index.html` (and this README) to the repo: **Add file → Upload files → Commit**.
3. Go to **Settings → Pages**. Under *Build and deployment*, set **Source: Deploy from a branch**, **Branch: main / (root)**, then **Save**.
4. Wait about a minute. Your site will be live at `https://<your-username>.github.io`.

To update the site later, edit `index.html` and commit again. GitHub republishes automatically.

## Adding screenshots later

Create an `images/` folder, add PNG or GIF files, and insert them inside a project card:

```html
<img src="images/meal-planner.png" alt="Meal planner adding items to a Kroger cart" style="width:100%;border-radius:10px;border:1px solid #e6e2da;">
```
