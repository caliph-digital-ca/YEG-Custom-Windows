# SEO change log

Changes made in Webflow to resolve SE Ranking site-audit issues. All were published to yegcustomwindows.ca and www.yegcustomwindows.ca.

## 2026-12-29: Egress window rules blog post (draft, not published)

| Page | SEO title | Schema |
|---|---|---|
| /egress-window-rules-edmonton | Egress Window Rules in Edmonton & Alberta (2027) | Article + FAQPage |

- Built in Webflow as a **draft** by duplicating /drafty-front-door-repair-or-replace-edmonton and replacing the header and article (same `blog-*` classes). Source copy is in [content/blog](../content/blog/README.md).
- Uses a root URL like the earlier posts, because there is still no `/blog` folder.
- The egress cost post (Blog 11) doesn't exist yet, so the sentence pointing to it was left out. The post links to /services/basement-egress-windows.
- **Source check before publishing:** the source PDFs could not be opened from the build environment. Web search results for the City's Secondary Suite Design Guide matched the 0.35 m², 380 mm and 760 mm figures. The $5,000 permit threshold could not be confirmed.
- **To do:** open the source links, confirm them for 2027, then turn off Draft in the page settings and publish the site.

## 2026-12-03: Two winter blog posts published

| Page | SEO title | Schema |
|---|---|---|
| /replace-windows-in-winter-edmonton | Can You Replace Windows in Winter in Edmonton? | Article + FAQPage |
| /drafty-front-door-repair-or-replace-edmonton | Drafty Front Door? Repair or Replace in Edmonton | Article + FAQPage |

- Built by duplicating /frost-inside-windows-edmonton and replacing the header and article (same `blog-*` classes). Source copy is in [content/blog](../content/blog/README.md).
- Published at root URLs like the earlier posts, not the planned `/blog/...` slugs, because there is still no `/blog` folder.
- `/window-replacement` doesn't exist, so the winter post links to /services/window-door-installation-and-repairs. It links to the frost post with a page link.
- Removed the editor note "[confirm for winter jobs]" from the 30–60 minutes per unit sentence (and the "On our site, we note that" lead-in) before publishing.
- Published the site to yegcustomwindows.ca and www.yegcustomwindows.ca.

## 2026-12-02: Image too big, and alt text on the replaced images

SE Ranking flagged three oversized PNG photos in the CMS: the **Storm & Entry Doors** service image (`SLIDING-DOOR_1.png`, shown on most pages through the services list) and two photos in the **Screen Door Installation & Replacement** project gallery (`image (1).png`, `bottom screen.png`).

- The images were replaced with compressed WebP versions by hand in the Webflow CMS. The API can't compress CMS images: Webflow's asset compression only covers the asset library.
- The replacements came in without alt text, so the next audit flagged them as "Alt text missing":
  - **Storm & Entry Doors** (Services): the alt "Storm door installed on a home entrance" was already set, but the item was left in Draft with unpublished changes, so the live page had no alt. Published the item.
  - **Screen door gallery** (Our Works): the new `image (1).webp` had no alt and had moved to the end of the gallery. Set alt "Sliding screen door, second view" and moved it back to 2nd place.
- `bottom screen.png` ("Storm door with bottom screen") is no longer in the screen door gallery. Re-add it as WebP if it was removed by mistake.
- Published both items and the site to yegcustomwindows.ca and www.yegcustomwindows.ca.

### Still open: noindex pages in XML sitemap

/promo and /thanks are noindex but still in the sitemap (SE Ranking error). The API token can't change sitemap settings (403). **To do (manual):** in each page's settings in the Webflow Designer, turn off sitemap indexing for Promo, Thanks and Style Guide, click Save, then publish.

## 2026-12-02: Alt text missing (site-wide)

SE Ranking flagged images without alt text on 20 pages (home, about, promo, our-work, catalogue, contact, every service and location page, and both blog posts).

