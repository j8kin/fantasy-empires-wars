# Lore Wiki: Two-Layer Canon and Editorial Audit

**Status:** Proposal for review  
**Scope:** Documentation architecture and editorial findings only. This document does not establish new in-world facts or resolve intentional mysteries.

## 1. Canon model

The lore should support two distinct accounts of Orrivane's past.

### 1.1 The Nulwardens' Chronicles (in-world account)

This is the account most readers and players encounter first. It is the received historical record associated with the Nulwardens/Nullwardens (the spelling is not yet standardized).

Treat it as an in-world source, not as an omniscient narrator. It may contain:
- sincere but incomplete testimony;
- institutional bias and omissions;
- interpretations presented as facts;
- contradictions between different chroniclers or eras;
- deliberate distortions, propaganda, or records whose provenance is uncertain.

Public lore should not automatically label every disputed statement as false. It should let players discover inconsistencies through quests, characters, artifacts, locations, and conflicting documents.

### 1.2 True History (author/AI reference)

A separate body of material records what actually happened in the setting, to the extent the author has decided it. It is the reference layer for continuity and future writing.

This layer should distinguish:
- **Established truth** — author-confirmed facts;
- **Known to be false** — claims in the Chronicles that contradict established truth;
- **Unresolved by design** — questions for which no final answer has been chosen;
- **In-world uncertainty** — facts that are true, but not known to any current character or source.

Do not invent answers to unresolved questions when editing either layer.

## 2. Suggested Wiki organization

Keep the existing gameplay pages useful and accessible. Organize lore pages by source and subject:

- **Lore / The Chronicles** — public-facing, in-world history and accounts.
- **Lore / Peoples and Cultures** — races, societies, customs, and relationships as described by sources.
- **Lore / Doctrines and Factions** — beliefs, institutions, leaders, and political history.
- **Lore / Places and Relics** — locations, artifacts, and the stories attached to them.
- **Lore / Contradictions and Clues** — optional player-facing material only when it is intended to be discoverable in-game.
- **Author Archive / True History** — unlinked reference pages, not linked from Home or the normal sidebar.
- **Author Archive / Canon Ledger** — chronology, confirmed facts, disputed claims, unresolved questions, and source provenance.
- **Author Archive / Agent Guide** — rules for AI-assisted edits and continuity checks.

The proposed names are placeholders. Existing page names and links should be preserved or redirected rather than broken during migration.

## 3. Handling the unlinked archive

GitHub Wiki pages are not individually private. An unlinked page can still be opened by anyone who knows its URL; public wiki content may also be indexed or copied. Cloning the Wiki repository exposes every page.

Therefore, the archive can provide **discovery friction and spoiler separation**, not access control. Do not put credentials, personal data, or anything that must remain confidential there. If secrecy is required, use a private repository or another access-controlled store.

For the requested direct-link/local-clone workflow:

1. Keep author-archive pages out of the Home page, normal sidebar, and player-facing cross-links.
2. Use stable, explicit page names such as `Author-Archive-True-History` and `Author-Archive-Canon-Ledger`.
3. Put a clear spoiler/author-only notice at the top of each archive page.
4. Maintain an index of archive pages for maintainers and AI agents, but do not link that index from public navigation.
5. Keep a local clone as the complete working corpus. An agent that is given the clone or direct page links can read the archive; an agent restricted to public navigation should not be assumed to have found it.
6. Treat search-engine discovery as possible. Unlinked is not equivalent to unindexed.

## 4. AI-agent editing contract

Any agent editing lore should follow these rules:

- Preserve the distinction between the Chronicles and True History.
- Never silently rewrite an in-world claim to match the True History.
- Never promote speculation, rumor, or an unresolved question to established truth.
- Cite the source page and relevant passage when proposing a correction.
- Record contradictions in the Canon Ledger instead of resolving them without author approval.
- Keep established names, dates, places, and faction relationships consistent.
- Mark new material as a proposal until approved by the author.
- Avoid exposing archive-only information in player-facing summaries, release notes, or public pages unless explicitly instructed.

