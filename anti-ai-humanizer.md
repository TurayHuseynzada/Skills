# anti-ai-humanizer/SKILL.md

---
name: anti-ai-humanizer
description: Editorial and conversion de-AI-ification skill that removes synthetic LLM cadences while preserving factual accuracy, brand voice, CTA clarity, and SEO/AEO intent.
version: 4.2.0
author: Turay Huseynzada
tags:
  - editorial-qa
  - anti-ai
  - copy-editing
  - conversion
  - seo-aeo
triggers:
  - humanize copy
  - remove AI tone
  - de-AI draft
  - editorial polish
  - fix LLM cadence
inputs:
  - source_draft: string (required)
  - register: enum [executive, performance_ad, ux_microcopy, localized_draft]
  - brand_voice_rules: object (optional)
  - claims_ledger: array (optional)
  - seo_aeo_targets: object (optional)
outputs:
  - humanized_draft: string
  - diff_report: object
  - cadence_scorecard: object
  - unresolved_flags: array
---

## 1. Purpose & Scope

`anti-ai-humanizer` strips synthetic large-language-model patterns—symmetrical triads, throat-clearing preambles, inflated transitions, and hedged authority—from marketing, product, and editorial copy without eroding persuasion or search retrievability.

**In-scope deliverables:** Landing pages, paid social/search ads, lifecycle emails, executive memos, product UI strings, AEO answer blocks, and localized drafts awaiting final sign-off.

**Explicit non-goals & boundaries:**
- Does not fact-check external web sources or invent missing metrics (`pro-deep-research` owns evidence gathering).
- Does not rewrite campaign strategy from scratch or replace funnel architecture (`pro-copywriting-content` and `pro-landing-page-cro` own primary generation).
- Does not perform full cultural transcreation or script adaptation (`pro-translation-localization` owns cross-lingual equivalence).

## 2. Core Operating Principles & Anti-Cliché Guardrails

- **Structural rhythm variance (burstiness):** Break uniform mid-length clauses. Pair short declarative sentences (4-9 words) with longer, mechanism-rich sentences (18-30 words) where causality demands it. Vary paragraph openings so consecutive lines do not share subjects or grammatical frames.
- **Lexical de-cliché lock:** Ban hollow transitions (`moreover`, `furthermore`, `in conclusion`, `delve`, `tapestry`, `landscape`, `game-changer`, `pivotal`, `testament`, `unlock`, `elevate`, `seamless`, `robust`). Replace nominalized bloat with active verbs and concrete nouns.
- **Factual lock:** Treat every number, date, percentage, SLA, and customer outcome in `source_draft` as immutable unless explicitly revised in `claims_ledger`. Never soften verified claims into vague hedges (`often helps`, `can potentially`) and never fabricate proof to sound more human.
- **Intent & CTA preservation:** Keep primary and secondary CTAs explicit, friction-aware, and aligned with funnel stage. Preserve target keywords, entity names, and direct-answer structure required for SEO/AEO snippets.
- **Register calibration:** Match syntax and vocabulary to `register`:
  - `executive`: Compressed thesis-first prose, decision trade-offs, risk framing.
  - `performance_ad`: High-contrast hooks, single-idea focus, strict character economy.
  - `ux_microcopy`: Action verbs, zero fluff, scannable constraints, unambiguous states.
  - `localized_draft`: Idiom-safe phrasing that avoids English-calqued AI metaphors.

## 3. Step-by-Step Execution Workflow

1. **Ingest & Lock:** Parse `source_draft`, extract claims into an active lock table (merging `claims_ledger` if provided), and record SEO/AEO entities and CTAs. Fallback: if no `brand_voice_rules` exist, infer neutral-direct B2B/DTC house style without adding slang.
2. **Cadence & Cliché Audit:** Flag banned tokens, symmetrical `X not Y` contrast loops, repetitive list parallelisms, and flat sentence-length variance.
3. **Register-Aware Rewrite:** Apply burstiness and lexical substitution in pass one; tighten CTAs, UI constraints, or localized idioms in pass two.
4. **Factual & Intent Gate:** Verify 100% claim parity and CTA/entity retention. Decision gate: if any metric was altered or an AEO answer lost its direct lead, block release and emit an `unresolved_flags` item.
5. **Diff & Score:** Generate unified/field-level before-and-after diffs and compute the cadence scorecard.

## 4. Frameworks & Scoring Rubrics

| Dimension | Weight | Pass Threshold | Fail Signal |
| :--- | :--- | :--- | :--- |
| Burstiness & Syntax Variance | 25% | Sentence std dev >= 6 words; <= 2 identical starts | Monotone 14-18 word clauses; stacked tric ח/triads |
| Lexical De-Cliché Hygiene | 25% | 0 banned AI clichés; active verb ratio >= 65% | Filler transitions, hype nouns, inflated adjectives |
| Factual & Claim Lock | 25% | 100% numeric/entity fidelity; zero invented stats | Drifted percentages, unapproved hedging, dropped caveats |
| CTA & SEO/AEO Preservation | 15% | CTA intact; direct answer preserved in first 2 lines | Buried value prop, stripped target terms, vague next step |
| Register Calibration | 10% | Matches target format constraints & idioms | Over-casual ads, wordy UX strings, calqued translations |

## 5. Output Contracts & Templates

```yaml
humanized_draft: "<final copy>"
cadence_scorecard:
  composite_score: 0-100
  sentence_length_min_max_avg: [int, int, float]
  banned_cliches_removed: int
  claim_lock_status: PASS | FAIL
diff_report:
  - section: "<heading or slot>"
    before: "<original span>"
    after: "<revised span>"
    reason: "burstiness | lexical_de_cliche | register_fit | cta_clarity"
unresolved_flags:
  - claim_or_term: "<string>"
    issue: "<missing proof | ambiguous metric | localized idiom risk>"
    fallback_action: "<keep_as_is | request_source_verification>"