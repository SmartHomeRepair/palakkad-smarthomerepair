# palakkad.smarthomerepair.in

Standalone landing page for **Smart Home Repair — Palakkad**. Single page, no build step,
no framework. Same brand language as `kottayam.smarthomerepair.in`, different copy, structure
and local detail.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole page: inline CSS, inline JS, JSON-LD |
| `assets/logo-*` | Brand logo, AVIF/WebP/PNG at 480/680 (`banner-1200.png` kept for og:image) |
| `sw.js` | Service worker (`shr-palakkad-v1`), network-first HTML |
| `robots.txt` | `Allow: /` + sitemap reference |
| `sitemap.xml` | Single canonical URL |
| `CNAME` | `palakkad.smarthomerepair.in` for GitHub Pages |
| `_headers` | Cache headers for Cloudflare Pages / Netlify |

## Content decisions (do not "fix" these back to Kottayam)

- **No Google reviews section.** The 50 reviews on the Kottayam page belong to a Kochi/Kottayam
  profile. Reusing them here would be a false review claim, so this page ships
  "What We Fix", a 4-step booking process and a 90-day guarantee band instead.
- **No street address, no map embed.** There is no verified Palakkad address yet, so the page
  frames the service as doorstep/coverage rather than a shop. JSON-LD `address` has
  locality/region/country only and no `hasMap`.
- **No `aggregateRating`.** Same rule as `LOCAL-RANKING-PLAN.md`.
- **Support number is 8077736696**, not the Kottayam page's 7428336522.
  Bookings stay on **6238054003**.
- **Palakkad-specific detail** (information gain, not filler): Palakkad Gap heat and longer
  run times, hard-water scaling on heaters and drums, voltage-spike PCB/compressor faults.
- Coverage list (Kalpathy, Vadakkanthara, Chandranagar, Kunnathurmedu, Olavakkode, Puthur)
  is written with "we confirm your area before booking" hedging — see the checklist below.

## Pre-publish checklist

1. **Confirm coverage.** Walk the six localities in `#areas` and the FAQ. Delete any the team
   will not actually drive to, and keep the "we confirm before booking" line if coverage is
   partial.
2. **Confirm hours.** Page says Mon–Sun 9:00–20:00, WhatsApp 24/7. Change if wrong.
3. **Confirm the support number.** 8077736696 is the parent-site line — make sure complaints
   from Palakkad customers should route there and not to Kottayam.
4. **Google Business Profile.** Create or claim one for Palakkad before or at launch. Once a
   real, serviceable address exists, add `streetAddress` + `postalCode` to the JSON-LD
   `address`, add `hasMap`, and put the address in the `#lead` info card (replacing
   "Palakkad town"). Do not invent one.
5. **Test both WhatsApp forms** on a phone: the booking form (`#bookings`) and the
   feedback/complaint popup (`#support`). Check the message body says "Palakkad" and goes to
   the right number.
6. **Test the offline path**: load once, go offline, reload — the service worker should serve
   the page. Bump `CACHE` in `sw.js` whenever you ship a change to `index.html`.

## Deploy (GitHub Pages)

```bash
# from this folder
git init
git add .
git commit -m "Palakkad landing page"
git branch -M main
git remote add origin https://github.com/SmartHomeRepair/palakkad-smarthomerepair.git
git push -u origin main
```

Then in the repository: **Settings → Pages → Source: Deploy from a branch → main / root**.
`CNAME` is already in the repo, so Pages will serve `palakkad.smarthomerepair.in`.

### DNS

At the `smarthomerepair.in` DNS provider add:

```
Type: CNAME
Name: palakkad
Value: <github-username>.github.io
TTL: 3600 (or Auto)
```

Wait for DNS, then tick **Enforce HTTPS** in Pages once the certificate is issued.

## After launch

1. Add `https://palakkad.smarthomerepair.in/sitemap.xml` in Search Console and submit it.
2. Request indexing for the homepage.
3. Link to it from `smarthomerepair.in` (footer areas list or a city link) so it is not an
   orphan. One descriptive link beats a sitewide footer link block.
4. Watch GSC for "Palakkad" queries only — do not retarget this page at Kochi or Kottayam
   terms, or it will compete with the parent site and the Kottayam subdomain.
5. Leave the internal links inside the page pointed at on-page anchors. If the site grows,
   add real pages (`/ac-repair-palakkad`, `/faq`) only when there is unique content for each.