Suggested metadata at the top of archive pages:

```yaml
---
canon_layer: true-history
audience: author-and-agents
spoiler_level: full
status: draft
---
```

For in-world pages, use a corresponding `canon_layer: chronicles` value. These labels are editorial metadata, not a security mechanism.

## 5. Initial audit of the currently indexed Wiki

This audit is based on the public Wiki pages currently indexed through the Wiki mirror. It is a content/continuity review, not a claim that every page or every recent edit has been exhaustively verified.

| Area | Observation | Recommended treatment |
|---|---|---|
| Home navigation | The Lore entry is labelled **Fractions**, while its target page is titled **Player's Doctrine**. | Rename the navigation label to **Doctrines and Factions** or **Player's Doctrine**; retain the existing target. |
| History title | The History page heading says **Orrivan**, while the body consistently uses **Orrivane**. | Correct the heading if **Orrivane** is the intended canonical spelling. |
| History chronology | The History page mentions the Age of Shards, Age of Heroes, and Great Schism. Player's Doctrine refers to the First Epoch, late First Epoch, and Third Epoch. No mapping between these systems is given. | Add a chronology ledger and explicitly map the eras, or preserve them as conflicting source traditions if that is intentional. |
| Nulwarden naming | Current text uses **Nullwardens**, **Nullwarden**, and **Nullwarden archives**. The requested concept has also been referred to as **Nulwardens**. | Confirm the canonical spelling and apply it consistently. Do not normalize it without author approval. |
| Peoples and races | Character material lists Human, Dwarf, Elf, Dark Elf, Orc, and Undead. The doctrine comparison table omits Dark Elf; Overview also names Halflings. Some hero descriptions use **Shadow Elf**. | Decide whether these are separate peoples, alternate names, or different gameplay categories; document the distinction. |
| Orc/Ogr terminology | Hero descriptions contain **Ogr** and an apparent **Org** typo, while other pages use **Orc**. | Confirm whether Ogr is a distinct people/unit or an alternate spelling; correct only clear typographical errors after confirmation. |
| Land count | Lands says there are nine land types, but its visible base-land sections enumerate more than nine named types (including special mana lands). | Clarify whether “nine” refers to a subset, a gameplay grouping, or an outdated count. |
| Magic lore | Magic lists Druid mana generation with a question mark and contains other uncertain source notes. | Keep uncertainty visible until mechanics and lore are confirmed; do not convert question marks into canon. |
| Character chronology | Sereth Vael is dated to the Third Epoch, while Nullwarden archives describe a similar unnamed sorceress centuries earlier. | This is a strong potential mystery, not necessarily an error. Preserve both accounts and record the discrepancy in the ledger. |
| Driven Doctrine | Its account places the Warsmith constructs before nations and before alignment; Kaer Dravane's history includes competing claims about his identity and age. | Treat these as intentional unknowns unless the author confirms otherwise. Cross-reference the True History rather than inventing an explanation. |

## 6. Suggested Canon Ledger format

| ID | Topic | Chronicles claim | True History | Status | Player reveal |
|---|---|---|---|---|---|
| CHR-001 | Example topic | What the in-world source says | Author-confirmed fact or unresolved | Confirmed / false / unresolved | Quest, artifact, character, or none |

Keep one row per material discrepancy. Link to the exact Wiki pages and, where useful, to the game data or source code that depends on the fact.

## 7. Recommended next steps

1. Confirm the canonical spelling of Nulwardens/Nullwardens and the intended era names.
2. Approve the two-layer canon model and the unlinked archive convention.
3. Create the archive pages with metadata and an agent guide, without adding invented true-history content.
4. Revise the public-facing History page so it reads as a sourced in-world account rather than an unquestioned omniscient summary.
5. Resolve only confirmed editorial errors; keep deliberate mysteries intact.
6. In a separate pass, compare lore claims with game data and record mechanical inconsistencies without mixing code fixes into lore edits.
