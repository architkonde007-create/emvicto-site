# EMVICTO teaser site

A single-page "coming soon" teaser for EMVICTO, a wearable for endurance athletes. It's plain static HTML, CSS and JS with no build step.

## Files
- `index.html`: the whole site. The logo is embedded inside it as a data URI (CSS mask on `.logo`).
- `logo.png`: the EMVICTO wordmark, white on transparent. Kept as a source file.
- `favicon.svg`: a droplet icon.

## Design rules (don't change without asking)
- Dark, restrained, "tech product" look. Palette tokens live in `:root`. There's no bright accent. `--signal` is used only in tiny touches.
- Fonts: Geist and Geist Mono from Google Fonts.
- Hero: a scroll-driven canvas sequence inside a tall sticky runway (`.hero` height = `--runway`). At the top it is the droplet alone (no logo). Scrolling makes it fall (crisp points, never streaks or blur; it keeps spinning, stretches slightly and has a glossy highlight), hit an invisible floor, splash ONCE, and each splash particle makes a single arc straight into place to assemble the EMVICTO wordmark (targets are sampled from the logo mask), then crossfade to the real DOM wordmark; the rest of the page scrolls in after. Phases are fractions of scroll progress `p` in `frame()` (fall ends ~.34, assemble ~.62, crossfade .70-.78). Reduced-motion users get the finished state.
- Section order: hero, statements (text only), LIMITLESS pinned section (hand-on-head photo stays fixed while 4 lines change), blurred readout as a glass HUD over the bike banner, the science (numbers + refs in a tap-to-open dropdown on phones, open on desktop), COMING SOON (thin white-to-grey gradient letters, no photo: Archit's pick), early-access form, footer. A frosted top bar with the small logo appears only after the big wordmark scrolls away.
- Hero runway is 461svh with `P_END = .82`: same scroll distance per animation phase as before, minus the dead hold after the wordmark forms. Don't change the droplet itself.
- Naming: EMVICTO is the company; LIMITLESS is the product.
- Science claims: only use figures verified against the original paper, and cite them in the `.refs` list. The Instagram plan's "500 mL/h vs >2 L/h" line is NOT yet verified, so don't use it. Note: reference #24 in the Desktop evidence review is mis-attributed (the paper is Lara et al. 2016, not Martínez-Cabrera).
- Don't state where the device is worn; placement is undecided. No PCB photos on the site.
- Never write "Built in Pune" (or any location line) anywhere on the site unless Archit explicitly asks for it.
- Design trials go in separate noindex pages (`preview.html`, …); never change `index.html` design until Archit says which version he likes. `preview.html` holds the earlier alternative (pinned photo statements idea dropped; has the "Same race. Different sweat rate." poster). `preview-light.html` is a light-mode trial (Dec 2026): inverted palette tokens, ink-coloured droplet particles (same motion), full-bleed pinned photo, multiply grain.

## Tasks to go live
1. **Waitlist form:** `FORM_ENDPOINT` in `index.html` is a placeholder (`https://formspree.io/f/YOUR_FORM_ID`). Replace it with the owner's real Formspree form endpoint, or set up an alternative the owner approves. Test that a submission arrives.
2. **Deploy to Vercel** as a static site (no framework, output = repo root).
3. **Connect the domain `emvicto.com`**, registered at GoDaddy. Add `emvicto.com` and `www.emvicto.com` in Vercel, redirect www to the apex, then give the owner the exact DNS records Vercel shows so they can add them in GoDaddy DNS.
4. Nice-to-have: an OG share image (1200×630, dark with the logo) and `robots.txt`.

## Photos (athlete section)
- Nike-style: full-bleed, gapless, big bold uppercase type, B&W + grain. Photos live in `photos/` (Archit's purchased Ironman 70.3 Goa shots, photographer logo cropped out with his OK). Never repeat near-duplicate photos. Only the first caption says Goa. No name or founder bio; revisit when more athletes exist.

## SEO / AEO / GEO (Dec 2026)
- `<head>`: descriptive `<title>`, canonical `https://emvicto.com/`, OG/Twitter tags, and an Organization + WebSite + WebPage JSON-LD graph (`alternateName` "Emvicto"). `sameAs` has Instagram `https://www.instagram.com/emvicto.co/` (confirmed by Archit); add other profiles only once he confirms them.
- The h1 has visually hidden text "EMVICTO" (`.sr-only`) so crawlers read the brand; the visible logo is `aria-hidden`.
- `robots.txt` (allows all, blocks `/preview.html`, points to the sitemap), `sitemap.xml` (homepage only; bump `<lastmod>` on real content changes), `llms.txt` (plain facts + cited science for AI assistants; keep it in sync with the site and the content rules above).
- IndexNow key file: `03da61df9d32e95f7280359f64ca487e.txt` at the root. After meaningful changes, POST the changed URLs to `https://api.indexnow.org/indexnow` with that key (notifies Bing, which feeds ChatGPT search and Copilot).
- Google Search Console: verified for architkonde03@gmail.com via `google88f999a35a8eec3a.html` at the root (never delete it) plus the older meta tag (another account). In the browser pane that account is `/u/1/` (e.g. https://search.google.com/u/1/search-console?resource_id=https%3A%2F%2Femvicto.com%2F). Sitemap submitted and homepage indexing requested 2026-12-14.
