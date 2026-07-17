# Portfolio site

A four-page static portfolio site (Home / Video / Photo / About). Plain HTML + CSS,
no build step, no dependencies.

## Preview it locally

Just **double-click `index.html`** — it opens in your browser. That's the whole preview.
Edit any `.html` or `css/styles.css` file and refresh the browser to see changes.

## File map

| File            | Page                                             |
|-----------------|--------------------------------------------------|
| `index.html`    | Home / title card (name, role, buttons)          |
| `video.html`    | Video grid (vertical 9:16 tiles)                 |
| `photo.html`    | Photo grid (4:5 tiles)                           |
| `about.html`    | Bio + headshot + contact links                   |
| `css/styles.css`| All styling, one file                            |
| `fonts/`        | Self-hosted PP Neue Machina (WOFF2)              |
| `images/`       | Hero, headshot, and work thumbnails             |

## Typeface

Self-hosts **PP Neue Machina** (Plain: Light / Regular / Ultrabold) as WOFF2 in `fonts/`,
declared via `@font-face` in `styles.css`. No external font requests.
**License note:** this is the "Free for Personal Use" cut (Pangram Pangram). Fine for a
personal portfolio; a commercial license would be needed for commercial use.

## What's placeholder (swap later)

- **Name** — `First Last` throughout
- **Role line** — "Videographer / Photographer / Editor" on the home page
- **Bio** — placeholder paragraphs in `about.html`
- **Media** — gray `.tile` blocks in the video/photo grids, and the "Portrait" /
  "Headshot" blocks. These become `<img>` tags or video embeds once we have real content.
- **Contact links** — `href="#"` on Email / Instagram / TikTok / LinkedIn

## Deploy (later)

Drag this whole folder onto [Netlify](https://app.netlify.com/drop) → it's live at a
free `something.netlify.app` URL. Add a custom domain in Netlify's dashboard when ready.
