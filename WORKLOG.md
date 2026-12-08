# Work log

## 2026-12-08

### Illustrate every first-author paper on Publications

- Found that the Palomar 5 publication entry lacked figure metadata. Reused the already published Figure 5 crop with descriptive alt text and caption.
- Documented the image fields for future first-author journal entries and updated PLAN and CHANGELOG.
- Production-safe Jekyll build and git diff --check passed. Checked that both first-author entries render clickable PNGs with alternative text and captions.
- GitHub Pages built e22876b at 22:38:18 Asia/Shanghai. Verified both first-author entries and matched both live PNGs to their repository files.

### Align the two Galactic science introductions

- Rewrote both homepage research rows as two similarly sized paragraphs covering data, methods and scientific results.
- Placed each journal DOI in a matching standalone link below the text. Removed the inline proper-motion DOI, the generic Publications link and the citation in the proper-motion caption.
- Production-safe Jekyll build and git diff --check pass. Rendered HTML confirms 72 words per topic, matched link placement, two descriptive captions and scope limited to Galactic science.
- GitHub Pages built 368df2c at 22:17:59 Asia/Shanghai. The live Galactic science section matches the validated build.

### Publish the formal Palomar 5 journal record

- Goal: update the existing Palomar 5 record and homepage for DOI 10.3847/1538-4357/aec258.
- Sources: verified IOP citation metadata and publisher-deposited Crossref record against ORCID and arXiv v2. Online December 8, issue December 10, The Astrophysical Journal 1013(1), 118. Use online date and IOP spellings for all 12 authors.
- Files: homepage DOI link, publication detail and list, source notes, changelog and continuity docs. The existing detail URL and arXiv link carry forward. List now shows 11 journal articles, two first-author papers and nine co-authored papers.
- Commands and checks: status/branch/fetch/history, curl for primary records, production-safe Jekyll build, focused generated-HTML assertions for the three pages, and git diff --check. All passed.
- Deployment: GitHub Pages built 5655c8c at 22:09:51 Asia/Shanghai. Live homepage, list and detail all show the expected DOI, first-author placement and journal citation. No remaining issues for this update.

## 2026-11-04

### Remove redundant authorship reminders from publication summaries

- Goal: remove `(including Yun-Ao Xiao)` after `et al.` in co-authored publication entries.
- Recovery: status/branch/fetch/history and WORKLOG/PLAN inspected; main ahead one prior export-documentation commit; .DS_Store untouched.
- Root cause: publication-entry.html added a conditional co-author suffix to every abbreviated author line. Removed that conditional only. Full author lists and name emphasis retained.
- Files: _includes/publication-entry.html, WORKLOG.md, PLAN.md.
- Commands: bundle exec jekyll build; generated-HTML assertions; git diff --check.
- Validation: production build passes; all 11 entries and full-author disclosures retained; no `(including` in rendered publications.
- Separate cleanup: user rejected the independent ChatGPT Showcase. Deleted /Users/island/Desktop/chatgpt_research_showcase and /tmp/yunao-research-showcase.tar.gz. No GitHub showcase repository existed; the source provider was Sites/Cloudflare artifact hosting.
- Cloud cleanup limit: Sites has no exposed delete tool; native app control is blocked and Sites management browser navigation timed out. Follow-up get_site found public access; changed to custom owner-only, verified one owner, zero groups/external visitors. Site appgprj_6aea8c24ed0c8191af6fa5dea4a432fb and its managed source still require permanent deletion through Sites UI (slug yunao-xiao-research). Do not recreate it.
- Deployment: 6f104571ff83acb7fc18a5c1592f38911b005662 pushed to main; GitHub Pages built without error at 2026-11-04 09:56:36 Asia/Shanghai. Live HTML verified: no including suffix; all 11 entries and author disclosures retained.
- Next: cloud permanent deletion remains a manual Sites UI action; homepage correction is complete.

## 2026-10-27

### Export the complete stream animation as a temporary desktop GIF

- Goal: save the current six-stream animation from 0 to 3 Gyr on the Desktop, then remove the one-off export program.
- Recovery: status/branch/fetch/history and WORKLOG/PLAN read; main/origin synchronized at 35e199d; existing .DS_Store untouched.
- Export: reused the actual canvas renderer and model in temporary headless Chrome; default view, 48 Myr/s, 1280×720, 20 fps, 1,251 frames including both endpoints. Added a time readout and tail legend to the exported canvas.
- Output: /Users/island/Desktop/stellar-stream_0-3Gyr.gif; 30,462,575 bytes; 62.55 seconds; infinite loop.
- Commands: temporary Node/Playwright capture, ffmpeg palettegen/paletteuse, ffprobe, Pillow full-frame decoding and first/final-frame visual inspection.
- Validation: six streams throughout; exact 0/3000 Myr endpoints; all 1,251 GIF frames decode with 50 ms delays; loop count zero; copied output hash verified.
- Cleanup: removed .local/temporary-stream-gif entirely, including export script, browser fixture, PNG frames, palette and QA files. No dependencies installed and no website source/assets changed.
- Remaining issues: none. Next: continue homepage work only when requested; this export requires no deployment.

