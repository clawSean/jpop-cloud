# Log

## 2026-11-03 — Inbox Island 0.5.0 public pages

- Replaced the stale `0.4.9`, Arc/Dia, and Halloween-era publication copy with
  the exact Chrome-first `0.5.0` release boundary and remaining live-pilot,
  Google restricted-scope verification, and Chrome Web Store review gates.
- Updated the effective privacy policy to disclose Chrome Identity's temporary
  token cache, per-run cache removal, and Disconnect cleanup without claiming
  that Google-side consent is revoked.
- Committed and pushed source as `b81d59f`, then deployed only the two changed
  HTML files to the existing static root. Source, VPS, and HTTPS SHA-256 match
  for the homepage (`5eacc80599f65974a23734103891d36bb3f921fe1dbbda6f09eced8bedae8329`)
  and privacy policy (`de648167f5a0155384deda74b26e96f7a0952592ebee14fdbc878ba52fadedfe`).
  The publication contract and live Chrome proof pass at 390px and 1440px with
  zero failed resources or browser exceptions. Rollback:
  `/root/rollbacks/inboxisland-before-0.5.0-site-20261104T050955Z.tar.gz`
  (SHA-256 `422b3905d7d0248b9f8b54c3bd1a2ea74354472cbd435630f6ac0bf68f3f82cd`).

## 2026-11-02 — Mailreef OAuth publication pages

- Added a public Mailreef homepage, privacy policy, and terms under
  `/mailreef/` so the private External OAuth app can move from Testing to
  Production without weekly refresh-token expiry.
- Documented the exact read-only Gmail scope, local credential isolation,
  bounded broker and screening path, configured AI-provider processing,
  Limited Use posture, revocation/deletion controls, and non-authorizing output.
- Added a deterministic publication-contract test. All existing static checks
  pass. Committed source was deployed to the existing `jpop.cloud` static root
  without a DNS, Caddy, or service change; all three routes return HTTPS 200,
  source/VPS hashes match, and managed Chrome phone-width proof reports zero
  page errors.

## 2026-10-13 — Nick & Morty homage

### Homepage discovery route (2026-10-15)

- Added a direct **Get Schwifty ↗** route to the `jpop.cloud` primary
  navigation while preserving the existing full-width portal door and command
  palette entry.
- Merged source PR #22 as `4a6251a` and deployed the exact merged homepage.
  Source, VPS, and public SHA-256 match
  `8deaf1975126d056925db3d5b7419a216d4286d68144988b3fdb0b13f12658c8`.
  Public browser proof passes at 320/390/768/1440px with the link visible in
  desktop navigation and the accessible phone menu. Rollback:
  `/root/rollbacks/jpop-before-schwifty-nav-20261015T180017Z.tar.gz`
  (SHA-256
  `590067fdc028c9f0e6f47ed1e9f358c6f1bdee438e0a5ac9dc64bed482ef21ed`).

### Mobile title and gutter polish (2026-10-15)

- Reviewed the live 390px geometry after JPop flagged the hero as undersized
  and too close to the phone edges. The prior title occupied about 65% of its
  text column behind 14px gutters.
- Raised the Portal Mutation title to a 79.95px rendered size at 390px, loosened
  its two-line rhythm and bottom spacing, and gave the mobile hero exact 20px
  side gutters. The longest title line now occupies 80.9% of the text column.
- Merged source PR #20 as `a79f1b5`, deployed the exact merged HTML/CSS behind a
  timestamped rollback, and matched source/VPS/public SHA-256. Production
  browser proof passes at 320/390/768/1440px with no overflow, browser
  exceptions, failed resources, or interaction regressions. Rollback:
  `/root/rollbacks/jpop-before-schwifty-mobile-title-polish-20261015T162924Z.tar.gz`
  (SHA-256
  `0050edf929c3bad87d99e4142c41b9b65a3f1ae2b5588d9793550f00c67d03e3`).

