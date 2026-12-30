# Generator Fuel Cost Calculator Nigeria

Single-file static site (inline CSS/JS, no framework, no backend). Built 2026-12-30 from
`~/workspace/nigeria-calculators/research.md` section 3 + illogical item I9, decision P3,
`~/workspace/nigeria-calculators/RULES.md`, and Website Method sections 0, 4, 5, 12.

Placeholder live URL (replace everywhere when Cloudflare assigns the real one):
`https://generator-fuel-cost-calculator-nigeria.pages.dev/`

## Files
- `index.html` — calculator, guide cards, How It Works, measure-your-own instructions, FAQ, sources, disclaimer, cross-links, 13 ad placeholders.
- `404.html` — `noindex,follow`, home link.
- `sitemap.xml` — homepage, lastmod 2026-12-30.
- `robots.txt` — allow all, sitemap line on placeholder URL.
- `og.svg` — unique 1200×630 share image (fuel-can mark), also shown on-page with alt text.

## Inputs
- Fuel type (petrol/diesel, label only)
- Fuel price ₦/litre — user-entered, **no live price claim**; example default ₦1,000 labelled illustrative
- Consumption litres/hour — user-entered; optional size/load preset **ranges** labelled estimates
  (preset fills the range midpoint into the editable box)
- Hours/day (clamped 0–24 with warning), days/month (clamped 0–31 with warning)
- Optional: oil & maintenance ₦/month (default 0), average load kW (cost/kWh),
  generator kVA (overload warning at load > kVA × 0.8), fuel budget ₦, fuel on hand in litres

## Outputs
Cost/hour, litres/day, cost/day, cost/week (7 days of use), litres/month, fuel cost/month,
maintenance/month, total/month, total/year (monthly × 12), fuel cost/kWh (if load entered),
litres a budget buys, running hours a budget covers, running hours from fuel on hand.

## Formula
- `cost/hour = L/h × ₦/L`
- `litres/month = L/h × hours/day × days/month`
- `cost/month = litres/month × ₦/L (+ maintenance)`
- `cost/kWh = cost/hour ÷ average load kW`
- `hours from litres = litres ÷ L/h`; `litres from budget = budget ÷ ₦/L`

Privacy: inputs are never stored or sent; only the light/dark theme choice is kept in
`localStorage` (P5). Theme is set before paint; first visit follows the system setting.

## Ads
Exactly 13 placeholder banner slots with `data-ad-slot` 1–13 and `data-ad-size`
(728x90 ×4, 300x250 ×4, 320x50 ×3, 160x600 desktop rails ×2; sticky bottom 320x50 with
close button; 728 slots fall back to 320x50 on mobile). No Adsterra keys or scripts yet —
insert only codes from Zain's own dashboard (Method section 9), clean banners only.

## Sources
- Honda EU22i leaflet: https://honda.co.uk/content/dam/local/uk/brochures/industrial/EU22i%20Generator%20Launch%20Leaflet.pdf
- Elemax SH7600EX spec: https://sepehrdiesel.com/wp-content/uploads/2020/02/SHE7600.pdf
- Firman SPG3000E2 listing (conflicting claims, I9): https://kara.com.ng/sumec-firman-generator-spg-3000e2
- Planning ranges: https://skyweb.com.ng/how-much-fuel-does-a-generator-consume-per-hour/ ·
  https://www.odmach.com/diesel-generator-fuel-consumption-per-hour.html

## Verification (2026-12-30, scripted)
- JS syntax: `node --check` on extracted scripts — OK.
- Duplicate IDs: none (36 IDs).
- Ad slots: 13, sizes as above. JSON-LD parses (Organization, WebSite, BreadcrumbList, FAQPage).
- Known-value tests from research, run against the page's own compute function — all PASS:
  - T1: 0.9 L/h, ₦1,000/L, 6 h/day, 30 days, 1.25 kW → ₦900/h, 5.4 L/day, ₦5,400/day,
    162 L/month, ₦162,000/month, ₦720/kWh (also week ₦37,800, year ₦1,944,000).
  - T2: 2.0 L/h, ₦1,500/L, 8 h/day, 26 days, 6 kW → ₦3,000/h, ₦24,000/day,
    416 L/month, ₦624,000/month, ₦500/kWh.
  - Edge: zero price/consumption and out-of-range hours/days produce finite results,
    divide-by-zero outputs show “—”. Budget/tank reverse checks pass
    (₦9,000 at ₦1,000/L and 0.9 L/h → 9 L, 10 hours; 4.5 L → 5 hours).
- Enemy-eye fixes applied: sticky-ad close button kept inside the viewport on small
  screens; result panel sticky only on desktop (no mobile overlay); on-page OG image
  `height:auto` (no distortion); side rails hidden below 1400px; 728 slots shrink to
  320x50 on mobile; long numbers wrap instead of overflowing.

## TODOs before “done”
- [ ] Replace placeholder URL with the real Cloudflare Pages URL in canonical, OG/Twitter,
      JSON-LD, sitemap.xml, robots.txt (and cross-links if sibling slugs get suffixes).
- [ ] Insert Google site-verification meta tag (HTML comment marks the spot; same tag all 7 sites).
- [ ] Google Stitch design project + Google AI Studio app links saved and given to Zain (Method 2–3).
- [ ] GitHub repo push, Cloudflare Pages deploy, Search Console property + sitemap + indexing.
- [ ] Live mobile verification at 390px (buttons, toggle, calculator, ad slots, no overflow).
- [ ] Re-check consumption preset ranges and example-price labelling at launch.

- Ads implemented locally 2026-12-30: real Adsterra clean banner units (728x90/300x250/320x50/160x600) in all 13 slots via same-origin `ad-frame.html` (key/size whitelist validation). Pending: push, deploy, live verification. Note: Adsterra has no finance category (Other used) and no gambling blocklist control was found; adult ads OFF. Gambling is not claimed blocked.

- Mobile ad-placement polish 2026-12-30: result amounts nowrap (no mid-number splits), tables fit 390px, sticky-ad footer padding + safe-area, exact-size centred ad slots, 44px tap targets. Pending: push, deploy, live mobile check.
