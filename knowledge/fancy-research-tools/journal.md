---
title: Journal
project:
  name: fancy (research) tools & workflows
  repository: https://github.com/DigitalHumanitiesCraft/digitalhumanitiescraft.github.io
method:
  name: Promptotyping
  url: https://lisa.gerda-henkel-stiftung.de/digitale_geschichte_pollin
status: active
language: en
created: 2026-10-01
updated: 2026-12-21
authors: [Christopher Pollin]
generated-with: Claude Code (Claude Opus 5.5)
template:
  name: Vorlage Journal
  version: 0.4
  url: https://dhcraft.org/Promptotyping/promptotyping-document/journal
  alias: https://dhcraft.org/Promptotyping/#promptotyping-document-journal
related: [project, specification, plan]
---

# Journal

The curated backward-looking provenance index of the project. Current facts and rules stand in the responsible documents, future work in [plan](plan.md), open inputs in the section Open below.

## Open

Questions for the operator, each with the recommendation of the session that raised it:

- The arrow knowledge curation of the Promptotyping card ends at the frame of the four working forms, while figure 1 of the manuscript ends it at Distillation (`src/components/fancy/MethodFigure.astro`). Recommendation: end it at Distillation as in the manuscript.
- The music of the advert video was generated with ACE-Step. The video is no longer on the page, but it stays on YouTube and in the LinkedIn post, so its licence matters there. Recommendation: keep it and name the licence in the upload text in `dhcraft-promo/fancy-research-tools/youtube.md`.

Work without a commission yet:

- ACTIVE-WORK lists for this project the action to put the Agentic Edition Pipeline first on the page and to show SZD-HTR as its example. The page still lists the pipeline as the last method card and SZD-HTR as the fourth tool. No session has been commissioned with it, and it needs an interface plan before building.

Elsewhere, for a vault session:

- The operator file `Vault Operations/Lab/lanes/fancy.md` still lists FANCY-SITE-2026-11-10 as running and reports the state of 2026-11-11. Since then the video left the page, the three commits of klawiter-rescue are on origin, and CorrespExplorer is carried by its own session.
- In ACTIVE-WORK the entry fancy-research-tools says the video knowledge lies locally in `dhcraft-promo`. That repository is on GitHub and level with origin.

