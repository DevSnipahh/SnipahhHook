# Snipahh hook

A self-contained browser troll page. No build step, no dependencies, no server required. Drop it anywhere that serves static files and it works.

When a visitor clicks "buy", it fires a sequence of browser chaos: popup windows, audio, speech synthesis, permission requests, logout attempts across dozens of sites, clipboard flooding, storage filling, and more. Everything is configurable through `config.json`.

---

## Quick start

### GitHub Pages

1. Fork or clone this repository.
2. Edit `config.json` with your site title, Discord invite, and any other settings.
3. Update the Open Graph meta tags in `index.html` to match (see [CONFIGURATION.md](CONFIGURATION.md)).
4. Go to **Settings > Pages** in your GitHub repository.
5. Set the source to **Deploy from a branch**, pick `main` and `/ (root)`.
6. GitHub will give you a URL like `https://your-username.github.io/your-repo/`.

### Any static host (Netlify, Cloudflare Pages, Vercel, etc.)

1. Point the host at the root of this repository.
2. No build command. Publish directory is `/` (root).

### Local

```
npx serve .
```

or just open `index.html` directly in a browser (note: `config.json` loading requires a server due to browser CORS restrictions on `file://`).

---

## File structure

```
.
+-- index.html          Entry point and page structure
+-- style.css           All styles
+-- script.js           All behaviour (config-driven)
+-- config.json         User-facing configuration (edit this)
+-- media/
|   +-- logo.png        Favicon and OG image
|   +-- bg-1.png        Background images shown after activation
|   +-- bg-2.png
|   +-- bg-3.png
|   +-- bg-4.png
|   +-- bg-5.png
|   +-- bg-6.png
|   +-- bg-7.png
|   +-- bg-8.png
+-- README.md
+-- CONFIGURATION.md    Full config.json reference
+-- LICENSE
```

---

## Configuration

All user-facing settings live in `config.json`. See [CONFIGURATION.md](CONFIGURATION.md) for a full field-by-field reference.

The short version: change `site.title`, `site.discordUrl`, `embed.*`, `behavior.phrases`, and `behavior.searches` to make it your own.

---

## Adding or replacing background images

1. Put your `.png` or `.jpg` files in `media/`.
2. Update the `behavior.backgroundImages` array in `config.json` with the new paths.

The images are shown as a full-screen background after the "buy" button is clicked, and are also downloaded to the visitor's machine.

---

## Customising the rainbow bar

Edit the `ui.rainbow.top` and `ui.rainbow.bottom` arrays in `config.json`. Each is a list of CSS color values that form the gradient from left to right.

---

## Logout targets

The logout list is hardcoded in `script.js` in the `LOGOUT_SITES` object near the bottom of the file. Each entry is:

```js
ServiceName: ['METHOD', 'https://...url...', { optional: 'params' }]
```

Add, remove, or edit entries directly in that object.

---

## License

MIT. See [LICENSE](LICENSE).