### Emphasize Skills keywords, link project names and briefly show core labels

- Goal: bold important Skills terms and link named projects/facilities; remove moving core labels after the opening frames.
- Recovery: main/origin synchronized at a14fe81 after status/branch/fetch/history and WORKLOG/PLAN reads; existing .DS_Store untouched.
- Links: reused established institutional links; verified CSST data-system page and Yunnan University Mephisto article, plus public SHARP and gotta-asteroid-known repositories. NERSC, Xinglong, Hale, Blanco/DECam and LHAASO also linked in Skills.
- Files: about.md markup only; stream.js fades desktop labels from 40 to 100 Myr and omits them afterward; model/instructions/plan updated. Six-stream data, speed, colors and detailed prose retained.
- Validation: production-safe Jekyll build, JS syntax and whitespace checks pass. Text extraction confirms prose unchanged, with four items, 22 strong terms and nine links. Browser confirms all emphasis at weight 600, no overflow/errors, six labels at 0 Myr and none at 100 or 2400 Myr. Model data/footer unchanged. Screenshots: .local/skills-emphasis-links.png and six-streams-unlabeled.png.
- Deployment: 8ce9e5c pushed to main; exact Pages commit built without errors at 2026-10-27T08:50:11Z (16:50:11 Asia/Shanghai). Live HTML confirms four items, 22 emphasized terms and nine links; live versioned renderer SHA-256 matches source.
- Result: linked/emphasized Skills and opening-only type/mass labels are online.

### Add a six-stream population of globular clusters and dwarf galaxies

- Goal: three different-mass globular clusters plus three different-mass dwarf galaxies on varied orbits, with common leading/trailing colors.
- Recovery: main/origin synchronized at 9acf2fb; status/branch/fetch/history and WORKLOG/PLAN read. Existing .DS_Store left untouched.
- Investigation: current generator exports one fixed-mass Plummer progenitor; renderer assumes core index zero. Reviewed installed Gala 1.12 run/snapshot API and official mock-stream documentation before extending both formats.
- Generator: six separate Gala/Fardal integrations with Plummer masses/scales 2e4/15pc, 1e5/25pc, 5e5/45pc (clusters), 1e7/250pc, 5e7/450pc, 2e8/700pc (dwarfs). Distinct nodes/inclinations/speeds, 3 Gyr forward, 10 Myr frames and 12 Myr releases. Schema v2 records per-stream index ranges and orbit/mass metadata.
- Renderer: projects all six streams/cores in one coordinate system; shared #add2ff leading and #f1cf9a trailing colors; core markers use each Plummer scale; small desktop type/mass labels avoid overlap, wider framing fits the population. Caption counts and accessible canvas description updated; body content after the hero and footer are byte-identical.
- Data: 301 frames, 4,518 tracers plus six cores; gzip 3,843,030 bytes; 0.003 kpc quantization, maximum per-component error 1.5 pc. Maximum core relative energy drift 2.60e-9. 120 Myr smoke integration and full integration both pass finite-position, release-count, balanced-tail, energy and quantization assertions.
- Validation: decoded final binary checked for indices/coverage, distinct masses/orbital poles, core/tail membership, release masks and sentinel consistency. Python/JS syntax, production-safe Jekyll build, whitespace and generated HTML/asset/version checks pass. Browser confirms six streams at 2.4 Gyr, 2999 Myr wraps to 13–20 Myr while playing, pause/view/reset work; 1280/390/320 layouts have no overflow and error log is empty.
- Poster: captured the actual six-core canvas at exactly 0 Gyr via a temporary local capture page; final build removes the fixture. Screenshots: .local/six-streams-desktop.png and six-streams-mobile.png. Data and poster URLs versioned to avoid stale one-stream caches.
- Files: generate_stream.py, stream.js, binary/JSON, poster, hero caption/ARIA, home.css, model/README/continuity docs.
- Deployment: content 80f73a3 pushed to main; GitHub Pages built the exact commit without errors at 2026-10-27T08:42:03Z (16:42:03 Asia/Shanghai). Live HTML confirms six-stream caption/schema; CSS, renderer, JSON, binary and zero-time poster all match source SHA-256.
- Result: six different-mass/orbit streams with uniform tail colors are online.

