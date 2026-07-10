# Evaluation of the AI-for-education site (as of 20 May 2026 build)

This report evaluates the version of the site at commit `af9c771` and explains what the July 2026 rebuild changed and why. It is written to be deleted (or moved) before you push, if you prefer not to keep it in the repository.

## Overall assessment

The site's content is strong. The editorial position — AI as a collaborator rather than evidence, verification as a structural requirement, version-agnostic tool descriptions with "check current documentation" caveats — is coherent, current and unusually careful. The `ai-for-research` subsite (updated 16 May 2026) is the best part of the project: well written, well designed, self-contained and properly sourced.

The problems were almost entirely structural and technical rather than editorial.

## Specific findings

**1. Two sites in one, visually.** The main site used Tailwind (via the CDN script) with a sky-blue/slate look, while the research subsite used a hand-written stylesheet with serif typography and a paper/green palette. Moving between them felt like leaving one publication for another, even though the research subsite is presented as a companion. The rebuild applies the subsite's design system to the whole site via a shared stylesheet (`assets/site.css`), so the project now reads as one publication.

**2. Content invisible without JavaScript.** On the old pages, the home page's headline and subtitle, the platform cards, the ethics checklist, the toolkit grid, and the research/teaching stage explorers were all injected or rendered by JavaScript. With JavaScript unavailable (some crawlers, screen-reader edge cases, corporate lockdowns), several pages showed literal "Enable JavaScript" messages or empty headings. This also hurt search indexing of your best content. The rebuild makes all content static HTML; interactive stage explorers became native `<details>` accordions, which work everywhere, need no JavaScript at all, and are keyboard-accessible by default.

**3. Tailwind CDN in production.** `cdn.tailwindcss.com` is explicitly not intended for production use — it recompiles styles in the browser on every page load and adds a console warning. The rebuild removes the dependency entirely; the whole site now loads one small static stylesheet.

**4. Fragile absolute paths.** The home page referenced images as `/AI-for-education/images/...`, which only works when the site is served from that exact GitHub Pages subpath. The rebuild uses relative paths throughout, so the site also works locally and would survive a repository rename or custom domain.

**5. A 17 MB duplicate of the site inside itself.** The repository contained a nested `AI-for-education/` directory — an older copy of the whole site, including duplicate images — publicly reachable at `/AI-for-education/AI-for-education/`. The rebuild removes it; it remains in git history and in your legacy branch.

**6. Prompt templates locked inside JavaScript.** The three downloadable templates were embedded as JS strings and generated via Blob downloads. They now live as real files in `templates/` (both `.md` and `.txt`), which are directly linkable, indexable and versionable. The content is unchanged.

**7. Duplication between research.html and the research subsite.** The two covered overlapping ground with different framings. The rebuild keeps `research.html` as a genuine overview-and-gateway page (its lifecycle content is retained in accordions) and adds explicit signposts into the relevant subsite sections, rather than competing with it.

**8. Stale or broken details.** The NVivo link pointed to the old QSR International URL (NVivo is now a Lumivero product; the old domain no longer resolves cleanly) — updated. "Last reviewed" wording updated to July 2026 on the platform and toolkit pages after checking the listed tools still exist and the descriptions still hold (verified July 2026: all platform and toolkit links are live; descriptions were already sensibly version-agnostic, so none needed factual rewrites). The nav label "Writing Tool" pointed to the methods page rather than the tool itself, which was mildly confusing; the label is retained but the page now opens with a prominent button to the actual tool.

**9. Navigation order.** The old order (Home, AI Integration, AI Literacy, Prompting, Research, Teaching, AI Platforms, Writing Tool, Toolkit, Ethics) mixed concepts, workflows and tool lists. The new order follows a reader's journey: Home → Getting started → AI literacy → Prompting → Teaching → Research → Platforms → Toolkit → Ethics → Writing tool. All filenames are unchanged, so no external links break.

## What was deliberately not changed

The `ai-for-research/` subsite is untouched — it is recent, coherent and the design source for the rest. All page filenames are preserved so existing bookmarks and inbound links keep working. All substantive content (the assessment framework levels, the ten prompting principles, the ethics checklist, tool descriptions, the Bayesian methods page) is carried over verbatim or with only light copy-editing; nothing was cut. The hero image, signature image and videos are unchanged.

## Suggestions for later (not done, your call)

The seven unused numbered images (`images/1 AI web.png` … `7 AI web.png`) could be deleted; hero-image.gif (large) could be compressed or replaced with a still for faster loading. The Microsoft Forms link to the Generative AI Literacy Assessment Test could not be verified without submitting the form — worth a manual check. The Structured Feedback template (now in `templates/`) contains a Moodle link for the 24-25 academic year (`moodle3.newman.ac.uk/24-25/course/view.php?id=2553`); I left the template content untouched, but you may want to update that link to the current year's course. The YouTube introduction video on the research page is from the earlier build; consider whether it still reflects your current framing.
