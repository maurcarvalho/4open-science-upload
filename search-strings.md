# Search Strings and Selection Criteria

Reproduction material for the multivocal literature review. See `protocol.md` for the full method.

## Time window

Primary window 2019-2026. Seminal works outside the window are admitted only as baseline or foundation.

## White (formal) literature

**Databases:** ACM Digital Library; IEEE Xplore; Scopus; Web of Science; SpringerLink; ScienceDirect (Elsevier).

**Generic query (adapt field tags per database):**

```
("modular monolith" OR "modular monolithic" OR "modulith")
AND
(smell OR "smells" OR "anti-pattern" OR antipattern OR "anti pattern"
 OR "bad practice" OR "bad smell" OR pitfall OR "design flaw"
 OR coupling OR "boundary erosion" OR "architectural erosion"
 OR "technical debt" OR modulariz*)
```

For each database, record: the exact string used, the date, and the hit count.

## Grey literature

**Engine:** a general web search engine (incognito; record date). A second engine may be used as a cross-check.

**Seed query:**

```
("modular monolith" OR "modular monolithic" OR modulith)
(smell OR "anti-pattern" OR "bad practice" OR pitfall OR coupling OR "boundary")
```

**Tiers (used for quality assessment):** Tier 1 = books, theses, white papers, established outlets, and recognized practitioners with an editorial track record; Tier 2 = company engineering blogs and expert talks with transcripts; Tier 3 = forums, Q&A, and social posts (used with caution and only when corroborated).

**Stopping criterion:** screen results page by page until theoretical saturation (three consecutive sources adding no new code) or a maximum of the first ten result pages per query, whichever comes first. Record where saturation occurred.

## Snowballing

Backward and forward snowballing on all included sources and on the two anchor secondary studies, repeated until no new includable source is found.

## Inclusion criteria (all required)

- I1, concerns modular monolithic architecture (single deployable unit, internally modular).
- I2, describes at least one recurring, undesirable design or structural condition (smell / anti-pattern / failure mode), or a detection or refactoring for one.
- I3, written in English or Portuguese.
- I4, retrievable in full text.

## Exclusion criteria (any triggers exclusion)

- E1, exclusively about microservices or plain monoliths without a modular-monolith framing (admitted only as baseline).
- E2, marketing or product page, or a tutorial with no failure-mode or quality discussion.
- E3, duplicate (keep the most complete or authoritative version).
- E4, non-text without a transcript, or inaccessible.

## Screening output

Produce a PRISMA-style flow with counts at each stage (retrieved per source, after de-duplication, after title/abstract screening, after full-text screening, final included set) and report the grey/white split and the year distribution.
