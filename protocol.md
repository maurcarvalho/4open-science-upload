# MLR Protocol, Architectural Smells in Modular Monoliths

**Study type:** Multivocal Literature Review (MLR)
**Guidelines:** Garousi, Felderer & Mäntylä (2019) for grey literature/MLR; Kitchenham & Charters (2007) for the formal-literature review; Wohlin (2014) for snowballing.
**Target venue:** SBCARS 2026 (CBSoft). Double-anonymous. Deadlines: abstract **19 Jun 2026**, full paper **26 Jun 2026**.
**Companion:** the SBCARS 2026 submission that this protocol supports.

> This is a living, reproducible protocol. Register the version used in the anonymized artifact repository (`anonymous.4open.science`) before submission.

---

## 1. Background and objective

Microservices have mature, consolidated catalogs of architectural smells and anti-patterns, culminating in a tertiary study of **58 disjoint anti-patterns in 5 categories** (Cerny et al., JSS 2023). For **modular monoliths** no equivalent consolidation exists; failure modes are scattered across grey literature and mentioned only in passing inside broader secondary studies (Su & Li 2024; Al-Qora'n & Al-Said Ahmad 2025). None of the seven secondary studies consolidated by Cerny et al. addresses modular monoliths.

**Objective (GQM):** *Analyze* the white and grey software-engineering literature *for the purpose of* cataloging and characterizing *with respect to* recurring undesirable design/structural conditions (architectural smells/anti-patterns) *from the viewpoint of* architects and researchers *in the context of* modular monolithic architectures.

## 2. Research questions

| RQ | Question | Output |
|----|----------|--------|
| **RQ1** | Which architectural smells/anti-patterns are reported for modular monoliths? | The catalog (name, definition, symptom, cause, consequence) |
| **RQ2** | How does each relate to the 58-item microservices baseline (inherited, transformed, or novel)? | Mapping table |
| **RQ3** | By which build/test-time mechanism (fitness function) can each be detected before extraction? | Detection column |

## 3. Why grey literature is required (Garousi decision checklist)

Inclusion of grey literature is justified when several of the following hold; for this topic, the ticked items apply:

- [x] The subject is "complex" and not solvable by formal literature alone; MM quality knowledge is immature in academia.
- [x] There is a lack of volume/quality of evidence in formal literature (confirmed: the 2025 SLR included only 15 primary studies, none on smells).
- [x] Contextual/practitioner knowledge is the locus of the phenomenon (the concept itself originates and lives in industry: Service Weaver, Spring Modulith, Shopify, etc.).
- [x] A goal is to consolidate practitioner "state of practice."

Conclusion: an MLR (white + grey) is the appropriate method; a formal-only SLR would discard most evidence.

## 4. Search strategy

### 4.1 Formal (white) literature
**Databases:** ACM Digital Library; IEEE Xplore; Scopus; Web of Science; SpringerLink; ScienceDirect (Elsevier).
**Time window:** 2019-2026 primary; seminal works outside the window admitted only as baseline/foundation (e.g., Parnas 1972; Taibi & Lenarduzzi 2018; the 58-item catalog 2023).
**Generic query** (adapt field tags per database):

```
("modular monolith" OR "modular monolithic" OR "modulith")
AND
(smell OR "smells" OR "anti-pattern" OR antipattern OR "anti pattern"
 OR "bad practice" OR "bad smell" OR pitfall OR "design flaw"
 OR coupling OR "boundary erosion" OR "architectural erosion"
 OR "technical debt" OR modulariz*)
```

Record per database: the exact string used, the date, and the hit count.

### 4.2 Grey literature
**Engine:** Google (default region/incognito; record date). Optionally Bing as cross-check.
**Query (seed):**

```
("modular monolith" OR "modular monolithic" OR modulith)
(smell OR "anti-pattern" OR "bad practice" OR pitfall OR coupling OR "boundary")
```

**Grey-literature tiers (Garousi):** include 1st tier (books, magazines, white papers, theses) and 2nd tier (expert/company engineering blogs, conference talks with transcript); treat 3rd tier (forums, Q&A, social posts) with caution and only when corroborated.
**Stopping criterion (effort-bounded + saturation):** screen results page by page until **theoretical saturation** (three consecutive sources adding no new code), or a maximum of the first 10 result pages per query, whichever comes first. Record where saturation occurred.

### 4.3 Snowballing
Backward + forward snowballing (Wohlin 2014) on (a) all included sources and (b) the two anchor secondary studies (Su & Li 2024; Al-Qora'n & Al-Said Ahmad 2025). One iteration minimum; repeat until no new includable sources.

## 5. Selection criteria

**Inclusion (all required):**
- **I1**: concerns modular monolithic architecture (single deployable unit, internally modular).
- **I2**: describes ≥1 recurring undesirable design/structural condition (smell/anti-pattern/failure mode), or a detection/refactoring for one.
- **I3**: written in English or Portuguese.
- **I4**: retrievable in full text.

**Exclusion (any triggers exclusion):**
- **E1**: exclusively about microservices or plain monoliths without a modular-monolith framing (admitted only as baseline, not as a primary source).
- **E2**: marketing/product page or tutorial with no failure-mode/quality discussion.
- **E3**: duplicate (keep the most complete/authoritative version).
- **E4**: non-text without transcript (e.g., video), or inaccessible.

**Screening stages:** (1) title/abstract (or for grey lit, title/snippet/headings); (2) full-text. Two researchers; record decision and reason for each excluded full-text item. Produce a **PRISMA** flow diagram with counts at each stage and the white/grey split.

## 6. Quality assessment

**Formal literature:** standard QA checklist (clear aims; described method; reproducible; valid conclusions). Score 0/0.5/1 per item; no hard cutoff, used to weight evidence.

**Grey literature (Garousi checklist):** authority of the producer; methodology/rigor; objectivity (bias, vendor interest); date; novelty; outlet control; corroboration. Sources failing authority **and** objectivity are excluded; otherwise QA is used to grade evidence strength (see §8).

## 7. Data extraction form

One row per (source × smell). Fields:

`source_id | title | author(s) | year | type {white|grey-T1|grey-T2|grey-T3} | venue/outlet | QA_score | smell_label | proposed_category {BE|SC|DC|EV|other} | symptom | cause | consequence | ms_counterpart (from the 58) | relation {inherited|transformed|novel} | detection_mechanism | refactoring | evidence_quote | notes`

Pilot the form on 5 sources; refine before full extraction.

## 8. Coding and synthesis

**Hybrid coding.**
- *Deductive frame:* the 58 microservice anti-patterns / 5 categories (Cerny et al. 2023), plus Taibi & Lenarduzzi (2018) and Neri et al. (2020). Used to seed `ms_counterpart` and the inherited/transformed axis.
- *Inductive pass:* open coding for conditions with no counterpart in the 58-item baseline → candidate `novel` smells.

**RQ2 classification, operational definitions:**
- **Inherited**: the same smell; its definition is unchanged when the boundary becomes logical/in-process (e.g., *Cyclic dependency / Knot service*).
- **Transformed**: a microservices smell whose precondition is the *default or benign* state in a monolith, so the smell shifts meaning (e.g., *Shared persistency* → *unbounded cross-module schema access*; *Transactional integration* → *in-process cross-module transaction*).
- **Novel**: no counterpart in the 58-item baseline; an artifact of the single-process substrate (e.g., *Modular Monolith in Name Only*; *Public Surface Bloat*).

**Inter-coder reliability:** two coders independently code a random **20% sample**; compute **Cohen's κ**; target **κ ≥ 0.70**. Resolve disagreements by discussion; recompute on a second sample if κ < 0.70; then split the remainder. Report κ in the paper.

**Evidence strength per smell (for Table "evidence base"):**
- **Strong**: supported by ≥1 peer-reviewed source.
- **Moderate**: supported by ≥2 independent grey-T1/T2 sources.
- **Weak/analytical**: single grey source or derived analytically from the baseline.

**Synthesis:** thematic synthesis into the four families (BE/SC/DC/EV); per smell, extract the earliest build/test-time discriminating signal for RQ3 and express it as an architectural fitness function (Ford, Parsons & Kua 2017).

## 9. Quantitative items reported in the final version

| Item | Source |
|---|---|
| PRISMA counts (retrieved/dedup/screened/included; grey-white split; year dist.) | §5 screening output |
| Inter-coder agreement (κ) and number of sources per smell | §8 coding output |
| Evidence-base column of the evidence table | §8 evidence strength |

## 10. Threats to validity and mitigations

- **Construct**: loose use of "smell": adopt explicit definitions (code smell, architectural smell, anti-pattern) and exclude operational pitfalls.
- **Selection/coverage**: grey-lit incompleteness: multi-engine, snowballing, documented saturation.
- **Coder bias**: dual coding + κ + public protocol.
- **Baseline completeness**: novelty checked against the 58-item consolidation; residual risk is primary microservices literature not captured by it (state as limitation).
- **Reproducibility**: release protocol, strings, extraction sheet, coded set in the anonymized repo.

## 11. Roles and reproducibility

- **Coder A / Coder B:** [assign]. Both perform screening and the 20% reliability sample; remainder split.
- **Artifacts:** anonymized repository with the search strings, the master spreadsheet, the coded dataset, and this protocol. De-anonymize on acceptance.

## 12. Timeline (to 26 Jun 2026)

| Dates | Activity |
|---|---|
| Jun 5-8 | Execute white + grey search; de-duplicate; build master sheet |
| Jun 8-11 | Title/abstract + full-text screening; PRISMA; snowballing |
| Jun 11-15 | Pilot + full extraction; dual coding; compute κ |
| Jun 15-17 | Thematic synthesis; finalize catalog, mapping, and evidence table; report quantitative items |
| Jun 17-18 | Per-smell descriptions; fold into paper; resolve open citation checks |
| **Jun 19** | **Register abstract (JEMS3)** |
| Jun 19-24 | Port to CBSoft template; anonymize artifacts and the reference-implementation repository; internal review; page-limit check |
| Jun 25 | Final proofread; artifact packaging |
| **Jun 26** | **Submit full paper (JEMS3)** |

---

### Appendix A, Microservices baseline (deductive frame)

The 58-item catalog (Cerny et al. 2023), 5 categories used as the coding frame:
1. **Intra-service design** (e.g., Nano-service, Mega service/God object, CRUDY service, Data service, No API-versioning, Low cohesive operation, Ambiguous service).
2. **Inter-services decomposition** (e.g., Transactional integration, Co-change coupling, Microservice greedy, Service chain, Hub-like dependency, Cyclic dependency, Chatty service, Shared libraries, Wrong cuts, Knot service, Scattered parasitic functionality, Sand pile).
3. **Service interaction** (e.g., ESB misuse, Empty messages, Hardcoded endpoint, No API-gateway, Wobbly service interactions, Timeout, No health check).
4. **Security** (out of architectural-MM scope).
5. **Team organization** (out of architectural-MM scope; e.g., Golden hammer, Too many standards, No CI/CD, Local logging).

Categories 1 to 3 map to the paper's BE/EV, SC, and DC families respectively; 4-5 are out of scope.
