# Specification — Recovery from Long Covid resource menu

| | |
| --- | --- |
| **Status** | Published (v1) |
| **Live site** | https://stubble99.github.io/gez-long-covid-resource-menu/ |
| **Repository** | https://github.com/stubble99/gez-long-covid-resource-menu |
| **Prepared** | 20 December 2026 |

## 1. Purpose

Gez Medinger’s YouTube update *“Recovery from Long Covid has been a long time coming…”* (25 October 2026) links to many videos, papers and other resources. This project turns those links into a navigable, shareable menu so a reader can:

1. See each recommended video and the resources linked from its description in one place.
2. Understand what each linked research paper or case series is for and what it reports, before opening it.
3. Search across everything.

## 2. Source and scope

**Primary source:** https://www.youtube.com/watch?v=dnKwaF9EcRY (channel `@rundmc1`, Gez Medinger).

**In scope**

- Every direct link in the source update description.
- Every direct link in the descriptions of the six videos recommended in the update.
- One additional mitochondrial-dysfunction interview linked from the fasting videos, and the links in its description that are cited by the menu.

**Out of scope**

- Links found inside third-party web pages, social-platform posts or podcast link hubs.
- Videos linked beyond the second level of the above.
- Comments, transcripts and video content itself.
- Verifying clinical claims or assessing treatments.

Duplicate targets are consolidated into one entry. Shared links appear under each video that cites them.

## 3. Users and use cases

| User | Need |
| --- | --- |
| Person with Long Covid or a carer | Follow a topic from video to the supporting evidence without hunting through descriptions |
| Clinician or researcher | Quickly find the underlying papers, trials and reviews with a plain-language note on design and limits |
| Viewer of the source video | Find a specific linked resource (for example, a trial register entry) |

## 4. Content model

The menu holds 60 items across three data sets, defined as JavaScript arrays in `index.html`:

| Data set | Count | Fields |
| --- | --- | --- |
| `start` — source update and its non-video links | 4 | tag, title, description, URL, label |
| `videos` — recommended videos | 6 | tag, title, description, URL |
| `resources` — linked items | 50 | tag, title, description, URL, “found in” label |

Further structures:

- `relatedByVideo` — maps a YouTube video ID to grouped URL lists (for example *Research & further reading*, *Related videos*, *Clinical trials*). Each URL is resolved to a title and description by `relatedItem()`, which matches YouTube links by video ID (so `youtu.be` and `youtube.com/watch` forms are equivalent) and other links by normalised host and path.
- `researchBriefIds` — maps a resource title to a brief ID, which drives the “Purpose & findings” links.
- Research briefs — 32 HTML sections inside `<template id="researchBriefs">`, copied into `#briefs` at load. Section IDs follow `brief-<id>`.

### Recommended videos

