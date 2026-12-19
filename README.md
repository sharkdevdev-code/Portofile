# SharkDev portfolio

A one-page portfolio for SharkDev (SHARKDEV_ALT2), co-founder of RUSHED.
Dark Current-style hero and stat tiles, with RUSHED-style cream sections, bold type and the yellow ✳.

No build step. It's plain HTML, CSS and JS, so it runs straight on Cloudflare Pages.

## What's in the folder

| File / folder        | What it is |
|----------------------|------------|
| `index.html`         | The page |
| `content.json`       | **All the text, projects, pictures and links.** Edit this (or use the editor). |
| `uploads/`           | Your pictures and videos |
| `editor/`            | A point-and-click editor for `content.json` |
| `data/games.json`    | Saved Roblox stats, shown until live numbers load |
| `assets/`            | Styles and script (no need to touch) |
| `_headers`           | Cloudflare settings (no need to touch) |

## First upload to Cloudflare (once)

1. Log in to the Cloudflare dashboard → **Workers & Pages** → **Create** → **Pages** → **Upload assets** (drag and drop).
2. Give the project a name, e.g. `sharkdev`. Your site will be at `sharkdev.pages.dev`.
3. Drag in **this whole folder** (or the zip). `index.html` has to be at the top level, not inside another folder.
4. Press **Deploy**. Done.

Want your own domain? In the project, open **Custom domains** and add it.

## Adding new work (every time after that)

1. Go to **`your-site.pages.dev/editor/`**.
2. Edit your profile, add projects, upload pictures or videos, add Roblox place or group IDs.
   - **Preview site** shows your text changes before you publish.
3. Press **Download full site (.zip) for Cloudflare**.
4. In Cloudflare: your Pages project → **Create deployment** → drag in that zip → **Save and deploy**.

That's it. The editor can't change the live site by itself, so it's safe for it to be public. Nothing changes until you upload the zip.

### If the full-site button doesn't work

(For example if you opened `editor/index.html` by double-clicking it.)

1. Press **Download update pack**. It has your new `content.json` and new pictures.
2. Unzip it **into your site folder** and let it replace `content.json`.
3. Drag the whole site folder into Cloudflare → **Create deployment**.

### Editing by hand

Open `content.json` in any text editor. Put pictures in `uploads/` and point at them like `"image": "uploads/my-build.png"`.
Projects and gallery items also take `.mp4` videos or YouTube links.

## Roblox games

The **Games** section pulls live player counts, visits and likes from Roblox.
In the editor's **Roblox games** tab (or `content.json` → `roblox`):

- `places`: place IDs, the number in `roblox.com/games/<ID>/...`
- `groups`: group IDs. Every public game the group owns is added automatically.

Set `profile.robloxUserId` if you want, and make sure `studio.group.id` is your group so its member count shows.

## Check it on your own computer first (optional)

Double-clicking `index.html` won't load the content (browsers block that). Run a tiny local server from this folder instead:

```
npx serve .
```
or
```
python -m http.server 8000
```
then open the address it prints.

Command-line deploy also works if you like that better: `npx wrangler pages deploy .`

## Limits to know

- Cloudflare Pages allows files up to 25 MB each. Use YouTube links for long videos.
- Live Roblox numbers come through roproxy (a free public proxy). If it's down, the saved stats in `data/games.json` show instead.
