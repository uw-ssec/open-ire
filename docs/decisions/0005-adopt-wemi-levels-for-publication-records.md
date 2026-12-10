---
# prettier-ignore
status: proposed
date: 2026-12-07
decision-makers: Richard Boyechko
---

# Adopt WEMI Levels for Publication Records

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
five different things at once:

- the publication in general (title, authors, abstract, funders);
- which version it is (submitted, accepted, or published);
- one edition of that version (DOI, journal, volume, issue, publisher, date);
- one copy of it (the PDF we downloaded, at one URL); and
- how we found it (repository, reference, search term).

Additionally, the row has no field for the version, yet eligibility for deposit
depends on it. Crossref already tags its licenses by version, but we store that
evidence against whatever copy the row happens to hold. Versions also carry
their own DOIs. 1,635 articles have a bioRxiv or medRxiv preprint DOI, nearly
all from PMC. 499 of them share their exact title with an article under a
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
  but facts about an edition (its DOI, journal, issue, license) are repeated on
  every copy of it, and a copy described by two sources becomes two locations.
- **Work, expression, manifestation, item (WEMI), with source records beside
  them:** the levels of the IFLA Library Reference Model (FRBR's successor), as
  the Scholarly Works Application Profile (SWAP) applies them to repository
  records. Each fact has one place, at the level it describes.

## Decision Outcome

Adopt the WEMI levels, with source records kept apart from them:

- A **work** is one publication: title, type, abstract, subjects, funders, and
  authorships.
- An **expression** is one version of a work: submitted, accepted, published, or
  not stated.
- A **manifestation** is one edition of an expression, identified by a DOI or by
  a platform's own rendering of it (PMC's copy of a journal article): journal,
  volume, issue, pages, publisher, and publication date.
- An **item** is one file at one URL, as `article_file` holds today.
- A **source record** is what one repository returned, keyed as now by
  `(repository, reference)`. It is not a WEMI level: it records who told us
  what. It describes an item, or, for a source that holds no copy, a
  manifestation.

These rules place records and facts:

- A source that doesn't state the version puts its record under a "not stated"
  expression of the work. Every existing row starts there.
- Manifestations with the same normalized DOI are the same manifestation.
  Manifestations with different DOIs, such as a preprint and its journal
  article, join the same work only when relation data links them (Crossref's
  `is-preprint-of`, PMC, or OpenAlex). We do no fuzzy matching on title or
  authors for now.
- Deposit status transitions belong to the work, and name the item to deposit.
- OA evidence names the level it is about (work, expression, or manifestation)
  and the source record it came from.
- A `publication` view gives one row per work, with its chosen item, for reports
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
- Good, because the terms match those librarians already use, so the schema can
  be explained without translation.
- Bad, because every incoming record must be placed at each level, and sources
  often don't say which version they hold. OSTI calls a copy a "Journal Article"
  where OpenAlex calls the same copy a submitted version. Many records will stay
  under "not stated" until a source or a person settles them.
- Bad, because the line between a manifestation and an item is a judgment call
  for online copies. The rule above must be applied consistently, and edge cases
  written down as they come up.
- Bad, because linking versions with different DOIs depends on relation data we
  don't yet collect.
- Bad, because pipeline code handles four tables and their joins where it
  handled one, and the `publication` view must be kept in step with them.
- Bad, because works without a DOI never group. If we later match them on title
  or authors, we must merge works, including their deposit histories and
  evidence.
- Bad, because correcting a DOI means moving a manifestation, and its items, to
  another work.
- Bad, because the change needs a data migration (see
  [ADR-0002](0002-require-manual-database-migrations.md)). It creates a work, a
  "not stated" expression, and a manifestation per normalized DOI (and per
  DOI-less article), an item per `article_file`, and a source record per
  `article`. It then moves deposit transitions and OA evidence to their levels.
  Existing `extra.duplicate_sources` entries hold too little to rebuild full
  source records, so those sources must be crawled again.

## More Information

- [DOI duplicates pipeline](../../src/open_ire/pipelines/doi_duplicates_pipeline.py)
- [Models](../../src/open_ire/models.py)
- [OA evidence spider](../../src/open_ire/spiders/oa_evidence.py)

Revisit this decision if, once spiders record versions, most records still have
only a "not stated" expression: the expression table would then add little over
a version column. Revisit it too if a publication can be deposited more than
once (for example, as separate versions), or if we start matching works without
DOIs.