| Tag | Title | Related links |
| --- | --- | --- |
| Fasting 1 | Extended Fasting: An Effective Intervention for Long Covid? | 9 |
| Fasting 2 | Extended Fasting: What Does it Actually Involve? | 7 |
| Fasting 3 | Which Long Covid Symptoms Did Extended Fasting Help? | 8 |
| Fasting 4 | The Complex Interaction Between MCAS & Dysautonomia | 7 |
| EMDR | My EMDR Experience \| Make Visible Podcast #25 | 11 (Gez's extract plus 10 editor-added evidence links) |
| rTMS | Could This NHS Treatment Work For Long Covid? | 14 (5 from Gez's description plus 9 editor-added evidence links) |

### Research briefs (32)

DecodeME genetic risk factors · ME/CFS pathomechanisms (JCI) · circulating viral antigens (Swank et al.) · long-term fasting case series (Grundler et al.) · autophagy and spike-protein pathology · skeletal-muscle disturbance in Post-COVID/ME/CFS · neurological symptoms of ME/CFS · unifying hypothesis of ME/CFS · Mayo Clinic rTMS case series · non-invasive brain stimulation systematic review · rTMS in Long Covid systematic review.

Editor-added EMDR evidence (10): remote versus in-person EMDR in long-COVID trauma (Russo 2024; a randomised comparison with no untreated group) · Cochrane review of psychological therapies for chronic PTSD (2013) · four newer PTSD meta-analyses (Wright 2024 individual participant data; Simpson 2025 clinical and cost-effectiveness; Villegas-Ortega 2025 versus waiting list; Yang 2026, 65 studies) · CovEMERALD randomised pilot of EMDR after COVID-19 intensive care · randomised trial of EMDR for fibromyalgia · systematic review of EMDR for chronic pain · BMJ living systematic review of Long Covid interventions (context; its abstract does not name EMDR).

Editor-added rTMS evidence (9 links, plus briefs for the two registered trials already in Gez's description): sham-controlled case series (Sakib 2024) · retrospective iTBS cohort in Long Covid depression (Noda 2026) · two sham-controlled tDCS randomised trials, one null and one positive (Klírová 2024; Oliver-Mas 2023), labelled as tDCS, not rTMS · NICE guidance on rTMS for depression · two uncontrolled rTMS case series (Sasaki 2023; Noda 2022) · two reviews that pool Long Covid randomised trials (Tamariz 2026; the 2025 eClinicalMedicine meta-analysis, which analysed tDCS but not rTMS).

Each brief contains: **Purpose**, **What the study reports / proposes**, **Interpretation & caveats**, and source links. Study design (for example case series, narrative review, hypothesis) is stated in the metadata line.

## 5. Functional requirements

| ID | Requirement |
| --- | --- |
| F1 | The page opens with a medical-information notice before any resource content. |
| F2 | A “Start here” section lists the source update and its non-video links. |
| F3 | Each recommended video is a full-width card with a **Watch video** button and a collapsed **Related information · N links** panel. |
| F4 | The panel groups links by type. Each link shows its title, a one-line description, and — where a brief exists — a **Purpose & findings** link. |
| F5 | A collapsed **Complete resource index** lists every item as a card as a secondary cross-reference. |
| F6 | **Purpose & findings** links scroll to the matching brief on the same page. |
| F7 | A search box filters items by title, description, tag and (for videos) related-link text. The count line reports “N of 60 menu items shown”. |
| F8 | When a search term is entered, the resource index opens, and any video panel containing a match opens; clearing the term collapses them. |
| F9 | External links open in a new tab with `rel="noopener"`. |
| F10 | `research-briefs.html` presents the same briefs as a standalone page. |

## 6. Non-functional requirements

- **Static and self-contained:** no build step, no server, no external scripts, no network calls at runtime. Two HTML files plus documentation.
- **Hosting:** GitHub Pages from `main`, root folder, default domain, HTTPS enforced.
- **Design language:** IBM Carbon-inspired — IBM Plex Sans with Arial fallback, flat rectilinear layout, grey/white surfaces, `#0f62fe` interactive blue, `#161616` header, colour used sparingly.
- **Responsive:** single-column layout below 600 px; cards use an auto-fit grid above that.
- **Accessibility:** semantic headings, native `<details>`/`<summary>` for disclosure, labelled search input, visible link text; the notice uses a left border and text rather than colour alone.
- **Performance:** about 37 KB of HTML for the main page; no images.

## 7. Content and editorial rules

1. Titles, links and descriptions come from the source descriptions; summaries are navigation aids, not endorsements.
2. Briefs state the study design and keep hypothesis, association and demonstrated effect distinct.
3. Where a source description is truncated, the entry says so. One paper (*A unifying hypothesis of ME/CFS pathophysiology*) links to a title search because the video description truncates its URL.
4. Fasting content must carry the caution that the source videos advise medical consultation and supervision.
5. The site gives no treatment recommendations.
6. Editor-added links (not in the source video descriptions) sit in a separately labelled group ("Added evidence — not in Gez's description"), and the video card carries a note saying so. Currently this applies to the EMDR and rTMS videos.
7. A searched evidence gap is stated rather than filled: as of 21 December 2026, searches with two tools (Tavily and Consensus) found no randomised trial testing whether EMDR improves Long Covid or ME/CFS symptoms against no treatment or usual care; the closest, Russo 2024, randomised people to remote or in-person EMDR and had no untreated group. The added items are RCTs and reviews in related populations (PTSD, COVID-19 ICU survivors, fibromyalgia, chronic pain) and each brief says so.
8. rTMS evidence gap: as of 21 December 2026, searches (Tavily, Consensus) and reads of both registry records found no published sham-controlled randomised trial of rTMS in Long Covid. The UCLA pilot (NCT06586398) is listed as completed with 10 participants and safety as its primary outcome, with no results seen; the Amsterdam UMC trial (NCT07278206, 66 planned, fatigue primary outcome) is recruiting. Registry records are described as plans, not results.

## 8. Repository layout

```
/
├── index.html            Main menu with embedded research briefs
├── research-briefs.html  Standalone research briefs page
├── README.md             Overview, scope, sources, medical notice
└── spec.md               This specification
```

## 9. Update procedure

1. Edit the relevant file locally or in the GitHub web editor.
2. To add a resource: append to `resources`, add its URL to the right group in `relatedByVideo`, and (for research) add a title→ID entry in `researchBriefIds` plus a `brief-<id>` section in the template and in `research-briefs.html`.
3. Check the page: related-link titles resolve (no raw URLs shown), every `#brief-…` link has a target, and the search count equals the number of items.
4. Commit to `main`. GitHub Pages redeploys in about a minute.

## 10. Verification performed (v1)

- JavaScript syntax check with `node --check`.
- Browser checks: related-link titles for shortened `youtu.be` links resolve correctly; search for “Mayo Clinic” returns 2 items and opens the resource index.
- Live site: six video cards render; all 12 in-page `#brief-…` links resolve to existing sections.

## 11. Known limitations and open items

- Link targets were captured on 20 December 2026 and have not been monitored for link rot.
- The related-links panels are curated from video descriptions; later edits to those descriptions will not be reflected automatically.
- Brief content is concise and based on abstracts and publisher pages; some cited items are early-access or newly published and may be revised.
- Search matches text only; it has no synonym handling or tag facets.
- No analytics, print stylesheet or language versions.

## 12. Possible next steps

- Add a link-check script (GitHub Action) to flag broken URLs.
- Add tag filters (for example Paper, Trial, Video, Practical).
- Add brief pages for the rTMS trial registry entries.
- Re-run the EMDR search periodically; add any Long Covid or ME/CFS trial if one is published.
- Add a short “last verified” date per entry.
