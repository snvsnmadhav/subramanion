# K. Subramonian – Pediatric Physiotherapist website

Static one-page site. No build step: open `index.html` in a browser to preview.

## Files
- `index.html` – the whole page (text, styles, script)
- `media/hero.mp4` – looping highlight reel at the top of the page
- `media/clips/*.mp4` – 15 short looping therapy clips in the moving strip (with `.jpg` posters)
- `media/full-session.mp4` – the full promo video with chapter buttons
- `K-Subramonian-Resume.pdf` – downloadable resume

All children's and parents' faces in the videos are blurred.

## Publish on GitHub Pages (free, gives a username.github.io address)
1. Create a GitHub account and a new **public** repository named `<username>.github.io`
   (for example `subramonian-pt.github.io`).
2. Upload everything inside this `website` folder (not the folder itself) to the repository:
   on the repository page choose **Add file → Upload files**, drag the files and the `media` folder in, then **Commit changes**.
3. Open **Settings → Pages**, set *Source* to **Deploy from a branch**, branch **main**, folder **/ (root)**, and save.
4. After a minute the site is live at `https://<username>.github.io/`.

Every file here is under GitHub's 100 MB limit, so no extra setup is needed.

## Editing
- Clip captions: the `clips` array near the bottom of `index.html`.
- Chapters of the full video: the `chapters` array.
- Experience, skills and contact details are plain text in the same file.
