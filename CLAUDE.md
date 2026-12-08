# Swipeshop: project brief for Claude Code

Read this file and `AGENTS.md` before doing anything. `AGENTS.md` has Expo-specific rules (SDK 58 has breaking changes; check current docs and don't rely on memory).

## The product

A mobile shopping discovery app for iOS and Android. The user picks a category (furniture, clothing, bedding, collectibles, decor, footwear) and swipes through full-screen product cards pulled from many retailers. Right = keep, left = skip. The app learns their taste from swipes and keeps surfacing more relevant products. Kept items go to a list; tapping a product opens its detail page with a link to buy on the retailer's own site.

Think "Tinder for shopping", but it has to feel premium: minimal, modern, fast, with no clutter.

**Business model (later):** affiliate commission on outbound purchase clicks. That's why every buy link must eventually go through a server-side link rewriter. The app never stores affiliate secrets.

**Scale target:** thousands of products across many retailers at launch, built so it can grow well beyond that.

## Owner

Devin is the product owner, not an engineer. He runs the app on a Windows PC with Expo Go on his phone.
- Explain what you built in plain language, briefly. No jargon without a one-line explanation.
- When something needs him to act (install, sign up, paste a key), give exact steps for Windows / PowerShell.
- Push back if a request is a bad idea; say why and offer the better option.
- Ask before decisions that are expensive to reverse (auth providers, paid services, schema changes after real users exist).

## Tech stack (already set up; don't swap out)

- Expo SDK 58, React Native 0.88, TypeScript (strict), Expo Router (routes in `src/app/`)
- Reanimated 4 + Gesture Handler 3 for swiping (v3 API: `usePanGesture` + `GestureDetector`; shared values use `.get()` / `.set()`)
- Zustand + AsyncStorage for on-device state
- Supabase (Postgres + Auth + Edge Functions) as the backend
- Jest (`jest-expo`) for tests
- Always add packages with `npx expo install <pkg>`, never plain npm, so versions match the SDK.

## Architecture rules

```
src/
  app/              Screens only. Thin: compose hooks + components. No business logic.
  components/       Reusable, presentational UI. No data fetching.
  hooks/            Glue between data, store and recommender (e.g. useDeck).
  recommendation/   Pure TypeScript ranking engine. No React, no I/O. Must stay unit-tested.
  data/             ProductRepository interface + implementations (local now, Supabase in Phase 3).
  store/            Zustand stores. Record facts (swipes, saved ids); no ranking logic.
  domain/types.ts   Shared types. Must mirror the SQL schema.
  lib/              env, Supabase client, formatting helpers.
  theme/tokens.ts   All colors, type, spacing, radii. No raw hex values in components.
supabase/migrations/  SQL schema + row-level security.
```

1. **Screens never touch the catalog directly.** Everything goes through `ProductRepository`.
2. **The swipe log is the source of truth.** Taste profiles are recomputed from it.
3. **The recommender stays pure** so it can run in a Supabase Edge Function unchanged.
4. **Secrets:** only `EXPO_PUBLIC_SUPABASE_URL` and `EXPO_PUBLIC_SUPABASE_PUBLISHABLE_KEY` may be in the app. Service-role keys and retailer/affiliate credentials go in Edge Function secrets only. Never commit `.env`.
5. **Sample data stays obviously fake:** fictional retailers, `*.example.com` URLs. Never imitate a real store.

## Design direction ("The Pick", Forest & Butter; chosen by Devin, Nov 2026, replaces "D · Mix")

Cream pages (`#FBF7EC`), deep green-black text (`#1C2A22`), forest green (`#23412F`) for main buttons and the accent on text, icons and selected borders; butter (`#EBCB6B`) ONLY for picked / loved moments, always with dark text on it; slate (`#5D6A61`) for skip/pass (never red); a separate danger red (`#A8432F`) for errors and destructive actions. Full-screen photos sit on a dark "stage" (`#1C2A22`). Product cut-outs sit on clean white cards with a hairline border. Instrument Serif for names, prices and headings; DM Sans for everything else, with small spaced capitals for labels. No gradients, glows or sparkle icons; product photos are always the most colourful thing on screen. Symbol "the pick": two outlined cards + a tilted butter card (`BrandMark`). Sentence-case copy; buttons say exactly what they do. All values live in `src/theme/tokens.ts` (roles: action/onAction, accent, keep/onInk, skip, danger, card, stage, onPhoto/onPhotoMuted). Design board (claude.ai): https://claude.ai/artifact/FWVTNZhTpMd5SXQ7Wntk2m; proposal doc: https://claude.ai/artifact/PY7VUwXkmXmiSZhmvazjzh

## Current state: Phase 3 code is done; waiting on Devin's Supabase/Google/Apple setup and a two-phone test

**MVP scope (Devin's call): furniture only.** Rooms → product types:
- Bedroom: bed frames, nightstands, dressers
- Living room: sofas, accent chairs, coffee tables, TV stands, rugs
- Kitchen & dining: bar stools, dining tables, dining chairs

In code, "category" = room (`CATEGORY_IDS`) and "subcategory" = product type (`SUBCATEGORY_IDS`). Discover shows each room with a row of product types; the deck takes `/deck/<room>?type=<type>`. Product photos use the "showcase" fit (whole product visible over a blurred copy of itself) so store photos are never cropped. For you pill (Devin's Step 5 Option A, Nov 2026): `cardBadge` (`src/recommendation/badge.ts`, pure, tested) gives each deck card a separate `badge` (the engine's `forYou` field is untouched). "Still learning your style" (quiet outline pill) only while `tasteStage` is learning (<10 swipes, <3 keeps, no rooms); exploration cards get no pill (MVP); otherwise "For you · a, b" names a style/material/colour only if it lifts the card by the engine's own reason threshold (read-only, same maths as rank.ts), is a clear like by the Your taste bar (`CLEAR_LIKE` shared from summary.ts; never muted, "Show me more" counts), and the listing supports it (`listingSupports`: accents folded; woods need "solid"/"made of"/"oak wood"; finish names, "-look"/"effect"/"finish", faux/PU/PE/engineered, negations and colours of handles/hardware don't count). Max 2 labels within 22 chars, labels ≤16. Never brand, store or price. Screen readers hear the same ("Picked for you: a and b" / "Still learning your style"), nothing when there's no pill; the pill's space is always reserved. With today's catalog this is rare (finish names dominate): 3 of 40 cards for an oak/black shopper. Swipe controls (Devin's Step 4 Option A, Nov 2026): `DeckActionButton` (deck only; `GlassIconButton` elsewhere unchanged): same circles, sizes and positions (Skip/Keep 66, Undo 46, +6 slop); captions in `onPhotoMuted` (was 2.1:1, now ~9:1); Skip/Undo get `controlFill` + ring (`controlRing` / `controlRingSoft`), icons 36% of the button; Keep solid butter with no glow; unavailable Undo = outline only (`controlRingOff`), icon and caption `controlOff`, disabled for screen readers. Press: spring to 0.92 and back on the UI thread, action still fires on release; reduce motion = brief dim, no spring. Haptics unchanged (one per action). The deck container is `stage` so the card underneath (drawn at 95%) never shows cream at the edges while dragging. Swipe-deck layout (Devin's Step 3 Option A, Nov 2026): `deckLayout` (`src/lib/deckLayout.ts`, tested) works out where the photo, details and buttons sit from screen height, safe areas, tab bar and text size; the details get exactly the room they need (`infoHeight`: pill + two-line name + price row, 140 pt at default text) instead of a fixed 190 pt; photo starts 4 pt under the header (never under it), 20 pt gap to the details, 24 pt to the buttons; buttons unchanged (66 pt, caption height grows with text). If the photo would drop under 220 pt (small phone + large text) only the gaps tighten (12/16 pt). Same for every card, so nothing moves between cards. Measured photo: 230 / 350 / 398 pt on 375×667 / 393×852 / 430×932 (was 187 / 307 / 387). Swipe-card details (Devin's Option A, Nov 2026): name first in `cardTitle` (serif 24/28, two lines max with "…", always reserves two lines, sits on the price), then one row: price `cardPrice` (serif 22) · store name (`retailerName`, eyebrow caps, muted); the old 52 pt `price` treatment is gone from the card (still used elsewhere). Full title stays on the product page and in the card's spoken label; no title rewriting. The swipe card (For you + room decks) uses the "studio" fit instead (Devin's Option C, Nov 2026): a square card on the plain forest stage, filled with the photo's own edge colour; cut-outs measured by the nightly import (`products.image_meta`, `src/feeds/photoMeta.ts`, runner `photos.node.ts` with `sharp` installed only in the GitHub job) are drawn larger with 9% breathing room (`placePhoto` in `src/lib/photoLayout.ts`, max 2.5×, never smaller than whole). Room/lifestyle photos, unmeasured photos, edge-touching or tiny finds, and photos whose loaded shape doesn't match the measurement are always shown whole. The app falls back to the old columns if the image_meta migration hasn't been run. Measured on 172 real products: 66 cut-outs, 106 room photos, 0 failures, 7 s; typical gain +2–16% (sofas least: retailers already frame them tightly side to side).