### Restore four titled skill entries with substantive descriptions

- Goal: correct the interpretation of Skills: retain four titled points and expand the substance of each, rather than merely prefixing fragments with I or removing the item structure.
- Recovery: clean synchronized main/origin at 7439089 after status/branch/fetch/history and WORKLOG/PLAN reads.
- Evidence: existing homepage and earlier 374b8f7 copy supply the computing, pipeline, AI/agent, instrumentation and observing experience; no new credentials added.
- Files: about.md now has four titled articles with detailed first-person paragraphs; home.css restores readable label/content rows with mobile stacking; README/instructions corrected. Animation and other content unchanged.
- Validation: production-safe Jekyll build and whitespace checks pass. Browser confirms exactly four titled items with 65/69/70/65-word paragraphs, no overflow at 1280px or 390px, and a single-column title/body layout on mobile. Error log empty. Screenshot: .local/skills-four-detailed-items.png.
- Deployment: 5aa83ff pushed to main; GitHub Pages built the exact commit without errors at 2026-10-27T08:32:20Z (16:32:20 Asia/Shanghai). Live HTML confirms all four titled detailed entries; live stylesheet matches source byte-for-byte. Initial pre-build check saw the old HTML; a transient TLS failure on the CSS fetch was resolved by a successful curl retry.
- Result: four-item structure and substantive descriptions are online.

### Loop the stellar-stream animation and write Skills as first-person prose

- Goal: automatically restart playback at zero after the final frame; replace Skills fragments with normal I-based sentences.
- Recovery: main synchronized with origin at 719b1a0 after status/branch/fetch/history and WORKLOG/PLAN reads.
- Files: stream.js restarts at zero while remaining in playback; about.md now has four first-person paragraphs, with simple skills-copy styling replacing the definition list; README/model docs/instructions updated.
- Validation: production-safe Jekyll build and JS syntax pass. Browser set the timeline to 2999 Myr and resumed: it automatically wrapped to 10–16 Myr with the Pause button still active. Pausing holds at 164 Myr; Skills renders four first-person paragraphs, no definition list or horizontal overflow; browser error log empty. Screenshot: .local/skills-first-person.png.
- Deployment: 1d4c307 pushed to main; exact GitHub Pages build completed at 2026-10-27T08:27:21Z (16:27:21 Asia/Shanghai), without errors. Live Skills paragraphs verified; versioned CSS and animation-script SHA-256 values match source.
- Result: automatic looping and first-person Skills are online; no outstanding issue.

### Compact the GIF gallery and double stream playback

- Goal: four smaller GIFs on one row; double the current stream speed.
- Recovery: clean main/origin at d3e0893; status/branch/fetch/history and WORKLOG/PLAN reviewed.
- Files: home.css uses four equal columns, 16px desktop/8px mobile gaps; stream.js advances at 48 Myr/s (62.5 seconds for 3 Gyr); model docs and continuity instructions updated.
- Validation: production-safe Jekyll build, JS syntax and git whitespace checks pass. Browser confirms all four GIFs loaded, share one row at 213px each on a 1280px viewport, with no horizontal overflow; timeline advances and browser error log is empty. Screenshot: .local/gif-single-row.png.
- Deployment: a5ccabf pushed to main; GitHub Pages confirms exact commit built at 2026-10-27T08:23:14Z. Live versioned CSS and animation-script SHA-256 values match the source.
- Result: requested single-row gallery and doubled playback are online; no outstanding issue.

### Polish the stream scene, simplify captions and embed four observation GIFs

