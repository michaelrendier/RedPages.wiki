# The Red Pages

**The multi-user compilation of the data sets PTorrent users point PTorrent at**: what each data set is, where it lives, how
to reach it, and the rules that come with it. Named to tell it apart from the Yellow Pages of human history.
PTorrent: https://github.com/michaelrendier/PTorrent · This repository: https://github.com/michaelrendier/RedPages

This wiki is the human-readable side: **one page per data set**, exhaustive, kept up to date for every data set used or
submitted. The repository's list is the machine-readable side that every PTorrent app pulls into its on-device store.
Founding instructions: [[Red Pages: central repo for the collected datasets used by any user of PTorrent|Red-Pages-central-repo-for-the-collected-datasets-used-by-any-user-of-PTorrent.]]

## What a data-set page contains
1. **What it is.** The data set, its mission or archive, coverage, size, versions or releases.
2. **Where it is.** Archive, collection, landing page, canonical identifier (program, project, DOI, release).
3. **How to download it.** Every route: portal, API, bulk dump, mirror; request procedures and the **e-mail addresses**
   needed when a request has to be made.
4. **Indicators** (one line at the top of each page):

   | indicator | meaning |
   |---|---|
   | 🔑 credentials | personal, private credentials needed (an account, a login, a key): yes / no / for some products |
   | ⚙ API | an API exists; its **limits and requirements** are given in full below |
   | 🤖 robots.txt | robots.txt-compliant crawling is possible (and what the file allows) |
   | ⟳ in situ | the data can be evaluated **in situ**, without downloading the files (and how) |

5. **The API**, if it exists: endpoints, query languages (TAP/ADQL, REST, …), rate and size limits, required headers or
   keys, terms of use.
6. **Licence and citation** requirements.
7. **Labels**: NIST/MITRE marking where it applies (TLP, cybersecurity relevance, dirty / infected / poisoned data,
   private or proprietary).
8. **Evaluation and in-situ scripting** (subsection): scripts used against this data set, in whatever language they are
   written. A user may opt out of sharing proprietary work.

## PTorrent's purposes
A. identification · B. navigation · C. download · D. evaluation · E. in-situ evaluation (without downloading) ·
F. seeding of evaluations, torrent style.

## Access, attribution and safety
- ORCID is **required** to seed dangerous data and to reach the "contact this researcher" form; contact details appear
  only after a user's ORCID is provided **and confirmed**.
- Anonymous seeding is allowed for ordinary data sets, not for seeds with danger labels, password-protected seeds, or
  private or proprietary projects; without a confirmed ORCID and a paper trail that section of another researcher's seeds
  stays invisible. Attribution in papers and security both depend on the paper trail.
- Password-protected seeds are useless unless the researcher who knows their dangers personally passes on the keys; for
  now that researcher, a human, judges each request for access to dangerous data.

## Data sets
*No data-set pages yet (2026-11-28).* The first pages will cover the data sets PTorrent's own telescope work has already
used: Euclid DR1 (IRSA), JWST via MAST, NRAO (VLA, GBT), Chandra, HST, MeerKAT, Planck, SPARC.
