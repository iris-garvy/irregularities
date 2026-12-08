# Irregularities research records, version 1.1

Start at https://irregularities.org/data/index.json and read
https://irregularities.org/agents/guide.md for interpretation and coverage rules.
Files are UTF-8 JSON. Links are absolute HTTPS URLs; no JavaScript is required.

## Discovery

- `data/index.json` is the catalog. `dataset_version` identifies its contents.
  Entries marked `published` link to a page's `data_url`; `in_progress` entries
  have no public evidence export; `moved` entries are retired pages (see "Moved
  pages"). `sha256` and `bytes` describe a published entry's linked file.
- `data/<slug>/index.json` describes one phenomenon, its review snapshot, claims,
  chunked study indexes, related findings, reading list and known gaps.
  `opening` is the text the page opens with, "The idea and the evidence":
  `definition`, one sentence, and `story`, a list of paragraphs on the original
  work and how understanding developed, exactly as the page shows them. It is
  null when the page shows no opening. `bottom_line` is the page's "In brief"
  paragraph: a short overview of where the evidence stands, written only from
  the page's own claim summaries and statuses for its current version. The page
  shows it only when `opening` is null; it is kept here, unshown, on a page
  with an opening, and empty when none was written for the page's version.
  Each entry in `claims` gives the claim's `suggested_status` level and
  `summary`, so the state of the evidence can be read without opening the claims.
  The status levels (R0, R1, R2, C, ?) are defined in the guide's "Suggested
  status levels" section.
- `data/claim-map.json` says which page shows each claim (see "Claim map").
- A claim's `data_url` supplies its definition, displayed wording, original
  result, source groups and their study references.
- Follow `study_indexes` for searchable descriptions of sources and their
  stated subjects, operations and measures. Follow a study's `data_url` for
  detailed findings and measurement rows. File names are opaque; follow links
  rather than constructing them from paper IDs.
- A source reference, in a claim's groups, `related_findings` and
  `reading_list`, gives the source's `source_id` and `source_uid`, and the
  `data_url`, `sha256` and `bytes` of its study file.
- `related_findings` are groups of findings the review collected that bear on
  the phenomenon but need not test a claim as worded. Each gives a `title`,
  `summary`, `source_count`, its `examples` (source references with their
  `headline`, and a `page_url` where the page shows them), all its `sources`
  (each a `source_id` and `data_url`) and a `relationship_note`. `placement`
  says where the page files it: a claim `version` (a V of the topic the
  finding comes from) when it is shown with that claim, else the name of a
  topical section; null puts it under "Other findings". On a page that is not
  one whole topic, match it to its claim by `source_claim` (see below), not by
  `placement`.

Study-directory `version_assessments` preserve each claim's recorded test status,
including `tested_not_extracted`: testing is recorded but the needed measurements
are missing from the extracted rows. The shorter `versions` list includes only
the `tested` status and must not be used as an exhaustive test-coverage filter.

## Identity, snapshots and citations

`schema_version` describes this format. `snapshot.synthesis_tag` names the
underlying synthesis run; `snapshot.content_sha256` identifies the exported
topic content. Content may change without a new synthesis tag. Re-fetch the
root catalog to detect updates, and retain its `dataset_version` with an answer
when reproducibility matters. Hashes describe linked bytes and can be checked
before following additional references.

A claim `version` is local to the topic whose review defined it; its ref
`<topic>:<V>` names it across the site. A measurement `row_id` is local to a
study record of a topic. Every claim, source, row and relationship has a `uid`
that is unique across the dataset; use it when referring to measurements. The
same paper can occur in several topics with different extracted context, even
on one page (see the next section).

`page_url` and `page_placements` point to human-readable pages or existing study
blocks. `source.url` identifies the original paper, post or repository. A source
can be included in the export without a dedicated block on the human page.
Use its data link and original source, with the row's `locator`, in that case.

## Pages that are not one whole topic

Most pages show one whole topic: their claims keep that topic's V numbers and
the export is as described above. A page can also show only some of a topic's
claims, or claims from another topic; `data/claim-map.json` marks such a page
`"whole": false`. Its export adds:

- `snapshot.synthesis_tags` (each topic's synthesis run) and
  `snapshot.page_version`; `synthesis_tag` is the home topic's run.
- Claims numbered V1, V2, ... in the order the page shows them, and listed in
  that order. Each claim reference and claim file, and each claim placement in
  `page_placements` and relationship, carries `source_claim` (`<topic>:<V>`) and
  `label`, the number readers see on this page. `version` stays the topic's V,
  so two claims on one page can share a `version`: match findings to claims by
  `source_claim`.
- A claim's `uid` and page anchor use its id on the page: the V for a claim of
  the page's home topic (`self-repair/V6`, `#claim-v6`), `<topic-slug>-<v>` for
  one from another topic (`self-repair/copy-suppression-v6`,
  `#claim-copy-suppression-v6`).
- Only the page's own claims are exported; a topic's other claims are on the
  page that shows them. A claim with `on_page` false belongs to the page but
  has no page text yet: it is not shown and has no `page_url`. A relationship
  to a claim that is not on this page keeps its `source_claim`, with `label`
  and `claim_uid` null.
- Each source names its `topic`. The home topic's study files and uids are as
  on a whole page (`<slug>/<source id>`). Another topic's study files are named
  by topic and study, and their source, row and relationship uids start with
  `<slug>/<topic>/<source id>`, so a paper both topics hold has two study files.
  Each part of a uid is URL-encoded, so a source id's `:` and `/` become `%3A`
  and `%2F`: `self-repair/arXiv%3A2307.15771` (home topic),
  `self-repair/copy_suppression/arXiv%3A2610.02173` (another topic).
- `coverage.by_topic` gives each topic's `records` and `exported`: `all` for
  the home topic on its own page, `placed_on_page` when only the records the
  page places (claim evidence, original results, related findings, reading
  list) are exported.
- `related_findings` and `reading_list` entries name their `source_topic`.
  Each related finding also carries, as a relationship does, the claim its
  `placement` names: `source_claim` (`<topic>:<V>`), `label` and `claim_uid`.
  `placement` stays the topic's V, so two findings placed `V6` can sit on
  different claims. All three are null for a finding placed in a section or
  nowhere; `label` and `claim_uid` are null for a claim not on this page.
- `opening` and `bottom_line` are the page's own, written for its
  `page_version`; a topic's opening or In brief is never carried over. Until
  one is written for the page, `opening` is null and `bottom_line` empty.

## Claim map

`data/claim-map.json` (`"type": "claim_map"`) is the site's composition at this
build, so a claim can be cited by its ref `<topic>:<V>` wherever it moves.

- `pages` maps each live page's slug to its `id`, `home` topic, `title`,
  `whole`, `version`, `text_from`, `topics`, `claims` and `sources`. `version`
  is the home topic's synthesis tag on a whole page, else a hash of the claims
  it shows; the page's opening and In brief are shown only while written for
  it. `text_from` are the topics whose page text it uses. `topics` are the
  topics the page reads, in the builder's order: its home topic, its claims'
  topics in manifest order, then `text_from`, each once. A paper in the page's
  own reading list is shown from the first of them that lists it, and the
  site's edit sync relies on this order. `claims` gives each shown claim's `ref`, `id`, `label`,
  `anchor`, `section` and `planned_home` (a page it will move to, or null).
  `sources` say where the page's wording comes from: `kind` (topic, page,
  catalog or manifest), `id`, and the `paths` within it the page shows.
- `claims` maps each shown claim's ref to the `page`, `id`, `label` and
  `anchor` that show it.
- `retired` lists retired pages by `slug`, `topic` and `title`.

## Moved pages

A retired page keeps its address. Its catalog entry has `"status": "moved"`,
`moved_to` (the pages that now show its claims) and a `data_url` to
`data/<slug>/index.json`, which then holds only a tombstone
(`"type": "moved"`) with `slug`, `topic`, `title`, `page_url`, `note`,
`moved_to` and `not_shown`. Each `moved_to` item gives a claim's
`source_claim`, `claim_uid_before` (its uid in the old export), its `label`
and `page_url` on its new page, that page's `data_url` and the claim's
`claim_data_url`. `not_shown` lists the topic's claims that no page shows at
the moment. A tombstone has no snapshot or hashes; the old claim and study
files are gone.

## Evidence and scope

Study files preserve the merged extracted measurements and condition-specific
relationships. The subject, size, stage, operation, conditions, measure,
baseline, value, uncertainty, role, state and source locator are recorded as
stated, including unknown values. These fields are not a normalized checkpoint
registry. Check the actual subject and conditions rather than assuming that
two mentions of a model family describe the same experiment.

The `relationship` values are `supports`, `limits` and `challenges`.
`stored_label` retains the underlying `limits_scope` spelling for Limits.
Row references connect the
classification to its measurements; reasons, displayed paraphrases and
authors' conclusions have distinct attribution. Not every related measurement
is assigned to an existing claim; a version value of `none` preserves this fact.

Group counts are distinct sources within a claim/group, not counts of results
or votes. One source may occupy multiple groups. Original results are separate
from later sources. An original source selected for display does not by itself
establish that it tested that claim; inspect the original test flag and rows.

## Missing context and checks

Study coverage fields preserve read status, omitted results, untested parts,
missing information and extraction problems when present. The export includes
merged records used for published topics; it does not include every candidate
or every read that lacks a merged verdict. Topic coverage counts refer only to
that snapshot and do not measure completeness of the scientific literature.

`source_check` is separate from the stored record. Its status is `returned` or
`not_in_snapshot`; a returned check may cover only some rows or relationships.
Per-field flags and proposed corrections stay separate and do not silently
replace measurements or change group counts. Empty checks never mean approval.
Read disagreement reasons before reporting affected findings.

Some older returned label checks have no ID. All returned checks remain in the
study-level check arrays. A check is attached to an individual relationship only
when its ID has a compatible signature or its version, label and condition form
a unique exact match. `match_basis` describes the link; unmatched or ambiguous
checks remain explicitly available without a guessed assignment.

The guides and record format describe how to inspect the dataset. They are not
an automated assessment of how convincing a claim is.

## Changes in 1.1

- New: `data/claim-map.json`, and retired pages: catalog entries with status
  `moved` and their tombstones.
- Pages that are not one whole topic, and the fields their exports add.
  Pages showing one whole topic are exported as in 1.0, plus `opening`.
- New: `opening` in each page's index, the text the page opens with (null on a
  page without one). `bottom_line` is unchanged; the page shows it only when
  it has no opening.
- Identify a claim by its ref `<topic>:<V>` (`source_claim`, or the claim
  map) and a measurement by its `uid`: a page that shows two topics can hold
  the same paper, and the same V, twice.
