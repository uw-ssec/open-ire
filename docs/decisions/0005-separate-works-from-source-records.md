---
# prettier-ignore
status: proposed
date: 2026-11-23
decision-makers: Richard Boyechko
---

# Separate Works from Source Records

## Context and Problem Statement

Different spiders often find the same publication. PMC and a federal repository
such as NOAA, CDC Stacks, or OSTI may each return a record with the same DOI.
Today `DOIDuplicatesPipeline` keeps whichever record was stored first and drops
the others. All it saves from a dropped record is its repository and reference,
plus the title, publication date, or type if those differ, in the first record's
`extra.duplicate_sources`.

This loses data and makes the stored record depend on crawl order. The dropped
source's abstract, authors, URL, files, and authorships are never stored. To ask
"did PMC have this?", you have to search a JSON column.

The production snapshot of 2026-11-26 holds 87,648 articles. Of these, 1,164
carry `extra.duplicate_sources`: 1,005 for a dropped PMC record and 159 for a
dropped OSTI record. A repository can also hold the same DOI more than once: 94
DOIs appear in two or more articles from the same repository (mostly NOAA, then
OSTI and CDC Stacks), which the pipeline did not merge.

Some facts belong to the publication itself, not to any one source's record of
it. We deposit a publication in ResearchWorks once, whichever sources found it.
Its license, its journal's DOAJ listing, and its UW faculty authors are also the
same whichever source we learned them from. How do we keep every source's record
and still have one deposit status and one set of OA evidence per publication?

## Considered Options

- **Keep merging into `extra.duplicate_sources`:** no schema change, but loses
  data, depends on crawl order, and is hard to query.
- **One `article` row per source record, with deposit status and OA evidence
  still on `article`:** keeps every record, but a DOI found by two sources gets
  two deposit statuses that can disagree, and risks being deposited twice. OA
  lookups by DOI would run, and be stored, once per row.
- **One `article` row per source record, grouped by a view on normalized DOI:**
  fine for reports, but deposit status and OA evidence can't use a view as a
  foreign key, so they would stay per row.
- **A `work` table, with each `article` row belonging to one work:** every
  source record is kept, and per-publication facts have one place to live.

## Decision Outcome

Add a `work` table. A **work** is one publication. A **source record** is what
one repository returned for it, stored as an `article` row and keyed, as now, by
`(repository, reference)`. Every article belongs to exactly one work through a
non-null `article.work_id`.

- A work has a normalized DOI, unique when present. Articles with the same
  normalized DOI belong to the same work, whether they come from different
  repositories or the same one.
- An article with no DOI gets a work of its own. We do no fuzzy matching on
  title or authors for now.
- Deposit status transitions belong to the work.
- OA evidence belongs to the work. Evidence about one copy, such as which
  version a repository holds, also names the article (or file) it is about.
- The pipeline that drops DOI duplicates becomes one that finds or creates the
  work for each item, and stores every item as its own article.

The `article` table keeps its name. Renaming it would touch most of the
codebase, and "article" is already what spiders and pipelines call a source's
record.

### Consequences

- Good, because every source's full record is kept, whatever the crawl order.
- Good, because a publication has one deposit status, so it can't be deposited
  twice through two sources.
- Good, because "which sources found this work?" is a plain join.
- Good, because OA lookups by DOI run once per work instead of once per source.
- Bad, because every query must choose between source records and works.
  Counting `article` rows no longer counts publications.
- Bad, because deposit needs a rule for which source record supplies the
  metadata and file, for example "has a file, then most complete metadata".
- Bad, because works without a DOI never group. If we later match them on title
  or authors, we must merge works, including their deposit histories and
  evidence.
- Bad, because correcting a source record's DOI means moving it to another work,
  and possibly leaving an empty one behind.
- Bad, because `article` now names a source record, not a publication, which a
  new reader may not expect.
- Bad, because the change needs a data migration (see
  [ADR-0002](0002-require-manual-database-migrations.md)). It creates one work
  per normalized DOI and one per DOI-less article, and moves existing deposit
  transitions and OA evidence to them. Existing `extra.duplicate_sources`
  entries hold too little to rebuild full source records. Those sources must be
  crawled again.

## More Information

- [DOI duplicates pipeline](../../src/open_ire/pipelines/doi_duplicates_pipeline.py)
- [Models](../../src/open_ire/models.py)
- [OA evidence spider](../../src/open_ire/spiders/oa_evidence.py)

This follows the usual record-linkage split between source records and the
entity they describe, the same as FRBR's work and manifestation.

Revisit this decision if we start matching works without DOIs, or if a
publication can be deposited more than once (for example, as separate versions).
