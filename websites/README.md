# App Marketing Websites

How BrightDigit builds, audits, and ships marketing websites for Apple-platform apps. For the release sequence and milestone breakdown, see the [website launch checklist](launch-checklist.md).

## Stack and static configuration

**Rule:** Build app marketing sites with Astro and Tailwind CSS, deployed to GitHub Pages with a custom domain (`public/CNAME`, HTTPS enforced):

- Configure Astro with `build: { format: 'directory' }`, `compressHTML: true`, `@astrojs/sitemap` excluding `/404/`, and a `public/robots.txt` pointing at the sitemap.
- Keep app metadata, URLs, CTA state, pricing strings, analytics domain, support email, and legal dates in one `src/config.ts` file.
- Add build-time guards in `src/config.ts` and the build pipeline:
  - Throw if `PRIMARY_CTA === 'appstore'` while `APP_STORE_URL` is empty.
  - Refuse placeholder TestFlight URLs or sample release data on production deploys.
- Self-host fonts (`font-src 'self'`).
- Generate derived assets (favicons, Open Graph assets, responsive screenshots, and press-kit ZIPs) at build time from canonical source media rather than committing stale derived outputs.

**Why:** Static Astro output is fast, cheap to host, and easy to audit in pull requests. A single typed `src/config.ts` with build-time guards turns launch-day flips into a one-file edit and prevents broken placeholder links or forgotten sample data from ever shipping to production. Self-hosted fonts eliminate third-party font tracking and external latency.

