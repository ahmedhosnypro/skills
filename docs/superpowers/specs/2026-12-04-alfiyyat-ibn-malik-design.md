# Design: `alfiyyat-ibn-malik` skill

Date: 2026-12-04
Status: proposed

## Intent

A skill that gives an AI agent working competence in Arabic grammar (nahw/sarf/i'rab)
grounded in the classical tradition, distilled from:

- **ألفية ابن مالك** (the matn, ~1000 verses)
- **شرح ابن عقيل على الألفية** (Ibn Aqil's commentary)
- **أوضح المسالك إلى ألفية ابن مالك** (Ibn Hisham's commentary)

The skill serves three uses: tutoring learners, analyzing/i'rab of real sentences,
and checking/writing correct Arabic. It is a distilled reference + reasoning
protocol, not a retrieval system and not a replacement for the source texts.

## Sources (all OpenITI, raw text, verified reachable 2026-12-04)

| Work | URL | Size |
|---|---|---|
| ألفية ابن مالك | `https://raw.githubusercontent.com/OpenITI/RELEASE/v2025.1.9/data/0672IbnMalik/0672IbnMalik.Alfiyya/0672IbnMalik.Alfiyya.Shamela0008522-ara1` | ~98 KB |
| شرح ابن عقيل | `https://raw.githubusercontent.com/OpenITI/RELEASE/v2025.1.9/data/0769IbnCaqilBahaDinMisri/0769IbnCaqilBahaDinMisri.SharhCalaAlfiyya/0769IbnCaqilBahaDinMisri.SharhCalaAlfiyya.JK001328-ara1` | ~971 KB |
| أوضح المسالك | `https://raw.githubusercontent.com/OpenITI/0775AH/master/data/0761JamalDinIbnHisham/0761JamalDinIbnHisham.AwdahMasalik/0761JamalDinIbnHisham.AwdahMasalik.JK001455-ara1` | ~655 KB |

OpenITI texts carry `#META#` headers and page markers; they need a normalization
pass (strip markup, keep verse/section boundaries) before distillation.
Attribution to OpenITI and the original editors must be kept in the skill.

## Approach (chosen)

**Reference-per-باب, built by a pooled mission.** Rejected alternatives:

- Single giant SKILL.md — violates the 500-line cap, unusable in context.
- RAG/database skill — heavier, and the ask is a distilled "book for AI", not retrieval.

### Layout

```
skills/alfiyyat-ibn-malik/
  SKILL.md                  # when to use; how to reason about i'rab; how to consult references
  references/
    00-index.md             # باب map: number, name, file, verse range
    01-<bab>.md ...         # one file per باب (~75), each < 300 lines
  sources/                  # NOT committed raw dumps; see below
  tests/                    # i'rab test sentences with expected analyses
```

Each reference file: the matn verses for the باب, the rule(s) in plain modern
Arabic + English gloss, conditions/exceptions, worked examples with i'rab,
common learner errors, and cross-links to related أبواب. No prose padding.

### Build pipeline

1. **Acquire & normalize** — download the three texts into a scratch dir (not
   committed), strip OpenITI markup, split the ألفية into verses, align each
   verse with the two commentaries. Output: `work/aligned/<bab>.json`.
2. **Pooled mission** (pooled-missions skill) — one subagent per باب (~75),
   each given the aligned source for its باب + a strict template; produces
   `references/NN-<bab>.md`. A second, independent verification pass per file
   checks every rule against the source text and flags unsupported claims.
3. **SKILL.md** — written last, from the finished reference set.
4. **Tests** — `tests/` holds sentences with known i'rab (drawn from the
   شروح's own examples); a checklist/script verifies the skill's answers.
5. **Gates** — `skills/alfiyyat-ibn-malik/assets/verify_skill.sh` (or the
   repo-standard checks), 300-line reference cap, no personal paths, attribution.

### Size and cost (honest)

~75 أبواب × (1 author + 1 verifier) ≈ 150 subagent runs plus alignment and
review. This is a multi-session project, not a one-shot. v1 should target the
نحو half of the ألفية first (roughly the first 60 أبواب), with الصرف as v1.1,
unless the owner wants both at once.

## Goals

- Correct, source-grounded i'rab and rule explanation for the ألفية's coverage.
- Usable for tutoring, analysis, and writing/checking Arabic.
- Every rule traceable to matn + sharh.

## Non-goals

- Not a replacement for the printed شروح; not a fatwa/linguistic-authority source.
- No coverage beyond the ألفية's scope (no بلاغة, no modern linguistics).
- No raw source dumps committed to the repo.

## Open questions for the owner

1. Commit the normalized/aligned intermediate texts, or keep them out of the repo?
2. v1 = نحو only, or نحو + صرف together?
3. Language of the reference files: Arabic-primary with English glosses, or English-primary?
4. Should the skill be published to skills.sh, or kept local?