### Interdimensional Cable discovery cue (2026-10-14)

- Implemented Claude Foreman's focused UI/UX recommendation: a visible
  “Tap any character to explore” hint, a restrained Nick glow after three
  seconds, permanent dismissal after the first hover/focus/tap, and a still
  reduced-motion path.
- Merged source PR #18 as `fc91be5` and deployed the exact merged HTML/CSS/JS.
  Source, VPS, and public hashes match; browser proof passes at
  320/390/768/1440px with the discovery lifecycle, touch targets, menu, dossier,
  workflow controls, overflow, exceptions, and failed resources covered.
  Rollback:
  `/root/rollbacks/jpop-before-schwifty-cable-discovery-20261015T061453Z.tar.gz`
  (SHA-256
  `ae27f7fee7cb0b8ba7268764b8d6b4e928ef0e540ed1167527b552102903e99c`).

### Portal Mutation scale correction (2026-10-14)

- Enlarged the approved Creepster hero title after live review showed that its
  lower visual mass made the initial sizing feel timid. The corrected title
  occupies about 80% of its desktop copy column and gains roughly 38% more
  scale at the 390px phone width without changing the font, treatment, or
  surrounding layout.
- Merged source PR #16 as `1e6d06d` and deployed only the exact merged CSS.
  Source, VPS, and public SHA-256 match
  `3944dbf9282365bb4f282025ecb49c3d0d00f57e7086166e5f086fb0116f5b22`.
  Public browser proof passes at 320/390/768/1440px with zero overflow,
  exceptions, or failed resources. Rollback:
  `/root/rollbacks/jpop-before-schwifty-title-scale-20261015T052713Z.tar.gz`
  (SHA-256
  `a50c2668ea0ae8d43ab49075def1da54a40ceaff748adc560809d7a60468ff8f`).

### Portal Mutation title pass (2026-10-14)

- Replaced the compressed Bricolage/outline hero treatment with the approved
  **Portal Mutation** direction: Creepster lettering, toxic portal-green fill,
  purple dimensional shadow, and restrained glow. Body and interface typography
  remain unchanged.
- Added deterministic font-selection coverage and responsive title sizing.
  Local and public browser proof passes at 320/390/768/1440px with zero
  overflow, exceptions, or failed resources.
- Merged source PR #14 as `25fdf15` and deployed only the changed homage HTML
  and CSS. Both production hashes match merged source. Rollback:
  `/root/rollbacks/jpop-before-schwifty-portal-mutation-20261015T052003Z.tar.gz`
  (SHA-256
  `82f355301b9c6714a4e5261d6ad1c8613da08fbbfa0246df17eb41611c1716c0`).

### Canonical Get Schwifty spelling correction (2026-10-14)

- Corrected the public title, homepage/search copy, canonical URL, metadata,
  sitemap, CSS class naming, test expectations, and both share-card assets from
  **Get Shwifty** to the canon spelling **Get Schwifty**.
- Merged source PR #12 as `c29f0f0`, deployed the seven exact-hash runtime
  files, and moved the canonical host to `https://schwifty.jpop.cloud/`.
  `shwifty.jpop.cloud`, `/nick-and-morty/`, and the old share-card paths now
  redirect permanently to corrected canonical locations.
- Public browser proof passes at 320/390/768/1440px with zero overflow,
  exceptions, or failed resources. Preserved rollback archive
  `/root/rollbacks/jpop-before-get-schwifty-spelling-20261015T035034Z.tar.gz`
  (SHA-256
  `2baccfb203bfe653eaa753be96c298ca4bc31d4b63ab381e33916d9b808f502a`)
  plus the prior assets under
  `/root/rollbacks/retired-shwifty-spelling-20261015T035034Z/`.

### Get Shwifty canonical portal pass

- Prepared `https://shwifty.jpop.cloud/` as the canonical URL and retitled the
  experience **Get Shwifty**, while keeping the existing source route available
  for a permanent production redirect.