Phase 1:
- Discover screen: category tiles with remaining-item counts, plus search
- Swipe deck: drag and button swipes, Keep/Skip stamps, photo tapping, undo, haptics
- Recommender: content-based (style tags, material, color, brand, retailer, price band), skips weighted 0.6×, recency decay, 15% exploration, cold start until 3 keeps, taste carries across categories, re-ranks after every swipe behind the two visible cards, "Matches your taste for…" reasons
- Kept list, product detail with outbound buy link
- Supabase schema with RLS (not yet connected)
- Fictional sample catalog: 176 furniture products, 16 per type (generator can make 10k+ for load testing)

Phase 2:
- Named wishlists: Lists row on Kept, Select → Copy/Move to list, list screen (rename, delete, remove items), Add to list on product page. Rules in `src/domain/wishlists.ts`; migration `20261101000000_wishlists.sql`
- Search filters: category, store, price presets + min/max, live result count, removable chips (`src/domain/filters.ts`)
- First-launch taste picker (`/welcome`): 3–5 styles seed the taste profile as virtual keeps older than any real swipe
- Offline strip (expo-network), offline-aware Buy now, root ErrorBoundary, not-found screen
- Accessibility: reduce-motion support, card Keep/Skip screen-reader actions and swipe announcements, sheet Close buttons, 44pt+ tap targets, capped display-text scaling, WCAG contrast test
- Checks passing: typecheck, lint, 53 unit tests
- Sample photos are random placeholders from picsum.photos until real feeds arrive (Phase 4)

Phase 3 (accounts and sync; sign-in options chosen by Devin: Apple + Google only):
- Sign-in through Supabase with the secure browser sheet (PKCE), works in Expo Go (`src/lib/auth.ts`); account is optional
- `SupabaseProductRepository` (used automatically when `.env` is set) and `SupabaseSyncRemote`
- Sync engine (`src/sync/`): persistent outbox, first sign-in merges local history, pull-after-push, rejected changes dropped; tested with a simulated server and two simulated phones
- Account screen: sign in, sync status, Sync now, Sign out (clears the phone), Delete account (`delete_my_account()` database function)
- `npm run seed` writes `supabase/seed.sql` and `supabase/setup.sql` (all migrations + seed in one paste); both tested on a throwaway Postgres
- Setup steps for Devin: `docs/SETUP-ACCOUNTS.md`
- Not yet verified: against a live Supabase project, real Apple/Google sign-in, on two real phones
- Checks passing: typecheck, lint, 65 unit tests

