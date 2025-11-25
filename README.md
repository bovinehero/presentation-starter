# Reveal.js Presentation Starter

This repository is a **minimal, future‑proof slide deck starter** using
[Reveal.js](https://revealjs.com/) and **plain Markdown**.

- No build tools
- No Node/React/Vite
- Just static HTML + Markdown + a CDN‑served Reveal.js bundle

You can use this repo as a:

- Template for new talks
- GitHub Pages slide deck
- Long‑lived presentation format that’s easy to keep working

---

## 1. Structure

```text
.
├── README.md
├── metadata.yml
├── index.html       # Main slide deck HTML
├── slides.md        # Your slides in Markdown
└── assets/
    ├── css/
    │   └── custom.css   # Custom styles for your deck
    └── img/
        └── .gitkeep     # Put images here
```

- **`index.html`** – loads Reveal.js from a CDN and your `slides.md` file.
- **`slides.md`** – write your entire deck in Markdown.
- **`assets/css/custom.css`** – tweak fonts, colors, spacing, etc.
- **`assets/img/`** – store images and reference them from `slides.md`.
- **`metadata.yaml`** – high-level presentation metadata


---

## 2. Editing Your Slides

Open `slides.md` in your editor and use the following conventions:

- `---` creates a **new horizontal slide**.
- `--` creates a **vertical (nested) slide**.
- `Note:` lines (at the end of a slide) become **speaker notes**.

Example:

```md
# Title Slide

Welcome to my talk.

Note:
- Introduce yourself
- Mention the event name

---

## Problem

- Bullet 1
- Bullet 2

--

## Deeper Dive

This is a vertical slide under "Problem".
```

Save and refresh the browser to see changes.

---

## 3. Running the Deck Locally

Because this uses a separate `slides.md` file, you should serve it over
`http://` (not just open `index.html` via `file://`) so the browser can
load the Markdown file without CORS issues.

From the repo root you can use **any** simple static server, for example:

### Option A – Python

```sh
# Python 3
python3 -m http.server 8000
```

Then open:

- `http://localhost:8000/index.html`

### Option B – Node (if you already have it)

```sh
npx serve .
```

---

## 4. Keyboard Shortcuts & Speaker Notes

Once the deck is open:

- `→` / `Space` – next slide
- `←` – previous slide
- `Esc` – slide overview
- `F` – fullscreen
- `S` – **speaker view** (opens a new window with notes & timer)

Speaker notes are defined at the bottom of a slide with `Note:` lines in
`slides.md`.

---

## 5. Code Blocks & Syntax Highlighting

Code blocks in `slides.md` use standard fenced Markdown:

```md
```python
def hello():
    print("Hello, world")
```
```

Syntax highlighting is enabled via Reveal.js's highlight plugin and will
auto‑detect the language if not specified.

---

## 6. Theming & Custom Styles

`index.html` uses a dark Reveal.js theme by default. You can change the
theme by editing the theme CSS link in `index.html`:

```html
<link rel="stylesheet" href="https://unpkg.com/reveal.js/dist/theme/black.css" id="theme">
```

Available built‑in themes include: `black`, `white`, `league`, `beige`,
`sky`, `night`, `serif`, `simple`, `solarized`.

For more granular changes, use `assets/css/custom.css`.

Example overrides:

```css
/* assets/css/custom.css */

:root {
  --r-main-font: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
}

.reveal h1,
.reveal h2,
.reveal h3 {
  text-transform: none;
  letter-spacing: 0.02em;
}
```

---

## 7. Exporting to PDF

Reveal.js supports PDF export using the `print-pdf` query parameter.

1. Open your deck with `?print-pdf` appended:

   ```text
   http://localhost:8000/index.html?print-pdf
   ```

2. Use the browser’s print dialog:
   - Destination: “Save as PDF”
   - Layout: Landscape
   - Margins: Minimal
   - Background graphics: Enabled

This produces a PDF you can share with people who don’t want 
to or can't open the web version.

---

## 8. Deploying (e.g. GitHub Pages)

Because this is pure static content, deployment is simple.

### GitHub Pages (project site)

1. Create a new GitHub repo, e.g. `presentation-my-talk`.
2. Push these files to the `main` branch.
3. In **Settings → Pages**, set:
   - Source: `Deploy from a branch`
   - Branch: `main` / `/ (root)`
4. GitHub will publish your deck at:

   ```
   https://<your-username>.github.io/presentation-my-talk/
   ```

You can then reuse this repo as a template for future talks.

---

## 9. Customising for Your Workflow

Ideas to adapt this:

- Turn this into a **GitHub template repo** for new talks.
- Keep one repo per talk, or one repo with multiple `index-*.html` /
  `slides-*.md` pairs.
- Add a `talks/` directory that lists multiple decks.

This starter keeps the core as simple and durable as possible, so you can
build your own workflow on top of it.