- Built a code-native show-faithful portal from an irregular luminous lime rim,
  yellow-green vortex core, moving whorls, flecks, spatter, and reduced-motion
  fallback. Carried the portal through the cast map, closing ensemble art,
  homepage workshop door, and 1200×630 share card.
- Preserved all eight character channels, five workflow traces, explicit Nick
  credit, and privacy boundary. Local deterministic and browser checks pass at
  320, 390, 768, and 1440px with zero overflow, exceptions, or failed assets.
- Merged source PR #9 as `093d652` and the canonical-host return-link repair in
  PR #10 as `73ffc7a`. Added the `shwifty.jpop.cloud` Caddy route, permanently
  redirected the legacy page route, and used the existing wildcard DNS without
  a provider change. All eight runtime hashes match source; public browser proof
  passes at 320/390/768/1440px. Rollback:
  `/root/rollbacks/jpop-before-get-shwifty-20261014T020813Z.tar.gz` (SHA-256
  `d0ff4dd5b765090323974ddf659884052b5548353c268ecc2713bd7b8d574815`).

### Character-likeness pass

- Replaced the generic sci-fi stand-ins with immediately recognizable Rick,
  Morty, Summer, Beth, Jerry, Mr. Meeseeks, Birdperson, and Citadel designs in
  an original rendered treatment, preserving the existing 4×2 sprite geometry.
- Published a 234KB transparent AVIF atlas and matching 1200×630 social card,
  bumped the page asset cache key, and retired the obsolete v1 images to
  recoverable VPS storage.
- Merged source PR #7 as `81fc025`, preserved rollback archive
  `/root/rollbacks/jpop-before-nm-likeness-20261014T002755Z.tar.gz` (SHA-256
  `48d8e730620acf590f80bf1b42e40d72a58f2ca8f4e338c0c4f46820ed4c64ec`),
  and matched all five production hashes to source without changing Caddy or
  DNS. Public proof passed again at 320, 390, 768, and 1440px.

### Interactive ensemble pass

- Rebuilt the hero around an Interdimensional Cable system map with all eight
  credited entities visible at once, hover/focus/tap dossiers, direct casefile
  links, and Build/Test/Guard/Recover/Review workflow traces.
- Replaced the typographic placeholders with an original eight-character
  retro-future portrait atlas and matching social card while preserving the
  explicit fan-homage and Nick-ownership boundaries.
- Added a semantic relationship-map fallback, 44px interaction targets,
  reduced-motion handling, a sub-500KB published atlas, and exact browser proof
  at 320, 390, 768, and 1440px with no overflow, exceptions, or failed assets.
- Merged source PR #5 as `876e0e4`, preserved rollback archive
  `/root/rollbacks/jpop-before-nm-cable-20261013T200007Z.tar.gz` (SHA-256
  `4d26020bc7bce2768b483bbf7079f5a02607f8f7b31896f404323a8930c88c24`),
  and deployed the six exact-hash runtime files with normalized
  `caddy:caddy` / `0644` ownership and modes. Public 320/390/768/1440px proof
  passed again without changing Caddy or DNS.

- Added a dedicated `/nick-and-morty/` page as an explicitly credited,
  independent homage to Nick's character-driven agent ecosystem.
- Covered Nick, Morty, Summer, Beth, Jerry, Mr. Meeseeks, Birdperson, and the
  Citadel while keeping private host, credential, and network details out.
- Added a responsive eighth homepage workshop door, command-palette result,
  sitemap entry, 1200×630 share card, reduced-motion support, no-JavaScript
  content fallback, and local/public browser checks.
- Merged PR #3 as `80ca121`, preserved rollback archive
  `/root/rollbacks/jpop-before-nick-morty-20261013T181542Z.tar.gz` (SHA-256
  `81f15acecf0d9c19a2ecc5d011720fe1a6e3d35ada0af63abf51951b655ded30`),
  and deployed nine exact-hash files without a Caddy change.
