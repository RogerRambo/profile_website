# Ritesh Ojha — Portfolio

A single-page professional profile site. Plain HTML/CSS/JS — no build step, no
dependencies, no framework.

**Design concept:** the career timeline is styled as an operations console —
each role is logged like a support ticket, with tier labels and live status
indicators, mirroring seven years spent as an escalation point in SaaS
support.

## Files

```
index.html     — page structure & content
style.css      — design system (colors, type, layout, animation)
script.js      — nav toggle, scroll-reveal, active-link highlight, hero typing effect
assets/        — profile photo (jpg + webp)
```

## Preview locally

No build tools needed. Any static server works:

```bash
python3 -m http.server 8080
# then open http://localhost:8080
```

Or just double-click `index.html` (the typing effect and photo will still work;
a local server is only needed if your browser blocks `file://` requests for
the webp fallback).

## Deploy — GitHub

```bash
git init
git add .
git commit -m "Initial portfolio site"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```

## Deploy — Vercel

1. Go to [vercel.com/new](https://vercel.com/new) and sign in with GitHub.
2. Import the repo you just pushed.
3. Framework preset: **Other** (Vercel auto-detects it as a static site —
   no build command, no output directory needed).
4. Click **Deploy**. You'll get a live URL in under a minute.

Every future push to `main` auto-deploys.

## Customizing

- **Content**: edit the text directly in `index.html` — it's organized into
  clearly commented sections (Hero, About, Career Log, Skills, Contact).
- **Colors**: all defined as CSS custom properties at the top of `style.css`
  under `:root` — change `--teal` / `--amber` / `--bg` etc. to retheme.
- **Photo**: replace `assets/profile.jpg` and `assets/profile.webp` (keep the
  same filenames, or update the `<picture>` source in `index.html`).
- **Typed role lines**: edit the `roles` array near the bottom of `script.js`.
