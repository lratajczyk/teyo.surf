# Teyo website — teyo.surf

Static site for Teyo: handmade pumpfoil boards from the Baltic coast, Gdańsk.
Plain HTML + CSS, no framework, no build step. Hosted on GitHub Pages.

## Working rules (from the owner)

- **Every commit and every push needs the owner's explicit OK in chat.** Before asking, list the changed files and the commit message.
- **Show changes before committing.** Locally: serve with `python3 -m http.server 8123 --bind 127.0.0.1` and show http://127.0.0.1:8123/. In a cloud session: push to the `preview` branch (after OK) and give the link https://teyo.surf/preview/.
- Work on the `preview` branch. Merge `preview` into `main` (= production) only when the owner says so.
- The owner writes in Polish; reply in Polish. Site copy is in English.

## Deploy

- `.github/workflows/pages.yml` publishes `main` to https://teyo.surf/ and `preview` to https://teyo.surf/preview/ (noindex). A push to either branch rebuilds both. Takes about a minute.
- Pages source is set to **GitHub Actions**. The custom domain teyo.surf is set in repo Settings → Pages; DNS is at GoDaddy (A records to GitHub, `www` CNAME to lratajczyk.github.io). Do not touch MX/TXT/DKIM records: email (iCloud) and Kit depend on them.
- Use relative links (`./`, `styles.css`, `images/…`), never root-absolute `/…`, so pages also work under `/preview/`.
- `styles.css` and `main.js` are linked with a version (`?v=…`) on all twelve pages (en, pl, de × home, shop, terms, privacy). **Bump the number on every change to either file**, otherwise browsers keep the old copy for a while.

## Brand

- Calm, short sentences. No exclamation marks, no hype.
- Palette: white background, graphite/black type, light greys. No bright colors.
- System font stack, light weights for headings, small uppercase letter-spaced labels.

## Languages

- English is the default: `index.html`, `privacy.html`. Polish: `pl/`. German: `de/` (same markup, paths prefixed with `../`).
- **Every content or markup change must be made in all three languages.** The owner writes Polish copy; English and German are translations.
- EN pages send first-time visitors whose browser language is Polish or German to `pl/` or `de/` (inline script in `<head>`). The EN / PL / DE switch stores the choice in localStorage (`teyo-lang`), and a stored choice always wins.
- Pages link each other with `hreflang` alternates (en, pl, de, x-default); keep them in sync when adding pages.

## For AI agents and search engines

- Each home page has JSON-LD (Organization + WebSite + Product) in its own language. `llms.txt`, `robots.txt` (AI crawlers allowed, `/preview/` disallowed) and `sitemap.xml` sit at the root.
- **When facts change (copy, features, contact, shipping, status), update the JSON-LD in all three home pages and `llms.txt` too.**
- Board: 77 × 36 cm, 1.3 kg (given by the owner). The shop page and terms add "± 100 g"; the home page and JSON-LD do not (owner's choice). Volume is not mentioned anywhere. Rider range is deliberately not published. Do not add or guess it until the owner says so.
- Price (published with the preorder): €800 incl. VAT + €25 EU shipping. Deposit €400 / 1,750 zł, balance €425 / 1,850 zł incl. shipping. Delivery January–February 2027.
- Shipping: within the EU.

## Structure

- `index.html` — top bar (EN / PL switch), headline, intro, photo grid, about the workshop, feature carousel, waitlist (Kit form), footer.
- `main.js` — shared scripts: carousel, photo lightbox, language switch. UI strings follow `<html lang>`.
- `shop.html` — preorder page: photo carousel (feature photos), price, deposit/balance, how it works, specs, short terms. The button is the live Stripe Payment Link for the deposit.
- `terms.html` — terms of sale (Polish version is the source; EN/DE are translations). Seller address: ul. Akacjowa 27, 80-298 Leźno.
- `privacy.html` — GDPR policy for the waitlist and orders (Stripe, inFakt, courier). Controller: AHOLA Łukasz Ratajczyk, NIP 5832995668. Processors: Kit, Stripe, inFakt, courier. Update it if data collection or tools change.
- `styles.css` — all styles. The Kit form overrides at the bottom use `!important` on purpose (Kit injects its own styles).
- Kit form: JavaScript embed `data-uid="64d6f48a3a"`. Button text and placeholders are set in Kit, not here.
- Photos: `images/photo-1..7.jpg` (grid; photo-1 is the whole board from below), `images/feature-1..7.jpg` (carousel; photos of the first board). A grey placeholder shows if a file is missing.
- `images/og.jpg` (1200×630) is the link preview image (logo + title, rendered from HTML).
- Logo: a linocut print, scanned (`../brand/logo-linocut-scan.jpg`, outside the site). Cut out with transparent paper and the print texture kept: `images/logo-mark.png` ("teyo", top bar), `images/logo-full.png` ("teyo .surf", footer). Favicons `favicon-32.png`, `apple-touch-icon.png`, `icon-512.png` are the mark on white. Never redraw or retype the logo as text.

## Shop (Stripe)

- No backend. Stripe Payment Links on the live account: deposit link (limit 5 payments, terms acceptance required, EU shipping address, phone, tax ID) and a balance link that stays inactive until the boards are ready (owner switches it on, then emails it to each buyer).
- Prices are EUR with a PLN currency option, so customers in Poland see złoty and can pay with BLIK. Payment methods: card, Apple Pay, Google Pay, Link, BLIK. Klarna and Przelewy24 off.
- Stripe Tax is off on purpose (all sales are taxed at Polish 23% VAT below the EU OSS threshold; invoices are issued in inFakt). Prices are VAT-inclusive.
- The terms of service and privacy URLs are set in Stripe Settings → Business → Public details (Edit).
- Withdrawal: 14 days; the refund wording in the terms refers to consumer law (the law requires refunding outbound shipping too); return shipping is at the customer's cost.
- Custom boards (terms section 6): sold through an individual PDF offer (made outside the repo, never committed: it holds customer data) with one-off Payment Links, limit 1 payment each: deposit active, balance created inactive and switched on when the board is ready. The custom deposit is a *zadatek* (art. 394 KC), kept if the buyer cancels after work has begun; no 14-day withdrawal for custom-made goods (art. 38 ust. 1 pkt 3).