- Public proof passed at 390, 768, and 1440px with zero horizontal overflow,
  browser exceptions, or failed resources. The first asset request exposed an
  rsync-preserved `0700` directory; corrected it to `caddy:caddy` / `0755`,
  re-proved the new OG image plus existing assets, and documented the safer
  no-owner/no-group/no-perms deployment rule in the repo README.

## 2026-09-21 — Motion candidate promoted to production

- JPop approved the fully reviewed candidate for production.
- Merged PR #2 as canonical commit `8fa64d9` and deployed `index.html`,
  `styles.css`, and `site.js` to `/srv/websites/jpop.cloud`.
- Preserved rollback archive
  `home-before-motion-20260922-004839.tar.gz` before replacing production.
- Normalized deployed ownership/modes to `caddy:caddy` / `0644`; production
  hashes match merged source.
- Verified all filters, the Edge Tools Quick Look and focus return, progress-map
  state, zero overflow at 390/768/1280/1440px, and zero browser errors.
- Retired the now-redundant `/alive-motion-phase1/` route to recoverable VPS
  storage at `.retired/alive-motion-phase1-20260922-005148` after production
  proof; the canonical root remains the only current version.

## 2026-09-21 — Animated filters and workshop map

- Preserved commit `8bee6aa` as the exact rollback point JPop approved.
- Added animated Play, Travel, Tools, and Lab filtering without changing the
  seven-door content or direct-link/Quick Look behavior.
- Added accessible live result counts and removed filtered cards from keyboard
  navigation while hidden.
- Added a compact progress rail for Proudest, Workshop, and About on viewports
  wide enough to give it dedicated edge space; smaller screens keep the clean
  page without an overlay.
- Fixed the delegated FLIP transition during review, then verified every filter,
  progress state, Quick Look focus restoration, zero overflow at 390/768/1280/
  1440px, no browser errors, and the reduced-motion fallback.
- Published only to the noindex candidate route; production remains unchanged.

## 2026-09-21 — Motion and hierarchy refinement

- Preserved the hero-orbit composition while adding slow counter-rotation and
  restrained signal-dot breathing, with a static reduced-motion path.
- Removed Euro Summer from the workshop and command palette.
- Promoted Edge Tools to a featured wide door with stronger product/QA/ops copy
  and more expressive grid motion.
- Kept existing icon interactions and added a secondary `Live preview` hover,
  focus, and touch cue for the two preview-capable workshop doors.
- Rebalanced the seven-door desktop grid to avoid empty columns after removal.
- Published only to the noindex candidate route; production remains unchanged.
- Verified 390, 768, and 1280px layouts, zero page overflow, orbit animation,
  Edge Tools Quick Look, no browser errors, and reduced-motion coverage.

## 2026-09-21

- Rejected the first motion candidate because it replaced the production page's
  content architecture with an experiment that narrated its own changes.
- Rebuilt the candidate from the production homepage and preserved the visual
  GitHub crew, Proudest section, full eight-door workshop, About section, and
  existing navigation.
- Switched the flagship order to Sean first and Lobster Chat second.
- Added progressive-enhancement Quick Looks only to Sean, Lobster Chat, Claw
  Four, and Edge Tools. Links remain ordinary destinations without JavaScript;
  supported browsers upgrade them to semantic dialogs with View Transitions.
- Verified the candidate at 390px and 1440px, including dialog geometry,
  backdrop/button/Escape closing, focus restoration, zero page-level horizontal
  drift, reduced-motion rules, and absence of experiment/devlog copy.

## 2026-09-17

- Created the canonical project and first responsive single-page portfolio.
- Added selected work for Edge Tools, Lobster Chat, and the Sean/Clawdia agent system.
- Added privacy-specific Lobster Chat copy, product-method framing, background, credentials, and public evidence links.
- Kept unresolved LinkedIn and Clawdia showcase-repository URLs out of the live page rather than inventing destinations.
- Published `clawSean/jpop-cloud`, deployed committed static files to the VPS,
  replaced the old Sean redirect with a static Caddy route, and made `www` a
  permanent canonical redirect.
