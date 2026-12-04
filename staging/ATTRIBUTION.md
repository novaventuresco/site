# Attribution

<!-- Generated file. Rendered from pipeline/ATTRIBUTION.md on every run (D11). Do not edit this copy; edit the template. -->

---

## O*NET

This product incorporates information from the O*NET Database by the U.S.
Department of Labor, Employment and Training Administration (USDOL/ETA). Used
under the CC BY 4.0 license.

O*NET® is a trademark of USDOL/ETA.

CareerAtlas has modified all or some of this information. USDOL/ETA has not
approved, endorsed, or tested these modifications.

- **Source:** O*NET Database, USDOL/ETA — <https://www.onetcenter.org/database.html>
- **License:** CC BY 4.0 — <https://creativecommons.org/licenses/by/4.0/>
- **Release used:** `30.3`
- **Archive SHA-256:** `7758ec966fd91895b3d290b83c9f1f1d46730d37fdda4faac67104d1c0d2a780`
- **Downloaded:** `2026-08-16T19:00:36Z`
- **Generated:** `2026-12-04T17:58:55Z` by pipeline version `0.1.0`

### Modifications made

The following describes how the source data was transformed. CC BY 4.0 requires
that modifications be stated, and the specifics are what make the statement
meaningful.

- O*NET's published files were loaded into a project-defined relational schema. No values were altered, filtered, or reinterpreted at this stage.
- O*NET Importance and Level ratings were combined into a single per-item value for skills; the single published rating was taken for interests, work context and specific interest areas. All were scaled against declared scale bounds and grouped into four families — skills, interests, work context and specific interest areas — weighted equally. For 30 occupations O*NET has not rated on specific interest areas, those ratings were derived as the unweighted average of their published Primary-tier Related Occupations, and the occupation is marked in the payload as derived rather than rated. For 29 occupations O*NET has not rated on skills and work context, those ratings were derived as the unweighted average of their published Primary-tier Related Occupations, and the occupation is marked in the payload as derived rather than rated. A further 95 occupations were excluded: 77 residual "All Other" categories, 16 military occupations O*NET does not rate and 2 occupations with too few rated Related Occupations to derive from.
- Occupations were positioned in two dimensions by a UMAP projection of the descriptor vectors, and each was assigned a colour computed from its O*NET interest profile and a summary of the O*NET Specific Interest Areas it scores highest on.
- The 862 occupations O*NET has rated were grouped into territories and clusters by a hierarchical clustering of their projected coordinates; the 59 occupations whose descriptor vectors were derived rather than rated were each assigned to the grouping of their nearest rated neighbour in the same projection. Each grouping was assigned a name derived from the O*NET Specific Interest Areas its members carry, whether rated or derived as described above — the areas most of them share, reported with the proportion of members naming each, and flagged where two groupings could not be told apart by those areas — together with a colour computed from its members' O*NET interest profiles, and each territory a boundary polygon computed as the region of the map nearer to its members than to any other territory's, clipped to the convex hull of all occupations.
- A density surface was estimated over the projected coordinates of the 862 occupations O*NET has rated, and terrain geometry — elevation bands and contour lines — was derived from it, together with a sea-level threshold separating land from ocean chosen by a stated rule recorded alongside the artifact; the band and contour geometry is smoothed and simplified rather than emitted as traced, by parameters recorded alongside the artifact; a further 104 geometries were produced by intersecting those elevation bands with the territory boundaries of the occupation groupings, which are themselves derived from the same O*NET descriptors; the 59 occupations whose descriptor vectors were derived rather than rated contribute no density and were used only to place that threshold, so that none of them falls in the ocean.
- For 921 occupations, O*NET task statements and DWA links were matched against a project-authored lexicon of candidate physical objects; Software Skills entries were counted directly, without the lexicon. All three were aggregated into coverage and distinctiveness statistics. No values were altered. No O*NET text is reproduced beyond Software Skills category names.
- The projected coordinates, the territory and cluster assignments, and the terrain geometry derived from them were drawn to a single static image for human review. No occupation data was altered; the image is a rendering of artifacts produced earlier in this pipeline and adds no information to them.
- O*NET's own Summary Display Rank was reorganised into a three-level browse structure of six career interest types, 41 specific interest areas beneath them, and 921 occupations at the leaves, with an occupation appearing under every area and every interest type it belongs to rather than under one. For 30 occupations O*NET does not rate on interest areas, membership was derived from the areas shared by a majority of their published Primary-tier Related Occupations, and is marked as derived; where areas were shared equally, they are reported as equally ranked rather than placed in an order. O*NET's illustrative activities and illustrative occupations were carried through unchanged; the six interest types were additionally given plain-language names for a young audience.
- BLS National Employment Matrix percent-of-occupation figures were partitioned at sector level, filtered to a share floor, inverted, and joined to 890 O*NET-SOC codes at a stated precision loss; 31 occupations have no Matrix line item and are listed as excluded; the 4 level-3 industries whose title repeats their sector's are omitted as adding no information, removing 1542 entries across the occupation lists; and the self-employment bucket is relabelled 'Self-employed' from the source's 'Self-employed workers'. Base-year employment on each SOC code, all industries, is carried as published for 890 occupations; occupations sharing a SOC code carry its whole figure, which is never divided among them.
- BLS OEWS national cross-industry wage percentiles were joined to 919 of 921 O*NET-SOC codes and expressed as a ratio to the published all-occupations median, then cut into five bands. For 30 occupations OEWS publishes no row at the occupation's own SOC code and its broad SOC group's figures were used instead, marked as such; for 4 occupations OEWS publishes only hourly wages, and the ratio was computed against the national hourly median rather than converting to an annual figure. 2 occupations carry no band and state why. No wage value was altered, and none was imputed.
- O*NET's published Related Occupations were cut to the first 10 of the 20 ranked neighbours it lists for each occupation, and filtered to the 921 occupations on the map, leaving 9198 directed links; 12 were dropped because the occupation they name is not on the map, and are listed alongside the artifact. O*NET's own rank and tier were carried through unchanged. No relationship was added, removed on any other ground, reweighted, or inferred, and no similarity was computed.
- The artifacts of the preceding stages were combined into a single renderer payload of 921 occupations and 9198 directed links, joined so that each occupation carries its own coordinates, grouping, colour, interest areas, wage band and browse-tree membership in one record; 919 of those occupations carry a wage band and the rest state why they do not. Level-of-detail rules — which labels are drawn first, and the zoom at which each level begins — are carried as data rather than computed by the client, from the extent of the derived terrain, the grouping geometry, the published adjacency and the wage band as a tiebreak. No wage, coordinate, boundary, contour, membership or link was altered, added or removed. Structures carried in a different shape from the one they were published in, without any fact being dropped: each occupation's browse-tree membership travels on its own record rather than as a separate inverted list, and cluster membership is carried as occupation codes whose titles sit on those records; and each territory boundary segment is also carried once in a separate list, so an edge two territories share appears there once. The boundaries themselves are unchanged and no segment is dropped. From I2, each occupation also carries O*NET work-context ratings on the dimensions the filters read, rescaled to 0-1 on O*NET's declared scale; its Job Zone; a People, Information or Things grouping derived from O*NET work-activity ratings relative to the rated catalogue; and its base-year employment as the BLS Employment Matrix published it for its SOC code, drawn as star brightness; where several occupations share a SOC code, the one figure is drawn on the occupation whose title is the code's own, and where that occupation is not on the map it is drawn on none; the others are marked as not carrying it. 23 plain-language filters are derived from these at cut points and groupings this project chose. Work context and work activities for occupations O*NET has not rated are the average of their rated related occupations, and are marked as such. From I4, the payload also names, by digest, a three-dimensional form of the same density surface, built by a separate stage that discloses its own modifications; nothing in this payload is changed by it. From I5, each subject area also names one of the four activities O*NET publishes for it, chosen by this project to stand for the area, and shown word for word. It also names one territory and one occupation in it for a guided tour, and two of the browse tree's work types, chosen by this project, with a camera position and a position for the territory's name derived from the coordinates of the territory's occupations; no coordinate is changed by it.
- O*NET 30.3's official, alternate, short and reported job titles were restricted to the map's occupations, de-duplicated per occupation (54,376 kept) and tokenised into a search index with a matching and ranking rule of this project's. A table of 97 everyday words, authored by this project, was added; each maps a word to a title O*NET publishes. O*NET's Specific Interest Area names, and this project's six domain names, were tokenised in the same way, so that a search can offer a place in the browse tree.
- A description and a day-in-the-life were written for each of the map's occupations by a language model (claude-opus-5-5), from O*NET 30.3 data about that occupation and its BLS Employment Matrix industries, and two sections of its BLS Occupational Outlook Handbook profile where one reaches it, under a style guide this project authored. A second model pass checked every claim in the generated texts against that material. 10 of 921 texts have been reviewed by a person, and 871 by an independent model pass. 40 were edited by this project, to apply that pass's findings or to cut a contradiction the check found, which is not a review. The rest are marked unreviewed.
- A report counting the pictures and videos that exist for each of O*NET 30.3's occupations on the map, as graph.json carries them, in the Bureau of Labor Statistics' Occupational Outlook Handbook, CareerOneStop's career videos (US Department of Labor) and Wikimedia Commons by way of Wikidata, and on what terms. Wikimedia Commons was also searched by each job's O*NET title and the titles O*NET shows in My Next Move (I5 spec 01). The sidecar records each job's search query; a query taken from a My Next Move title has its bracketed parts, such as an abbreviation's expansion, removed. O*NET occupation titles and the map's territory labels are otherwise reproduced unaltered. BLS's and CareerOneStop's own statements of their terms are quoted in full. No picture or video is reproduced, only links and licence metadata. Wikidata's data is CC0.
- Maps each occupation on the map to its own CareerOneStop career video page, from CareerOneStop's published video spreadsheet (sponsored by the US Department of Labor). No video or image is reproduced, only links, and the links were checked on the date the file records. Occupations with no working page of their own, or whose video was rejected on review, carry no link and say why; no related job's video and no YouTube copy is substituted.
- A three-dimensional form was derived from the same density surface the density-and-contours stage estimated over the projected coordinates of the occupations O*NET has rated, by giving that surface a vertical profile; seen from above, the form's outline at each level is that stage's own elevation band geometry; the density surface itself is included, quantised to 16 bits, for shading, with the territory each grid cell falls in; each occupation was also given a depth, fitted to the four-family descriptor vectors with its projected position held fixed, so that occupations alike in those vectors sit nearer one another in three dimensions.