Recommender v2 (personalization upgrade):
- Per-shopper Bayesian logistic regression (`src/recommendation/model.ts`): learns which features explain keeps and skips, with uncertainty; long-term + right-now taste; learned price ceiling per product type
- Learns from more than swipes (`signals.ts`, stored in `src/store/signalStore.ts`, on-device only for now): Buy now ×3, list add ×2, detail open, photo browsing, un-keeping, fast vs slow skips
- Ranking (`rank.ts`): Thompson-sampling exploration, a "probe" card every 7th slot, variety between neighbours, budget and confident-dislike push-down, coverage-based first cards
- Occasional questions (`questions.ts`): engine code kept for the benchmark, but REMOVED from the app (Devin's call). The benchmark showed no gain (keep rate 70% vs 71% without) and it covered the photo. Steering taste happens on purpose in Your taste (more / less / forget)
- Simulated-shopper benchmark: `npm run engine-report` (v1 vs v2). v1 (`engine.ts`) is kept as the baseline and for the sync tests
- Checks passing: typecheck, lint, 125 unit tests

Onboarding (rebuilt Nov 2026, Devin's choices: welcome "2a", Forest & Butter, budget out of onboarding):
- `/intro` = Welcome: still, editorial ("Find your kind of beautiful."), style-name cards with a butter "Yours · Still to be found", trust line, Discover my style / Skip (skip → straight to For you, unpersonalized)
- `/taste-intro` (Devin's design, between welcome and rooms): "FIRST, A LITTLE ABOUT YOUR TASTE / Every great find starts with your taste.", three overlapping room photos with a one-time demo (nudge left + ✕, back, nudge right + butter heart; still with heart under reduce motion), steps See 8 rooms · Swipe right or left · See your style, "Let's find my style", "8 quick picks · About 30 seconds"
- `/rooms`: "Is this your kind of space?" (first room also shows "Swipe right if you love it, left if it's not you") 8 rooms on a dark stage, swipe or Not for me / Undo / Love it (`RoomSwipeCard`, same physics as product cards), progress ticks, style name shown after each answer, Skip after 4 (fewer than 4 answers → no reveal). Answers saved as they happen (`roomAnswers` in preferencesStore, on-device for now) so it resumes
- Rooms use Devin's 8 chosen photos (`assets/rooms/*.webp`, version 2) with attributes written from what each photo shows in `src/data/rooms.ts`. To swap a photo: image + attributes + raise `version`. Licence/source records for each photo still to be confirmed by Devin before launch. `assets/styles` (old AI photos) still feeds the style cards on the Your taste screen
- Scoring `src/recommendation/rooms.ts` (pure, tested): Love +weight, Pass −0.5×weight; seeds the model (`seedFeatures` in `buildTasteModel`) as capped (±0.8 lean, ≤1.5 keeps of evidence), fading starting guesses for style/colour/material; wood tone and shape are reveal-only (products don't carry them yet). Loved rooms' styles also saved as `stylePicks` (so they sync)
- Simulated shoppers: first-20-card keep rate 53% with rooms vs 41% without (with the real photos' attributes; test guards rooms > none)
- `/taste-reveal`: "Your taste is taking shape." loved rooms + up to 3 traits (one per kind, each needs 2 loved rooms agreeing) + at most one "Less your thing"; honest copy; Find my furniture (Done when redoing from Profile) / Redo. Arriving from the last room (`?settle=1`, no screen transition) it "settles" in ~1 s: starts on the dark stage with the loved rooms gathering into a logo-like stack (0.3 s), the stage fades to cream while they slide into their row (0.38 s, positions from `measureInWindow`), then headline/traits/buttons fade in; tap skips; reduce motion skips it
- `/setup/room` = "What are you shopping for right now?" (last question): four hand-drawn line pieces on paper tints (`RoomDrawing`, react-native-svg; tints `paperOat/Sage/Clay/Stone`), whole card tappable, quick 0.97 press, chosen card gets a butter outline + check, then "Start discovering" fades into a pinned slot ("Pick one to begin" holds its place) → For you on that room. Skip top-right. First visit (Devin's Step 6, Nov 2026): no introduction for shoppers who did the rooms (the old "Picked for your taste" `TasteNote` panel is gone). Shoppers who skipped the rooms see, on their first card only, the quiet pill saying "Swipe right to keep · left to skip" ("Swipe or tap to choose" when the long one wouldn't fit at large text; `firstActionHintText`, measured 5.3 pt/char + 8%). Rule `shouldShowFirstActionHint` (`src/lib/firstActionHint.ts`): no room answers, no product swipes, and `firstActionDone` (preferencesStore, set in useDeck when the first Keep/Skip goes through, cleared by Profile → Reset) is false, so Undo, restarts and room switches never bring it back and existing shoppers never see it. Visual only: screen readers keep the card's own Keep/Skip actions and hint, and the hidden badge isn't spoken while the hint shows. Budget no longer asked in onboarding (Profile → Budget; the engine learns price anyway). `/building` and the old 3×3 style picker are gone
- Profile → "Your rooms" re-runs the rooms (`/rooms?redo=1`)
- Checks passing: typecheck, lint, 216 unit tests

Navigation (custom CureAvo tab bar, `src/components/TabBar.tsx`):
- Tabs in `src/app/(tabs)/`: For you (`index`) · Discover · Kept · Profile. Each tab keeps its place; haptic on switch
- For you: one deck across every room (`useDeck()` with no room) plus room chips, preselected from the onboarding room. Onboarding now lands here. The first-launch redirect lives here
- Room decks (`/deck/<room>`), product pages, setup and account open full screen above the tabs (no tab bar). Shared deck UI: `src/components/DeckView.tsx`
- Kept tab badge: pieces kept since the tab was last opened (`keptSeenAt`)
- Profile: styles (`/welcome`), shopping-for room and budget (`/setup/room?edit=1`, `/setup/budget?edit=1`), account, privacy/disclosure/contact links, reset
- Checks passing: typecheck, lint, 133 unit tests

Swipe feel (Step 4):
- Drag shows an edge glow (champagne Keep / rose Skip) with a heart or ✕ mark; no text stamps
- Tilt follows where you grab (top vs bottom half); flings leave at their own speed and angle
- Skip/Keep buttons grow and the other dims while dragging (`drag` shared value from `SwipeDeck`)
- Swipe up opens the product page; Undo flies the card back in from the side it left
- Keep sends a small heart to the Kept tab (or the Kept button in room decks), which bounces (`KeepFlight`, `Pulse`)

Product page (Step 5):
- Full-screen photo with a details sheet you pull up (the sheet is the scroll content; the photo drifts behind it). Sticky bar: price, Keep heart, Buy now
- "Why it's for you" (`whyForYou` / `formatWhy` in `src/recommendation/detail.ts`): what they like about it, plus "within your budget" once the budget is known. Hidden when there's nothing honest to say
- "More like this" (`similarProducts`): look-alikes from the same room, nudged by taste, max two per brand, skipped pieces left out. Data via `useProductInsights`
- Tap a photo → `/photos/[id]` viewer: pinch or double-tap zoom, pan when zoomed, swipe down to close (`ZoomableImage`)
- No dimensions or reviews yet: the sample catalog has none, and we don't invent them (real feeds in Phase 4)
- Checks passing: typecheck, lint, 140 unit tests

Kept and lists (Step 6):
- Kept: running total ("7 pieces · $7,223"), list cover cards (2×2 photo collage + New list card), room chips with counts, sort sheet (Newest / price both ways). Rules in `src/domain/board.ts`
- Long-press a piece (Kept or a list) for a menu: Add to list, Buy now, Remove. No × on tiles
- Removing shows "Removed … · Undo" (`UndoToast`, `useUndoToast`); un-keep only counts as a taste signal once it sticks
- List page: total, Share (phone share sheet with each piece's name, price, store and link via `outboundUrl`), Rename, Delete; clearer empty state
- `useBuyNow` hook for Buy now outside the product page
- Checks passing: typecheck, lint, 148 unit tests

Buying hand-off (Step 7):
- Every Buy now goes to `/handoff/[id]`: ~1.1 s "Taking you to <store>" moment (Cancel available), then the store opens in a browser sheet inside the app (`visitStore` in `src/hooks/useBuyNow.ts`, always via `outboundUrl`). Network is checked right before opening; offline shows a calm message with Try again
- Affiliate disclosure next to every Buy now (`COMMISSION_NOTE` in `src/lib/disclosure.ts`): product page bar and the hand-off screen
- Back from the store: "Did you buy it?" pill at the top (`PurchasePrompt`, root layout). Asked once per product, fades after 15 s. "Bought it" = strongest taste signal (`purchase`, weight 4), adds to Kept with a BOUGHT tag and a Bought filter chip; product page shows "You bought this on …"
- Purchases live on this phone only for now (`src/store/purchaseStore.ts`, rules in `src/domain/purchases.ts`); not synced yet
- Checks passing: typecheck, lint, 153 unit tests

Your taste (Step 8):
- `/taste`: headline ("Mid-century, walnut and olive"), styles as photo cards, materials and colours as chips, price band for their room's key piece, "Less your thing", Start fresh. Plain words, no scores
- `tasteSummary` (`src/recommendation/summary.ts`): names a trait only with a clear lean (±0.5) AND 2:1 agreeing evidence. Tuned on simulated shoppers: likes right 90–99%, dislikes ~85%; a test guards ≥85%. Stages: learning (<10 swipes) / shaping / confident
- Tap a trait: Show me more (`boosted`, prior +1.2), Show me less (muted), Forget this (drops evidence before that moment). Start fresh = `reset` feedback: nothing before it counts; Kept, lists and budget stay
- Find it: Profile → "What we've learned", and a one-time "Your taste is taking shape" pill in For you after 30 swipes (`tasteRevealSeen`)
- Checks passing: typecheck, lint, 164 unit tests

Coming back (Step 9):
- Visits tracked on the phone (`src/store/retentionStore.ts`, rules in `src/domain/retention.ts`, `useVisitTracking` in the root layout). No streaks or badges by design
- Welcome back: after a new day and 12+ hours away, a card on For you ("30+ pieces picked for you since Tuesday" + 3 photos), once per return
- "Your weekly 10" (`pickWeekly` in `src/recommendation/weekly.ts`): best expected matches, no confident dislikes, max 2 per type and brand; chosen once per Monday-starting week and fixed; `/weekly` deck (useDeck with `onlyIds`) and a finish screen. Starts after 10 swipes or style picks
- Weekly reminder: local notification only (works in Expo Go; server push needs a dev build). Offered only after 2 visit days + 5 keeps, via our own card first, then the phone's prompt; Mondays 9:00; tap opens `/weekly`. Profile → Notifications toggle. Web preview remembers the choice but schedules nothing (`src/lib/notifications.ts`)
- For you header is ONE control (`DeckSwitcher`): "FOR YOU · ALL ROOMS ⌄" opens a small menu with the rooms, then shortcuts (Your weekly 10, What we've learned). A champagne dot on the pill means something new inside. No chips or banners over the photo (Devin: "the whole app should feel seamless")
- Welcome back card fades on its own after 6 s; the reminder offer lives on the weekly finish screen and in Profile, not over the deck
- Honest copy: "picked for you", never "new arrivals" (catalog is static until Phase 4)
- `expo-notifications` installed (SDK 58 version, offline install); plugin in app.json
- Checks passing (Step 9): typecheck, lint, 173 unit tests

Usability test with AI testers (Devin's idea) and fixes:
- 4 personas (rushed first-timer, careful planner, returning shopper, screen-reader user) did 43 tasks through a logging remote control (scratchpad tooling, not in the repo). Sighted testers: 30/31 done, ~1.5× the shortest tap count. Screen-reader results after task 2 were unreliable (harness), so only code-confirmed a11y findings were used
- Fixed (Devin chose all): weekly 10 tile on Discover (`WeeklyTile`); descriptive menu pill label + escape to close; one-time "press and hold" tip on Kept (`holdTipSeen`); labelled sort chip; price-sorted boards read row by row (`MasonryGrid order="rows"`); "Add to list" vs "Move to list" explained; un-keep on product page → "Removed from Kept · Undo" (`UndoToast` now also does plain confirmations); "Show me less" confirmation; reminder row is a real switch (`ProfileRow toggle`); "Did you buy it?" moved above the bottom bar and closes instantly; budget: finer stops + tap to type any amount (`parseDollars`, `budgetFromDollars`, `nearestIndex`), Profile row says "for a sofa"; UNDO caption; zoom ✕ acts on touch-down; "Why it's for you" is plain text; card spoken label includes material, colour and "Picked for you: …"; card underneath hidden from iPhone screen readers (`accessibilityElementsHidden`)
- Next: a short test with ~5 real people
- Checks passing: typecheck, lint, 176 unit tests

Phase 4 started: product feed import (Devin chose: nightly automatic, keyword rules now / AI tagging later, broken items hidden + report):
- Engine `src/feeds/` (pure, relative imports, tested): CSV reader, Awin adapter (`awinRowToItem`, `AWIN_COLUMNS`), keyword sorting into our 11 types with out-of-scope rules (outdoor, kids, mattresses, rug pads…), colour/material/style reading, size grouping by parent id or name+colour (rugs show 5'×8'), basic checks, injected-probe health check (photo loads and isn't a tiny placeholder; store page still that product), per-feed cap with variety, report with skip reasons + examples
- Nightly job logic `supabase/functions/import-feeds/handler.ts` (tested with fakes); now run by GitHub Actions (see below). The Edge Function (index.ts = Deno + PostgREST via fetch, no deps) is kept as an alternative. Deploy the bundle `supabase/dashboard/import-feeds.ts` (`npm run bundle-import`, esbuild). Secrets: AWIN_API_KEY, IMPORT_FEEDS_SECRET (x-import-secret header). Empty/failed downloads change nothing; products not refreshed in a run are set inactive
- Migration `20261107000000_product_feeds.sql`: `feed_sources`, `import_runs`, `import_report` view (security_invoker); all server-only (verified anon gets permission denied). Verified on a throwaway Postgres 16 plus an end-to-end run of the bundled function
- `SupabaseProductRepository` now hides inactive products from decks/search (saved ones still open by id)
- Local check: `npm run import-feed -- feed.csv.gz [--check]` (real feeds go in `.feeds/`, git-ignored)
- First real feed (Super Area Rugs, Awin 88509 / fid 107031) is stale: all photo links 404 and product pages 404 or redirect to a collection, so the health check correctly imports 0. Devin to contact the advertiser
- Setup guide: `docs/PRODUCT-FEEDS.md`. Going live needs the Phase 3 Supabase setup first
- Checks passing: typecheck, lint, 195 unit tests

Phase 4: Google-format feeds and the first approved brands:
- Most Awin brands moved to the "Google" feed format (feed ids like F1067). `src/feeds/google.ts` reads it (auto-detected per row): Shopify variant names "Product - Option / Option" → product, colour (colour word, else the last non-size option) and size; prices "169.99 USD" with sale price; page-builder CSS stripped from descriptions (linear regex, tested on hostile input)
- Products group by product page + colour; product ids now come from the group (`stableId`, 64-bit FNV), so they don't change when a size sells out
- Sorting fixes from real data: Google's "Home & Garden" no longer counts as garden; sofa/console/end/side tables, bed/dining benches, sofa pads, file cabinets kept out of our types
- Brands (Devin's Awin account 3147062): Sicotas 110532/F1067, Tribesigns 92307/F230, Welax 108888/F1055 (Awin name "HONSIT FURNITURE CO., LIMITED", store welaxhome.com). Dry run of the combined feed: 8,888 rows → 1,936 products (Tribesigns 1,138, Sicotas 760, Welax 38); sampled health check 158/158 healthy (photos load, pages exist). Super Area Rugs still stale
- Nightly job: secret `AWIN_GOOGLE_FEED_URL` (the Create-a-Feed link; holds the key, so Supabase secrets only), downloaded once per run and split by advertiser_id; one cron job per brand, 20 min apart, via `public.start_feed_import(source)` (tested on Postgres with net/vault stand-ins; anon denied)
- First live run (Devin's Supabase) failed with "failed to write whole buffer": Awin's gzip is 23 gzip members glued together and Deno's DecompressionStream stops after one. Fixed with `node:zlib` gunzipSync (bundle keeps `node:*` external). Reproduced and verified in Deno 2.9 locally
- Shopify stores answer "429 too many requests" after ~47 quick page visits, so the health check now checks EVERY photo (image CDN has no limit) but only a spread-out sample of store pages (40 per store, rotating daily, one at a time with a 0.5 s pause; 429/503 = wait 15 s and retry, never "broken"). If most sampled pages are broken the feed is treated as out of date (all hidden). `report.pageCheck` records it
- Bundled job run in Deno against the real feed with a stand-in database: Welax 38 (33 s), Sicotas 760 (59 s), Tribesigns 1,131 (46 s); all sampled pages healthy
- Live Supabase so far: secrets set, function deployed with JWT verification off (verified: returns its own "Not allowed."), pg_net/pg_cron enabled, vault secret + `start_feed_import` created, 3 brands in feed_sources. Nightly cron.schedule lines never run
- Live run then hit 546 WORKER_RESOURCE_LIMIT. Free Edge Functions get ~2 s CPU / 256 MB; measured per store ~1.8 s CPU and 265–350 MB even after optimising (CSV reader rewritten: 3.8 s/1.2 GB → 0.15 s/120 MB, identical output to Python csv on all rows; lazy Google descriptions)
- DEVIN'S CALL: the nightly import runs on GitHub Actions instead (`.github/workflows/import-feeds.yml`, 08:17 UTC + Run workflow button with optional single store; `scripts/run-imports.ts` via `npx tsx`, no npm install). Repo secrets: SUPABASE_URL, SUPABASE_SECRET_KEY (sb_secret_… or legacy service_role; sent as apikey, and as Bearer only if it's a JWT), AWIN_GOOGLE_FEED_URL, optional AWIN_API_KEY. This is a deliberate exception to "service-role keys only in Edge Function secrets": GitHub Actions secrets are server-side too. Exits non-zero on any failed store (GitHub emails Devin)
- Real-world wiring shared by both runners: `supabase/functions/import-feeds/supabase.ts` (`makeDeps`, `probe`); the Edge Function stays as an unused alternative
- Verified: clean checkout with no node_modules, real feed, stand-in DB: all 3 stores, 1,929 products, 157 s, exit 0. New-style key header logic checked against the live project (publishable key accepted; feed_sources correctly denied)
- Checks passing: typecheck, lint, 207 unit tests

Step 7 audit fixes (Devin approves each separately; audit doc https://claude.ai/artifact/WaYvFN47eMR3taP4StECgD):
- P1-1 full catalog coverage (Nov 2026): decks no longer see only the first 1,000 products by id. `listCandidates` (ProductRepository) reads the cached light index of every active product, keeps the eligible ones (room, type, store, price, not swiped: `isEligible`), and loads a seeded, even sample of at most `CANDIDATE_POOL_SIZE` (1,000, what the engine ranked before) by id in batches of 150 (`src/lib/candidatePool.ts`). `complete: false` means more remain: useDeck fetches the next batch when 30 cards are left and shows loading (or an error with Try again), never "seen everything", until nothing eligible is left (`shouldRefill`, `deckStatusFor`). The weekly 10 draws from it too. `listProducts` pages by id so swiped products don't use up its limit; `getProducts` and the index read in batches/pages by id (no 1,000-row cut-off); any failed request fails the whole call. Ranking, learning, badges untouched. Tests: `src/data/__tests__/catalogCoverage.test.ts` (fake PostgREST with the 1,000-row cap, `src/data/__fixtures__`), `src/lib/__tests__/candidatePool.test.ts`
- Checks passing: typecheck, lint, 308 unit tests
- P1-2 saved products that stop being sold (Devin's Option C, Nov 2026): the database only returns active products, so a kept product the import switched off used to vanish from Kept. Now Kept and list pages split saved ids into the live grid and an "Unavailable on CureAvo" section below it (`UnavailableSection`: last-seen photo or a placeholder icon, name or "A piece you kept", store, honest price, Remove with Undo; no Buy now, no product page). Rules in `src/domain/availability.ts` (pure, tested); hook `useAvailability` (`src/hooks/useProductSnapshots.ts`) only decides "unavailable" from a lookup that succeeded (a failed one keeps the existing error + Try again) and leaves out items added since the lookup started. Snapshots (`src/store/productSnapshotStore.ts`, `cureavo.snapshots.v1`, on this phone only, never a purchase link): written at Keep in the deck and on the product page (`priceAtSave` tied to that save's `savedAt`, never overwritten for it), on Add to list and before a store visit (no save price), and refreshed by every successful Kept/list lookup (`lastKnownPrice`, `lastConfirmedAt`; written only when something changed or hourly). "$X when you kept it" only when the save price matches the shown saved item; otherwise "Last seen at $X"; nothing when unknown. Header: "6 available · $1,505.94 · 2 unavailable" (unchanged "6 pieces · $…" when none). Clean-up: one mark-and-sweep pass per app start after every store has loaded (`useSnapshotSweep` in the root layout); a snapshot nothing points at (Kept, any list, purchases) is marked and deleted only after 7 days unreferenced. Sign out / delete account (`clearLocalAccountData`) and Profile → Reset clear them; `claimFor(userId)` before each sync drops another account's snapshots; an `epoch` bumped on every clear makes late lookups from before a sign-out or reset write nothing. Removing an unavailable piece isn't a taste signal. Not synced: a second phone shows "A piece you kept" for pieces discontinued before it ever saw them (future: server-side snapshots). No migration, no RLS change
- Checks passing: typecheck, lint, 339 unit tests
- P2 Undo timing (Nov 2026): Undo pressed while a card was still flying out used to undo the PREVIOUS swipe, then the flying card still landed and the deck was rebuilt from a stale list (A's skip undone, B kept anyway, A gone from the deck; Undo at the landing frame could also do nothing). Now a swipe is still recorded when the exit animation lands, but: each exit is tracked (`SwipeCard` reports `onLeave` with a flight number, `SwipeDeck` keeps the pending one and only commits that exact flight); Undo first calls back a card that's still leaving (`SwipeDeck.cancelPending` → `SwipeCard.cancel`: the existing settle spring, nothing recorded, no haptic), otherwise undoes the newest committed swipe; commits are by product id (`takeCard`), Undo uses `undoTarget` / `restoreCard` (`src/lib/deckState.ts`, pure, tested); useDeck reads the deck and its history from refs (`cardsNow`, `historyNow`) so two actions in one frame see each other; one history (DeckView's duplicate is gone; `undo()` returns what came back for the fly-in). A leaving card ignores drags; Undo is enabled while the first card is leaving. Gestures, thresholds, animations, sizes unchanged. Verified with a fake-clock browser harness (scratchpad `undo/regress.js`, 22 checks: Undo at 25 moments 0–320 ms incl. the landing frames, drag/fling/buttons, Undo ×3, reduced motion, tab/room switch and hiding mid-flight). Same pattern still in onboarding rooms (`RoomSwipeCard`), not changed
- Checks passing: typecheck, lint, 349 unit tests

Discovery Engine V3 (plan: `docs/DISCOVERY_ENGINE_V3.md`; Devin approves each phase):
- Phase 1, learning-data integrity (Nov 2026). Fix 1, history for inactive products: the model reads product attributes from the catalog, which only returns active products, so swipes/signals on switched-off products silently dropped out (6 keeps → 0, back to cold start). Now `src/store/productFactsStore.ts` (`cureavo.productFacts.v1`, on the phone only, no names/photos/links) saves what the engine reads (room, type, store, brand, styles, material, colour, price, currency, `featureVersion` 1, `capturedAt`) when a swipe is recorded and whenever a taste lookup gets the product live (backfill; only ids in the swipe log/signals, only when something changed). `currentTasteModel` (`src/hooks/tasteModel.ts`), used by For you, Your taste, Weekly 10 and the product page, merges them via `withHistoricalFacts` (`src/recommendation/historicalFacts.ts`, pure): live records always win, facts fill only missing ids; deck candidates still come only from the live catalog. A model built from facts is `toEqual` the live one (tested), so V2 ranking is unchanged. Fix 2, signal reset: the swipe-store subscription that wiped all signals and Your taste answers whenever the swipe list became empty (Undo of the only swipe, a sync with no swipes) is gone; signals are cleared only explicitly. `src/store/localLearningData.ts` is the one lifecycle for on-phone learning data (signals, facts, P1-2 snapshots): `clearLocalLearningData` (sign-out/delete via `clearLocalAccountData`, Profile → Reset) and `claimLocalLearningData(userId)` before each sync (owner recorded on the snapshot store; another account's data is dropped). Facts are swept like snapshots (7-day grace) against the swipe log and signals; an `epoch` stops late lookups writing after a clear. Limits needing server-side event history later: products that went inactive before this shipped and were never seen live on that phone; a second phone (facts aren't synced); hard-deleted products cascade-delete the account's swipes (switch off, never delete)
- Checks passing: typecheck, lint, 377 unit tests
- Engine Lab, Milestone 0 (Nov 2026): offline, reproducible evaluation in `src/recommendation/lab/` (synthetic catalogs with a hidden truth V2 never sees: design families, 6-dim visual space with 3 untagged dims, variants, label noise; shoppers defined on that truth; production pipeline: eligibility, `sampleIds` batches, refill, pinned re-rank, useDeck seeds; policies v2 / random / content / oracle; bootstrap CIs, paired comparisons). `npm run engine-lab` (full, ~11 min), `-- --quick` (~35 s), `-- --perf`. Baseline: `docs/ENGINE_LAB_BASELINE.md`, `docs/engine-lab/v2-baseline.{json,md}`. Golden snapshot test pins V2 (fails on any ranking/learning change). Old `sim/simulate.ts` kept for its tests. Finding: production candidate/first-deck seeds have no shopper component, so every new shopper gets the same first deck
- Checks passing: typecheck, lint, 397 unit tests
- Visual Intelligence, Milestone 1 Stage 1 (Nov 2026; plan `docs/VISUAL_INTELLIGENCE_M1_PLAN.md`; Stage 2 NOT approved): evaluation infrastructure only. No image was opened or embedded, and no app, ranking, learning, sampling, UI, schema or affiliate code changed. Pure modules in `src/vision/`:
  - schema (versioned manifest, questions, answers, export, `validateExport`);
  - grouping (union-find over same photo address without query string, same image hash in Stage 2, same store page decoded from the Awin `ued` link without `?variant=`, and confirmed duplicates; whole groups split per type, 60% test target, `findLeaks`, `questionSplit`);
  - sampling (seeded 200: type quotas, ≤60% per store, ≥30% hard cases, 12 colour-variant + 6 same-photo partners);
  - manifest (canonical JSON + SHA-256, `checkManifest`);
  - agreement (majority/ambiguous, Fleiss κ, Krippendorff α);
  - metrics (triplet accuracy, Spearman, pooled P@5/nDCG@10 as lower/upper/condensed with judged@k and a low-coverage flag, "pooled recall" only, AP, dev-only thresholds, cross-store ratio);
  - pooling (equal depth for every system + random + same group, same split and type only);
  - calibration (times, κ/α, colour and photo traps, attention checks, `workload`);
  - evaluate (runner + test lock);
  - fixtures and fixtureArt (synthetic world; drawn SVG furniture practice pack).

  Commands:
  - `npm run vision:sample` (manifest `data/vision-eval/manifest.json` from the 9 Nov snapshot: 200 products, dev 76 / test 124, 0 leaks, hash d711082b…; `-- --verify`);
  - `vision:fixture-pack`;
  - `vision:calibration` (Stage 1.5: `--simulate` replaced by `--tool-check`);
  - `vision:evaluate -- --fixture` (whole pipeline on synthetic data). A test-split run needs `--reason` and dev thresholds, runs once per manifest + system, and is logged in `data/vision-eval/test-runs.json`.

  Other pieces:
  - Annotation tool: `tools/annotate/index.html` (one local file, no libraries, a security policy blocking all network except our data and cdn.shopify.com images, per-rater shuffle and left/right swap, confidence, timing, resume, JSON export).
  - Model pilot: `tools/vision-models/` (pinned Python CPU environment; `measure_models.py --self-test` passes here; `--measure` blocked here because huggingface.co and download.pytorch.org are not allowed; `--embed` refuses without `--approval-ref`).
  - Docs: `docs/vision/EVALUATION_METHOD.md` (method, provisional acceptance bars), `LABELING_PROTOCOL.md` (rater guide, calibration, workload), `IMAGE_PERMISSIONS.md` (approvals needed from Awin + Tribesigns 92307, Sicotas 110532, Welax 108888, with request text).
- Checks passing: typecheck, lint, 427 unit tests
- Visual Intelligence Stage 1.5 (Nov 2026; still no real image processed; Stage 2 NOT approved). Two kinds of similarity:
  - `LABELS_VERSION` 2: triplets and pairs carry `ask` ('structure' | 'aesthetic', usually both on one screen; structure first), and answers store one value per dimension.
    - Structure: silhouette, proportions, edges, legs/base, construction; ignores colour, finish and photo.
    - Overall look (`aesthetic`): structure plus colour, wood tone, finish, texture and visual weight; ignores only the photography.
    - Retrieval relevance is judged on overall look. The primary gate is overall-look accuracy; structure is the diagnostic.
  - Calibration analysis per dimension: shape vs colour, finish noticed, photography ignored, contrast-pair ordering, copy rate, one- vs two-question timing (`dualCost`).
  - `evaluate` reports per dimension plus a "divergent" set (people's two answers differ); the fixture shows the structure-only and colour-aware stand-ins crossing over. Test lock unchanged.
  - Calibration pack v2 (`makeCalibrationPack`, drawn SVG with matte/gloss/woodgrain finishes): 17 screens, 30 judgments, neutral ids c01…; `raterCopy` strips the key and strata.
  - Outputs: `tools/annotate/cureavo-calibration-v2.html` (one standalone file for raters) and `packs/calibration-v2.json` (with key, for analysis).
  - Instructions: `docs/vision/CALIBRATION_INSTRUCTIONS.md`. `npm run vision:calibration -- --labels <dir>`, or `--tool-check` (scripted sheets, never reported as results).
  - Read-only `npm run vision:audit`: the frozen manifest is valid and its grouping re-derives identically, but 3 same-store families span dev/test (a Stria coffee table listed twice on near-identical pages, caught only by `pageKey`; a Stria name collision; Cas TV cabinet 2-door vs 3-door). Manifest v2 with same-name (`productNameKey`) + near-identical-page (`pageKey`) rules is proposed, NOT created (dry run: same 200 products, 41 change side, 75/125, all three resolved): do it once in Stage 2 after the perceptual-hash check. Until then v1 must not be used for test scoring.
  - Thin types are catalog limits: dining chairs are 1 design in the whole catalog.
  - Model harness: all models pinned via `snapshot_download(revision)` + open_clip `local-dir:`; `--resolve-revisions` (metadata only), and `--measure` needs `--yes-download`; licences Apache-2.0/MIT. Weights not downloaded.
  - `IMAGE_PERMISSIONS.md` lists 4 separate permissions: P1 private annotation, P2 temporary copies, P3 embeddings, P4 retention.
- Checks passing: typecheck, lint, 432 unit tests
- Calibration round 1 (14 Nov 2026, pack calibration-v2-1, study lead + 2 outside raters, drawings only): every gate passed (structure κ 1.00, overall look κ 0.87; shape over colour, finish noticed and photography ignored all 100%; attention checks 100%). Colour drove the overall look about 37% of the time when shape and colour disagreed. Ratings α 0.71/0.60 (0.53/0.44 for the outside raters alone): reported, not gated. Two questions on one screen cost 1.44× one. FINAL 8 Dec (three independent raters; a repeat session excluded): structure κ 1.00, overall look κ 0.56, ratings α 0.60/0.32 (overall-look ratings not usable as a gate), all judgment gates pass; one attention screen answered "can't tell" (next pack adds an instruction line). Workload about 5 h per rater at the reduced plan, half of it attribute forms: trim the form before the real round. PRIVACY: the repo is public, so raw exports (codes, timestamps) are git-ignored in `data/vision-eval/labels/` and kept privately; only the de-identified `data/vision-eval/labels-summary/*.json` (`npm run vision:summarize`) is committed. Write-up: `docs/vision/CALIBRATION_RESULTS.md`
- Visual Intelligence Stage 2 (approved 14 Nov 2026; research pilot, no production use). Report: `docs/vision/STAGE2_REPORT.md`.
  - Retailer-image work PAUSED: Awin permission is verbal only (A1 in `IMAGE_PERMISSIONS.md`), the P1–P4 scope isn't itemised, and there is no advertiser permission yet. A written follow-up request is drafted.
  - Manifest v2 created (`data/vision-eval/manifest-v2.json`, hash d8ff09ff…, same 200 products, 75/125, 0 leaks; v1 kept). New rules `same-name-family` and `near-identical-page` are opt-in in `groupRelated`, so v1 reproduces byte for byte. `manifest-v2.corrections.json` lists 114 corrections (2 leaks fixed). Grouping record `imageHashCheck` / `crossRetailerReview` are 'not-run'; `testScoringBlockers` refuses test scoring until both are done (`--image-hash-checked` / `--cross-retailer-reviewed` need person-confirmed `--duplicates`).
  - Privacy: the repo is public. Raw calibration exports were removed from the tree (still in history at a729bf0 until Devin approves a rewrite or makes the repo private).
  - Baselines `src/vision/baselines.ts` (tags, colour-aware, text TF-IDF, random; `npm run vision:baselines`, vectors git-ignored). Dev sanity check: text prefers the same store 86% vs 76% chance.
  - Reduced workload: 150 pairs, attributes by 2 raters per product plus a third or "uncertain" (`src/vision/attributes.ts`).
  - Real-photo timing pack: `src/vision/pilotPack.ts`, `npm run vision:pilot-pack`; dev only, 512 px; the rater file needs `--release --approval-ref`.
  - Model harness: retrieval latency added. `tools/vision-models/fetch_images.py` (bounded fetch, provenance, dHash candidates, purge) is not run. Manual-only `.github/workflows/vision-benchmark.yml` is not started. Model hosts are still blocked in this session. No model run, no winner.
- Checks passing: typecheck, lint, 442 unit tests
- 16 Nov 2026:
  - Synthetic benchmark run once on GitHub Actions (no cost; drawings only): all 4 models pass the technical bar; revisions pinned in `tools/vision-models/models.lock.json`; results in `docs/vision/BENCHMARK_SYNTHETIC.md`. No quality winner.
  - Repo-private checklist: `docs/REPO_PRIVATE_CHECKLIST.md`. Short P1–P4 requests: `docs/vision/PERMISSION_REQUESTS.md`.
  - Read-only MVP launch audit: `docs/LAUNCH_READINESS.md`. P0s:
    - the Tribesigns import has failed nightly since 14 Nov (duplicate external_id 46641698341083);
    - no eas.json or build setup, and a missing build env silently falls back to the sample catalog;
    - never run on a real phone or against live Supabase;
    - live sign-in untested;
    - the privacy policy must be reachable and accurate;
    - room-photo licences unconfirmed.
    Also: the status bar is still "light" on cream screens (P1). Waiting for Devin's approval.

## Phase plan

Build **one phase at a time**. Within a phase, work in small steps and commit after each working step.

### Phase 2: Polish and core features (local only, no backend)
- Named wishlists: create, rename and delete lists; move or copy items from Kept
- Search filters: price range, retailer, category
- First-launch taste picker: user taps 3–5 style images to skip the cold start
- Empty, error and offline states on every screen
- Accessibility pass: screen reader labels, reduced-motion support, tap target sizes
- **Done when:** all of the above works in Expo Go, and tests cover wishlist logic and the taste picker's effect on ranking

### Phase 3: Supabase backend
- **Ask Devin first:** which sign-in options (recommended: Apple + Google only)
- Auth flow, plus a `SupabaseProductRepository` matching the existing interface
- Sync swipes and wishlists, with an offline queue that replays when back online
- Seed script that loads the sample catalog into Supabase
- Merge local history into the account on first sign-in
- **Done when:** a user can sign in on two devices and see the same kept items and taste

### Phase 4: Real retailer data
- Edge Function jobs that pull affiliate product feeds into `products`; dedupe across retailers
- Server-side affiliate link rewriting; image CDN/resizing
- Move ranking server-side once the catalog passes ~50k products (consider pgvector embeddings)
- **Done when:** at least one real affiliate feed is live with working tracked links

### Phase 5: Launch prep
- Analytics funnel: swipe → detail view → buy click
- EAS builds, app icons, splash screen, store listings, privacy policy
- TestFlight and Google Play internal testing

## Working rules for every step

1. Say what you're about to build in 1–2 sentences.
2. Build it.
3. Run `npm run check` (typecheck + tests) and `npx expo lint`. Fix everything before moving on.
4. Commit with a clear message.
5. Tell Devin in plain language: what changed, how to see it on his phone, and what's next.
6. Stop at the end of each phase and wait for his go-ahead before starting the next.

Never mark something done that you haven't run. If you can't verify something (e.g. on a real device), say so.
