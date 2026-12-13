# Changelog

Versions of aoe2-codex. The rules have their own change log ([RULES.md, section 12](RULES.md#12-changes)).
Version plan: 1.0 completes level 1, 2.0 will bring the designs to level 2 and 3.0 to level 3
([levels](RULES.md#5-rework-levels)).

## 1.0 (13 December 2026): level 1 complete

The first release. Every civilization in scope is redesigned at level 1, and each has a history text.

### Designs

- **52 civilization designs** in [`civs/`](civs/), one file each, made under the [rules](RULES.md):
  - each civ is a defined people or state with a time window;
  - every bonus, unique unit, unique technology and team bonus passes a relevance test;
  - every element has a basis, with sources wherever possible, and contested points are listed.
- **Out of scope:** Wei, Shu, Wu and the Romans, which the site shows unchanged ([out-of-scope.md](out-of-scope.md)).
- **Renames and replacements:**
  - Ten civs are renamed: Saxons → Anglo-Saxons, Saracens → Arabs, Spanish → Castilians, Britons → English,
    Celts → Gaels, Teutons → Germans, Vikings → Norwegians, Slavs → Rus', Varangians → Swedes and
    Dravidians → Tamils.
  - The Huns are replaced by the Avars.
- **Levels:** the designs are level 1 throughout, plus 55 level-2 elements where history called for them:
  52 new unique technologies (nearly all reusing effects the game already has), two unique units with adapted
  statistics and one bonus.
- **Game conventions are flagged as such.** For example, the heavy-engine floor gives the Traction Trebuchet
  to the 14 civs that history leaves without a heavy siege engine.
- **Source checks:** every source the designs had flagged as not yet checked was confirmed at first hand or
  rewritten without the claim.

### History texts

- **52 texts** in [`history/`](history/), in English and under 1,000 words each. Each covers who the civ
  were, their rise, war and society, their end, how the codex renders them, contested points and sources.
- **AI-assisted.** Each text was written, checked by three separate AI reviews (facts and sources; agreement
  with the design and the time window; myths and readability) and revised. A final cross-civ check made
  shared events, names and dates agree.
- **Design-file corrections:** the reviews found over 300 errors in the design files, and each was checked
  against sources before it was fixed.

### Site (`historical/`)

- **The historical mode of the tech tree:** each civ's codex design, with a mark and a reason for every
  change. The marks are removed, added, game convention, new or changed unique item, and renamed.
- **Level labels:** an N1 or N2 tag on every change.
- **History button:** opens the civ's history text.
- **Compare page:** the codex tree side by side with the game's.
- **About page.**
- **Build and checks:** the site is generated from the designs by
  [`tools/build_site.py`](tools/build_site.py) and checked by [`tools/validate_civs.py`](tools/validate_civs.py).
- **Game data:** based on aoe2techtree with the data of Age of Empires II DE Update 188329.

### Known limits

- **Not a mod:** the designs cannot be played in the game.
- **Possible errors:** the historical content is AI-assisted and may still contain errors. Corrections with
  sources are welcome.
- **Not indexed yet:** the site's codex pages are kept out of search engines (noindex) until the project is
  announced.