- Goal: implement the user's animation-focused revision: start at zero, faster playback, stronger galaxy art direction, remove defensive explanations/report-style captions, use Pal5 Figure 5 and the four Desktop GIFs.
- Recovery: clean main/origin at da256d0; status/branch/fetch/history, WORKLOG and PLAN read before editing. Same canonical checkout; no subagents.
- Scene: generated a transparent face-on galaxy texture with the built-in image_gen skill; exact source copy in images/milky-way-disk.png and prompt in docs/GALAXY_ASSET.md. Canvas projects it onto the disk with a feathered edge, warm core and restrained starfield; simplified cluster label and controls. Original Gala trajectories retained. Playback now starts at 0 Myr and advances at 24 Myr/s (previously 15); HTML output/slider and static poster start at zero.
- Copy: removed the entire About this model panel, the quoted non-reproduction statement, manuscript/figure-number notes and image-level phrasing. Captions now describe the visual content directly; search-method prose is concise and positive.
- Figures: inspected PDF page 10 and extracted the complete Pal5 Figure 5 into images/research/pal5-structure.png (1356×1293), retaining all four panels. Replaced the SHARP still sequence with a 2×2 gallery of the four exact Desktop GIFs.
- GIFs: sources 20251204_0000098_link0274.gif, 20251204_000009h_link0306.gif, 20251208_00000cR_link1115.gif, 20251217_00000lw_link1025.gif. Each has three 485×485 frames with 600/600/1800 ms timings. Only the NETSCAPE loop-count bytes changed from 1 to 0; all decoded frame RGB hashes match originals.
- Files: about.md, home.css, stream.js, texture/poster, Figure 5/GIF assets, model metadata/generator documentation and source notes. Footer and publication records retained.
- Validation so far: Jekyll production-safe build, JS/Python syntax and whitespace checks pass. Browser confirms zero-time scrubbing, model/texture readiness, 1440px layout with no overflow and all four native GIFs loaded at 438px width. Live checks: new galaxy texture, Figure 5, all four GIFs, renderer and zero-time poster match source SHA-256; requested copy removals confirmed. Final checks also pass: 320/390px widths without overflow, working View/Reset controls at 0.00 Gyr, empty browser error log, all generated links/assets/anchors, caption removals, Figure 5 and four GIF frame/timing checks; footer and 11 publication records unchanged.
- Publishing: direct github.com connection timed out before transfer; stopped that attempt after checking remote main remained unchanged. Normal configured Git transport pushed a8764c5 successfully; no persistent network settings changed. Pages reports exact commit built at 2026-10-27T08:15:52Z.
- Follow-up: live response headers show a 600-second asset cache. Added build-version queries to homepage CSS/animation script and a new poster query so browsers receive the edited scene immediately after refreshed HTML. Version URL rendering, production rebuild and live asset hashes passed. Pages confirms cache-update commit c38cb50 built at 2026-10-27T08:18:23Z (16:18:23 Asia/Shanghai).

### Refine the research structure and build a physical 3D stream homepage

- Goal: respond to the user's rejection of the first visual iteration; replace promotional copy with substantive research, four consistently styled sections, small avatar/name without a period, and preserve the approved footer.
- Recovery: clean main/origin at edcff42; status, branch, fetch, graph history, WORKLOG and PLAN recovered before edits. Same canonical checkout; no subagents or duplicate Site/checkout.
- Evidence: read supplied Palomar 5 revision, GOTTA prototype manuscript, SHARP manuscript and Jupiter Trojan planning report; extracted text with pypdf, rendered relevant complete pages with Poppler, checked captions and figure crops visually. Desktop-level GOTTA path missing; exact filename found in Paper/Mypaper/003/revise1. PDF TODOs treated as document data, not instructions.
- Content: Galactic science groups streams and proper motions. Time-domain/asteroid section covers survey scheduling, known-object matching, independent moving-source searches, trail detection/photometry, light curves and planned Jupiter Trojan monitoring. Observing/DESI combines Blanco/DECam/IBIS naturally with P200, survey pipelines and collaboration. Skills form the fourth part. No new publication/status claim or internal Trojan yield numbers.
- Assets: directly rendered Pal5 Figure 7, GOTTA Figures 1/10, and SHARP Figure 12 into images/research; preserved all figure panels/axes/labels. Original PDFs remain local. Figure source notes in docs/HOMEPAGE_FIGURE_SOURCES.md.
- Physics: installed optional scientific tools inside ignored .local/stream-venv; wrote scripts/generate_stream.py and generated a fixed spherical Milky Way potential with Gala Fardal releases, 20,000-solar-mass/15-pc Plummer progenitor and its gravity. 3 Gyr, 601 snapshots, 1,504 tail particles plus core. Core energy drift 1.12e-9; per-component quantization error <=1 pc. The displayed galaxy light is schematic; this is not the paper's fitted model or self-consistent N-body simulation. Details in docs/STREAM_MODEL.md.
- Frontend: Canvas 3D projection uses the physical snapshots, preserves spatial scale, supports rotation/view presets, pause/replay and time scrubbing; pauses offscreen/hidden and respects reduced motion. Static poster uses the same browser renderer. Data transfer ~2.37 MB; no live-site scientific runtime/dependency.
- Files: about.md; new home.css/stream.js/data/figure assets/generator docs; head/scripts includes; punctuation in masthead; removed slogan intros from academic subpages; scripts excluded from publication. Footer source/design retained unchanged.
- Validation so far: Python syntax and actual scientific run passed; production-safe Jekyll build passed; browser 1440/390 checks show no horizontal overflow, 78/54px avatars, exactly four research headings, working time endpoints (0/3000 Myr), view changes and loaded figures. Mobile QA found and fixed scale-bar/caption overlap. Final internal link/asset/anchor checks, all four headings, rejected-copy absence, metadata/contact, 11 publications, 30 unique sitemap URLs, JS/Python syntax and git whitespace checks pass. Browser error log empty; 320/390/1440px layouts have no horizontal overflow. View reset and manuscript image loading also verified.
- Deployment: content commit `4519743` pushed to main; authenticated Pages API confirms exact commit built with no error at 2026-10-27T07:47:27Z (15:47:27 Asia/Shanghai).
- Live checks: correct four-section homepage and removed copy confirmed; remote model JSON/binary, renderer, manuscript figures and static poster match local SHA-256 values. Native live browser navigation timed out; interactive/browser QA was completed on the identical local production output, while online content/assets were verified via HTTPS.
- Result: all requested content/layout changes and the physical stream prototype implemented and deployed. Remaining scientific limitations are documented, not unresolved implementation work. Next: continue any user-directed visual adjustments from this checkout.

