# Habibat Salaam — Portfolio

Static GitHub Pages version of the Framer portfolio formerly at `https://habibatsalaam.framer.website`.

It is plain HTML and CSS with all images and fonts stored locally. There is no build step, no Framer runtime, and no third-party scripts.

## Pages

| Route | Source file | Notes |
| --- | --- | --- |
| `/` | `index.html` | Home / work overview |
| `/about/` | `about/index.html` | About |
| `/contact/` | `contact/index.html` | Contact |
| `/work/tell-a-doc/` | `work/tell-a-doc/index.html` | Case study |
| `/work/designing-a-scholarship-platform-for-two-completely-different-audiences-—-without-making-either-feel-like-an-afterthought/` | matching directory | Case study |
| `/work/inner-garden/` | `work/inner-garden/index.html` | Case study |
| `/resume/` | `resume/index.html` | Blank page from the original Framer sitemap |
| `/page/` | `page/index.html` | Blank page from the original Framer sitemap |

`404.html` is a custom not-found page in the same design.

## Preview locally

```sh
python3 -m http.server 8000
```

Then open `http://localhost:8000/`.

## Deploy to GitHub Pages

1. Push this repository to GitHub.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`.
4. Save.

All internal links and asset paths are relative, so the site works both at a root domain and in a project subdirectory. For this repo (`kehindesalaam/habibat.github.io`), Pages will serve it under `https://kehindesalaam.github.io/habibat.github.io/`. If the repo is transferred to the `habibat` account, it becomes the user site at `https://habibat.github.io/`. For a custom domain, add a `CNAME` file in the repository root.

## What changed from the Framer version

- Removed Framer runtime scripts, module preloads, analytics, editor bar, and the "Made in Framer" badge.
- Removed canonical and `og:url` tags pointing at the old Framer domain so the cloned site does not declare the old URL as canonical.
- Downloaded all responsive image variants, fonts, and favicons into `assets/` and rewrote every URL to use them locally.
- Rewrote internal links to relative directory URLs (for example `../about/`).
- Recreated the home hero entrance animation in CSS with `prefers-reduced-motion` support.

## Existing links worth checking

These match the live Framer site and were left unchanged:

- The Contact page Email card displays `salaamohabibat@gmail.com` but its `mailto:` link points to `hello@habibatsalaam.com`.
- The Contact page LinkedIn card links to `https://www.linkedin.com/` rather than the profile URL used in the header.
- Both the "Resume" footer link and the "View resume page" card link to the home page. The `/resume/` and `/page/` routes exist but are blank.