**Examples:**
- [brightdigit/mistico.dev](https://github.com/brightdigit/mistico.dev) (`src/config.ts` with `PRIMARY_CTA` guard, `scripts/generate-favicons.js`, `scripts/generate-responsive-screenshots.js`, `scripts/generate-press-kit-zip.js`).
- [brightdigit/month.bar](https://github.com/brightdigit/month.bar) (`public/CNAME`, `src/config.ts`, `scripts/generate-favicons.js`, `scripts/generate-press-kit-zip.js`).
- [brightdigit/atleast.app](https://github.com/brightdigit/atleast.app) (`src/config.ts`, `scripts/generate-press-kit-zip.js`).

**Exceptions:** Sites that only use system fonts do not need bundled webfont files. Source assets that require external tooling outside CI (such as hand-encoded demo videos) may be checked in as canonical inputs while derived web variants and press-kit ZIPs stay generated.

## Security, analytics, and newsletter

**Rule:**

- **Content Security Policy:** Ship a strict CSP in `<meta http-equiv="Content-Security-Policy">` (GitHub Pages cannot set custom HTTP response headers). Lock down `script-src 'self'` (plus the analytics host when enabled), `font-src 'self'`, `object-src 'none'`, and `base-uri 'self'`.
- **Analytics:** Use cookieless Plausible Analytics (`script.outbound-links.tagged-events.js`) with per-placement CTA tagged events, matching dashboard conversion goals, and App Store Connect campaign query parameters (`pt` and `ct`) on App Store links.
- **Newsletter:** Use a static Buttondown signup built as a plain HTML `<form>` with a per-app tag and double opt-in enabled. Allow `form-action https://buttondown.com` in the CSP and disclose the newsletter processor on `/privacy/`.

**Why:** A `<meta>` CSP closes the most common static-site injection vectors without requiring a proxy in front of GitHub Pages. Cookieless Plausible plus App Store Connect `pt`/`ct` parameters measures which page and CTA placement drives installs without cookie banners or cross-site tracking. Plain HTML Buttondown forms need zero client-side JavaScript or backend endpoints.

**Examples:**
- [brightdigit/atleast.app](https://github.com/brightdigit/atleast.app) and [brightdigit/mistico.dev](https://github.com/brightdigit/mistico.dev) (`src/components/BaseHead.astro` CSP meta tags and Plausible CTA event wiring).

**Exceptions:** Sites without a newsletter omit the Buttondown form and `form-action https://buttondown.com` directive. Direct-download macOS apps that are not on the App Store do not use App Store Connect `pt`/`ct` parameters.

## Legal pages and pre-release privacy audit gate

**Rule:** Every app marketing site publishes four standard pages:

- `/privacy/` — Privacy Policy
- `/terms/` — titled **"Terms of Use"** (matching App Store Review Guideline 3.1.2 and EULA link labels)
- `/support/` — Support and FAQ, including stable anchor IDs if the app links directly into help sections
- `/press/` — Press kit, boilerplate, screenshots, icons, and downloadable press-kit ZIP

Before shipping 1.0 (and before any update that adds an SDK, framework, or data flow), run a mandatory **privacy policy audit gate** comparing `/privacy/` side by side against both the **shipping app binary** and the **App Store Connect App Privacy nutrition label**. Verify that all three agree on:

- Analytics SDKs, whether device model or identifiers are collected, and any in-app opt-out toggle
- Crash reporting services (for example, Sentry)
- Purchase history and receipt handling (for example, StoreKit or RevenueCat)
- iCloud / CloudKit sync and what stays in the user's private database
- Sensitive entitlements and frameworks (for example, HealthKit)

**Why:** App Review rejects mismatches between the App Privacy nutrition label, the linked privacy policy, and what the binary actually ships—and stale copy erodes user trust. Titling `/terms/` as "Terms of Use" matches Apple's auto-renewable subscription and EULA expectations without confusion.

**Examples:**
- [brightdigit/atleast.app](https://github.com/brightdigit/atleast.app) (`src/pages/privacy.astro`, `src/pages/terms.astro`, `src/pages/support.astro`, `src/pages/press.astro`).
- [brightdigit/mistico.dev](https://github.com/brightdigit/mistico.dev) and [brightdigit/month.bar](https://github.com/brightdigit/month.bar) (standard four-page legal and press layout).

**Exceptions:** Direct-download and open-source macOS apps that are not sold through the App Store skip App Store Connect nutrition label checks and subscription/EULA-specific wording in `/terms/`.

## SEO, link previews, and LLM discovery (GEO)

**Rule:**

- Emit a `<link rel="canonical">` URL on every page.
- Include complete Open Graph and Twitter card metadata: `og:site_name`, `og:image`, `og:image:width`, `og:image:height`, `og:image:alt`, and `twitter:image:alt`.
- **Cache-busting OG card swap at launch:** Publish the release-day Open Graph image under a new filename (such as `og-appstore.png`) while keeping the pre-launch `og.png` intact so X, LinkedIn, Slack, Discord, and iMessage fetch the new card without breaking previously cached links.
- **Pre-launch search hiding:** If a site uses `noindex, nofollow` (or a `SEARCH_INDEXING` toggle) before release, always pair it with a tracked release-day issue to flip indexing back on and restore Lighthouse SEO assertions.
- **Structured data:** Emit JSON-LD appropriate to each page (`Organization`, `SoftwareApplication`, `FAQPage`, `Article`, `HowTo`, `BreadcrumbList`) and validate it in CI.
- **LLM discovery (GEO):** Generate `/llms.txt` and `/llms-full.txt` at build time, write answer-first copy, include concrete FAQs, and publish honest comparison and use-case guides.

**Why:** Social platforms aggressively cache Open Graph URLs by path; changing the filename guarantees launch-day shares show the live App Store card while older beta shares still render cleanly. Tracked issues prevent a site from launching permanently de-indexed. Validated JSON-LD, `/llms.txt`, and direct comparison/use-case pages help both search engines and AI assistants describe the app accurately.

**Examples:**
- [brightdigit/atleast.app](https://github.com/brightdigit/atleast.app) (`public/og.png` + `public/og-appstore.png`, `src/pages/compare.astro`, `src/pages/use-cases.astro`, `src/content/articles/`).
- [brightdigit/mistico.dev](https://github.com/brightdigit/mistico.dev) (`src/pages/llms.txt.ts`, `src/pages/llms-full.txt.ts`, `src/pages/cloudkit-console-alternative.astro`, `src/content/guides/`, `scripts/validate-schema.mjs`).
- [brightdigit/month.bar](https://github.com/brightdigit/month.bar) (`public/llms.txt`, `public/llms-full.txt`, `scripts/validate-schema.mjs`).

**Exceptions:** Single-purpose utility apps do not need a large editorial blog; a concise FAQ plus one or two honest use-case or comparison pages is enough.

## CI and quality gates

**Rule:**

- **Lighthouse CI:** Trigger on `pull_request` only—never `push:`—so merged PRs are not audited twice. Run a **mobile + desktop** matrix against shared budgets in `lighthouserc.json`:
  - Performance `>= 0.90`
  - Accessibility, Best Practices, and SEO `>= 0.95`
  - Turn SEO assertions off for `404.html`
- **Link and schema checks:** Run an internal link, fragment anchor, and app-help-URL contract check (`scripts/check-links.js`) and JSON-LD validation (`scripts/validate-schema.mjs`) in CI on every build or pull request.
- **Action versions:** Pin GitHub Actions to current Node.js 24-compatible major versions:
  - `actions/checkout@v7`
  - `actions/setup-node@v7`
  - `actions/configure-pages@v6`
  - `actions/upload-pages-artifact@v5`
  - `actions/deploy-pages@v5`
  - `actions/upload-artifact@v7`

**Why:** Running Lighthouse on both mobile and desktop catches layout shifts, oversized images, and contrast regressions before merge while keeping CI minutes focused on open PRs. Checking fragment anchors catches broken deep links that shipped inside the app's Help menu or Support screens. Pinning Node.js 24-compatible action majors avoids runner deprecation warnings and surprise runtime failures.

**Examples:**
- [brightdigit/mistico.dev](https://github.com/brightdigit/mistico.dev) (`.github/workflows/lighthouse.yml`, `lighthouserc.json`, `scripts/check-links.js`, `scripts/validate-schema.mjs`).
- [brightdigit/atleast.app](https://github.com/brightdigit/atleast.app) (`.github/workflows/lighthouse.yml`, `scripts/check-links.js`, `scripts/check-links.allow`).
- [brightdigit/month.bar](https://github.com/brightdigit/month.bar) (`.github/workflows/lighthouse.yml`, `.github/workflows/validate-schema.yml`).

**Exceptions:** While a pre-launch site has `noindex, nofollow` enabled, Lighthouse SEO assertions may be temporarily relaxed only when tracked by the release-day issue that restores them.

## Direct-download and open-source Mac app exceptions

**Rule:** Direct-download and open-source macOS apps distributed via notarized DMG, Sparkle (`/appcast.xml`), and a Homebrew cask follow the rest of this standard but omit App Store–only requirements:

- Safari Smart App Banner (`<meta name="apple-itunes-app">`)
- App Store–specific Open Graph card swap (`og-appstore.png`)
- App Store EULA and auto-renewable subscription language in `/terms/`
- App Store Connect App Privacy nutrition label reconciliation and `pt`/`ct` campaign parameters

**Why:** Those items only apply to apps distributed through Apple's App Store and would either be dead markup or misleading copy for direct-download Mac software.

**Examples:** Direct-download macOS apps replace the App Store CTA in `src/config.ts` with the notarized DMG download URL, Sparkle appcast feed, and Homebrew cask install command.

## Related

- [Website launch checklist](launch-checklist.md) — three-phase launch milestones (`Before Release`, `On Release`, `After Release`)
- [App checklist](../apps/checklist.md) — shipping checklist for the app itself
- [CI and release](../ci-release/README.md) — general BrightDigit CI conventions