### Redesign the academic homepage and update observing/contact/search details

- Goal: implement the user's Apple-style UI request; record completed Blanco/IBIS observations, new phone, and weaker search visibility for Yunao Xiao/yunaoxiao.
- Recovery: clean main synchronized with origin/main at 12ac434; ran status, branch, fetch, graph history, WORKLOG/PLAN/README reads before edits. Used the designated checkout only.
- Design: followed Sites presentation/local-preview guidance and https://getdesign.md/apple/design-md. This is the existing GitHub Pages site; Sites hosting cannot directly deploy to its GitHub repository. No duplicate Site or checkout created.
- Files: homepage; home/archive/single/talk layouts; shared head/nav/footer/scripts/SEO; new site.css/site.js and decorative SVGs; configuration/navigation; publication category links; education/talk/teaching headings; README, search docs, changelog and continuity docs.
- Content: retained existing research paragraphs and publication records/statuses. Chile observing now explicitly completed with Blanco/DECam/IBIS; phone +1 (904) 983-7673 with tel:+19049837673. Fixed empty teaching archive link and Reduction spelling.
- Search finding: supplied Google email reports first impressions on Oct 6. Added yunaoxiao to existing Person aliases, Yunao Xiao to the search title, stable identity id/portrait/affiliation. Retained canonical URLs, verification, ORCID/GitHub and no social-profile additions. No ranking guarantee or new Search Console submission claimed; sitemap account report not rechecked.
- Commands: production-safe Jekyll build; Python rendered HTML/JSON-LD/link/sitemap checks; browser desktop/tablet/phone review; git diff checks. Initial visual QA caught nested Markdown rendering as literal tags; converted text blocks to semantic HTML and rebuilt. Link checker initially misclassified a protocol-relative external URL; corrected checker. System node absent; use the bundled runtime for JS syntax check.
- Validation so far: homepage content/metadata assertions pass; 30 unique sitemap URLs; responsive widths 1440/721/390/320 have no homepage overflow; mobile menu and native disclosures reviewed. Final internal link/asset/anchor, JSON-LD, five primary headings, all 11 publication URLs, JS syntax and git whitespace checks passed.
- Deployment: content commit `aa61526` pushed to main. Authenticated GitHub Pages API reports exact commit built, no error, 2026-10-27T07:03:32Z (15:03:32 Asia/Shanghai).
- Live validation: HTTPS homepage and stylesheet serve the new UI; completed observing, new clickable phone, Yunao Xiao title/yunaoxiao alias and Google verification confirmed. Publications retains 11 entries; teaching title/link correction is online. Empty analytics configuration no longer loads an unused tracker. Existing Twitter/X link is retained in the contact area.
- Result: requested refresh completed and deployed. Google ranking and the separate signed-in sitemap processing report remain external follow-ups. No additional indexing request or recurring automation created.
- Next: assess name-variant query impressions after Google recrawls, and maintain future content from this checkout.

## 2026-10-05

### Correct scope: remove unrequested homepage social-profile additions

- User clarified the goal is Google discoverability of the social accounts themselves, not adding accounts or extra identity text to the personal homepage. Stopped the previous approach immediately.
- Restored `_config.yml`, `_includes/author-profile.html`, and `_pages/about.md` exactly to their pre-addition state in `844a719`: removed the new visible name-variant paragraph, Instagram/TikTok sidebar entries, new social sameAs URLs, and TikTok alternate name. Earlier approved search metadata, ORCID/GitHub links and Google verification remain intact.
- Prior commit `d458f1d` had already deployed; this corrective commit must also be pushed and its live deployment verified. No external Instagram/TikTok settings or bios were changed.
- Commands: git status/log/diff; targeted restore from verified prior commit; Jekyll safe build and rendered-output assertions; git diff --check.
- Result: corrective commit `d186a8a` deployed successfully. Direct live HTTP check confirms the new paragraph and all Instagram/TikTok references are absent, and the Google verification tag remains. Refreshed local browser preview also shows the restored homepage.
- Next: discuss social-profile discoverability separately; do not add these accounts to the homepage or change external profile/privacy settings without agreed scope.

