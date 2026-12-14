Project: Anton Tolkunov Portfolio

Summary:
- Static portfolio website for Senior Product Designer role search.
- Main page: hero, selected work, about, mentorship, and contact sections.
- Added case-study page: `real-de-checkout.html` linked from the Real.de card.
- Design style: dark minimal editorial, responsive, with light/dark theme toggle.

Recent update:
- 2026-12-14  Sentinel next steps now match the test: five people already saw the prototype and the screens changed. The line that said the sessions had not been run is gone. The pilot with one insurer stays the step after that.

- The third row of Selected Work matches the first: Trivago spans 7 columns and Okko 5 on desktop.
- Selected Work starts with Vodafone Secure Net, Sentinel, then Visual QA on desktop and mobile.
- About now shows Anton's portrait (assets/anton-tolkunov-portrait.jpg), cropped to 4:5 on desktop and square on smaller screens.
- Sentinel case on the homepage and at sentinel.html. The clickable prototype is embedded in the case and opens at /sentinel-app/. Concept prototype, one LinkedIn breach, dashboard then four decision screens, Teenage Engineering references. Tests are framed as a hypothesis proof of concept with 5 real users: conclusions only, no session write-ups. Inspired by earlier identity-threat work, aimed at support and confidence after the notice. Stills in assets/sentinel/. Work card uses assets/sentinel/thumb.jpg. Case hero is an HTML cover pipeline (Notice → Plan → Run → Result), same chip grammar as Visual QA: looping wash gradient. Below 1100px the board height is auto, chips sit in a 2×2 grid and expand in flow; from 1100px the chips stay in one row and the board grows downward when a step opens, same as mobile. The app build is in sentinel-app/. A .nojekyll file at the site root keeps Pages from dropping the _next assets. The case closes on how AI was used: Cursor for the competitor read, the Next.js 16 prototype, the design system from references and vibe, and the GitHub Pages export at /sentinel-app. The designer kept the calls. Tablet and laptop stills show the column holding, then the rail and the exposed-data panel. The tablet frame has an even bezel on all sides; the laptop base is wider than the lid. Device bottoms and captions line up via subgrid. The before/after table has a 9.5rem label column and wider side padding, so FUNCTIONAL no longer touches the text. A Business impact section after The field sells Sentinel to German insurers (the carrier route was dropped): 7M stolen logins a year, 27.3M household policies, what ERGO, HUK, Generali, AXA and Allianz sell today, white-label suppliers that stop at the alert, per-policy pricing, team of six plus pentest, GDPR review and per-insurer integration (no euro build sums), risks and next steps. Design system specimen under Visual system: color, type, components. A White label section follows with four phones (assets/sentinel/wl-*.png, 844x1732) showing Mein ERGO and Meine AXA, plus links to /sentinel-app/?brand=ergo and ?brand=axa. Marked as a concept not affiliated with either insurer. Sources sit in small lines; revenue and cost figures are marked as estimates. Resolution ends with Back to dashboard, which clears the session and returns to the start. Case copy was de-slopped: fewer chopped sentences, no "X, not Y" pairs, the homepage card line rewritten to match.
- LinkedIn square for Visual QA, in the glass-phone style of the six-steps post: assets/article-visual-qa-sq.png (2160×2160). Two attempts, Live review and Ticket factory, into one Hybrid. No effort-model percentages.
- Logo marks share one line under "Companies that trust me". Panasonic and Docsvision are cropped to their ink so the empty SVG padding does not drop them.
- Spare Key is off the homepage. The case file stays in the repo, with no card.
- Hero has no eyebrow. The page opens on the name. Location stays in the contact line.
- Article image for the 6-to-2 cleaning-tool story.
  Landscape: assets/article-six-to-two.png
  LinkedIn square, 2160×2160: assets/article-six-to-two-sq.png
- 2026-10-21  Spare Key case and card retitled. Screenshots recaptured from the English UI.
- 2026-10-20  Added zapasnoy-klyuch.html and a work-grid card. Concept prototype, not a shipped metric. Screenshots in assets/zapasnoy-klyuch/.
- Favicon from the Figma export (16px black mark). Nearest-neighbor upscale to favicon.png (32) and apple-touch-icon.png (192). Linked on all live case pages.
- Added a dedicated Mentorship section with social proof (100+ sessions),
  mentoring focus, and CTA link to ADPList booking.
- Updated homepage copy and structure:
  - New navigation: Work, About, Resume, LinkedIn
  - New hero headline and positioning statement
  - New introduction text for target role narrative
  - Added company logo cloud as text badges (Vodafone, real.de, trivago, Panasonic, obey clothing, okko.tv, docsvision)
