# Mohammad Zarif Joya — Personal Site & Blog

A static, host-ready personal website and blog built from scratch — no build step, no dependencies, no framework. Just HTML, CSS, and a small amount of vanilla JS.

## What's inside

```
index.html                  Home page (hero, about, dual career/language timeline, skills, blog preview, contact)
blog.html                   Full blog index
posts/
  kabul-to-kleinwallstadt.html
  teaching-to-terminal.html
  learning-german-as-a-programmer.html
  databases-behind-the-exam.html
css/styles.css              All design tokens & styles
js/main.js                  Mobile nav toggle + active-link highlighting
assets/favicon.svg          Monogram favicon
```

## Editing content

- **Text**: open any `.html` file in a text editor and edit directly — there's no templating engine, so what you see is what renders.
- **Colors & fonts**: all design tokens live at the top of `css/styles.css` under `:root`. Change a hex value there and it updates everywhere.
- **Adding a blog post**:
  1. Duplicate `posts/learning-german-as-a-programmer.html` as a starting template.
  2. Update the `<title>`, the `eyebrow` (category · read time), the `<h1>`, and the body copy inside `<article class="post-body">`.
  3. Add a matching card to `blog.html` and to the "From the blog" section in `index.html`, linking to your new file.
- **Photo**: the current design uses a text-based "ID card" instead of a photo. To add your photo, insert an `<img>` tag inside `.id-card` in `index.html` and add an `img { border-radius: 8px; margin-bottom: 14px; }` rule if you'd like it rounded.

## Running locally

No build tools needed. Either:

- Open `index.html` directly in a browser, or
- Serve it locally for accurate relative-path behavior:
  ```bash
  cd site
  python3 -m http.server 8000
  ```
  Then visit `http://localhost:8000`.

## Deploying

Any static host works. A few options:

**Netlify / Vercel (drag & drop)**
Go to the Netlify or Vercel dashboard → "Add new site" → drag the whole project folder in. Done — no configuration needed.

**GitHub Pages**
1. Create a new GitHub repository and push this folder's contents to it.
2. In the repo, go to *Settings → Pages*, set the source branch to `main` and the folder to `/ (root)`.
3. Your site will be live at `https://<username>.github.io/<repo-name>/`.

**Any traditional web host (e.g. via FTP)**
Upload the contents of this folder to your host's public directory (often `public_html` or `www`) — no server-side processing required.

## Notes

- Fonts (Fraunces, Source Sans 3, IBM Plex Mono) load from Google Fonts via `<link>` tags in each page's `<head>`. If you'd rather self-host fonts for privacy/performance, download the font files and swap the `<link>` tags for local `@font-face` rules in `styles.css`.
- The site respects `prefers-reduced-motion` and includes visible keyboard focus states.
- All contact details are pulled from the CV supplied: email, phone, and city. Update these directly in the footer of each page if they change.