### Connect visible name variants and identify social-profile candidates

- Goal: connect Yun-Ao Xiao, Yunao Xiao, and xiaoyunao to the homepage and explain metadata/Search Console versus visible page content.
- Finding: Person metadata already uses Yun-Ao Xiao with alternateName values Yunao Xiao, xiaoyunao and 肖云奥, plus confirmed ORCID/GitHub sameAs URLs. No extra lowercase duplicates are needed.
- Changed: `_pages/about.md` adds a natural visible sentence about publication names, GitHub username, and ORCID. Search title/description/verification stay intact.
- Account lookup: user requested searching @xiaoyunao and confirming before adding. Public Instagram https://www.instagram.com/xiaoyunao/ exists, displayed name Yunao Xiao, bio To see the world; ownership confirmation requested. TikTok https://www.tiktok.com/@xiaoyunao displays Couldn't find this account; do not add an unverified link. Other same-name search results do not establish ownership.
- Commands: git status/branch/fetch/history; official Google/Schema.org reference reads; web search and public browser profile lookup; Jekyll safe production build; HTML/JSON-LD assertions; git diff --check.
- Validation: visible name variants and existing identity metadata/verification tag render correctly. Search Console inspection page still shows the accepted indexing request, not completed indexing; no repeat request submitted.
- User confirmed Instagram ownership and supplied corrected TikTok handle @yunaoxiao1007. Public TikTok page opens and shows handle yunaoxiao1007 / display name vvxiao. Added both URLs to Person sameAs; added TikTok handle as an alternate name and both accounts to the profile sidebar (`_config.yml`, `_includes/author-profile.html`). No external account bio/settings changed.
- Validation after profile additions: production build passed; visible Instagram/TikTok links match confirmed profiles, Person JSON-LD lists all four confirmed URLs and requested name variants, old incorrect TikTok candidate absent, title/description/Google verification preserved.
- Remaining: no account-identification blocker. Next: publish and check live name/profile changes; indexing timing remains controlled by Google.

### Verify Search Console ownership and request homepage indexing

- Verification tag commit `5a2369f` deployed successfully; exact tag confirmed in the live homepage head. Search Console reports **Ownership verified**, method HTML tag.
- Created/verified URL-prefix property https://xiaoyunao.github.io/ in the user's signed-in Google account.
- Submitted sitemap.xml. Submission accepted, but initial report says **Couldn't fetch / Sitemap could not be read**, with zero discovered pages. No detailed cause shown. Direct live HTTP/XML checks pass; Google live URL test is in progress.
- Home URL Inspection confirms **URL is unknown to Google**, no previous crawl/referring sitemap. Request indexing succeeded: **Indexing requested**, added to a priority crawl queue. This is not yet confirmation of indexing or search ranking.
- Online validation: descriptive title and description present; robots references the sitemap; 30 unique sitemap URLs; removed sample CV/blog URLs return 404. Local preview rebuilt with development URL and responds correctly when bypassing the environment proxy for localhost.
- Follow-up diagnosis: Google's live URL test at Oct 5, 2026 09:26:43 reports **URL is available to Google**, **Crawl allowed: Yes**, **Page fetch: Successful**, **Indexing allowed: Yes** for sitemap.xml. No website-side fetch/robots defect identified.
- Resubmitted the same sitemap once after the successful live test; submission accepted, but report still shows **Couldn't fetch**, type Unknown, zero discovered pages. Do not call this successfully processed. Underlying report cause is unconfirmed; Google documentation notes transient failures and automatic retry for several days.
- Remaining: Google must process sitemap and homepage request; actual indexing is not yet confirmed. Recheck the sitemap report later and investigate further if the error persists. Keep verification token permanently; no paid domain/server or scheduled monitoring.

### Deploy SEO changes and add Google verification tag

- SEO commit `c18d544` deployed successfully by GitHub Pages at 2026-10-05T12:22:08Z.
- User completed Google sign-in while work continued. Created the URL-prefix property for https://xiaoyunao.github.io/ and read its account-specific HTML tag directly from the verification dialog.
- Changed `_config.yml` to publish the supplied verification content value; verification/submission remain pending until this deployment is online.
- Validation: production-safe Jekyll build and rendered verification-tag assertion; development preview rebuilt and served successfully via direct localhost connection (the environment HTTP proxy returns 502 for localhost).
- Next: verify ownership in Search Console, submit sitemap.xml, and inspect/request homepage indexing.

