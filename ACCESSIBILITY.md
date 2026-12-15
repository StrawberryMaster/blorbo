# Accessibility
blorbo is a collection of site skins for [Archive of Our Own](https://archiveofourown.org) (AO3), along with a small catalog and preview site for browsing them. Accessibility matters here because a skin changes how AO3 looks while people read, browse, and interact with the whole site. In this case, a distinctive theme shouldn't make fic hard to read, hide buttons, or break someone's reading setup.

Disabled readers, writers, and contributors should be able to browse the catalog, test skins, open issues, and submit pull requests. You don't need to know CSS, standards numbers, or accessibility jargon to report a problem.

Last reviewed: December 2026.

## Priorities
A site skin only controls presentation: colors, contrast, typography, spacing, borders, and backgrounds. Within those limits, we focus on a few core outcomes:

- **Readable fic text.** Long-form reading should feel comfortable, with soft contrast in dark themes instead of pure white on pure black. For primary reading text, we aim for APCA Lc 75 to 90+ alongside WCAG 2.1 AA/AAA contrast ratios.
- **Legible metadata and tags.** AO3 work cards pack in tags, blurbs, warnings, and other stats, sometimes in excess. We aim for APCA Lc 60+ on small text so metadata doesn't vanish into card backgrounds.
- **Usable controls and forms.** Buttons, dropdowns, links, text fields, textareas, selects, fieldsets, and checkboxes need to stay visible in every theme. Dark themes have to style form fields directly so browser-default light boxes don't pop up. We target APCA Lc 45+ for control text and at least Lc 30 for borders and field boundaries.
- **Visible focus and keyboard navigation.** Skins should keep or restyle `:focus` and `:focus-visible` outlines so keyboard users can always tell where they are. We prefer relative units (`rem`, `em`, `%`) over fixed pixels so browser zoom and text-size settings keep working.
- **Layouts that hold up.** Themes shouldn't cover content, bury controls, or fall apart on narrow screens. Dark themes need to style all page wrappers (`html`, `body`, `#outer`, `#inner`, `#main`) so AO3's white background doesn't bleed through.
- **Respecting AO3's structure.** Skins are pure CSS. They layer onto AO3's markup without stripping useful defaults or breaking native page behavior.

**WCAG AA/AAA and APCA are working targets, and not verified compliance claims.** We check skins manually and run contrast math, but we have not run a formal or independent audit across every skin, AO3 page, and state. Passing our checks doesn't mean every browser or assistive setup has been tested. If something breaks for you, please open an issue.

## Contributor expectations
When adding a new skin or editing an existing one:

- Keep each theme in a single, self-contained CSS file under `skins/`. Don't use `@import`, external stylesheets, or third-party web fonts. Browser extensions like Stylus might load them, but AO3's skin parser strips or rejects them. Stick to system font stacks and relative units where practical.
- Check contrast everywhere your skin touches: `#workskin` prose, tags and blurbs, action buttons, header nav, comments, comment bylines, and form fields. Use the targets under [Priorities](#priorities), and avoid `#ffffff` on `#000000`.
- Style keyboard focus alongside hover states. If you turn off a default outline, replace it with an obvious focus indicator.
- For dark themes, make sure every page wrapper and form element is styled. Check desktop width, narrow mobile screens, and 200% browser zoom. `preview.html` is a good first pass, though testing on live AO3 pages is always better when you can.
- Show what you checked in your pull request: which skins changed, which areas you verified (fic text, tags, buttons, forms, comments, focus, narrow viewports), the contrast numbers or screenshots you used, and any gaps left over. Screenshots and screen recordings are helpful, but never required.

This repository has no automated CI or accessibility test suite. Checks happen by hand during maintainer review, and maintainers may ask for contrast, focus, form, or layout fixes before merging. Do avoid unrelated visual tweaks that make an existing skin harder to read.

## Reporting accessibility issues
Open an issue at [github.com/StrawberryMaster/blorbo/issues](https://github.com/StrawberryMaster/blorbo/issues). You don't need to know what's causing the bug first! If you're on the fence about whether something counts as an accessibility issue, send it anyway.

Helpful details to include:
- the skin name, and whether you saw the issue on the catalog site, `preview.html`, or AO3 itself;
- what you were trying to do and which page or URL it happened on;
- what happened versus what you expected;
- your browser and operating system;
- any assistive tech or input method involved, if you want to share it (screen reader, keyboard-only, screen magnification, voice control, etc.).

Screenshots and recordings are optional. You never need to disclose a disability, medical details, or CSS guesses, plain descriptions of what got in your way are enough. If a problem comes from AO3 itself rather than a skin, we may still be able to suggest a CSS workaround or point you toward AO3 support.

### Severity
Maintainers set or confirm severity during triage, so reporters don't need to pick one:

- **Critical:** A skin blocks reading or using AO3 outright. Fic text is unreadable against the background, content or controls are hidden or covered, or a form can't be used at all. We fix these first.
- **High:** A core task can be hard. Tags or metadata are unreadable, main controls lose their focus ring, or a dark theme leaves big white patches behind light text. You might be able to work around it by switching skins, but the theme itself isn't usable as meant.
- **Medium:** A clear barrier with an easy workaround. Secondary text has weak contrast, a dropdown or banner is tough to read, or a narrow screen overflows. You can still finish what you're doing with zoom or another theme.
- **Low:** Minor rough edges like slight contrast dips, hover/focus mismatches, or small spacing and alignment bugs that don't block anything.

### How we respond
blorbo is a spare-time volunteer project, so response times are best-effort. We aim to acknowledge new accessibility reports within 7 days with next steps, follow-up questions, or a temporary workaround. Critical barriers jump to the front of the line. Actual fix times depend on severity and spare time however, and we'll tell you in the issue thread whether a fix is planned, needs another contributor's help, or isn't possible.

When a fix lands, we may ask if you're up for checking it in the preview or on AO3 before closing the issue. In the meantime, you can swap skins or remove the skin in your AO3 Skins dashboard to go back to AO3's default look. Feel free to drop your own workaround in the issue thread too.

## Ownership and maintenance
Accessibility for blorbo is handled by the repository owner, **StrawberryMaster**, who triages reports, reviews skin PRs for contrast, focus, and form bugs, and keeps this file current. There isn't a separate accessibility team as of now. If maintenance hands off to someone else, this section will be updated alongside the rest of the repo.

## Supported environments

**Skins**
- Built for AO3's default web interface (`archiveofourown.org`) in current versions of Chrome, Edge, Firefox, and Safari across desktop and mobile widths.
- Not tested: older browsers, third-party AO3 extensions or userscripts, forced browser color/font overrides, or stacking blorbo skins on top of other custom AO3 skins. AO3 controls the underlying HTML and updates it occasionally, so skins can break after site changes and need patches.

**blorbo website**
- The catalog (`index.html`) targets current desktop and mobile browsers with JavaScript and network access. It fetches `README.md` and loads Markdown, sanitization, and syntax-highlighting scripts from CDNs.
- The previewer (`preview.html`) targets current desktop and mobile browsers over HTTP(S) and includes a static fallback list for `file://`. It renders a bundled sample work page for previewing works.

**Input and assistive technology**
- Mouse, touch, and keyboard navigation are all supported targets. In `preview.html`, the skin menu uses native buttons, opens via keyboard, and closes on `Escape`. On the catalog page, controls work by keyboard and the CSS preview modal closes on `Escape`.
- We haven't run formal tests across a full matrix of screen readers or other assistive tools. Because skins are CSS-only, they don't touch AO3's HTML, ARIA attributes, reading order, or keyboard scripting, so screen reader behavior mostly follows AO3 itself. Still, a few themes inject glyphs, labels, or decorative text through `::before` and `::after` `content`, which screen readers handle inconsistently (see [Known limitations](#known-limitations)).

## Known limitations
These are the known gaps as of December 2026. If you hit one, open an issue anyway because concrete examples help us prioritize fixes.

- **Targeted checks, not a full audit.** Reviews focus on common trouble spots like fic prose, tags, buttons, comments, and forms. Individual themes may still hide low-contrast secondary text, tricky gradients, or background images that basic contrast math misses. We haven't done an independent WCAG/APCA audit or a screen reader matrix.
- **The preview only shows one sample page.** `preview.html` renders a single work page using a static snapshot of AO3's default CSS. It skips the dashboard, search results, collections, comment forms, error banners, and live AO3 updates, so the real site may behave differently.
- **Skins can't fix AO3's own bugs.** CSS can't repair missing alt text, broken heading order, missing form labels, or sitewide keyboard behavior. Those belong upstream with AO3 and OTW, though we can sometimes help with visual workarounds.
- **CSS-generated content and external images.** Several skins use `content` for decorative symbols, mirrored text, or labels, and many pull background images or textures from external URLs. Screen readers may read generated text out loud or skip it unpredictably, and blocked or dead image links can change how a theme looks. If you want to avoid generated text or external assets, pick a simpler theme or stick with AO3's default skin.
- **Focus, sizing, and zoom vary across older themes.** Many skins set custom focus rings, yet not every control in every skin has been checked for focus visibility or 200% zoom. Some themes use fixed pixel font sizes on decorative elements like labels or banners that ignore browser font-size preferences (full-page zoom still scales them). Report any specific element that fails.
- **Catalog site rough edges.** On `index.html`, the search input relies on placeholder text instead of a persistent `<label>`, the mobile sidebar toggle doesn't expose its expanded state to assistive tech, and the code-preview modal doesn't move focus inside on open or return it on close (though `Escape` closes it). The page also needs external CDN scripts; if those fail, read `README.md` directly or open `preview.html` locally.
- **No automated checks.** Without CI accessibility linting, regressions can slip through manual review, especially in skins adapted from third-party themes. User reports are one of our main ways of catching them.

**Workarounds:** on AO3, you can switch skins or drop back to the default skin anytime from your Skins dashboard. Browser zoom and your browser's built-in font or high-contrast settings also stay available.

## Feedback and improvements
Have an idea for improving blorbo's skins or site accessibility, or spotted something wrong or outdated here? Open an issue at [github.com/StrawberryMaster/blorbo/issues](https://github.com/StrawberryMaster/blorbo/issues), or send a pull request! Feedback from disabled users, accessibility folks, and anyone who runs into friction here is always welcome. If you're reporting an issue though, do use the issue template steps above so it gets triaged cleanly. Bigger shifts to priorities or supported environments will be discussed openly in the repo before updating this file.
