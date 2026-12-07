# Flesh and Blood playmats for sale

A one-page gallery of the playmats: photo cards grouped by type, filters, search, sorting,
and click-to-enlarge photos. No build step: `index.html` plus the `photos` folder is the whole site.

## Put it on GitHub Pages

1. Sign in at github.com, click **New repository**, name it e.g. `fab-playmats`, set it to **Public**, and create it.
2. On the new repository page, click **uploading an existing file**.
   Drag in **`index.html`** and the **`photos`** folder from this folder (keep the folder structure), then **Commit changes**.
3. Go to **Settings → Pages**. Under "Build and deployment" choose **Deploy from a branch**,
   branch **main**, folder **/ (root)**, and **Save**.
4. After a minute or two the page is live at `https://<your-github-username>.github.io/fab-playmats/`.
   The address is also shown at the top of the Pages settings.

## Updating it

Everything you'd change is at the top of the script in `index.html` (look for "Edit here").
On GitHub, open `index.html` and click the pencil icon to edit it in the browser, then **Commit changes**.
The live page updates within a minute or two.

- **Mark a mat sold:** find its entry and change `"sold": false` to `"sold": true`. It stays on the page with a "Sold" overlay.
  To remove it completely, delete its whole `{ ... },` entry.
- **Change a price:** edit its `"price"` number.
- **Copies:** `"qty"` is how many you have; above 1 it shows "×2" on the photo.
- **Contact line:** set `const CONTACT = "..."` (for example your Discord name) to show it under the intro.
- **Add a mat:** copy an existing entry, give it a new `"id"`, and upload its photos as
  `photos/<id>.jpg` (about 1400 px wide) and `photos/thumbs/<id>.jpg` (about 640 px wide).
  `"section"` must be one of: `T4`, `T3`, `T2`, `ST`, `WP`, `RE`.