---

## Secondary sources

**BLS National Employment Matrix** — U.S. Bureau of Labor Statistics, Employment
Projections program. Public domain; no permission is required and none is implied.
Round: `2025-35`. Supplies the occupation-by-industry figures in
`industry.json`. Wage and projection data published in the same files are
deliberately not used; the wage figures come from OEWS instead.

**BLS OEWS** — U.S. Bureau of Labor Statistics, Occupational Employment and Wage
Statistics. Public domain; no permission is required and none is implied.
Release: `May 2025`. Supplies the wage percentiles in `wages_us.json` and
the national median every wage band is a ratio to. State, metropolitan and
industry-specific estimates published in the same file are deliberately not used.

**BLS Occupational Outlook Handbook** — U.S. Bureau of Labor Statistics. Public
domain; BLS asks to be cited, and this is that citation. Edition: `2025-35 edition, reference period May 2025, last updated 8/26/2026`.
Two sections of each profile, *What they do* and *Work environment*, are part of
the material each text in `descriptions.json` is written from (I3 spec 02, D60).
Its pay, outlook and *How to become one* sections are deliberately not read, and
neither are its photographs, which BLS licenses from others and cannot clear for
reuse.

Canadian wage detail is deferred and no Canadian source is read (D3 and D4, both
amended 2026-09-03). `wage_detail.ca` ships as a placeholder marked
unavailable when the payload is assembled (I0b spec 03), so the absence is
disclosed there rather than only here.

The 2018 SOC major-group titles (U.S. Bureau of Labor Statistics, public domain)
are transcribed into the pipeline as labels and appear in spec 06's report. They
are naming, not data, and nothing is owed for their use; they are named here
because this document's claim about secondary sources should be checkable.

<!--
Job Bank Wages — Employment and Social Development Canada, via open.canada.ca
under the Open Government Licence – Canada. Release: {JOBBANK_RELEASE}.

Commented because Canadian wage detail is deferred, unscheduled, and no Job Bank
file is read. Kept rather than deleted so a revival has the wording and the
licence to hand. It must stay inside this comment: `render` requires every token
outside a comment to be filled, and there is no release to fill this one with.
-->
