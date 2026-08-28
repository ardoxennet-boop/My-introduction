# intro

A single-page personal site. Monochrome, textured, built to scroll through slowly rather than skim.

## Run it

No build step. Open `index.html` directly, or serve the folder:

```
python3 -m http.server 8000
```

## Deploy on GitHub Pages

1. Push this folder to a repo (e.g. `username/username.github.io`, or any repo with Pages enabled).
2. In the repo, go to **Settings → Pages**, set the source to the branch containing `index.html` (root).
3. GitHub will publish it at `https://<username>.github.io/<repo>/` (or the root domain if the repo is named `<username>.github.io`).

## Notes

- Everything lives in `index.html` — one file, no dependencies beyond Google Fonts.
- Ambient stone motion runs on CSS keyframes, decoupled from scroll; a small script adds scroll parallax on a separate transform layer so the two never conflict.
- Respects `prefers-reduced-motion`.
