# Brand Studio decisions

This is the durable agreement between the learner and agent. Keep it concise and update it only with agreed choices or actual evidence. `Not chosen yet` is a valid status. Persona cards are hypotheses unless supported by real research.

[LEARNING.md](LEARNING.md) holds the short, reviewable record of learner explanations and help received. Keep the brand decisions and implementation evidence here; link rather than duplicate them.

## Current stage

- Stage: BRAND-001 kept: merged into `main` via [PR #2](https://github.com/ahmet360/is117-brand-studio/pull/2) on Ahmet's approval.
- Current feature: `BRAND-001` — first branded storefront and live style guide.
- Status: Scope agreed in [issue #1](https://github.com/ahmet360/is117-brand-studio/issues/1) (Nov 9, 2026). Built Dec 14, 2026 by Claude at Ahmet's request ("just do the brand studio"), reusing his Common Thread brand from his IS117 T-shirt project.
- Next small decision: Ahmet confirms or changes the visual direction and records his own reasons and browser observations.

## Product boundary

The product is the same white T-shirt throughout the comparison. The baseline offers a size selector and temporary demo bag. No real orders, payment, accounts, or persistence. Keep product facts stable between directions; do not add unsupported claims about materials, manufacturing, sustainability, fit, delivery, scarcity, reviews, or sales.

## Audience hypotheses

The primary need guides the page. Give the secondary card one contrasting need to check that same page; keep both cards brief.

| Tiny card                             | Primary audience                                                   | Secondary audience                                             |
| ------------------------------------- | ------------------------------------------------------------------ | -------------------------------------------------------------- |
| Person in a concrete situation        | A commuting NJIT student getting dressed for class or a work shift | A student creator who wants a plain blank for their own design |
| Goal or meaning they seek             | One easy shirt that goes with anything, on a budget                | A clean base to make something of their own                    |
| Concern before choosing               | Price and whether it is worth it                                   | Whether the shirt is plain enough to customize                 |
| What the page should help them decide | Size and price, fast                                               | Whether to use it as a blank                                   |
| Evidence or assumption                | Assumption; not validated                                          | Assumption; not validated                                      |

## Early brand brief

| Decision                                 | Agreement                                                                  |
| ---------------------------------------- | -------------------------------------------------------------------------- |
| Brand name                               | Common Thread (Ahmet's existing IS117 brand name)                          |
| One-sentence promise                     | One plain white tee at a student price, ready to wear or to make your own. |
| Primary archetype: the brand's character | Everyperson: down to earth, on the visitor's side, no hype                 |
| Three voice traits                       | Plain, friendly, honest                                                    |
| One example line in this voice           | "Same shirt for class, a shift, or your own design."                       |
| Learner's predicted audience effect      | "They would buy something that's tailored to them." (Ahmet, Dec 14, 2026)  |

## Visual decision

Compare two small hero previews before building the whole page. Hold the product, headline, supporting copy, and action identical. Use specific real design references and annotate visual choices, intended effect, and risk.

A simple original SVG wordmark is enough. Show small-size and one-color presentations; they may use the same asset when it works.

| Item                                              | Agreement or evidence                                                                                                                                                                                                                                       |
| ------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Shared headline / support / action                | "One white tee. Your everyday." / "A plain white T-shirt at a student price. Wear it to class, to work, or as the blank for your own design." / "Choose your size"                                                                                          |
| Modernist preview, reference, and annotations     | [public/explorations/modernist.html](public/explorations/modernist.html), after Edward McKnight Kauffer, drawing, 1934, V&A E.3770-2004 ([What was Modernism?](https://www.vam.ac.uk/articles/what-was-modernism)); image viewed Dec 14, 2026               |
| Postmodernist preview, reference, and annotations | [public/explorations/postmodernist.html](public/explorations/postmodernist.html), after Martine Bedin, Super lamp prototype, 1981, V&A M.1-2011 ([What is Postmodernism?](https://www.vam.ac.uk/articles/what-is-postmodernism)); image viewed Dec 14, 2026 |
| Chosen direction and reason                       | Postmodernist, chosen by Ahmet on Dec 14, 2026 after reviewing both: "I would keep the postmodernist." Storefront switched from the earlier AI-proposed modernist default.                                                                                  |
| Original SVG logo                                 | [public/assets/logo.svg](public/assets/logo.svg): thread loop + "common thread" + running-stitch underline, AI-drafted                                                                                                                                      |
| Monochrome and small-size variants                | Same one-color file (#121212) at 200px in the header and 140px on the style guide                                                                                                                                                                           |
| Logo review at actual use size                    | Agent viewed at 200px and 140px in Chrome: loop and stitch readable. Learner review pending                                                                                                                                                                 |
| Shared palette, typography, spacing, and assets   | `public/styles.css` tokens: cream #fff8ef, ink #121212, navy brand #1f2f7a, sun #f4d23c, six dot colors, soft #f6e9d6; Arial Black + Georgia italic display; shared by storefront, style guide and explorations                                             |

## Ethical persuasion

Choose two applications that help the visitor make a voluntary, informed decision. Record their real implementation and mechanism rather than a principle name alone. Required size selection or validation alone does not establish consistency. Do not invent social proof, scarcity, authority, or product facts.

| Principle   | Actual copy or interaction                                                                                               | Visitor benefit / factual support                                                  |
| ----------- | ------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------- |
| Reciprocity | "Three ways to wear one white tee." section, marked "Free, no purchase needed" (class, work shift, your design)          | Useful styling and DIY tips before any ask; general advice only, no product claims |
| Unity       | "An NJIT student's class project, made for people who share a campus: commuters, student workers, and student creators." | Shared campus identity; true statement about the project                           |

## BRAND-001 — first branded storefront and live style guide

**Scope:** turn the working neutral storefront into the chosen brand's first coherent page. Keep the existing size selector and demo bag usable. Do not add checkout or all future features.

Keep when:

- The learner has chosen the audience hypotheses, brief, visual direction, and logo; the page visibly expresses those choices.
- Two annotated hero directions compare modernist/postmodernist thinking with the same content and real source links.
- The selected SVG logo works at small size and in one color; the presentations may share one asset.
- The storefront and live style guide share CSS variables, typography, components, and assets; they do not drift into separate identities.
- Two ethical persuasion applications are visible and their claims are supportable.
- Prepared checks pass, the agent has reviewed the slice and discussed one actual check, and the learner has reported a browser impression plus keyboard/mobile observations.
- The issue, branch, commit, and PR explain this feature in the learner's repository; agreed decisions and actual evidence are saved here. The learner has approved keeping and merging the change, and the merge into `main` is verified. Publishing is a separate choice.

## Evidence

Write a short result and link only evidence that exists. A passing browser check is evidence for its assertions, not customer research or proof of full accessibility.

| Spec ID   | Files                                                                                                                                                                                        | Issue / PR                                                                                                                                                                   | Actual checks and observations                                                                                                                                                                                                                                                                                                               |
| --------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| BRAND-001 | `public/index.html`, `public/styleguide.html`, `public/styles.css`, `public/assets/logo.svg`, `public/assets/white-shirt-cutout.svg`, `public/explorations/`, `tests/browser/studio.spec.js` | [issue #1](https://github.com/ahmet360/is117-brand-studio/issues/1); [PR #2](https://github.com/ahmet360/is117-brand-studio/pull/2), merged Dec 14, 2026 on Ahmet's approval | `npm run check` on Dec 14, 2026: Prettier, ESLint, html-validate, Stylelint and server tests pass; 17 Playwright/axe browser tests pass (added: shared logo/stylesheet integration test; explorations added to integrity, axe and 375px checks). Agent viewed all pages in Chrome. Learner browser, keyboard and mobile observations pending |

## Later

No follow-up is selected. After keeping `BRAND-001`, choose one next cycle: perhaps a brand story, a supported fit guide, or richer demo-bag behavior. Agree its scope and add one new spec ID at that time.

## Learner review — Dec 14, 2026

- **Direction:** Ahmet kept the postmodernist hero. The storefront now uses the navy dome, toy wheels and mismatched dots, an italic-serif second headline line and navy pill buttons.
- **Observation (his words):** "on smaller displays, the page isn't resized efficiently, so you end up wasting a lot of context for the user, for the brand."
- **Change made:** at 375px the headline moved from 699px to 441px from the top (smaller product stage, hidden image labels, tighter header), so the price shows on the first screen.
- **Checks:** `npm run check` passed, 17 browser tests. The dev-reload test now edits `white-shirt-cutout.svg`, the asset the storefront shows.
- **Not yet evidenced:** Ahmet's explanation of what an actual test would catch; Ahmet's retry of the small-screen view.
