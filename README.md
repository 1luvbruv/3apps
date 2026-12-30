# 3apps

A tiny static landing site hosting Tom's small self-made tools. No build step, no external CDNs.

## Structure
```
index.html          landing page (lists live in the PROJECTS and AUDIO_TOOLS arrays)
assets/             card images
3notion/index.html  3notion — Notion-like offline notes app
3sticker/           3sticker — image → sticker maker (on-device AI, models self-hosted in 3sticker/models)
stingin-roger-ext-gear-offset-calculator/
                    Max for Live tool page + download zip
```

## Add a web app
1. Create a folder, e.g. `myapp/`, with an `index.html` (self-contained).
2. Put a screenshot in `assets/myapp.png` (16:10 looks best).
3. Add an entry to the `PROJECTS` array in `index.html`:
```js
{ name: "myapp", url: "myapp/", image: "assets/myapp.png",
  description: "One-line description.", tags: ["Tag 1", "Tag 2"] }
```

## Add an audio / Max for Live tool
1. Create a folder, e.g. `mytool/`, with an `index.html` and the download file.
2. Put a card image in `assets/mytool.png` (16:10 looks best).
3. Add an entry to the `AUDIO_TOOLS` array in `index.html`:
```js
{ name: "mytool", url: "mytool/", image: "assets/mytool.png",
  description: "One-line description.", tags: ["Tag 1", "Tag 2"] }
```

## Run locally
`python3 -m http.server 8000` in this folder, then open http://localhost:8000.

## Deploy
Any static host works: upload the whole folder (GitHub Pages, Netlify Drop, Cloudflare Pages).
