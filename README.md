<p align="center">
  <img src="./assets/smoald-readme-banner.png" alt="SMOALD" width="100%" />
</p>

# SMOALD.com — Brand-House Hub

**🔗 Live:** [https://smoald.com](https://smoald.com) · also at [smoald.pages.dev](https://smoald.pages.dev)

The homepage of SMOALD — a single hub linking everything I build, learn, sell and live, founded and run by Joshua Kay.

## What It Does
- A parent homepage with two "doors": **SMOALD AI** (build) and **SMOALD Learn** (learn)
- A clean **red + gold theme** on white, with the SMOALD lightning-bolt logo
- A **hub-and-spoke map** showing every product under each hub — live vs. coming soon
- A page per mini-hub listing its spokes
- Serves my full developer portfolio in-house at `/ai/hire` (with a `/hire` shortcut)
- Live on **Cloudflare Pages** at the `smoald.com` domain

## Built With
- **HTML & CSS** — static, hand-built pages, no framework
- **One shared stylesheet + script** — every page is themed from a single `assets/style.css` (red + gold, switched per page via a `data-hub` attribute) with shared `assets/site.js` for behaviour
- **Cloudflare Pages** — hosting; chosen after a [250+ source hosting comparison](./prompts/choose-hosting-platform/) for allowing commercial use on its free tier
- **GitHub Actions** — deploys on every push to `main`: stages the public files from `.deployfilter`, ships them, then checks the live site is serving the new build *and* that nothing internal is reachable
- **Cloudflare Pages Functions** — the enquiry form's server side, in `functions/api/`
- **Stripe Payment Links + a verified download Function** — three licence tiers, Stripe as merchant of record, the zip delivered automatically once a session is paid
- **Cloudflare DNS** — the `smoald.com` custom domain
- **`/prompts` library + GitHub Actions** — documents and auto-tests the prompts that built the site

## Architecture
Static HTML pages sharing one stylesheet and one script; everything dynamic is a
Cloudflare Pages Function under `functions/api/`:

- `enquiry.js` — the contact form → Turnstile bot check + KV rate limit and
  blocklist → Claude Haiku (language detection + English translation) →
  Resend → email
- `download.js` — the theme download. Stripe Payment Link → `/templates-thanks`
  → `GET /api/download?session_id=…` → asks Stripe whether that Checkout Session
  is paid → streams the zip from the latest GitHub release of the private theme
  repo. The zip is never a public URL.

Deploys go through an **allowlist** (`.deployfilter`): nothing reaches smoald.com
unless named there. `docs/`, `scripts/` and `tests/` never ship, and CI fails the
build if any of them ever answer anything but 404.

Stripe products, prices and links for the theme are managed by
`scripts/stripe_theme_setup.py`, not by hand — it is idempotent, so a price change
is a re-run.

## How to Run It
1. Clone the repo
2. Open `index.html` in your browser — it's a static site, no build step
3. To deploy: **push to `main`** — `.github/workflows/deploy.yml` publishes to
   Cloudflare Pages and then checks smoald.com is really serving the new build.

   **Do not run `wrangler pages deploy .` from the repo root.** That publishes
   every working file — notes, scripts, this workflow — which is how a third
   party's email address once ended up live on the site. Stage it first, the
   way CI does. (The account id is needed because the Pages token cannot list
   accounts, and `wrangler login` refuses while `CLOUDFLARE_API_TOKEN` is set.)

   ```
   export CLOUDFLARE_ACCOUNT_ID=709dfa1ba244a9d4e780015aa4ea426c
   rsync -a --delete --prune-empty-dirs --filter='merge .deployfilter' ./ .deploy/
   wrangler pages deploy .deploy --project-name=smoald --branch=main
   ```

   `.deployfilter` is an allowlist: nothing reaches smoald.com unless it is
   named there, so a new internal folder is private by default.

   Note Pages strips `.html` and redirects, so `/services.html` serves at
   `/services` — keep canonicals, the sitemap and internal links on the clean
   form. And check a deploy by its **content**, never its status code: while the
   site was stale every path still returned 200.

## Testing
- `node --test` — eight cases for the download Function: every refusal (bad id,
  unconfigured, unknown session, unpaid, wrong product, release without a zip),
  HEAD never touching GitHub, and the streamed happy path. Stripe and GitHub are
  stubbed, so it runs offline in under a second. Kept in `tests/`, not
  `functions/`, because Pages would serve `/api/download.test` as a route.
- **CI deploy checks** — after every deploy: is the new build actually live, is
  anything internal reachable, did staging drop a load-bearing file.
- **Prompt evals** — `/prompts` has its own runner and workflow.
- Fifteen cases for the enquiry Function: English, translated, translation
  down, rate limit, bot refusals, honeypot, `[Spam?]` tagging, blocklist,
  KV outage, failed-send retry and the no-JavaScript post. Resend, Turnstile,
  Anthropic and KV are all faked, so it runs offline too.
- **Accessibility** — axe on the visible form (0 violations), colour contrast
  measured by hand, and the empty-form path tested in a browser.
- Ten browser tests for the form's own checking (`tests/enquiry-form.test.js`):
  jsdom builds the real contact and home pages and runs the real
  `assets/enquiry.js`, so an empty form, a bad email, clearing an error and a
  complete send are checked on both pages. jsdom is the repo's only package,
  and it is test tooling — `npm ci` before `node --test`; nothing ships.
- Not covered yet: the pages themselves. The live
  purchase path was proven once by hand with a real £39 order, refunded.

## Engineering Decisions
- **Allowlist, not denylist, for what ships.** The failure mode becomes a missing
  page instead of a leaked note. Learned the hard way.
- **Stripe as merchant of record, prices tax-inclusive.** Keeps VAT off a sole
  trader; the number on the page is the number charged.
- **Download from a GitHub release, verified per session,** rather than R2 or an
  emailed link. The release is versioned by the theme's own CHANGELOG, the repo
  stays private, and a buyer can come back to the same page for the file later.
- **Prices changed by script.** Stripe prices are immutable; the script adopts
  existing products, adds the new price, moves the default and archives the old
  link so a bookmarked £29 can't still be bought.
- **Spam protection fails open; suspected spam is labelled, not deleted.**
  Each defence switches itself off until its key exists, and a KV or
  translation outage lets the enquiry through. A sales pitch arrives tagged
  `[Spam?]` — losing one real customer costs more than filing ten pitches.
- **Check contrast by measuring it, not only with axe.** The form fades in,
  and axe skips anything still invisible — its first run reported no
  problems on a form it could not see.
- **Every failure path names an email address.** Unconfigured, unknown, unpaid,
  no zip — a buyer is never left with a blank page.

## My Journey
*In the order it happened — from first decision to live site.*

### 2026-06-08 — Designed the SMOALD brand architecture
Before writing any code, I settled the brand: a Virgin-style hub-and-spoke with one parent (SMOALD) over three mini-hubs — **AI, Learn, Store**. I merged six imagined divisions down to three and named the build hub "AI" (over Tech/Dev). **Key lesson:** build the founder brand that gets me hired *now*, not the full holding company — an org chart isn't traction.

### 2026-06-14 — Researched free hosting and chose Cloudflare
I ran a deep, 250+ source comparison of free hosting tiers against one lens — *which genuinely allow commercial use for free*. That ruled out Vercel's Hobby tier (commercial use banned) and GitHub Pages, and surfaced Render's expiring free database. **Decision:** Cloudflare — commercial use allowed, no expiry, unlimited static bandwidth. **Key lesson:** "free" almost always has an operational catch (sleeping, expiry, size caps), not a legal one.

### 2026-06-15 — Built & shipped the SMOALD.com brand hub
Turned the brand-architecture brief into a live, 4-page "brand house" on Cloudflare Pages with the `smoald.com` domain, then archived the prompts that built it with an eval harness. Built the hub, added the full hub-and-spoke model, wired in my portfolio at `/ai/hire`, renamed "Tech" → "AI", and connected the domain. **Key lesson:** Cloudflare Pages custom domains need DNS records the API won't auto-create, and a Pages-only token can't list accounts — plus I fixed a Windows UTF-8 crash in the eval runner.

### 2026-06-15 — Homepage redesign from a Figma design
I merged a Figma design I liked — a red/yellow/orange colour system and an interactive "Ecosystem" visual — into my existing homepage, keeping all my copy, founder framing and sub-pages intact. I built it as a preview first so the live site stayed safe, deployed the redesign, then swapped in my real logo (removing its background automatically with a small Python script). **Key lesson:** this site only goes live when I run the deploy command — a git push alone doesn't publish it.

### 2026-06-16 — Shipped the first Store product: SMOALD Living
SMOALD Living (my homeware storefront) went live, so I wired it into the hub and made the Store page tell the truth — its card is now a live link, the ecosystem panel and door counter show "1 live", and the old "coming soon" badge and title became "first product live". **Key lesson:** a product's status lives in more places than you'd think (a card, a panel, a counter, a badge, even the page title) — a launch only feels finished after a sweep across all of them.

### 2026-06-16 — Added a fourth hub: SMOALD Lifestyle (on an experiment branch)
I grew the brand house from three doors to four — a new green/teal **SMOALD Lifestyle** hub with two coming-soon spokes (SMOALD Travel and SMOALD Fitness & Wellness). I reshaped the homepage to match: a new door card, updated hero, and the interactive Ecosystem diagram redrawn from a triangle into a diamond — plus Lifestyle added to every nav and footer. I did it all on a `living-experiment` branch so the live site stayed safe. **Key lesson:** adding one hub ripples everywhere — a tri-colour system, a 3-spoke diagram and copy that said "three doors" all had to become four — so branching first let me restructure freely without touching smoald.com.

### 2026-06-23 — Rebranded to red + gold and went live (four doors)
I redesigned the whole site from the old dark theme to a clean white background with the SMOALD **red + gold** brand colours and my real lightning-bolt logo, then merged the four-door version (adding **SMOALD Lifestyle**) into `main` and deployed it live. Along the way I pulled all the repeated CSS/JS into one shared stylesheet, rebuilt the Store page around the live SMOALD Living product, and recoloured the Lifestyle hub from green to gold. **Key lesson:** a deep gold reads as orange when it fills a button — even a two-colour brand needs rules about *where* each colour goes; and one shared stylesheet turned the whole reskin into a handful of edits, not hundreds.

### 2026-06-23 — Polished the launch: LinkedIn link + branded README banner
After going live, I added my real LinkedIn link to the portfolio page (contact + footer) and redeployed, then gave this README a proper brand cover banner — the lightning bolt above the SMOALD wordmark on a white card. **Key lesson:** a transparent logo follows GitHub's light/dark theme, so I baked a white card into the image to keep it on the brand's white background; and upscaling a small PNG looks blurry, so I render the wordmark as *text* to keep it crisp at any size.

### 2026-09-11 — Turned the hub into a business that can be hired
The site stopped being a brand showcase and started selling: the homepage now leads with the offer, and `services`, `pricing`, `portfolio`, `about`, `contact` and `products` joined it alongside four legal pages. I built the enquiry form as a Cloudflare Pages Function on Resend — honeypot, length caps, HTML escaping, origin check — and proved it by watching a real email arrive. Then I automated deploys with GitHub Actions, which is how I discovered the live site had been two months out of date. **Key lesson:** a 200 status code proves nothing — every URL answered perfectly the whole time the site was stale — and "it goes live when someone remembers to run a command" is a bug in the process, not the code.

### 2026-09-12 — Made the design a product, and got listed where buyers look
I pulled the ThaiBridge design out into its own theme repo — 1,127 lines of CSS behind 33 colour tokens, a second colourway, five demo pages and a three-tier licence — so it became a product rather than one site's stylesheet. I settled a VAT question I'd raised twice (Stripe is merchant of record, so the fix was inclusive pricing, not switching tax off), fixed the honey farm's 21.6-second load down to 0.26s, and listed the business on Google Business Profile, Search Console and PeoplePerHour. **Key lesson:** check *which account* you're looking at before drawing conclusions — a whole confident line of reasoning turned out to be about the wrong Stripe account; and rebranding only really works if the translucent colours are derived from the tokens too, which is why 42 hardcoded `rgba()` values became `color-mix()`.

### 2026-09-12 — Put the theme on sale, and stopped the site publishing its own notes
The Classic & Modern theme became genuinely buyable — three Stripe Payment Links at £29 / £99 / £249, wired into `/products` only after loading each checkout to confirm it showed the right product at the right price. Then I found the deploy had been publishing the whole repo root, so my working notes — one of them carrying a friend's email address — were live at public URLs. I fixed it by staging the site into a clean folder before shipping, switched to an allowlist so a new internal folder is private by default, deleted nine old deployments that still served the address, and added a CI step that now fails the build if anything internal is reachable. **Key lesson:** a 200 status code is not evidence — the file was reported gone twice before it actually was, once because the fix silently did nothing and once because a delete loop reported success while deleting nothing. Only asking the live URL settled it.

### 2026-09-13 — Put the brand back on top of the business
The commercial rebuild had quietly dropped the thing the site was built around: the red/gold **SMOALD** wordmark and the four doors. I compared the live page with the June version in git, found the wordmark, door and acronym styles were all still in the stylesheet — only the homepage had stopped using them — and re-assembled the hero: wordmark first, then the web-development headline and CTAs, then the Build / Learn / Shop / Live pills and the four door cards. Gold now runs through the eyebrows, step numbers and live tags too, using a darker readable gold for small text because the brand gold fails contrast on white. Built on a branch, compared full-page screenshots against `main`, then fast-forward merged and confirmed smoald.com was serving it. **Key lesson:** "we removed too much" is usually a re-assembly job, not a rebuild — check git before writing anything new; and a brand colour that works as a 100px wordmark can be unreadable as 12px text, so decide *where* gold goes, not just *whether*.

### 2026-09-13 — The sale delivers itself
A buyer now gets the theme seconds after paying: Stripe sends them to a thank-you page whose download button is backed by a Pages Function that checks the session is paid and streams the zip from a private GitHub release. I repriced to £39 / £99 / £299 with an idempotent script that adopted the existing products, added the prices, and archived the old links — five live runs, five different failures, each now a line in the script. Proved it with a real £39 purchase, refunded. Also: a seventh PeoplePerHour offer, a site outline drawn after the fact from ThaiBridge's real routes, and the repo's first Function tests. **Key lesson:** an edit that "succeeded" three times had done nothing — the replace never matched and never asserted. Read the file back; green output is not the artefact.

### 2026-09-27 — The enquiry form stops spam and speaks every language
The form was getting a steady stream of spam, much of it in other languages, from the same sender using different addresses. It now has a Cloudflare Turnstile bot check, a per-IP rate limit and a blocklist in one small KV store (no database), and Claude Haiku translates non-English enquiries into English while keeping the original. Suspected sales pitches still arrive, tagged `[Spam?]`, and every defence fails open so a real customer is never turned away. **Key lesson:** asking "rate limit or spend limit?" found that an organisation-wide spend cap would have switched off the ThaiBridge tutor too, so limits belong on the workspace, not the account.

### 2026-09-27 — The enquiry form, checked for everyone who uses it
An accessibility check found four failures on the enquiry form. The worst: pressing Send with a field missing threw the visitor off the page onto a bare error, losing what they had typed. The form now stays put, names the missing fields and moves the cursor to the first, and its faint text, borders and privacy link meet WCAG AA contrast. **Key lesson:** axe's first run said "no problems" because the form hadn't faded in yet — a clean automated result on invisible content proves nothing.

## What's Next
- Add a CV PDF + LinkedIn link to the portfolio page
- Consider folding the standalone portfolio repo fully into this hub
- A Flask/Jinja edition of the Classic &amp; Modern theme

## Copyright

© 2026 Joshua Kay, trading as SMOALD. All rights reserved. The code is public to read, not to reuse. See [`LICENSE`](./LICENSE) for what is and isn't allowed.