The further open points of the page (rights of the Literaturarchiv Salzburg as an example of an offer, runtime fonts and phone width of the demos, archiving, review state in coOCR/HTR, licence of coOCR/HTR, real cases, AI Act clause) stand in [plan](plan.md#open-points).

## Entries

### 2026-10-01 integrated Positioning as a DHCraft service

- Source: operator instructions in the founding session, starting from a chat remark about a colleague's prompted markup editor
- Target: [project](project.md), [specification](specification.md)
- Result: a professional, research-grounded service of Digital Humanities Craft OG for research, cultural heritage, companies and administration, named "fancy (research) tools!", with two request paths and billing per hour or agreed fee.

### 2026-10-01 rejected Showcase and volunteer collective

- Source: first two drafts of the same session, commits squashed before publication
- Target: [project](project.md)
- Reason: the operator chose a professional service. The showcase lacked an offer, the collective conflicted with paid DHCraft work.

### 2026-10-01 integrated Tools from a repository sweep

- Source: sweep of the public repositories of DigitalHumanitiesCraft and chpollin with live checks and screenshots
- Target: [data](data.md), `index.html`
- Result: three tools added, candidates without licence, without Pages site, with open rights questions or ended are listed in data.md with reasons.

### 2026-10-01 integrated Prism identity and design variants

- Source: operator requests for a white, academic look with spectrum accents, then for a dhcraft.org variant and further variants
- Target: [design](design.md), [specification](specification.md#adr-002-one-content-source-variants-as-themes)
- Result: main variant Prisma plus DHCraft, Edition, Labor and Raster, generated from one content source, with an overview page.

### 2026-10-01 integrated Knowledge base after the Promptotyping convention

- Source: Konvention Promptotyping Documents and its templates in the vault
- Target: all documents in `knowledge/`, `CLAUDE.md`
- Result: index, project, specification, data, design, testing, plan, handoff and journal with the required frontmatter. The plan omits the status tracker of its template, because the global instructions ban status markers in notes.

### 2026-10-01 integrated Optimisation round across all variants

- Source: operator request to improve every variant and to reach every design from the start page
- Target: `index.html`, `assets/style.css`, `tools/`, [specification](specification.md), [design](design.md), [testing](testing.md)
- Result: variant switch in every footer, copyable e-mail address, shorter figure caption, state lines leading with what works, Open Graph metadata and link previews per variant, WebP screenshots with `srcset`, a smaller provider logo, a swipeable section row on phones, a 404 page, updated print rules and `tools/check.cjs` as a repeatable check run.

### 2026-10-01 integrated Sharper screenshots and the image rule

- Source: operator request for good screenshots everywhere and for style-fitting generated images, to be produced by Codex
- Target: `tools/shoot-tools.cjs`, [data](data.md#images), [specification](specification.md#adr-008-screenshots-as-evidence-generated-images-as-identity), [design](design.md#generated-images), `AGENTS.md`
- Result: tool screenshots retaken at double pixel density by a repeatable script, Kulturpool-Demo shown as a real screenshot after its licence field was checked, generated images limited to a labelled motif per variant with prompts ready for Codex.

### 2026-10-01 integrated Decisions taken on the operator's behalf

- Source: operator instruction to take every open decision and carry it out
- Target: [specification](specification.md#adr-009-decisions-taken-on-the-operators-behalf), [plan](plan.md), `en/`, `datenschutz/`, the DHCraft website repository
- Result: Prisma remains the main variant, a privacy statement and an English version are published, dhcraft.org links the page, the L.I.S.A. article is linked as evidence, the keyboard pass joined `tools/check.cjs`.

### 2026-10-01 rejected Generated motif images through Codex

- Source: operator request to generate images with Codex
- Target: [design](design.md#design-history)
- Reason: the installed Codex CLI offers no image generation, and a paid image API needs consent. A hand-drawn SVG motif styled per theme took its place, see [specification](specification.md#adr-010-hand-drawn-motif-instead-of-generated-images).

### 2026-10-02 integrated One design after dhcraft.org

- Source: operator decision to keep the dhcraft.org look and to keep the other designs as vault knowledge
- Target: `assets/style.css`, all pages, `tools/`, [design](design.md), [specification](specification.md#adr-011-one-design-after-dhcraftorg)
- Result: the DHCraft theme is merged into the only stylesheet, variants, overview, switch, build script and unused fonts are removed, the watercolour logo became the favicon. Prisma, Edition, Labor and Raster are documented as design documents in the vault, their code stays in commit 54a6fff.

### 2026-10-02 integrated Tool selection narrowed, Research Mission Control added

- Source: operator decision to drop three tools and to add Research Mission Control to the methods
- Target: `index.html`, `en/index.html`, `assets/style.css`, `tools/shoot-tools.cjs`, [data](data.md)
- Result: Wissensbilanz-Dashboard, Kulturpool-Demo and Objekt-Bestimmung left the page with their images and diagram styles. Research Mission Control joined as fourth method with a diagram and the state of its own README, and the methods grid runs in two columns.

### 2026-10-02 integrated Brief for generated method images

- Source: operator request for images on the four method cards that fit the design, generated by Codex
- Target: [method images](method-images.md), [specification](specification.md#adr-012-generated-illustrations-for-the-method-cards), [design](design.md#generated-images), `AGENTS.md`, `.gitignore`
- Result: a brief with style, palette, one prompt per method, file names under `assets/img/source/` and acceptance criteria. Generated illustrations on the method cards are allowed by ADR-012.

### 2026-10-02 integrated SZD-HTR and the Stefan Zweig Bibliography

- Source: operator decision to add both tools, reversing their earlier exclusion
- Target: `index.html`, `en/index.html`, `tools/shoot-tools.cjs`, [data](data.md)
- Result: SZD-HTR is shown as the tool for transcribing a whole collection with checking tiers, distinct from the interactive coOCR/HTR, with a screenshot of its statistics view that shows no facsimile. The rescued bibliography is shown as a data rescue with source-bound statements. State lines follow each repository's own status.

### 2026-10-02 integrated Condensed German page with method illustrations

- Source: operator request for less text, symbols instead of prose and images that fit the design
- Target: `index.html`, `assets/style.css`, `tools/encode-images.cjs`, [design](design.md#interaction-patterns), [data](data.md#images)
- Result: visible text roughly halved by one-sentence solutions, ability icons, maturity chips and `<details>` for state and evidence. The method cards show the generated infographic-v3 series. The English page follows after the operator has reviewed the German draft.

### 2026-10-02 integrated Slimmer rows and the prism in the hero

- Source: operator review of the live page, asking for fewer levels per tool, one logo, no abilities section and correct ability claims
- Target: `index.html`, `assets/style.css`, [design](design.md#interaction-patterns), [specification](specification.md)
- Result: the schematic letter figure and the provider line left the hero, the prism motif moved there. The abilities strip became a one-line icon legend. Tool and method rows have four levels with icon-only abilities and plain links. "Daten bleiben im Haus" was replaced by "LLM-gestützt" and "Läuft im Browser", because coOCR/HTR, teiCrafter, SZD-HTR and the bibliography pipeline send data to a model, coOCR/HTR and teiCrafter with a selectable provider including a local one.

### 2026-10-02 integrated Agentic engineering offer

- Source: operator decision to build on the concept "Prompt Engineering as a Service" and present the page as the offer for agentic engineering, with research by three read-only agents on the vault, dhcraft.org, terms and comparable offers
- Target: `index.html`, `en/index.html`, `assets/style.css`, [ADR-013](specification.md#adr-013-positioning-as-an-agentic-engineering-offer), [project](project.md), [data](data.md#provider), [design](design.md#interaction-patterns), `CLAUDE.md`
- Result: hero line "Agentic Engineering für alle, die mit Wissen arbeiten", a section `#angebot` with learning, building together and building for the client, a models block that names frontier language models without providers and two places of use, a costs block with flexible billing, budget first and structural reasons for low cost, a quality claim on reviewed code, Sichtung in the first process step, two new fit items and a budget question in the request. The English page now mirrors the German structure and no longer claims that data stay in-house.

### 2026-10-02 integrated The page moves into dhcraft.org

- Source: operator decision that the agentic engineering offer belongs on dhcraft.org as a subpage
- Target: site repository `dhcraft-site` (`src/i18n/fancy.ts`, `src/components/fancy/`, `src/pages/fancy-research-tools/`, `src/pages/en/fancy-research-tools/`), [ADR-014](specification.md#adr-014-the-page-moves-into-the-dhcraftorg-site), `README.md`, `CLAUDE.md`
- Result: the page is rebuilt in Astro with identical main content, verified by a text and attribute comparison of both languages and the privacy pages, and passes axe, overflow, image and keyboard checks at 1440 and 320. The site navigation got the item "Agentic Engineering" and a later burger breakpoint, the inactive language link a contrast fix. Offer and team links became relative.

### 2026-10-02 integrated Quality claims checked against the tools, prism removed

- Source: operator request for quality claims that are strictly true, and for an empty right half of the hero
- Target: `src/i18n/fancy.ts` and `src/components/fancy/FancyPage.astro` in the site repository, [design](design.md#history-of-the-quality-claims), [plan](plan.md)
- Result: a read-only agent checked every claim against code, tests and knowledge bases of the five tools. Documented requirements held everywhere. Tests, code review and expert control are now phrased as the working method for client projects. Open formats name TEI, PAGE XML, METS/MODS, JSON-LD and CSV and IIIF as image input. Expert control states which layer of model, agent and expert a content has reached. GAMS is offered, no longer promised on request. The prism left the hero and the share image was retaken.

### 2026-10-02 integrated Principles instead of quality claims

- Source: operator correction that Promptotyping is one method among several and that the provider does not review code, with a request for a more formal register
- Target: `src/i18n/fancy.ts` in the site repository, [design](design.md#principles), [ADR-013](specification.md#adr-013-positioning-as-an-agentic-engineering-offer)
- Result: the section is titled Grundsätze. Project knowledge comes first and determines the context engineering method. Tests and code review gave way to a framework for coding agents and a declared maturity that names professional revision and independent review as conditions for productive use. "Passt nicht" names productive operation without independent review. Hero, offer, models, costs, process and request moved to a formal register, and costs mention model usage fees.

### 2026-10-02 corrected Knowledge base after the move into the site

- Source: coordinating brief with the operator's corrections, the repository state after commit 7c3577d, which retargeted `tools/` and removed the standalone page, and `src/i18n/fancy.ts`, `src/components/fancy/`, the route files, `astro.config.mjs` and `src/components/Nav.astro` of the site repository
- Target: all documents in `knowledge/`, `CLAUDE.md`, `AGENTS.md`, `README.md`
- Result: every document now describes the page as a subpage built by the site repository and this repository as its knowledge and asset workshop, recorded as an amendment of [ADR-014](specification.md#adr-014-the-page-moves-into-the-dhcraftorg-site). Superseded or amended decisions carry a marker with a pointer. The operator's copy corrections became the [content rules](specification.md#content-rules), the state line gave way to the terms maturity chip and ability icon, [data](data.md) points to the site repository and records anchor and maturity per entry, [method images](method-images.md) describes the series in use and the open version 4 of Research Mission Control, [testing](testing.md) the checks against the site preview. Open lists left the journal entries for [plan](plan.md).

### 2026-10-02 integrated No other institutions on the page

- Source: operator decision that the page names no other institutions, after a vault check found the client list partly unsupported, one entry contradicted by the operator's own case study
- Target: `src/i18n/fancy.ts` and `src/components/fancy/FancyPage.astro` in the site repository, [CR-06](specification.md#content-rules), [data](data.md#provider)
- Result: the client list and the institute named for GAMS left the page. Wer wir sind now states teaching at universities in Austria and Germany and the role of technical partner in funded projects, as the vault records show.

### 2026-10-02 corrected Checks and knowledge after the site cleanup

- Source: read-only audit of this repository against the current site
- Target: `tools/check.cjs`, `tools/shoot-tools.cjs`, [testing](testing.md), [project](project.md), [design](design.md), [data](data.md), [INDEX](INDEX.md)
- Result: the page checks fail on any route that does not answer 200, which a missing route serving the site's 404 page had passed before, and a failed screenshot recipe ends the run with an error. The documented syntax check loops over every script, because `node --check` reads only its first file. The knowledge names the navigation pill fancy (research) tools, drops the client institutions and the institute behind GAMS from the page description, and fixes smaller stale statements.

### 2026-10-03 integrated Knowledge and scripts move into the site repository

- Source: operator request to have everything about the page in one place
- Target: `knowledge/fancy-research-tools/`, `scripts/fancy-research-tools/`, `CLAUDE.md` and `AGENTS.md` of the site repository, [ADR-015](specification.md#adr-015-knowledge-and-scripts-move-into-the-site-repository), [INDEX](INDEX.md#storage-zones), [testing](testing.md#how-to-run)
- Result: the knowledge base, the image prompt logs and the scripts left DigitalHumanitiesCraft/fancy-research-tools, which keeps a README pointing here. The scripts find the site root from their own location. Earlier journal entries keep the paths that were valid at their date.

### 2026-10-19 corrected Meta description within search snippet length

- Source: SEO check of dhcraft.org, operator approval of the shortened wording
- Target: `description` in both languages of `src/i18n/fancy.ts`
- Result: the description fell from 250 (DE) and 252 (EN) characters to 153 and 156, under the commonly cited guideline of about 160 characters for a search snippet, which search engines actually truncate by pixel width. It keeps agentic engineering, the results, frontier language models and the three forms of collaboration, and drops coding agents and the list of sectors.

### 2026-10-21 integrated Uniform links and Research Mission Control withdrawn

- Source: operator feedback on the live page
- Target: tool and method rows in `src/i18n/fancy.ts` and `src/components/fancy/FancyPage.astro`, knowledge per [ADR-016](specification.md#adr-016-uniform-links-no-ability-icons-research-mission-control-withdrawn)
- Result: repository links carry one label and the GitHub mark, Promptotyping, Grounded Vault and the bibliography link their videos, Promptotyping also its blog post. Grounded Vault and the Agentic Edition Pipeline lost their evidence link, the ability icons and legend left the page, research previews carry a not-finished note, and Research Mission Control left the methods. Verified by a production build and screenshots of both sections, not yet pushed.

### 2026-10-21 integrated Tools without evidence and request links

- Source: operator feedback that the link rows repeat what the page says elsewhere
- Target: tool rows in `src/i18n/fancy.ts` and `src/components/fancy/FancyPage.astro`, the amendment of [ADR-016](specification.md#adr-016-uniform-links-no-ability-icons-research-mission-control-withdrawn)
- Result: tools link only the tool, the repository and a video where one exists. coOCR/HTR and teiCrafter carry the chip Experiment and the not-finished note, teiCrafter reads as a template to fork.

### 2026-10-21 integrated Page slimmed and optimised after three reviews

- Source: operator decision to slim the page (commit d089227) and the decisions from three reviews of that state on copy, layout and knowledge base
- Target: `src/i18n/fancy.ts`, `src/components/fancy/FancyPage.astro`, `scripts/fancy-research-tools/shoot-og.cjs`, `public/fancy-research-tools/img/`, `CLAUDE.md`, [ADR-017](specification.md#adr-017-page-slimmed-to-offer-examples-methods-and-contact) and every document of this knowledge base
- Result: the lede says what fancy (research) tools are and puts learning in workshops and training first, the contact invites a conversation or material, the mail subjects carry no dash, and principles, process, fit lists, the models block and the maturity disclaimer stay off the page. The layout puts offers and methods on white with paper cards, in one or three columns, primary actions above a second row of links, the e-mail address once, Wer wir sind as an aside with its own h2 and the accent line outside the h1. Method images are no longer linked, Laufende Demo shows blue and Bestand gesichert green, the Research Mission Control images left `public/`, and share images exist per language. The card Gemeinsam entwickeln names work from a first prototype to the finished tool, and the example policy excludes non-commercially licensed content, client projects without consent such as Notker and a return of the Kulturpool demo, with no new examples in this round. Verified by `npm run build`, `tsc --noEmit`, `check.cjs` with and without `LINKS=1` ending in all checks passed, and full-page screenshots in both languages at 1440, 1024, 768 and 390 pixels. Not pushed.

### 2026-10-21 integrated Three levels per card, no who-we-are block

- Source: operator feedback on the local preview
- Target: tool and method cards and the contact section in `src/components/fancy/FancyPage.astro`, the about keys in `src/i18n/fancy.ts`
- Result: every card reads title, one paragraph with the not-finished note appended, and one row with maturity chip, button and links. The block Wer wir sind left the page. Verified by build, `tsc`, `check.cjs` and screenshots at 1440 and 390 px.

### 2026-11-05 integrated Page renamed to tools and workflows

- Source: operator decision of 2026-11-05, handed over by the session that updates the vault and the workshop deck for 9 and 10 November 2026
- Target: `src/i18n/fancy.ts`, `src/i18n/content.ts`, `src/i18n/excellence.ts`, `src/components/fancy/FancyPage.astro`, `src/components/Nav.astro`, the share images, `scripts/fancy-research-tools/shoot-tools.cjs`, `CLAUDE.md`, `AGENTS.md`, [ADR-018](specification.md#adr-018-page-renamed-to-tools-and-workflows) and the documents of this knowledge base
- Result: the page is called fancy (research) tools & workflows in title, metadata, share images, hero, lede, mail subjects, privacy statements, navigation pill and every link text of the site that names it. `#methoden` opens with the sentence that the tools above are built with these methods and workflows, and SZD-HTR reads SZD OCR/HTR Pipeline. The navigation folds below 1240 pixels with 20 pixels between its links, the brand stays on one line above that width, and the pill wraps in the open phone menu. The CorrespExplorer recipe skips the introductory tour and opens the timeline by its address, after the view bar lost its text labels. A test run into a scratch folder produced the timeline, the published screenshot was not retaken. Verified by `npm run build`, `tsc --noEmit`, the syntax check, `check.cjs` with `LINKS=1` passing every page check, with LinkedIn answering 403 to the script and 200 to a browser user agent and GitHub answering 504 once and 200 on a repeat, and a scan of `dist/` that found no content from `knowledge/`. Not pushed.

### 2026-11-05 corrected Knowledge base curated against the code

- Source: operator request to curate the repositories after the renaming, a reading of every document against `src/i18n/fancy.ts`, `FancyPage.astro` and the scripts, and a link check of every address in [data](data.md)
- Target: [data](data.md), [specification](specification.md#adr-017-page-slimmed-to-offer-examples-methods-and-contact), [method images](method-images.md), [design](design.md#binding-to-the-action-layer), `CLAUDE.md`
- Result: the privacy statement moved back among the facts on the page, target groups and teaching moved to the withdrawn facts, because neither appears on the page since 2026-10-21. The SZD OCR/HTR Pipeline row points to the renamed knowledge index `knowledge/INDEX.md` of its repository, which had answered 404 under its former name, and states the current checking tiers. ADR-017 records that chip, button and links share one row and that Wer wir sind left the page. The dormant Research Mission Control image task left the current task of the image brief. The rules name the opening sentence of `#methoden` as the one exception to standing explanatory prose.

### 2026-11-10 integrated Examples audited, screenshots retaken, advert video prepared

- Source: operator commission of 2026-11-10 to improve copy and interface, finish every example and integrate the advert video, an audit of every tool and method against the default branch of its repository by a subagent, and a browser inspection of every demo at 1440 and 390 pixels in the light and the dark colour scheme
- Target: `src/i18n/fancy.ts`, `src/components/fancy/FancyPage.astro`, `scripts/fancy-research-tools/shoot-tools.cjs`, the screenshots and the new folder `video/` under `public/fancy-research-tools/`, [data](data.md), [design](design.md), [plan](plan.md#open-points), [ADR-019](specification.md#adr-019-advert-video-in-the-hero-and-licence-in-the-tool-rows), `CLAUDE.md`
- Result: every demo and every link answers. The description of the SZD OCR/HTR Pipeline names the three states an object can have, since a machine transcribes and does not check, and no longer speaks of a whole estate while a rerun of failed objects is pending. The description of coOCR/HTR says that a reading stands beside the page image, since line and image region are linked only where coordinates exist. Each tool row states its licence. The not-finished note lost its request form. All five screenshots were retaken, the start page of the Stefan-Zweig-Bibliographie had changed and has a new alt text, and the CorrespExplorer recipe accepts the new spelling of the button that skips the tour. Two maturity sources in [data](data.md#tools) had gone and point to the repositories now. The hero holds the advert video as a file of the site, switched on by the YouTube address in `fancyAdvert`. Found and left to the operator or the tools' repositories: sample images of coOCR/HTR without recorded source, no recorded consent of the archive behind the two Stefan Zweig examples, sideways scrolling of the SZD demo on a phone, fonts from a public font service in two demos, and no dark scheme in any demo. The page keeps the site's layout, navigation, footer and light theme. Verified by `npm run build`, `tsc --noEmit`, the syntax check, `check.cjs` with `LINKS=1` against the preview, where LinkedIn answered 403 to the script as before, and `check.cjs` against the development server with the video shown, where only the development toolbar raised findings. `dist/` holds nothing from `knowledge/`. Not pushed.

### 2026-11-10 integrated Three levels per entry, code figures for four methods, video accepted

- Source: operator review of the local page on 2026-11-10, passed on by the coordinating session, with the words "das Video finde ich sehr gut" and the request recorded verbatim in [design](design.md#operator-feedback), the decisions of the same day in `brand-assets/web/design.md`, and the main figures of Promptotyping, Grounded Vault and Second Brain Vault in their local clones
- Target: `src/components/fancy/FancyPage.astro`, the new `src/components/fancy/MethodFigure.astro`, `src/i18n/fancy.ts`, `scripts/fancy-research-tools/shoot-og.cjs`, the share images, the removed files `method-*.webp`, [ADR-020](specification.md#adr-020-three-levels-per-entry-and-code-figures-for-four-methods), [data](data.md#method-figures), [design](design.md), [plan](plan.md#open-points), `CLAUDE.md`
- Result: every tool row and method card reads title with maturity chip, one paragraph and one row of text links. Buttons, the GitHub mark, the hero button row and the caption under the video are gone. The four method cards, Second Brain Vault among them, carry inline SVG figures derived from each method's own main figure, and the Agentic Edition Pipeline has a figure drawn from its README. The generated images and their caption left the page. The page shows the accepted video without waiting for the YouTube address. An interface plan preceded the rebuild and held no direction question. Verified by `npm run build`, `tsc --noEmit`, the syntax check, `check.cjs` with `LINKS=1` against the preview, where only LinkedIn answered 403 to the script as before, playback of the video in the built German and English page without a request to another host, and screenshots of both pages at 1440 and 390 pixels in the light scheme. `dist/` holds nothing from `knowledge/`. Not pushed.

### 2026-11-10 integrated Stronger screenshots and a redrawn pipeline figure

- Source: operator review of the published page on 2026-11-10, recorded in [design](design.md#operator-feedback), and a check of every public target of the page by the coordinating session
- Target: `scripts/fancy-research-tools/shoot-tools.cjs`, the screenshots of teiCrafter, CorrespExplorer and the SZD OCR/HTR Pipeline, `src/components/fancy/MethodFigure.astro`, `src/i18n/fancy.ts`, [data](data.md#images), [plan](plan.md#open-points)
- Result: CorrespExplorer shows the map of its reference dataset, the correspondence of the Hugo Schuchardt Archiv, and its row names the licence of the sample data. The SZD entry shows a handwritten letter by Stefan Zweig with facsimile, transcription and the note that a person checked it. The teiCrafter link opens the editor with its public example through the deep link `#example=szd`, where it opened an empty editor before, and the screenshot shows that example. The three recipes use a smaller window, so the views stay readable on a card. The figure of the Agentic Edition Pipeline is one row of six stations with icons, coloured by who acts, with the return of corrections, the project knowledge and the result. The prepared new name of the SZD entry waits for the operator's word. The facsimiles on two screenshots are a rights question recorded in the plan. Verified by `npm run build`, `tsc --noEmit`, the syntax check, `check.cjs` with `LINKS=1` against the preview and screenshots at 1440 and 390 pixels in both languages. Not pushed.

### 2026-11-10 integrated Example renamed SZD-HTR, home page definition of Promptotyping aligned

- Source: decision passed on by the coordinating session on 2026-11-10, covered by the operator's general consent to its recommendations, to call the Stefan Zweig tool SZD-HTR everywhere with the line Transkription und Prüfung des Nachlasses von Stefan Zweig, and its request to bring the home page in line with the definition of Promptotyping that the start page of the Promptotyping repository carries since that day
- Target: `src/i18n/fancy.ts`, [data](data.md#tools), [plan](plan.md#open-points), and outside this page `src/i18n/excellence.ts` and `src/i18n/content.ts` of the home page
- Result: the example reads SZD-HTR in both languages, and its paragraph opens with the line on transcription and review, so the entry keeps three levels. The viewer header and the README of the tool's repository carry the same name and line in a local commit there. On the home page Promptotyping is a working practice that translates research data and their contexts into research artefacts through Knowledge Engineering, Context Engineering and Agentic Engineering, the link reads Die Spezifikation der Arbeitspraxis, and the training card names Knowledge, Context und Agentic Engineering. The link to the Promptotyping skill still points to the repository `promptotyping-skill`, unchanged. A reading of the home page on screen in both languages found a light scheme under a dark system setting, no sideways scroll at 390 pixels and no request to another host. Verified by `npm run build`, `tsc --noEmit` and `check.cjs` with `LINKS=1` against the preview. Not pushed.

### 2026-11-11 corrected Figure language per page version, ordinary navigation entry

- Source: operator feedback of 2026-11-11 on the German page and the site header, recorded in [design](design.md#operator-feedback)
- Target: `src/components/fancy/MethodFigure.astro`, `src/i18n/fancy.ts`, `src/components/Nav.astro` of the site, [data](data.md#method-figures), [design](design.md#interaction-patterns)
- Result: the German page labels the figures of Promptotyping and Grounded Vault in German except for the methods' own terms, Second Brain Vault says Repo-Verzeichnis, and the result of the Agentic Edition Pipeline stands clear of the correction label. The offer page is an ordinary entry of the site navigation without pill, gradient or mark, in both languages and in the phone menu. The arrow knowledge curation of the Promptotyping card was compared with figure 1 of the manuscript repository, where it ends at Distillation, and left as it is for the operator's decision. Verified by `npm run build`, `tsc --noEmit`, `check.cjs` with `LINKS=1` against the preview and screenshots of both language versions at 1440 and 390 pixels. Not pushed.

### 2026-11-11 corrected Advert video removed from the page

- Source: operator instruction of 2026-11-11 to remove the video from the page entirely
- Target: `src/components/fancy/FancyPage.astro`, `src/i18n/fancy.ts`, `public/fancy-research-tools/video/`, `scripts/fancy-research-tools/shoot-og.cjs`, [specification](specification.md#adr-021-advert-video-removed-from-the-page), [data](data.md#advert-video), [design](design.md)
- Result: the hero holds its text alone, the page has no video element, and the video file, its poster and its captions are no longer served. The production sources in `dhcraft-promo` and the upload on YouTube stay.

### 2026-11-14 integrated Handoff dissolved into the journal

- Source: the operator's decision of 2026-11-14 that a Promptotyping repository no longer keeps `knowledge/handoff.md` and that the journal opens with what is open
- Target: this journal, `CLAUDE.md`, [INDEX](INDEX.md)
- Result: the handoff held no open point, so nothing was carried over. Its process rule, to check source and target, integrate durable content, record the transition here and then remove the point, now applies to the points under Open.

### 2026-11-18 integrated Facsimile question closed, CorrespExplorer interface plan superseded, handoff

- Source: three decisions of the operator of 2026-11-18, passed on by the Research Coordination, and the state report of the same day read against Git
- Target: this journal, [plan](plan.md#open-points)
- Result: the facsimiles of letters by Stefan Zweig on the screenshots of teiCrafter and SZD-HTR may be used, so that open point left the plan. The sample images of coOCR/HTR may be used as well, as the tool's repository records in commit 7e71412 of `knowledge/IMPROVEMENTS.md`, so the example stays and that open point left the plan too. Terms of use per image are still not recorded there. The interface plan for CorrespExplorer of 2026-11-10 with its six direction questions is superseded, because the CorrespExplorer session keeps its own plan in that repository's `knowledge/plan.md`. Open was rewritten as the complete list of the state report. All repositories this work touched were level with origin on 2026-11-18.

### 2026-12-21 Crafter family

The offer now distinguishes trying an example from adapting a research template. The approved introduction links to Promptotyping and the cards describe what a new team can reuse. Both languages passed the build, type, keyboard, accessibility and link checks.
