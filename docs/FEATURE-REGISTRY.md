# Feature registry — behaviors that look accidental but aren't

Some behavior in this codebase is easy to mistake for a bug, a leftover,
or dead code — and "fixing" it would actually undo a deliberate decision.
This file exists so that doesn't happen again the way it did with the
"Open full tour" button (implemented, then appeared reverted on the live
site ~10 days later — root-caused in [`DEPLOYMENT.md`](./DEPLOYMENT.md#why-a-fix-can-look-reverted-when-the-code-is-fine),
tracked structurally in [`DESIGN-SYSTEM.md`](./DESIGN-SYSTEM.md#responsive--conditional-behavior-registry)).

**Before removing, "simplifying," or refactoring anything that looks
unnecessary — check this list first.** If you make a deliberate,
non-obvious decision that a future editor (human or agent) could plausibly
undo by accident, add a row here in the same commit.

## Marketing site

| Behavior | Where | Why it's deliberate | If you're "fixing" this, stop and check |
|---|---|---|---|
| "Open full tour" button hidden below 640px width | `app/globals.css` `.detail-tour-btn` media query | Misaligned with other buttons on mobile; new-tab navigation is confusing to return from on a phone. Desktop keeps it. | This is a **width** rule, not a device check — see `DESIGN-SYSTEM.md` for why that's intentional. Full detail row lives there. |
| Founder splat iframes mount only on desktop (≥821px) and only once scrolled near the viewport | `components/Founders.js` (`useIsDesktop`, `IntersectionObserver`) | Avoids starting two WebGL contexts on page load, and avoids them entirely on phones; mobile shows a still that links to the tour | Don't "simplify" to always-rendered iframes or drop the observer; keep the JS breakpoint in sync with the 820px CSS rule. The iframe target needs the PLAY `team_*` tours deployed. |
| Hero autoplay: no pause button, no hover-pause, keyboard-focus pause only; watchdog keeps it playing | `components/Hero.js` | Hover-pause made autoplay look broken (cursor nearly always over the hero); the watchdog/gesture retry covers browsers that refuse or stall `play()` | Don't re-add `onMouseEnter` pause or drop the `:focus-visible` check (a mouse-clicked dot would pause it again). Don't remove the watchdog interval as "redundant" with `onEnded` — it's what recovers refused/stalled clips |
| Project detail switches between "live tour" and "coming soon" purely based on whether `project.url` is set | `components/Detail.js`, `data/projects.js` | One field, two rendered states — no separate "status" enum | Don't add a redundant `status: 'comingSoon'` field; just omit/add `url` |
| Tour URLs in `data/` say `https://gospl.io/tours/...` but the production build embeds/links them root-relative | `components/tourUrl.js`, used by `Detail.js` and `Founders.js` | So beta.gospl.io shows beta's tours and gospl.io its own (PR #18); `next dev` and the GitHub Pages preview (no player) keep the absolute URL | Don't "fix" the mismatch by editing data URLs or dropping `tourUrl()` around new iframes/links; keep data URLs absolute per CLAUDE.md |
| Hero videos: 720p to phones, 1080p to desktop; files not in git | `components/Hero.js` (`SLIDES`, `MOBILE_MQ`) | Saves phone bandwidth; the clips are too large for the repo and are uploaded to `public/assets/HERO/` on the server by hand | Don't move the resolution choice into SSR'd markup — picking it in `useEffect` is what stops phones fetching 1080p. Keep the 820px breakpoint in sync with `globals.css` |
| Hero dots render the line PNGs at native 24×8, with no active-state width change | `app/globals.css`: `.hero-dot img` (component: `components/Hero.js`) | The dot images are pre-drawn at 24×8; the earlier 28px/40px stretch with a width transition blurred them (PR #21). The active slide is shown by the image itself, not by resizing | Don't re-add `width`/`transition` rules or a `.hero-dot.active img` width override to "make the active dot bigger" — check the dots stay crisp at 24×8 |
| Hero title spaces are text nodes between the `.word` spans, not inside them | `components/Hero.js` (`hero-title`) | A trailing space inside an `inline-block` span is dropped by browsers, which ran the words together (PR #22) | Don't fold the space back into each span's text to "tidy" the `Fragment` — the words will collapse again |
| `public/hannes.vcf`, `public/nik.vcf` and `public/ivan.vcf` exist with nothing on the site linking to them | `public/` (served at `/hannes.vcf`, `/nik.vcf`, `/ivan.vcf`) | The QR codes on the team's phone wallpapers point at these URLs (PR #25, `ivan.vcf` added in PR #27); each vCard embeds its photo inline | Don't delete or rename them as unreferenced assets — printed/distributed QR codes can't be updated. Keep them at the site root |
| Contact form has both a honeypot *and* a math captcha | `components/ContactForm.js` | Two independent, cheap spam defenses; neither alone is as effective | Don't remove either thinking the other "already covers it" |
| `reduced-motion` overrides are centralized in one media-query block in `globals.css` | `app/globals.css`, near the top | Single place to update when adding new animated components, instead of scattering `@media (prefers-reduced-motion)` per-component | Adding a new `transition`/`animation`? Add its selector to that existing block, don't create a new one elsewhere |
| Detail overlay's Tab-trap only considers *visible* focusable elements (`offsetParent !== null`) | `components/Detail.js` `handleKeyDown` | Without this check, Tab can land on the "Open full tour" button even while it's `display: none` on mobile | Any new focusable element added inside the detail overlay needs to be legitimately hideable via normal CSS `display`, not `visibility`/`opacity` tricks that `offsetParent` wouldn't catch |
| Asset/internal links go through a `BASE` constant instead of a literal `/path` | Every component that renders `href`/`src` | `NEXT_PUBLIC_BASEPATH` differs between production (`''`) and the GitHub Pages preview (`/GoSPL.Website`) — see `ARCHITECTURE.md` and `DEPLOYMENT.md` | A hardcoded path works on production and silently 404s only on the preview deploy — easy to miss if you only ever test against production |
| Production deploy is manual; GitHub Pages preview is automatic | Repo-wide | See `DEPLOYMENT.md` in full | A merged fix isn't "live" until someone runs the manual production deploy — don't report a fix as shipped-to-users without checking which target you mean |

## Tour player system

The player's own docs in the PLAY repo (`handover.md`, `player/README.md`,
`admin/README.md` — see [`TOUR-PLAYER-SYSTEM.md`](./TOUR-PLAYER-SYSTEM.md))
already track this kind of thing in depth for that codebase. Two are
worth surfacing here because they're the *same pattern* as this file's
namesake bug — a device/mode gate that was narrowed or widened on
purpose and could easily be "fixed" back to the wrong state:

- **`chrome-hidden` applies on *every* device by default, not just
  mobile.** An earlier version only hid the stock viewer UI on mobile
  (`platform.mobile` gate); that gate was deliberately removed so it's
  device-independent everywhere (`handover.md` §10.4). If stock UI
  chrome ever reappears "only on desktop," this gate is the first place
  to check — don't assume it needs a `platform.mobile` check re-added.
- **Hotspot/infoSpot/GLB-asset coordinates all need the same
  local→world flip** (`worldX=-x, worldY=y, worldZ=-z`, plus a matching
  180° yaw) documented in `handover.md` §2 — every time this was
  re-derived from an entity's live transform instead of applied as fixed
  arithmetic, it produced a visually-plausible-but-wrong result (upside
  down / underground). Don't re-derive it; reuse the documented formula.

## When you find a new one

Add a row to the appropriate table above (or a new table, if it's a
distinct subsystem) in the same commit as the change that makes it
non-obvious. A decision explained only in a commit message or a chat
session is invisible to the next edit; a row here is what that edit
actually has a chance of reading first.