- Preserved a timestamped VPS rollback copy, validated and reloaded Caddy, then
  verified live HTTPS, content/assets, local/live hashes, desktop rendering, and
  true 390px mobile rendering without horizontal overflow.
- Ran a final Fable 5.1 review and tightened privacy wording, role framing,
  navigation labels, contrast, heading semantics, public evidence links, and
  mobile-menu keyboard behavior. Redeployed the reviewed version with a second
  rollback copy and repeated live hash/content/mobile proof.
- Ran a second bounded Fable 5.1 review for the friends, family, and employer
  audience. Accepted the faster two-line hero, earlier Edge context,
  plain-language privacy descriptions, clearer method navigation, and a less
  repetitive About section. Rejected unconfirmed contact links and unnecessary
  stock-style personalization.
- Rejected the warm-editorial portfolio direction after JPop correctly called it
  an application instead of an invitation. Researched adventurous independent
  portfolio and product sites, then rebuilt the page as a midnight workshop.
- Made Lobster Chat and Sean the two primary doors, added a visual GitHub crew
  rail, surfaced eight live hosted experiences, and added project filters plus
  an optional all-destinations palette.
- Used two bounded Fable 5.1 passes for creative direction and hostile review.
  Restored exact privacy boundaries, removed unsupported hype, corrected
  credentials, raised small type, fixed contrast and filter semantics, removed
  fragile scroll reveals, and replaced the beige-era favicon/social card.
- Deployed an obscure temporary preview, normalized Caddy ownership/modes, and
  verified desktop and iPhone rendering, zero horizontal overflow, lazy image
  loading, mobile menu state/scroll lock, filters, and palette results before
  allowing the redesign onto the root domain.
- Published the reviewed source, preserved a timestamped production rollback,
  deployed the root site, removed the retired beige social card, normalized
  ownership/modes, and matched production hashes to source. Root, assets, and
  canonical `www` redirect returned 200; production interactions passed again.
- Ran three independent Fable 5.1 mobile reviews covering art direction,
  product hierarchy, and copy. Applied their shared recommendations: faster
  hero pacing, visual-first flagship cards, clearer calls to action, tighter
  mobile spacing, shorter project doors, readable privacy details, unclipped
  filters, plainer About copy, touch feedback, and touch-safe command search.
- Preserved the requested top-of-page GitHub rail and visible privacy promises
  despite reviewer suggestions to move or collapse them. Deployed with rollback
  archive `mobile-polish-20260918T055436Z.tar.gz`, normalized `caddy:caddy / 0644`,
  matched source/production hashes, and re-proved mobile and desktop rendering,
  menu/scroll lock, filters, 13 palette destinations, zero scrollable horizontal
  drift, and public 200 responses.
- Built an isolated `alive` candidate rather than replacing the homepage. It adds
  a cached public-work pulse, a tappable project constellation, screenshot-backed
  quick-look drawers, and a stable same-origin comparison route. Both experiment
  routes are `noindex`; the mobile comparison intentionally opens each version
  full-screen instead of rendering unusably narrow paired frames.
- Published `/alive/` and `/compare/` without touching the root homepage. Normalized
  production ownership and modes, verified public `200` responses and source/live
  hashes, exercised the constellation and quick-look dialog, and reviewed desktop
  side-by-side plus iPhone layouts with no horizontal drift.
# 2026-09-21 — Consolidate oversized section gaps

- Replaced the desktop hero's unbounded full-viewport stage with a bounded responsive height while preserving its composition and orbit.
- Removed stacked bottom/top padding between the GitHub crew and Proudest sections.
- Left the already-compact mobile rhythm unchanged.
- Verified the live noindex candidate at desktop and 390px with zero horizontal overflow.
- Production remains untouched.