### Prepare search visibility and Search Console verification

- Goal: improve Google discoverability using the existing free GitHub Pages address; user reports adding homepage links to ORCID and GitHub.
- Findings: live homepage/robots/sitemap return 200 with no indexing block. Template computed a description but omitted the standard meta tag; sitemap exposed sample posts, a 2199 duplicate URL, and fictional CV. Empty course-image placeholder also generated an indexable page.
- Files: `_config.yml`, `_includes/seo.html`, homepage and section metadata, utility pages/sitemap, README, docs/SEARCH_VISIBILITY.md, CHANGELOG.md, PLAN.md.
- Changes: descriptive homepage title with xiaoyunao, research description, Person alternate names/profile links, sharing image, GitHub sidebar link. Excluded unused template sources without deleting them; disabled future posts; kept actual teaching/talk/publication/education content. Utility pages use noindex and are omitted from XML sitemap.
- Commands: git status/branch/fetch/history; official Google verification/title documentation; Jekyll safe production build; Python rendered HTML/JSON-LD/XML assertions; git diff --check.
- Validation: production build passed; actual records and metadata verified; sitemap URLs unique with no sample posts/CV/future dates. Initial assertion caught Markdown treating the title's vertical bar as a table; title now uses plain-text HTML escaping.
- Search Console: opened the service in the in-app browser, which shows the signed-out landing page. Asked user for account-specific HTML verification tag. No verification token invented; property verification, sitemap submission and indexing request remain pending.
- Next: publish the validated SEO changes; insert the user's verification tag when available, deploy it, then complete verification and submit sitemap.

### Publish education and research-profile update

- Goal: push the user's approved second content iteration.
- Commands: git status/fetch/ahead-behind check; direct HTTPS git push; GitHub Pages builds API; live homepage and Education HTTP checks.
- Result: content commit `374b8f7` pushed to main; GitHub Pages reports built with no error at 2026-10-05T03:26:09Z.
- Validation: live homepage contains AI-assisted coding, DESI-2, active-asteroid monitoring, and Blanco; live Education contains September 2025 onward and the completed 2022–2025 master's dates. Branch synchronized after the content push.
- Files changed afterward: WORKLOG.md and PLAN.md record the completed deployment; both are excluded from site output.
- Remaining issues: none for this deployment. Next: continue refinements from this checkout when requested.

### Update education, skills, collaboration, and asteroid science

- Goal: update PhD education, add Blanco observing plans and language/AI/agent experience, describe DESI-2/IBIS participation, and strengthen the asteroid science narrative.
- Files changed: `_education/01.md`, `_education/02.md`, new `_education/03.md`, `_pages/education.md`, `_pages/about.md`, CHANGELOG.md, PLAN.md, and source notes in docs/PROFILE_SOURCES.md.
- Education: public ORCID confirms B.S. 2018-09 to 2022-07, M.S. 2022-09 to 2025-07, Ph.D. starting 2025-09 with no end date. Retained UCAS naming from the existing site and explicitly added NAOC as research institution. Preserved undergraduate minor, advisor, and thesis information.
- Content: named Python, Java, HTML and LaTeX; added AI-assisted coding/agent workflows; Blanco visit remains upcoming. DESI-2 and IBIS participation follows the user's statement, with primary-source links. Added active-asteroid monitoring goals, photometric/morphological diagnostics, mass-loss mechanisms, and volatile/physical-evolution motivation without claiming discoveries.
- Rendering fix: the generic archive include used empty title links and excerpt-only education content; education now renders complete records with working detail links and explicit descending start-year order. Removed malformed unclosed strong tags from original entries.
- Commands: git status/branch/fetch/history; ORCID educations API; primary-source web lookup; Jekyll safe build with development config; Python assertions on rendered text, education chronology and links; git diff --check; browser inspection of Education and homepage.
- Validation: build passed; requested terms and DESI-2/IBIS URLs render; all three education dates and ordering match ORCID; education detail links are non-empty; visual inspection passed.
- Remaining: no implementation blockers. This iteration is local and not yet pushed; earlier deployment remains online.
- Next: review current local preview and publish this iteration when requested.

### Publish homepage refresh

