# Personal site

A simple static site built with [Astro](https://astro.build): landing page with
contact info, a Markdown blog, and a photo gallery. No servers or databases —
GitHub Pages rebuilds and publishes the site automatically every time you push.

## Everyday tasks

### Write a blog post

Create a new `.md` file in `src/content/blog/`. The filename becomes the URL
(`my-trip.md` → `/blog/my-trip/`). Start the file with:

```markdown
---
title: My trip to the coast
date: 2026-07-15
---

Your post text goes here, in plain Markdown.
```

### Add photos

Drop image files (`.jpg`, `.png`, `.webp`) into `src/photos/`. They appear on
the Photos page automatically — no code changes needed. The filename becomes
the caption (dashes turn into spaces), and photos are sorted newest-filename
first, so a `YYYY-MM-DD-description.jpg` naming pattern keeps them in order:

```
src/photos/2026-07-15-sunset-at-ocean-beach.jpg
```

Astro resizes and compresses images at build time, so you can drop in
full-size photos straight from your camera or phone.

### Edit the landing page

The homepage (bio, contact links) lives in `src/pages/index.astro`. It's mostly
HTML — edit the text between the tags. **TODO:** it currently has placeholder
GitHub/LinkedIn URLs; search for `YOUR-GITHUB-USERNAME` and replace them.

### Publish changes

```sh
git add -A
git commit -m "New post"
git push
```

GitHub Pages picks it up and the live site updates in a minute or two.

## Previewing locally

```sh
npm install        # first time only
npm run dev        # then open http://localhost:4321
```

The preview live-reloads as you edit files.

## One-time setup: publishing to GitHub Pages

1. Create a repo on GitHub named `YOUR-GITHUB-USERNAME.github.io`
   (using that exact name means the site lives at the root URL with no
   extra configuration).
2. Replace `YOUR-GITHUB-USERNAME` in `astro.config.mjs` with your username.
3. Push this project to the repo:
   ```sh
   git remote add origin git@github.com:YOUR-GITHUB-USERNAME/YOUR-GITHUB-USERNAME.github.io.git
   git push -u origin main
   ```
4. On GitHub: **Settings → Pages → Source → GitHub Actions**.

After that, every push to `main` deploys automatically via
`.github/workflows/deploy.yml`. The site will be at
`https://YOUR-GITHUB-USERNAME.github.io`.

## Project layout

```
src/
  content/blog/     ← blog posts (one .md file per post)
  photos/           ← photo gallery images
  pages/            ← the site's pages (index, blog, photos)
  layouts/          ← shared page frame (header, nav)
  styles/global.css ← all the styling
public/             ← files served as-is (favicon)
```