## Hero title alignment follow-up

- Removed vertical centering from the desktop hero so the kicker and title stay
  anchored directly beneath the fixed navigation on tall screens.
- Preserved the mobile hero override, orbit composition, and lower section rhythm.
# 2026-10-12 — Inbox Island product page

- Added a dedicated responsive product page and draft pilot privacy policy for
  `inboxisland.jpop.cloud`.
- Kept the page honest about the restricted `gmail.readonly` grant, local-only
  processing, no Inbox Island server, memory-only tokens, bounded sync, and
  pre-publication status. No source, release, or install link was invented.
- Verified both routes through a local static server. Arc headless screenshot
  mode did not complete, so visual browser proof remains pending.
- Published committed source `905961a` to `/srv/websites/inboxisland.jpop.cloud`,
  added the dedicated Caddy route, validated and reloaded Caddy, obtained TLS,
  and verified public HTTPS `200` plus exact source/live hashes for `/` and
  `/privacy/`. Existing sites were not modified.

## 2026-10-22 — Inbox Island publication readiness

- Replaced the draft privacy page with the effective October 22 policy covering
  handled Gmail fields, short-lived token use, local retention, Limited Use,
  Google revocation, support, and private vulnerability reporting.
- Linked the live public source and support repository from the product page,
  labeled 0.4.9 as a candidate, and kept Arc/Dia, real-mail, Store review, and
  restricted-scope verification claims explicitly pending.
- Added a static publication contract test for source links, scope/disclosure,
  retention, support/security channels, and draft-language removal.
- Deployed the exact committed product, privacy, and stylesheet bytes to the
  dedicated production root with normalized `caddy:caddy` ownership, `0755`
  directories, and `0644` files. All three public routes return HTTP 200 and
  their SHA-256 hashes match source.
- Re-ran the real Chrome production smoke at 390px and 1440px across the
  product and privacy routes; source/support links, disclosures, effective
  policy, responsive layout, resources, and exception checks pass. Preserved
  rollback `/root/rollbacks/inboxisland-before-publication-20261022T1430PDT.tar.gz`
  (SHA-256
  `85e5dfba9c16583a28c2a7632227d6df9b94dae4ce1c9b6682ea3f0e49def1d0`).

2026-11-07 · Sean · decision · Started a broad `media.jpop.cloud` library inside
the existing JPop workshop project, using a manifest-driven static site and a
separate VPS web root so songs, videos, images, and posters can be added without
a new backend · `DECISIONS.md`, `rollouts/2026-11-07-media-subdomain.md`, `STATUS.md`

2026-11-07 · Sean · change · Launched `media.jpop.cloud` with a manifest-driven multi-format library, two existing public visual pieces, native media viewing, filters, deep links, a 1200×630 share card, homepage discovery, upload instructions, exact source/deploy/public hashes, and public 320/390/768/1440px browser proof; merged PRs #24/#25, added a validated Caddy route, preserved both root/Caddy and homepage rollbacks, and left Caddy active · `media/`, `index.html`, `site.js`, `sitemap.xml`, `tests/media-*.mjs`, `/srv/websites/media.jpop.cloud`, `/etc/caddy/Caddyfile`

2026-11-07 · Sean · correction · Replaced the Media Room's two composite demo banners with eight independently shareable transparent PNGs, grouped them as the Get Schwifty Cast collection without merging the files, added per-asset sharing/downloads/deep links, documented the atomic upload contract, merged PR #27 as `b1594da`, deployed exact hashes behind rollback `/root/rollbacks/media-before-atomic-assets-20261108T010823Z.tar.gz`, and passed public Chrome proof at 320/390/768/1440px · `media/`, `README.md`, `tests/media-*.mjs`

