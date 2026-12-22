# Arman Amir Portfolio

The source of [armanamirportfolio.vercel.app](https://armanamirportfolio.vercel.app/), the portfolio of Arman Amir: Penn State IST senior, founder of Optimal Engagement, and AI engineer looking for a full-time role from May 2027.

## What's here

| Path | What it is |
| --- | --- |
| `index.html` | The whole site in one file: markup, styles and scripts. |
| `assets/arman-amir-*.jpg` | The headshot, at two sizes. |
| `assets/tether-*.jpg` | Screenshots of Tether's five channels, used in the Optimal Engagement chapter. |
| `vercel.json` | The security headers Vercel adds to every page. |

There is no build step. Vercel serves the files as they are, and every change merged into `main` goes live on its own.

## Sections, in page order

1. Intro and statement
2. Optimal Engagement: the studio, the attention data behind it, Tether, Sous and the six rules
3. Selected work: the TechTrend marketing agent, the YouTube Shorts agent and Auto File Organizer
4. More builds, including the class projects
5. Experience, skills, education, leadership, music and contact

## Editing

- Text lives in the HTML between `<main>` and `</main>`. Change it in place.
- Colors, type and spacing are set once as tokens in the `:root` block at the top of the `<style>` tag, with a second set for light mode under `:root[data-mode="light"]`.
- Optional links (GitHub, music) go in `LINKS` near the top of the main script. A button or contact row appears once its link is filled in.
- Scroll animations read `data-at`, `data-done`, `data-from`/`data-to` and `data-tick` attributes, which hold points from 0 to 1 along a section's scroll.

## Security headers

`vercel.json` tells browsers that this page may only load and talk to itself and Google Fonts, and that no other site can put it in a frame. If you add something from another address (a video, an analytics script, a different font host), add that address to the `Content-Security-Policy` line too, or browsers will block it.

## Try it locally

Open `index.html` in a browser. Fonts (Archivo and JetBrains Mono) load from Google Fonts.
