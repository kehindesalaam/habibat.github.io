# Habibat Salaam | Product designer

Static GitHub Pages portfolio for Habibat Salaam, migrated from the Framer site at `https://habibatsalaam.framer.website`.

It is plain HTML and CSS with all images and fonts stored locally. There is no build step, no Framer runtime, and no third-party scripts.

## Pages

| Route | Source file | Notes |
| --- | --- | --- |
| `/` | `index.html` | Home, selected work, working style, about preview |
| `/about/` | `about/index.html` | Illustrated about page with a hidden accessible heading |
| `/contact/` | `contact/index.html` | Contact details and availability |
| `/work/tell-a-doc/` | `work/tell-a-doc/index.html` | Tell-A-Doc case study |
| `/work/scholarstream/` | `work/scholarstream/index.html` | ScholarStream case study. The old long em-dash URL now redirects here |
| `/work/inner-garden/` | `work/inner-garden/index.html` | inner Garden case study |
| `/resume/`, `/page/` | redirect stubs | Previously blank Framer pages. Both now redirect to the home page |
| `404.html` | `404.html` | Custom not-found page |

## Preview locally

```sh
python3 -m http.server 8000
```

Open `http://localhost:8000/`.

## Deploy to GitHub Pages

1. Push the repository to GitHub.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`.
4. Save.

All internal links and asset paths are relative, so the site works at a root domain or a project subdirectory. This repo (`kehindesalaam/habibat.github.io`) serves at `https://kehindesalaam.github.io/habibat.github.io/`. If it is transferred to the `habibat` account, it becomes `https://habibat.github.io/`. For a custom domain, add a `CNAME` file in the repository root.

## Changes from the original Framer site

### Copy and information hierarchy

- Rewrote visible HTML copy to remove AI phrasing, em dashes, curly quotes, mixed UK/US spelling, and typos. Headings, buttons, labels, and meta titles now use consistent sentence case.
- Replaced the generic home section title with `Selected work` and rewrote all three project summaries to lead with specifics.
- Replaced `Design principles` with `Working style` and four concrete habits: watch real users, name the friction, cut extra steps, check the whole flow.
- Rewrote the about preview around counselling psychology and how it shapes research and design work.
- Rewrote the contact headline and availability line, and fixed the contact cards: the Email card links to `salaamohabibat@gmail.com`, the LinkedIn card links to the real profile, and the Resume card is now a Work card pointing to `/#work`.
- Removed the broken Resume links from the footer and removed the blank Framer pages from navigation. Both old routes redirect home.
- Rewrote the Tell-A-Doc hero, introduction, role, problem, goals, approach, and reflections in first-person plain English, with a proper h1/h2 hierarchy.
- Renamed the ScholarStream URL from the em-dash slug to `/work/scholarstream/` and added a redirect at the old path.
- Updated titles and descriptions for every page and the 404 page.

### Layout, typography, and polish

- Made the header full width at the content max-width so the brand, nav, and section text share the same left edge.
- Reworked the mobile header into one compact row of links instead of a stacked list, and fixed the 320px nav clipping.
- Set a clearer type scale: 64px hero, 36px section headings, 22px case study subheadings, 18px body copy with 1.55 line-height, 16px on mobile.
- Added text-wrap balance on headings and pretty wrapping on body copy.
- Fixed the Working style card layout so all four cards use the same flex column structure and align cleanly.
- Fixed Work cards so all three covers use the same 3:2 frame, titles and descriptions start at the same height, and tag rows align along the bottom.
- Made the primary action on About the blue `Get in touch` button and made `Read my story` an outline button.
- Made the Email card the primary blue action on Contact and vertically centered the Contact and 404 content between nav and footer.
- Made the hero illustration scale down on small screens.
- Added subtle hover, active, and focus-visible states, selected text styling, a skip link, reduced-motion handling, and consistent footer link tone.
- Removed the Framer runtime, analytics, module preloads, editor bar, and the Made in Framer badge.

### Accessibility

- Added descriptive alt text to every content image on the home, about, and case study pages.
- Moved `role="main"` onto the actual page content, added a skip-to-content link, and added `aria-current="page"` to active nav links.
- Removed fake nested link spans from Contact cards, removed empty `rel` attributes, and added `rel="noopener noreferrer"` to new-tab links.
- Added a hidden h1 to the image-only About page.

## Known limitations

- The case study process boards (Tell-A-Doc, ScholarStream, inner Garden) and About illustrations are image files. The copy baked into those images still has the original wording and punctuation. Updating it requires the source design files or regenerated images.
- There is no resume content in the repository, so the Resume page is a redirect stub. Add a PDF or page at `/resume/` if needed later.
- Social share cards (`og:image` / `twitter:image`) are not set because no final custom domain has been chosen. Add absolute URLs once the domain is fixed.
