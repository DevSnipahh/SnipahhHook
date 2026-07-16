# Configuration reference

All settings are in `config.json` in the root of the project. The script loads this file at startup and falls back to built-in defaults if it is missing or malformed.

Changes take effect on the next page load. There is no build step.

---

## `site`

Controls the text and links rendered in the UI.

| Field        | Type   | Default              | Description                                                     |
|--------------|--------|----------------------|-----------------------------------------------------------------|
| `title`      | string | `"snipahh hook"`     | Name shown in the card and used as the page `<title>`.         |
| `discordUrl` | string | `"#"`                | URL for the Discord button. Use a full invite link.             |
| `buyUrl`     | string | `"#"`                | URL for the buy button. Set to `"#"` to keep it as a trigger.  |

Note: if `buyUrl` is anything other than `"#"`, the button becomes a real link and the troll payload will not fire on click. Leave it as `"#"` unless you want to link to an actual purchase page.

---

## `embed`

Controls the Open Graph and Discord embed metadata. These values are applied to meta tags at runtime by the script.

**Important:** social media crawlers and Discord itself do not execute JavaScript. For the embed preview to work when someone pastes the link, you must also update the corresponding `<meta>` tags in `index.html` manually to match these values.

| Field        | Type   | Default                        | Description                                                             |
|--------------|--------|--------------------------------|-------------------------------------------------------------------------|
| `title`      | string | `"snipahh hook"`               | Embed title shown in Discord / social previews.                        |
| `description`| string | `"$$$..."`                     | Embed description. Long dollar-sign strings work well for the effect.  |
| `themeColor` | string | `"#20dfaf"`                    | Hex color of the embed sidebar stripe in Discord.                      |
| `imageUrl`   | string | `"/media/logo.png"`            | Absolute or root-relative URL of the embed thumbnail image.            |
| `siteUrl`    | string | `"https://your-domain.com"`    | Canonical URL of the site, used in the `og:url` meta tag.              |

---

## `ui`

Controls visual elements that are not controlled by CSS.

### `ui.rainbow`

The two animated gradient lines at the top of the card.

| Field    | Type     | Description                                                                 |
|----------|----------|-----------------------------------------------------------------------------|
| `top`    | string[] | Array of CSS color values for the brighter top line, left to right.        |
| `bottom` | string[] | Array of CSS color values for the darker bottom line, left to right.       |

Both gradients animate with a shimmer effect. The animation speed and delay are controlled in `style.css` (`.rainbow-1` and `.rainbow-2`).

Example:

```json
"rainbow": {
  "top":    ["#ff0080", "#7928ca", "#ff0080"],
  "bottom": ["#7f0040", "#3c1465", "#7f0040"]
}
```

### `ui.logoutMessageColor`

| Field                 | Type   | Default  | Description                                             |
|-----------------------|--------|----------|---------------------------------------------------------|
| `logoutMessageColor`  | string | `"red"`  | CSS color of the logout status messages in the corner.  |

---

## `behavior`

Controls what the troll payload does.

| Field               | Type     | Default  | Description                                                                                                            |
|---------------------|----------|----------|------------------------------------------------------------------------------------------------------------------------|
| `maxPopupWindows`   | number   | `3`      | Maximum number of popup windows open at once. Most browsers block popups after the first anyway.                       |
| `popupWindowWidth`  | number   | `480`    | Width in pixels of each popup window.                                                                                  |
| `popupWindowHeight` | number   | `260`    | Height in pixels of each popup window.                                                                                 |
| `popupVelocity`     | number   | `15`     | Pixels per tick that child windows move when bouncing around the screen.                                               |
| `popupTickMs`       | number   | `50`     | Milliseconds between each bounce update. Lower = faster movement.                                                      |
| `alertIntervalMs`   | number   | `30000`  | Milliseconds between random `alert()` or `print()` dialogs after activation. Set to `0` to disable.                   |
| `phrases`           | string[] | see below| Words spoken via the Web Speech API. A random one is chosen each time.                                                 |
| `searches`          | string[] | see below| Search queries opened in the first popup window via Google.                                                            |
| `backgroundImages`  | string[] | see below| Paths to images relative to the site root. One is shown as a full-screen background, and all are triggered as downloads. |

Default phrases:

```json
["hooked", "snipahh", "get hooked"]
```

Default searches:

```json
["snipahh", "snipahh hook"]
```

Default background images:

```json
[
  "media/bg-1.png",
  "media/bg-2.png",
  "media/bg-3.png",
  "media/bg-4.png",
  "media/bg-5.png",
  "media/bg-6.png",
  "media/bg-7.png",
  "media/bg-8.png"
]
```

---

## Full default config.json

```json
{
  "site": {
    "title": "snipahh hook",
    "discordUrl": "https://discord.gg/your-server",
    "buyUrl": "#"
  },
  "embed": {
    "title": "snipahh hook",
    "description": "$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$",
    "themeColor": "#20dfaf",
    "imageUrl": "/media/logo.png",
    "siteUrl": "https://your-domain.com"
  },
  "ui": {
    "rainbow": {
      "top":    ["#38b0da", "#cb46cd", "#cce335", "#cb46cd", "#38b0da"],
      "bottom": ["#1d5e74", "#6c256d", "#6d791c", "#6c256d", "#1d5e74"]
    },
    "logoutMessageColor": "red"
  },
  "behavior": {
    "maxPopupWindows": 3,
    "popupWindowWidth": 480,
    "popupWindowHeight": 260,
    "popupVelocity": 15,
    "popupTickMs": 50,
    "alertIntervalMs": 30000,
    "phrases": ["hooked", "snipahh", "get hooked"],
    "searches": ["snipahh", "snipahh hook"],
    "backgroundImages": [
      "media/bg-1.png",
      "media/bg-2.png",
      "media/bg-3.png",
      "media/bg-4.png",
      "media/bg-5.png",
      "media/bg-6.png",
      "media/bg-7.png",
      "media/bg-8.png"
    ]
  }
}
```