- Replaced logo badges with real SVG logos where reliable sources exist:
  Vodafone, real.de, trivago, Panasonic, Obey, okko.tv, Docsvision.
- Adjusted logo cloud presentation:
  - Logos are 2x larger
  - Logos are rendered in a single muted gray tone for both dark and light themes
  - Removed frames/background capsules around logos
- Updated case links on homepage:
  - Real.de card now links to `real-checkout.html`
  - Trivago card now links to `trivago-talent-community.html`
- Updated contact email to `antontolkunov@me.com` across pages.
- Added `Mentorship` link to desktop and mobile navigation.
- Logo wall tuning:
  - Panasonic logo scaled to 3x
  - Docsvision logo scaled to 2x
  - `space-3` set to `4rem` locally within logo wall
- Logo wall redesigned as a single-line marquee:
  - Continuous horizontal scrolling animation across full viewport width
  - Kept horizontal spacing consistent with logo-wall tuning
  - Mobile version uses 2x smaller logos
  - Added `prefers-reduced-motion` fallback (animation disabled for motion-sensitive users)
- Replaced Vodafone and trivago icons with full-text SVG logo variants where applicable.
- Logo wall assets:
  - Vodafone: repo file `VF_Logo_RGB_BLACK.svg`
- Added subheader above logo wall: "Companies that trust me".
- Styled logo-wall subheader using the same `section-label` pattern as "Selected Work" (left-aligned).
- Added new case page `vodafone-secure-net.html`:
  - Full narrative for Vodafone Secure Net redesign
  - Role, timeline, reach, and results
  - PNG screen exports from Figma file `portfolio` (Cleaning Tool section) in `assets/vodafone-cleaning-tool/`:
    dashboard context, onboarding step, cleaning progress, scan results, success state, mid-scan reference frame
  - Final metrics summary cards (drop-off and NPS)
- Replaced Vodafone Cleaning Tool card on homepage with a live link to the new case.
- Contact form posts via FormSubmit (`formsubmit.co`) to `antontolkunov@me.com` with redirect back to the site after send. First submission may require confirming the inbox once on FormSubmit’s side.
- Restructured `vodafone-secure-net.html` narrative:
  - Section order: Problem, What We Found, UX Research (new), Design Decisions, Before/After, Design Exploration, Testing, Complete Flow, Results, What I Learned
  - Added UX Research section with placeholders for journey maps, session notes, affinity diagrams
  - Added placeholders in Design Exploration for early sketches and visual research moodboard
  - Restored onboarding screen in What We Found and scan-progress in Testing
- Real.de checkout case (`real-checkout.html`) — honest experiment framing:
  - New Experiment section: grocery web / DE / checkout starters segment, primary + guardrail metrics
  - Result copy without invented A/B percentages; "meaningful improvement" language
  - Homepage card metric: "Checkout completion ↑ · A/B validated"
  - Impact detail: "Checkout completion ↑ · validated in A/B"
- Added case page `visual-qa.html` (Design Visual QA process):
  - Sync vs async experiments, converge animation (design/eng/QA → hybrid)
  - Animated 4-step pipeline; cover board with staggered chips
  - Homepage: replaced WIP Overview Summary card with link to Visual QA
  - Narrative: PO-gated live QA, QA ticket habit as first filter, AI-assisted residual tickets
- 2026-10-13 — aligned site with CV (single source of truth):
  - Titles: official job titles everywhere; "Lead" only as project scope
    (Secure Net: Senior Product Designer · design lead; Real.de: Senior UX Designer · sole UX designer;
    Trivago: Digital Product Designer · design lead on the project)
  - Hero/About: "Senior Product Designer"; intro and bio rewritten in plainer voice
  - Secure Net: reach ~0.5 million users; "NPS" renamed to average recommendation score (5.0 → 6.5 out of 10);
    backend part credited to the vendor; added "close the app without losing progress" and optional Coach link
  - Skills: "B2B / SaaS" -> "B2B Tools", "Team Leadership" -> "Mentoring"
  - `assets/Anton_Tolkunov_CV.pdf` replaced with the October 2026 CV (Vodafone 2020–September 2026, drop-off 60% → 40%)
  - TODO: add Secure Net screens showing the "you can close the app" message
- 2026-10-13 — Secure Net "Three coordinated decisions": the single result card is now centered on screens ≤768px
  (mobile rule `left: 5%` no longer overrides the card's centering)
- 2026-10-14 — Secure Net: "Anton Tolkunov" logo and nav links use the same header styles as all other pages
  (size, letter-spacing, weight, hover)
- 2026-10-14 — Secure Net: header now follows the light theme (added the `[data-theme="light"] .site-header` rule the other case pages already had)