- **Site assets:** set alt text on 20 image assets in the Webflow asset library. Every static image element on the site uses "inherit" alt, so these apply wherever the image appears.

  | Asset | Alt |
  |---|---|
  | `Hero.webp` (home + location hero) | Large windows looking out onto trees |
  | `44.webp` (about, our-work, contact, blog hero) | Wood front door and black-framed windows on a stone house exterior |
  | `44.webp` (catalogue hero) | Bright sunroom with black-framed windows and a patio door |
  | `61BRbOphu+L Background Removed…webp` | Canadian and Alberta flags |
  | `Placeholder Image.webp` (about) | Installer using a drill to fit a new window frame |
  | `Placeholder Image.webp` (home/location feature) | Floor-to-ceiling white uPVC windows and patio door overlooking a garden |
  | `Placeholder Image.webp` (contact) | Map pin marking the YEG Custom Windows location |
  | `Screenshot 2026-09-25 at 9.47.59 AM.webp` | Couple enjoying the view through energy-efficient windows, with ENERGY STAR badge |
  | `edmonton-174104_1280.webp` | Edmonton downtown skyline |
  | `Column.webp` (location template) | Street map |
  | `Checkmark.webp` (promo) | Checkmark |
  | `electrical-energy.svg` | Energy efficiency icon |
  | 5 logo copies (`…ChatGPT Image Sep 14…webp`) | YEG Custom Windows logo |
  | Unused starter files (`Starter+Project+blur.webp`, `Placeholder Image - Landscape.svg`, `image.svg`) | Generic descriptions |

- **CMS images:** the CMS image fields had no alt, and the bound image elements (`about_image`, `work_image`, `services_image`, `product7_image`, `catalogue_image`, `works_link-image`) inherit the CMS alt. Added alt to every image in:
  - **Services** (6 items): e.g. "Basement egress window with window well", "Sliding patio door with screen door".
  - **Offers** (4 items): e.g. "Foggy and broken window glass repair offer".
  - **Catalogues** (15 items, thumbnail + gallery): the product name, e.g. "Bay window", "Doorlite collection entry door, style 3".
  - **Our Works** (6 items, main image + 70 gallery photos): described from the photo's subject, e.g. "Window replacement, before" / "after", "Double entry door with two sidelites", "Basement egress window installation, photo 4".
  - Side effect: Webflow's API requires the image URL with the alt, so it re-imported each CMS image as a new file (same image, new file ID and URL). The Sealed Unit and Cracked Glass project main images were both `image18.jpeg`; Webflow mapped both to the same file, which indicates they were identical uploads.
- **Meta Pixel `<noscript>` image** in the /promo head code: added `alt=""` (decorative 1x1 pixel).
- **Restored noindex on /promo:** the `<meta name="robots" content="noindex, follow">` added on 2026-11-19 had been overwritten when the Meta Pixel was pasted in (same as /thanks). Re-added it above the pixel code.
- Checked every page's image elements: none override alt with empty text.
- Published CMS items and the site to yegcustomwindows.ca and www.yegcustomwindows.ca.

## 2026-11-26: /thanks page audit issues

- **Multiple H1 tags:** the hidden catalogue section on /thanks had a CMS card heading set to H1 (style `heading-style-h5`). Changed it to H3, so "We will give you a call shortly!" is the only H1.
- **External link to 3XX:** the "Caliph Digital" credit link in `footer_component` pointed to `caliphdigital.ca` (no scheme), which redirects. Changed it to `https://www.caliphdigital.ca/`. Site-wide, as the footer is on every page.
- **Internal link missing anchor:** the navbar and footer logo links (`navbar_logo-link`, `footer_logo-link`) to the homepage contained only an image with no alt text. Added `aria-label="YEG Custom Windows home"` to both and gave the logo image alt text (below).
- **Alt text missing:**
  - Logo asset (`ChatGPT Image Sep 14, 2026, 09_13_15 AM 1.webp`): alt "YEG Custom Windows logo". Site-wide, wherever the image inherits asset alt.
  - Hero background `window-condensation-in-winter.webp`: alt "Condensation on a window in winter".
  - Meta Pixel `<noscript>` tracking image in the /thanks head code: added `alt=""` (decorative 1x1 pixel).
- **Restored noindex:** the /thanks head code no longer had the `<meta name="robots" content="noindex, follow">` added on 2026-11-19 (it was replaced when the Meta Pixel was added). Re-added it above the pixel code.
- **No inbound links:** expected for a form confirmation page that is noindexed; no change.

## 2026-11-20: Multiple H1 tags

