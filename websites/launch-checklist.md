# Website Launch Checklist

How BrightDigit plans and executes an app marketing website launch across three GitHub milestones. See [App Marketing Websites](README.md) for the underlying technical standards.

## Three-milestone launch structure

**Rule:** Track every app website launch with three GitHub milestones:

1. `v1.0.0 — Before Release`
2. `v1.0.0 — On Release`
3. `v1.0.0 — After Release`

Prepare all release-day site changes in a single reviewable pull request tied to the `On Release` milestone so launch day is one merge instead of a scramble of ad-hoc edits.

**Why:** Separating beta preparation from the atomic release-day flip and post-launch distribution keeps launch day low-risk while ensuring nothing—especially privacy audits, indexing toggles, or directory outreach—gets lost during beta or forgotten after launch week.

**Example:** [brightdigit/atleast.app milestones](https://github.com/brightdigit/atleast.app/milestones) (`v1.0.0 — Before App Store Release`, `v1.0.0 — On App Store Release`, `v1.0.0 — After App Store Release`).

**Exceptions:** Direct-download and open-source macOS apps keep the same three milestones, swapping App Store–specific items for their notarized DMG, Sparkle `/appcast.xml`, and Homebrew cask equivalents (see [Exceptions](#exceptions)).

## Phase 1 — Before Release (`v1.0.0 — Before Release`)

Everything that can be completed, reviewed, and verified during TestFlight or beta before the app goes live:

- [ ] Primary CTA in `src/config.ts` points at the real beta / TestFlight link (no placeholder URLs)
- [ ] Real app icons (including dark and tinted variants where applicable) and current screenshots imported and built into responsive web assets
- [ ] `/press/` page complete with downloadable, build-generated press-kit ZIP
- [ ] Self-hosted demo video encoded in WebM and MP4 with a poster frame
- [ ] Draft `/press/launch/` press release written and staged (ready to publish on release day)
- [ ] Pre-1.0 privacy audit gate passed: `/privacy/` matches both the shipping app binary and the App Store Connect App Privacy nutrition label (analytics SDKs, device model, opt-out toggle, crash reporting, purchase history, iCloud/CloudKit, HealthKit/entitlements)
- [ ] Final pricing and `/terms/` ("Terms of Use") verified against the app's purchase model and App Store Review Guidelines
- [ ] Visual, responsive, and accessibility QA passed with mobile and desktop Lighthouse budgets green
- [ ] Long-lead press and reviewer pitches sent

## Phase 2 — On Release (`v1.0.0 — On Release`)

Ship as one prepared, pre-reviewed flip pull request once the app is live:

- [ ] Switch `PRIMARY_CTA` / `RELEASE_STATE` in `src/config.ts` from beta/TestFlight to the live App Store (or direct download) URL
- [ ] Set `APP_STORE_ID` so `<meta name="apple-itunes-app">` activates the Safari Smart App Banner
- [ ] Swap Open Graph image metadata to the cache-busted release filename (such as `og-appstore.png`) while keeping `og.png` intact
- [ ] Flip `SEARCH_INDEXING = true` (removing `noindex, nofollow`) and restore Lighthouse SEO assertions if pre-launch hiding was enabled
- [ ] Publish `/press/launch/`
- [ ] Enable the dismissible site-wide launch banner (`SHOW_LAUNCH_BANNER`)

## Phase 3 — After Release (`v1.0.0 — After Release`)

Distribution, verification, and post-launch cleanup once the live site has deployed:

- [ ] Verify the domain in Google Search Console and submit the sitemap (`/sitemap-index.xml`)
- [ ] Verify Plausible conversion goals and App Store Connect `pt`/`ct` campaign attribution are recording live traffic
- [ ] Submit to relevant directories (Product Hunt, Indie App Catalog, Mac/developer directories, AlternativeTo, curated Awesome lists)
- [ ] Run community and newsletter outreach (Show HN, relevant subreddits, Swift/Apple newsletters, Apple press follow-ups)
- [ ] Populate hidden-until-set footer social and directory links as listings go live
- [ ] Remove the temporary launch banner and "New" pill after launch week

## Exceptions

For direct-download or open-source macOS apps (notarized DMG + Sparkle `/appcast.xml` + Homebrew cask):

- **Phase 1:** Omit App Store Connect privacy nutrition label reconciliation and App Store subscription/EULA terms; still audit `/privacy/` against the shipping binary.
- **Phase 2:** Point `PRIMARY_CTA` at the signed DMG download (and expose the Homebrew cask command and Sparkle feed) instead of setting `APP_STORE_ID`, Smart App Banner, or `og-appstore.png`.
- **Phase 3:** Verify Plausible download conversion goals without App Store Connect `pt`/`ct` attribution.
