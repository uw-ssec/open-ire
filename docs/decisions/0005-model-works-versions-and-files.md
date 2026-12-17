---
# prettier-ignore
status: proposed
date: 2026-12-17
decision-makers: Richard Boyechko
---

# Model Works, Versions, and Files

## Context and Problem Statement

Different spiders often find the same publication. PMC and a federal repository
such as NOAA, CDC Stacks, or OSTI may each return a record with the same DOI.
Today `DOIDuplicatesPipeline` keeps whichever record was stored first and drops
the others. All it saves from a dropped record is its repository and reference,
plus the title, publication date, or type if those differ, in the first record's
`extra.duplicate_sources`. The dropped source's abstract, authors, URL, files,
and authorships are never stored, and which record survives depends on crawl
order.

The production snapshot of 2026-12-03 holds 87,648 articles. Of these, 1,164
carry `extra.duplicate_sources`: 1,005 for a dropped PMC record and 159 for a
dropped OSTI record. A repository can also hold the same DOI more than once: 94
DOIs appear in two or more articles from the same repository (mostly NOAA, then
OSTI and CDC Stacks), which the pipeline did not merge.

Dropped duplicates are a symptom. The cause is that one `article` row describes
four different things at once:

- the publication in general (title, authors, abstract, funders);
- one version of it, with that version's DOI, journal, volume, issue, publisher,
  and date;
- one copy of that version (the PDF we downloaded, at one URL); and
- how we found it (repository, reference, search term).

Additionally, the row has no field saying which version it is, yet eligibility
for deposit depends on it. Crossref already tags its licenses by version, but we
store that evidence against whatever copy the row happens to hold. Versions also
carry their own DOIs. 1,511 articles have a bioRxiv or medRxiv preprint DOI,
nearly all from PMC. 504 of them share their exact title with an article under a
different DOI: the same paper as preprint and as journal article, counted, and
potentially deposited, twice. Grouping records by DOI alone can't join them.

How do we keep every source's record, know which version each copy is, and still
have one deposit status per publication?

## Considered Options

- **Keep merging into `extra.duplicate_sources`:** no schema change, but loses
  data, depends on crawl order, and is hard to query.
- **Two levels, a work per DOI over source records:** keeps every record and
  gives one deposit status per DOI. But it still can't say which version a copy
  is, and a preprint and its journal article become two works.
- **Two levels, with a version on each source record:** the shape OpenAlex and
  Unpaywall use for their works and locations. It answers the version questions,
  but facts about a version (its DOI, journal, issue, license) are repeated on
  every copy of it, and a copy described by two sources becomes two locations.