The homepage, /promo, /catalogue and every /locations/* page had more than one H1.

- Cause: the product card title (class `heading-style-h5`) inside the catalogue collection list was set to H1, so each page got an extra H1 for every product shown.
- Fix: changed that heading from H1 to H2 on **Home**, **Promo**, **Catalogue** and the **Locations Template**. The class is unchanged, so it looks the same. Each page now has only its hero H1.
- Checked **Services Template** (already H3), **About** and **Our Work** (no such heading); no changes needed.

### Edmonton location typos

The Edmonton CMS item (Locations collection) had typos in its headings, which also fed its meta description:

| Field | Before | After |
|---|---|---|
| H1 Heading | Window & Door Services in Edmontoon | Window & Door Services in Edmonton |
| H2 Heading | Edmon Window & Door Service Companyoon | Edmonton Window & Door Service Company |

Published to yegcustomwindows.ca and www.yegcustomwindows.ca.

## 2026-11-20: Slow page loading and Speed Index

SE Ranking flagged slow loading on /locations/fort-saskatchewan and a poor Speed Index on the homepage.

- Cause: the site's images were large, uncompressed PNG/JPG files (about 13 MB in total). The hero image alone (`Hero.png`) was 1.4 MB and appears on the homepage and every location page.
- Fix 1: converted 19 PNG/JPG assets to WebP with Webflow's asset compression: 12.98 MB down to 1.29 MB (90% smaller). The conversion replaced the files in place, so the PNG/JPG originals are no longer stored in Webflow. `Hero.png` went from 1.39 MB to 27 KB.
  - Not converted: `fav-icon.png` and `web-clip.png`, which stay PNG for browser and device icon support. SVG files were already small.
- Fix 2: the hero image (`header_background-image`) on the **Home** page and **Locations Template** now has `loading="eager"` and `fetchpriority="high"`, so the browser loads it first instead of lazy-loading it.
- Published to yegcustomwindows.ca and www.yegcustomwindows.ca.

## 2026-11-19: Internal links to 3XX redirect pages

Every page linked to `https://yegcustomwindows.ca/` (non-www), which 301-redirects to `https://www.yegcustomwindows.ca/`.

- Cause: the **Offers** link in the `navbar_component` (shown on every page) was an absolute URL, `https://yegcustomwindows.ca/#offers`.
- Fix: changed it to the relative link `/#offers`, so it always stays on the current domain with no redirect.
- Checked the homepage, footer, services grid and CTA components; no other absolute non-www links found.

## 2026-11-19: Titles and meta descriptions

### Title too long (service pages)

Service page titles come from the **Services Template** (CMS collection page). Its SEO title changed:

- Before: `{Name} - Edmonton WIndow & Door Installation Company`
- After: `{Name} | YEG Custom Windows`

| Page | New title | Chars |
|---|---|---|
| /services/window-door-installation-and-repairs | Window & Door Installation and Repairs \| YEG Custom Windows | 59 |
| /services/cracked-foggy-glass-replacement | Cracked & Foggy Glass Replacement \| YEG Custom Windows | 54 |
| /services/basement-egress-windows | Basement Egress Windows \| YEG Custom Windows | 44 |

### Title too short (static pages)

| Page | Before | After |
|---|---|---|
| /about | About | About Us \| YEG Custom Windows Edmonton |
| /our-work | Our Work | Our Work \| Window & Door Projects in Edmonton |
| /catalogue | Catalogue | Window, Door & Glass Catalogue \| YEG Custom Windows |
| /contact | Contact | Contact Us \| Free Window & Door Quotes in Edmonton |
| /thanks | Thanks | Thank You \| YEG Custom Windows |

### Duplicate description

/promo and /thanks reused the homepage description. Each now has its own:

- **/promo**: Save 33% on cracked and foggy glass repairs in Edmonton. We replace just the glass, not the whole window. Claim your offer and book a free quote today.
- **/thanks**: Thanks for contacting YEG Custom Windows. We've received your request and will be in touch shortly about your window, door or glass project.

### Description too long

The service meta description is built as `{H2 Heading}. {Short Description}`. For /services/window-door-installation-and-repairs (167 chars), the CMS item's Short Description was shortened:

- Before: New installs, replacements, and repairs on existing windows and doors — done to code, done clean.
- After: New installs, replacements and repairs — done to code, done clean.

Resulting description: 136 chars.

## 2026-11-19: Orphan pages (/promo, /thanks)

Both pages had no incoming internal links but were listed in the sitemap. /thanks is a form confirmation page and /promo is a paid-ad landing page, so they should not be indexed.

- Added `<meta name="robots" content="noindex, follow">` to the page head code of /promo and /thanks.
- **To do (manual):** exclude /promo and /thanks from the sitemap in Webflow page settings (the API token lacked permission). Consider excluding /style-guide too.

## 2026-11-25: First two blog posts published

| Page | SEO title | Schema |
|---|---|---|
| /frost-inside-windows-edmonton | Frost on the Inside of Windows? Edmonton Guide | Article + FAQPage |
| /condensation-between-window-panes-edmonton | Foggy Window Repair Edmonton: Condensation Between Panes | Article + FAQPage |

- Built as static pages copied from /about, with the article in new `blog-*` classes. Source copy is in [content/blog](../content/blog/README.md).
- Published at root URLs because a `/blog` folder needs the Webflow Designer open. **To do:** move them into `/blog` and add 301 redirects.
- `/window-replacement` doesn't exist, so that link points to /services/window-door-installation-and-repairs.
