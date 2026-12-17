# Open IRE Documentation

A configurable crawler for collecting articles from open-access research
repositories.

## Contents

- [Architecture](architecture.md) — Spiders, pipelines, and storage overview
- [Architecture Decision Records](decisions/README.md) — Why the code is shaped
  the way it is
- [SharePoint Integration](sharepoint.md) — Managing credentials and requesting
  new integrations

## Glossary

### Article Life Cycle Stages

These are the stages an article may pass through on its way to publication, as
defined by the NISO Journal Article Versions (JAV) recommended practice
([NISO RP-8-2026](https://doi.org/10.3789/niso-rp-8-2026)). Depending on the
publishing model, an article may pass through some or all of them.

| Stage                                       | Description                                                                                                                                                                                                             | Common synonyms                                                                                  |
| ------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| **AO**: Author's Original                   | The version the author considers an initially completed work, before submission for formal peer review. The author may make it public (e.g., on a preprint server).                                                     | preprint (when publicly posted), author's draft                                                  |
| **SMUR**: Submitted Manuscript Under Review | The version formally submitted by the author for review managed by a publishing entity. Usually not public; it may be revised over several rounds of review.                                                            | submitted manuscript, submitted version; sometimes preprint                                      |
| **PMUR**: Published Manuscript Under Review | New in 2026. An article published openly while it undergoes peer review, in open peer review or "Publish, Review, Curate" models. Moves to AM or directly to VoR once it passes review.                                 | reviewed preprint                                                                                |
| **AM**: Accepted Manuscript                 | The version accepted for publication after review, before the publisher's copyediting and typesetting. The publisher now becomes responsible for it.                                                                    | postprint, Author Accepted Manuscript (AAM), Author's Manuscript, Final Peer-Reviewed Manuscript |
| **PF**: Proof                               | Created during production: the copyedited manuscript, galley proofs, page proofs, and revised proofs. Intended for internal use, so usually not public. Abbreviated **P** in the 2008 version.                          | galley proof, page proof                                                                         |
| **VoR**: Version of Record                  | The formally published, stable, citable article that the publisher maintains. Later corrections and enhancements remain VoR, ideally tracked with [semantic version numbers](https://semver.org/) (e.g., 1.0.0, 1.1.0). | published version, publisher's version, definitive or final published version                    |

Notes:

- **"Preprint" is not a stage.** RP-8-2026 treats it as an attribute that can
  apply to one or more versions (usually AO, SMUR, or PMUR): an article the
  author has made publicly available, generally before peer review.
- The 2008 stages **CVoR** (Corrected Version of Record) and **EVoR** (Enhanced
  Version of Record) are deprecated. Both map to VoR, with the change recorded
  by incrementing the semantic version.
