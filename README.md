# 404 Nyan

A 404 page. The page is missing. The cat is not.

404 Nyan is a free, single-file 404 page: a pixel cat on a blue screen with a glitching test-card trail.
It blinks. It has excuses. It does not know where your page went either.

![404 Nyan on desktop and mobile](assets/screenshots/preview.png)

Live demo: `https://404nyan.github.io/404-nyan/` (once GitHub Pages is on).

## What it is

- One file. `404.html`. About 28 KB.
- No build step. No dependencies. No network requests. No tracking.
- Inline SVG cat, inline CSS and JS, a small embedded pixel font.
- Works on phones. No horizontal scroll.
- Respects `prefers-reduced-motion`. Animation stops. The page stays readable.
- "take me home" goes to `/`.
- Tap the cat or press any key for another excuse. There are several. None of them are good.

The trail is straight test-card bars. It glitches. That is intentional. Mostly.

## Quick start

1. Copy `404.html` into the root of your site.
2. Tell your host to serve it for missing pages. Most already do.
3. Visit a page that does not exist. Meet the cat.

That is the whole install.

### Any static host

Most static hosts look for `404.html` in the output folder by themselves. Put it there. Done.

### GitHub Pages

Put `404.html` in the root of the branch or folder Pages publishes from. GitHub serves it for unknown paths.

### Netlify

Put `404.html` in your publish directory. Netlify uses it automatically.
If you want to be explicit, add this to `_redirects`:

```
/*    /404.html   404
```

### Vercel

Put `404.html` in your output folder (for plain static sites: the project root or `public/`). Vercel serves it for unknown paths.

### Cloudflare Pages

Put `404.html` in your build output folder. Served automatically, unless you use a single-page-app fallback.

### nginx

```nginx
error_page 404 /404.html;
location = /404.html {
    internal;
    root /var/www/your-site;
}
```

### Apache

In your site config or `.htaccess`:

```apache
ErrorDocument 404 /404.html
```

Reload the server after changing its config. The cat will wait.

## Make it yours

Everything is in `404.html`. Open it in a text editor.

| What | Where |
|---|---|
| Colours | `:root` at the top of the `<style>` block (`--bg`, `--blue`, `--eye`, ...) |
| Excuses | the `q=[...]` array near the bottom |
| Home link | `<a class="home" href="/">` |
| Text on the cat | the four `<text>` lines in the SVG ("STOP: 404 snack not found") |
| Page title | `<title>` |

If your site lives in a subfolder, change the home link to that folder.
Keep the small footer credit, or credit "404 Nyan" somewhere else on your site. See the license section.

## GIF and sticker pack

Same cat. Same bad luck. In `pack/`.

| Scene | GIF (720x720) | Caption |
|---|---|---|
| Buffering | `pack/gifs/01-buffering-stuck.gif` | Buffering at 99%. Still believing. |
| Blue screen | `pack/gifs/02-bsod-run.gif` | Fatal exception. Kept running anyway. |
| Kernel panic | `pack/gifs/03-kernel-panic-reboot.gif` | Too many zoomies. Rebooted. Fine now. |
| Empty bowl | `pack/gifs/04-empty-bowl-404.gif` | 404: snack not found. Still optimistic. |
| Sleeping | `pack/gifs/05-503-sleeping.gif` | 503: cat unavailable. Retry in 3 snacks. |
| Flying | `pack/gifs/06-flying-glitch.gif` | Trail glitching. Cat is fine. |

Stickers, same six scenes:

- `pack/stickers/discord/`: emoji (128 px GIF) and stickers (320 px APNG).
- `pack/stickers/telegram/`: video stickers (WEBM) and static stickers (WEBP), 512 px.
- `pack/stickers/png-static/`: plain PNGs.

More captions: `pack/CAPTIONS.md`.

Also on GIPHY: https://giphy.com/channel/404nyan

## License

Two licenses. One for code. One for the cat.

| Files | License |
|---|---|
| Code: the HTML, CSS and JavaScript in `404.html` and `index.html` | MIT, see [`LICENSE`](LICENSE) |
| Artwork: the pixel cat and its test-card trail (the SVG in the HTML files), everything in `pack/` and `assets/` | CC BY-NC 4.0, see [`LICENSE-ART.md`](LICENSE-ART.md) |
| Font: VT323, subset and embedded in the HTML files | SIL Open Font License 1.1, see [`LICENSE-FONT-OFL.txt`](LICENSE-FONT-OFL.txt) |

In short: use the page on any non-commercial site. Change it. Credit "404 Nyan".
The footer line in the page already does the crediting. It is small. It is polite.
Commercial use of the artwork is not allowed under this license.

Copyright (c) 2026 404 Nyan.

404 Nyan is not affiliated with any other cat. Especially the famous one.