- **Work, expression, manifestation, item (WEMI), with source records beside
  them:** the levels of the IFLA Library Reference Model (FRBR's successor), as
  the Scholarly Works Application Profile (SWAP) applies them to repository
  records. But in our data nearly every manifestation would be one repository's
  copy, described by exactly one source record, so the level adds little beyond
  a judgment call: is PMC's copy of an article a manifestation or an item?
- **WEMI with manifestation folded into expression:** work, version, and file,
  with source records beside them. A version holds the facts a manifestation
  would, and every copy is a file of its version.

## Decision Outcome

Model publications as works, versions, and files, with source records kept apart
from them. This is WEMI with manifestation folded into expression, much as
BIBFRAME folds expression into work. We use plain names instead of FRBR's: its
terms are unfamiliar to most readers, and "item" already means something else in
Scrapy.

- A **work** is one publication: title, type, abstract, subjects, funders, and
  authorships.
- A **version** (FRBR's expression) is one version of a work's content. It has a
  stage from the NISO Journal Article Versions practice (see the
  [glossary](../README.md#glossary)), or "not stated". It also holds the
  version's DOI and publication details: journal, volume, issue, pages,
  publisher, and publication date. Each revision of a preprint, such as
  bioRxiv's v1 and v2, is a version of its own.
- A **file** (FRBR's item) is one copy of a work at one URL, downloaded or not,
  as `article_file` holds today. It belongs to a version once we know which one:
  PMC's copy of a journal article, for example, is a file of its version of
  record.
- A **source record** is what one repository returned, keyed as now by
  `(repository, reference)`. It is not a WEMI level: it records who told us
  what. It describes a file, or, for a source that holds no copy, a version.

These rules place records and facts:

- "Preprint" is not a stage. A version is marked as a preprint when it was
  posted publicly before peer review, or when a source calls it a preprint
  without saying more.
- A file whose version no source states belongs to its work alone, until a
  source or a person settles it. We don't group such files under a shared "not
  stated" version, which would claim they hold the same content.
- What a DOI identifies comes from the metadata of the agency that registered
  it, not from its prefix. Crossref types a bioRxiv DOI as `posted-content` of
  subtype `preprint`, and a journal's DOI as `journal-article`. The same prefix
  can cover both: Cold Spring Harbor uses `10.1101` for bioRxiv and for its
  journals. A DOI registered as a preprint gives a version marked as a preprint;
  any other DOI gives a version of record.
- Versions with the same normalized DOI are the same version. Versions with
  different DOIs, such as a preprint and its journal article, join the same work
  only when relation data links them (Crossref's `is-preprint-of`, PMC, or
  OpenAlex). We do no fuzzy matching on title or authors for now.
- Deposit status transitions belong to the work, and name the file to deposit.
- OA evidence names what it is about (a work or a version) and the source record
  it came from.
- A `publication` view gives one row per work, with its chosen file, for reports
  and notebooks that want the shape `article` has today.

The `article` table becomes `source_record`, since "article" would otherwise
name a different thing in each part of the code.

### Consequences

- Good, because every source's full record is kept, whatever the crawl order.
- Good, because deposit can ask which version a file is, and which license
  applies to that version.
- Good, because a preprint and its journal article are one work, once linked,
  and so get one deposit status.
- Good, because a deposit names the exact file it sends.
- Good, because "which sources found this work?" and "how many publications?"
  are plain joins and counts.
- Good, because each level maps to a FRBR term, so librarians can check the
  model against the standard they know.
- Bad, because every incoming record must be placed at each level, and sources
  often don't say which version they hold. OSTI calls a copy a "Journal Article"
  where OpenAlex calls the same copy a submitted version. Many files will have
  no version until a source or a person settles it.
- Bad, because typing a DOI takes a lookup at its registration agency for each
  new DOI.
- Bad, because folding manifestations into versions is a departure from FRBR
  that librarians may question, and needs this record to explain it.
- Bad, because a version can have only one DOI. A preprint posted to two
  servers, or an article published in two places, would need an identifier
  table. This is rare in our data, so we leave it until it is needed.
- Bad, because journal fields are empty on versions that were never published,
  such as most preprints and accepted manuscripts.
- Bad, because linking versions with different DOIs depends on relation data we
  don't yet collect, and that registration agencies don't always have: Crossref
  records no `is-preprint-of` for the bioRxiv preprint of
  `10.1038/s41586-022-04654-9`.
- Bad, because pipeline code handles four tables and their joins where it
  handled two, and the `publication` view must be kept in step with them.
- Bad, because works without a DOI never group. If we later match them on title
  or authors, we must merge works, including their deposit histories and
  evidence.
- Bad, because correcting a DOI means moving a version, and its files, to
  another work.
- Bad, because the change needs a data migration (see
  [ADR-0002](0002-require-manual-database-migrations.md)). It creates a work per
  normalized DOI (and per DOI-less article), and for each DOI a version typed by
  its agency's metadata, holding the article's DOI and journal details. It
  creates a file per `article_file`, belonging to the work with no version, and
  a source record per `article`. It then moves deposit transitions and OA
  evidence to their levels. Existing `extra.duplicate_sources` entries hold too
  little to rebuild full source records, so those sources must be crawled again.

## More Information

- [DOI duplicates pipeline](../../src/open_ire/pipelines/doi_duplicates_pipeline.py)
- [Models](../../src/open_ire/models.py)
- [OA evidence spider](../../src/open_ire/spiders/oa_evidence.py)
- [Article life cycle stages](../README.md#article-life-cycle-stages)

Revisit this decision if, once spiders record versions, most files still have no
version: the version table would then add little over a column on the source
record. Revisit it too if versions with several DOIs or several published forms
become common (bring back the manifestation level), if a publication can be
deposited more than once (for example, as separate versions), or if we start
matching works without DOIs.
