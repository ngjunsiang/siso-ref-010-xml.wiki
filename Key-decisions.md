# Key decisions

## 1. The files are copied exactly — never hand-edited

**Decision.** Everything mirrored here is byte-identical to the official SISO
distribution zip. We don't fix typos, reformat, or "improve" anything inside the
mirrored files.

**Why.** The whole value of a mirror is that you can trust it to match the official
source. One local edit would break that trust for every user and every version
after it.

**Limitation.** If SISO's own file contains an error (say, a misspelled label in a
description), it stays wrong here until SISO publishes a corrected version. Fixes
belong upstream — open an issue here only to point out the mismatch.

## 2. Only freely licensed files are committed

**Decision.** The repository carries the XML data, the XSD schema, the RPR
enumeration files, the XSL conversion tools, and SISO's Makefile and README. The
human-readable renditions (Word, HTML, PDF, Excel) and the operations manual are
**not** in the repository at all.

**Why.** SISO's license has two parts: the *schema and API files* may be reused by
anyone, for any purpose, with attribution; the *documents* may only be reused for
noncommercial purposes. Many projects embed this repository as a git submodule, so
everything committed here gets re-distributed by every consumer. Keeping the tree
to the freely licensed part means anyone can use the mirror for any purpose.

**Limitation.** A clone gives you the data, but not the pretty PDF. Download the
documents directly from SISO when you need them.

## 3. Licensed documents were removed even from git history (October 2026)

**Decision.** The documents weren't merely deleted from the latest tree — the git
history was rewritten so that no past commit contains them either, and the version
tags were re-pointed to the cleaned commits.

**Why.** Distributing old versions is still distributing them. A tag that hands out
the restricted documents would defeat decision 2.

**Limitation.** Very old references to pre-rewrite commits (for example, submodule
pins recorded by other repositories back then) may eventually stop resolving on
GitHub.

## 4. Tags follow SISO's version numbers; a "release" is just a tag

**Decision.** Official versions are tagged exactly as SISO numbers them (v35, v37,
…). Snapshots of this repository's own layout get separate v0.x tags for submodule
consumers. Publishing means pushing an annotated tag — there are deliberately no
GitHub "Release" objects.

**Why.** Consumers pin tags, and SISO already publishes the official distribution; a
GitHub Release would just duplicate that and become one more thing to keep in sync.

**Limitation.** If you want release notes or the full document bundle, get them from
SISO's official distribution — this repository's release page doesn't exist.

## 5. Every mirrored version is verifiable

**Decision.** Each mirrored file is anchored by a SHA-256 checksum (recorded in the
README), and CI validates the XML against SISO's own XSD schema on every push.

**Why.** The official zip is not kept in the repository, so checksums are the
independent proof that the mirror is byte-exact.

**Limitation / example.** To verify a checkout yourself, compare SHA-256 sums
against the README manifest, then run:

```
xmllint --nonet --noout --schema SISO-REF-010.xsd SISO-REF-010.xml
```

## 6. The main branch is protected

**Decision.** Force-pushes and deletions on `main` are blocked for everyone,
including the repository owner. Regular pushes still work.

**Why.** A mirror that can silently rewrite its own history is less trustworthy;
the block makes accidental history changes impossible.

**Limitation.** If a licensing problem ever required another history rewrite (as in
decision 3), branch protection must be lifted first and re-applied afterwards.
That friction is accepted on purpose.