2026-11-07 · Sean · change · Audited 1,047 generated media files totaling 907 MB, kept ClawPop as the full-resolution source of truth, and shipped a public-safe local-source publisher that produces a deterministic 18 MB VPS bundle instead of exposing the Mac directly. Expanded the live library to 32 atomic assets across six collections (songs, synthetic voice demos, videos, posters, and images), added AVIF/AAC derivatives, generated covers/posters, content-addressed caching, private-path denial, and bounded card animation; merged PRs #29/#30, matched the complete 51-file local/VPS tree, and passed public 320/390/768/1440px Chrome proof with native audio/video controls · `scripts/build-media-room.mjs`, `scripts/media-room-catalog.json`, `media/`, `tests/media-*.mjs`, `/srv/websites/media.jpop.cloud`

2026-11-12 · Sean · change · Added the nine FLUX.2 Klein 9B Industrial Afterimages as independent share/download/deep-link assets in the Media Room, merged PR #33, deployed the committed build to the VPS with rollback, matched source/VPS hashes, and passed public 320/390/768/1440px browser proof · `scripts/media-room-catalog.json`, `media/library.json`, `tests/media-check.mjs`, `/srv/websites/media.jpop.cloud`

2026-11-12 · Sean · change · Added Cut the Wire and The Glass Remembers to Original Songs, built 160 kbps AAC listening copies and generated covers, deployed the exact five changed public files with a rollback manifest, matched local/VPS/public hashes, and passed static plus live 320/390/768/1440px browser checks · `scripts/media-room-catalog.json`, `media/library.json`, `tests/media-check.mjs`, `/srv/websites/media.jpop.cloud`

2026-12-11 · Sean · correction · Removed hard-coded counts from the Media Room static fallback copy after a freshness audit found the pre-JavaScript status line and noscript note still saying 32 assets in 6 collections while the live manifest holds 43 in 7. Both strings are now count-free; the script-rendered count is unchanged. Merged PR #34 as `7fc8f83`, deployed the single `index.html` behind `/root/rollbacks/media-index-before-static-counts-20261211T213408Z.html`, matched source/VPS/public SHA-256 `4248fc03a43779f4216bcd7b714fbe4019e5bf400622efbb2090307c1f684a52`, and confirmed the rendered page reports 43 assets in 7 collections.
2026-12-12 · Sean · change · Added JPop/Joel's “The Bots Got the Jobs” to Original Songs as a playable, shareable Media Room item. Published source `7e435dd`, built 44-item bundle, passed static and local/public 320/390/768/1440px browser checks, deployed only manifest/MP3/cover with rollback `/root/rollbacks/media-bots-song-20261212/library.json`, and matched local/VPS/public SHA-256 for all three files. · `scripts/media-room-catalog.json`, `media/library.json`, `tests/media-check.mjs`, `/srv/websites/media.jpop.cloud`

2026-12-14 · Sean · change · Published seven OpenRouter-generated tracks in the Media Room as labeled Sean the Crustacean Sessions, including rough auditions and The Robot Got Laid Off Too. Merged source PR #35 (`56cc350`), deployed 14 new audio/cover files plus manifest with rollback `/root/rollbacks/media-openrouter-20261214T183624Z/library.json`, matched public/local hashes for all 15 files, and passed public browser smoke at 320/390/768/1440px. OpenRouter account credits API reported $20 total credits and $13.655109338 usage ($6.344890662 remaining) at check time; key-specific limit remaining was $4.36. · `scripts/media-room-catalog.json`, `media/library.json`, `/srv/websites/media.jpop.cloud`

2026-12-14 · Sean · change · Added “I Taught the Robot to Call In Sick” to Sean the Crustacean Sessions. Merged source PR #36 (`6b59880`), deployed the new MP3/cover and 52-item manifest, matched local/VPS/public hashes, and passed static plus local/public 320/390/768/1440px browser smoke. Rollback: `/root/rollbacks/media-robot-sick-20261214/library.json`. · `scripts/media-room-catalog.json`, `media/library.json`, `/srv/websites/media.jpop.cloud`
