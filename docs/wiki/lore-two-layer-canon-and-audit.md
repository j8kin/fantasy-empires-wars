# Lore Wiki: Two-Layer Canon and Editorial Audit

**Status:** Proposal for review  
**Scope:** Documentation architecture and audit plan. This document does not establish new in-world facts or resolve intentional mysteries.

## 1. Canon model

The lore should support two distinct accounts of Orrivane's past.

### 1.1 The Nulwardens' Chronicles (in-world account)

This is the account most readers and players encounter first: the received historical record associated with the Nulwardens/Nullwardens (spelling to be confirmed).

Treat it as an in-world source, not an omniscient narrator. It may contain sincere but incomplete testimony, institutional bias, omissions, mistaken interpretations, deliberate distortions, propaganda, and records whose provenance is uncertain.

Public lore should not automatically label every disputed statement as false. Let players discover inconsistencies through quests, characters, artifacts, locations, and conflicting documents.

### 1.2 True History (author/AI reference)

A separate body of material records what actually happened, to the extent the author has decided it. It is the continuity reference for future writing.

Each entry should distinguish:
- **Established truth** — author-confirmed facts.
- **Known falsehood** — a Chronicles claim that conflicts with established truth.
- **Unresolved by design** — a question for which no final answer has been chosen.
- **In-world uncertainty** — a fact that is true but not known to current characters or sources.

Agents must not invent answers to unresolved questions.

## 2. Suggested Wiki organization

Keep gameplay documentation accessible and organize lore by source and subject:

- **Lore / The Chronicles** — public-facing, in-world history and accounts.
- **Lore / Peoples and Cultures** — peoples, societies, customs, and relationships as described by sources.
- **Lore / Doctrines and Factions** — beliefs, institutions, leaders, and political history.
- **Lore / Places and Relics** — locations, artifacts, and the stories attached to them.
- **Lore / Contradictions and Clues** — player-facing material only when intended to be discoverable in-game.
- **Author Archive / True History** — unlinked reference pages, not linked from Home or normal sidebar.
- **Author Archive / Canon Ledger** — chronology, confirmed facts, disputed claims, unresolved questions, and source provenance.
- **Author Archive / Agent Guide** — rules for AI-assisted edits and continuity checks.

These names are proposals. Preserve existing page names and links, or provide redirects, during any migration.

## 3. Handling the unlinked archive

GitHub Wiki pages are not individually private. An unlinked page can still be opened by anyone who knows its URL; public wiki content may also be indexed or copied. Cloning the Wiki repository exposes every page.

The archive therefore provides **discovery friction and spoiler separation**, not access control. Do not put credentials, personal data, or anything that must remain confidential there. If actual secrecy is required, use a private repository or another access-controlled store.

For the requested direct-link/local-clone workflow:

1. Keep author-archive pages out of the Home page, normal sidebar, and player-facing cross-links.
2. Use stable page names such as `Author-Archive-True-History` and `Author-Archive-Canon-Ledger`.
3. Put a clear spoiler/author-only notice at the top of each archive page.
4. Maintain an index for maintainers and AI agents, but do not link that index from public navigation.
5. Keep a local clone as the complete working corpus. An agent given the clone or direct page links can read the archive; an agent restricted to public navigation should not be assumed to have found it.
6. Treat search-engine discovery as possible. Unlinked is not equivalent to unindexed.

## 4. AI-agent editing contract

Any agent editing lore should:

- Preserve the distinction between the Chronicles and True History.
- Never silently rewrite an in-world claim to match True History.
- Never promote speculation, rumor, or an unresolved question to established truth.
- Cite the source page and passage when proposing a correction.
- Record contradictions in the Canon Ledger instead of resolving them without author approval.
- Keep established names, dates, places, and faction relationships consistent.
- Mark new material as a proposal until approved by the author.
- Avoid exposing archive-only information in player-facing summaries, release notes, or public pages unless explicitly instructed.

Suggested metadata for archive pages:

```yaml
---
canon_layer: true-history
audience: author-and-agents
spoiler_level: full
status: draft
---
```

For in-world pages, use `canon_layer: chronicles`. These labels are editorial metadata, not a security mechanism.

## 5. Wiki audit status and access limitation

**A page-by-page audit has not yet been completed.** The GitHub Wiki is enabled on the repository, but the available GitHub integration could read the main repository and could not retrieve the separate Wiki repository or its page contents. The Wiki clone remote was also unreachable from the available execution environment.

To avoid inventing findings, no specific Wiki-page typo, chronology conflict, or navigation defect is asserted here. The page-level audit remains an explicit follow-up task once the Wiki content can be supplied as a clone/export or made accessible through a suitable GitHub connection.

### What can be checked next

For every existing Wiki page, record:
- page title and navigation location;
- whether the page is an in-world Chronicles source, an author note, or gameplay documentation;
- named entities, dates, places, factions, and magic rules;
- claims that conflict with another page;
- claims that conflict with source code or game data;
- whether the conflict is an intentional mystery, a biased account, or an editorial error (author decision required).

## 6. Preliminary source-code consistency notes

These are observations from the main repository's source/specification files, **not claims about the inaccessible Wiki pages**:

| Area | Observation | Follow-up |
|---|---|---|
| Place naming | `Sun Spire Peaks` vs `Sunspire Peaks` appears in different source/spec references. | Choose a canonical display name or document the variant as historical/in-world usage. |
| Crystal Basin | The enum key is `CRISTAL_BASIN` while its display string is `Crystal Basin`. | Decide whether to correct the internal typo; avoid changing serialized identifiers without checking compatibility. |
| Artifact consumability | `GAUNTLETS_OF_POWER` and `AMULET_OF_PROTECTION` are categorized as artifacts, while their data marks them `isConsumable: true`. | Confirm intended game behavior before changing data. |
| Lore foundations | Source data refers to Orrivane, five-color magic, alignments, several peoples, special lands, heroes, relics, quests, and the Driven doctrine/Warsmith constructs. | Use the game data as a cross-check, not as proof that every mechanic description is complete lore canon. |

## 7. Suggested Canon Ledger format

| ID | Topic | Chronicles claim | True History | Status | Player reveal |
|---|---|---|---|---|---|
| CHR-001 | Example topic | What the in-world source says | Author-confirmed fact or unresolved | Confirmed / false / unresolved | Quest, artifact, character, or none |

Keep one row per material discrepancy. Link to exact Wiki pages and, where useful, to the game data or source code that depends on the fact.

## 8. Recommended next steps

1. Confirm the canonical spelling of Nulwardens/Nullwardens.
2. Approve the two-layer canon model and unlinked archive convention.
3. Supply the Wiki pages (clone/export) for a real page-by-page audit.
4. Create archive pages with metadata and an agent guide, without adding invented True History content.
5. Revise public-facing history pages so they read as sourced in-world accounts where appropriate.
6. Resolve only confirmed editorial errors; preserve deliberate mysteries.
7. In a separate pass, compare lore claims with game data and record mechanical inconsistencies without mixing code fixes into lore edits.
