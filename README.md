# ryandivan.com

Personal academic website, built with the [Astro Scholar](https://github.com/shravanngoswamii/astro-scholar) theme by Shravan Goswami (MIT license). Every push to `master` builds and deploys the site to GitHub Pages; pull requests get a build check.

## Where to edit things

| What | File |
| --- | --- |
| Name, contact, social links, CV link | `src/consts.ts` |
| Home page bio and news | `src/pages/index.astro` |
| About page (education, experience, teaching, talks, other work, coursework) | `src/pages/about.astro` |
| Publications | `src/data/publications.bib` (BibTeX) |
| Highlighted author (you) | `src/data/authors.json` |
| Research projects | `src/data/projects.json`, images in `public/projects/` |
| Photo, favicon, PDFs | `public/` (`profile.png`, `favicon.*`, `pdfs/`) |

To add a CV link, put the PDF in `public/` and set `CV_URL` in `src/consts.ts`.

## Run locally

```sh
npm install
npm run dev      # http://localhost:4321
npm run build    # production build in dist/
```