- Goal: push the approved homepage refresh to GitHub and verify deployment.
- Commands: git status/fetch/history; git push origin main; transport retries; final successful push with per-command `http.proxy=` and HTTP/1.1; GitHub Pages builds API; HTTP checks of live homepage and publications.
- Result: `main` advanced from `d133858` to `232f451`, preserving both local commits. GitHub Pages reports this exact content commit as built, with no build error (2026-10-05T03:04:44Z).
- Validation: live homepage includes cartoon_selfie.png and asteroid research; live publications page includes 10 journal articles, 9 co-authored papers, and arXiv:2607.19162. Local branch synchronized with origin after the content push.
- Transport findings: proxy-routed Git upload repeatedly timed out; direct HTTPS succeeded. No permanent Git/network settings changed. Prepared API fallback performed only a read: it detected the already-updated branch and exited without mutation.
- Files changed afterward: AGENTS.md, PLAN.md, WORKLOG.md record publishing authorization and verified deployment; these documents are excluded from website output.
- Remaining issues: none for this deployment. Next: continue homepage refinements from this canonical checkout when requested.

## 2026-10-04

### Refresh avatar, research, and publications

- Goal: replace avatar, rewrite My Research including asteroid work, complete public co-authored publications, and verify template extension/image support.
- Changed: `_config.yml`, `_pages/about.md`, `_pages/publications.md`, new `_publications/*.md` and publication include/styles, `_layouts/single.html`, avatar/style, `.gitignore`, README and continuity docs. Migrated the three outdated `_submits` records into `_publications`.
- Research: three themes—stellar streams/halo (Palomar 5), deep SDSS–DESI astrometry, and SMT/GOTTA asteroid scheduling/matching/photometry. Removed the stale “1st-year” qualifier. Used the existing public homepage, published proper-motion study, ASAS and GOTTA repository descriptions; no unpublished numerical results added.
- Bibliography: public ORCID contains 10 journal papers (one first-author, nine co-authored); arXiv author-name variants recover those 10 and one additional first-author Palomar 5 preprint. Added DOI/arXiv links, full author lists, concise summaries, and explicit preprint status. See docs/PUBLICATION_SOURCES.md.
- Avatar: exact byte copy of user-provided cartoon_selfie.PNG to images/cartoon_selfie.png; rounded-square CSS preserves the whole illustration. Publication figures now render; reused existing proper_motion.png.
- Commands: git fetch/status/history; ORCID public API, arXiv API, Crossref/publisher lookup; Homebrew Ruby 3.3 install; BUNDLE_PATH=.local/bundle bundle install; bundle exec jekyll build; jekyll serve with development config; Python metadata/output checks; git diff --check.
- Setup/debugging: Homebrew dependency install hit a bottle-metadata error; Ruby itself installed successfully and OpenSSL loaded. Initial build caught an undefined new Sass variable; replaced it with the template's existing text-color variable. Used arXiv English author names for CSST distortion paper because publisher metadata interleaves Chinese name components.
- Validation: Jekyll production and development builds passed; all 10 ORCID DOIs match, 11 arXiv IDs are unique, authorship and generated detail pages verified. Avatar SHA-256 matches supplied original. Maintenance files absent from generated output. Browser verified loaded images, 11 entries, expandable authors, desktop avatar, and no horizontal overflow at 1440px or 390px on the publications page.
- Remaining: user may supply additional non-public papers or updated Palomar 5 status. Existing unrelated template pages/placeholders remain for a later requested review. No push/deployment performed.
- Next: review local homepage/publications preview and refine text or add user-selected scientific figures; publish only when requested.

### Establish canonical workspace

- Goal: locate the existing personal homepage and establish its canonical local workspace.
- Found: `xiaoyunao/xiaoyunao.github.io`, an existing Jekyll/academicpages website.
- Workspace: `/Users/island/Desktop/personal_page`; cloned directly into the previously empty directory.
- Commands: `gh repo list xiaoyunao`, `gh repo clone xiaoyunao/xiaoyunao.github.io .`, `git status --short --branch`, `git branch --show-current`, `git fetch --all --prune`, `git log --oneline --decorate --graph -n 15 --all`, `git rev-list --left-right --count HEAD...@{upstream}`, `git remote -v`.
- Findings: branch `main` tracks `origin/main`; both pointed to `d133858` after cloning; existing README contains template instructions; no existing WORKLOG.md, PLAN.md, or repository AGENTS.md.
- Files added: `AGENTS.md`, `WORKLOG.md`, `PLAN.md` for workspace continuity. Existing website files remain untouched.
- Validation: clone and fetch succeeded; ahead/behind count was `0 0`; original checkout was clean. Documentation reviewed with `git diff --cached --check`; website build deferred because no website changes were requested.
- Remaining: no setup blockers; local dependency installation and website build have not been attempted.
- Next: await the user's homepage change request; perform all future maintenance from this checkout. Record setup in a local documentation commit; do not push or deploy during this task.
