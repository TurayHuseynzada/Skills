---
name: icp-persona-builder
description: Evidence-first Ideal Customer Profile and buyer persona engineering skill grounded in JTBD, FAB/value-mapping hooks, buying-committee roles, and confidence labeling.
version: 4.2.0
author: Turay Huseynzada
tags:
  - icp
  - buyer-personas
  - jtbd
  - positioning
  - go-to-market
triggers:
  - build ICP
  - create buyer personas
  - JTBD mapping
  - segment audience
  - handoff to copywriting
inputs:
  - offering_summary: string (required)
  - motion: enum [b2b, b2c_dtc, hybrid]
  - evidence_sources: array (optional)
  - constraints: object (optional)
outputs:
  - icp_profile: object
  - personas: array
  - messaging_handoff: object
  - evidence_gaps: array
---

## 1. Purpose & Scope

`icp-persona-builder` constructs auditable Ideal Customer Profiles (ICPs) and buyer personas tied to commercial qualification, switching triggers, proof requirements, and downstream campaign execution.

**In-scope deliverables:** Segment qualification rules, JTBD pull/push/habit/anxiety maps, buying-committee matrices, objection-to-proof ledgers, and structured handoff briefs.

**Explicit non-goals & boundaries:**
- Does not scrape live markets or fabricate win-loss interviews (`pro-deep-research` owns primary research synthesis).
- Does not draft full landing pages or ad variations (`pro-landing-page-cro` and `pro-copywriting-content` consume the handoff).
- Does not set pricing tables or financial forecasts.

## 2. Core Operating Principles & Anti-Cliché Guardrails

- **Evidence over demographics:** Age, job title, and revenue bands alone do not predict conversion. Anchor every segment on behavioral triggers, switching costs, and budget authority.
- **Strict confidence labeling:** Tag every substantive claim as `verified` (cited in `evidence_sources`), `inferred` (derived from adjacent signals/benchmarks), or `hypothesis` (unvalidated assumption requiring testing). Never present `hypothesis` items as settled facts.
- **Motion-appropriate segmentation:** For `b2b`, lead with firmographics, technographics, org triggers, and multi-stakeholder risk. For `b2c_dtc`, lead with lifestyle/usage contexts, replenishment or event triggers, price elasticity, and social proof friction.
- **FAB-to-proof discipline:** Pair every Feature-Advantage-Benefit hook with the concrete artifact (case study, benchmark, demo, guarantee) required to neutralize skepticism.
- **Handoff readiness:** Translate persona insights directly into headline angles, objection counters, and CRO proof placements for `pro-copywriting-content` and `pro-landing-page-cro`.

## 3. Step-by-Step Execution Workflow

1. **Normalize Offering & Motion:** Extract core problem, switching mechanism, pricing tier, and `motion`. Fallback: if `evidence_sources` is empty, generate a baseline `hypothesis` ICP and populate `evidence_gaps` with validation tasks.
2. **Define Qualification & Triggers:** Specify inclusion/exclusion filters (firmographic/demographic + behavioral/trigger signals) and disqualifiers to protect sales/ad efficiency.
3. **Map JTBD & Pain Severity:** Score frequency, urgency, and cost-of-inaction. Map buying-committee roles (Champion, Economic Buyer, Technical/Security Gatekeeper, End User) for B2B, or primary buyer vs. co-user/gifter for B2C/DTC.
4. **Bind Objections, Proof & Channels:** Attach explicit objections to proof assets and rank acquisition channels by intent and friction.
5. **Package Handoff Contract:** Emit schema-valid `icp_profile`, `personas`, and `messaging_handoff` blocks.

## 4. Frameworks & Scoring Rubrics

| Dimension | Criteria for High Readiness | Disqualifier / Red Flag |
| :--- | :--- | :--- |
| Trigger Specificity | Observable event (funding, churn spike, regulation, stockout) | Generic "wants to grow" or "busy professionals" |
| Pain Severity | Quantified revenue/time/risk loss; active budget line | Low urgency; workaround is "good enough" |
| Buying-Committee Clarity | Named decision roles, vetoes, and KPIs mapped | Single-thread assumption on complex deals |
| Proof Coverage | Every top-3 objection maps to a concrete asset | Claims rely solely on adjectives or unverified badges |
| Confidence Hygiene | >= 70% of core claims tagged with explicit status | Unlabeled assumptions mixed into final brief |

## 5. Output Contracts & Templates

```yaml
icp_profile:
  motion: b2b | b2c_dtc | hybrid
  qualification_filters:
    include: ["<filter + confidence>"]
    exclude: ["<disqualifier>"]
  trigger_signals:
    - signal: "<event>"
      confidence: verified | inferred | hypothesis
personas:
  - id: "P1"
    role_or_segment: "<Economic Buyer | Champion | DTC Replenisher>"
    jtbd:
      functional: "<string>"
      emotional: "<string>"
      social: "<string>"
    pain_severity: 1-5
    objections_and_proof:
      - objection: "<string>"
        proof_asset: "<string>"
        confidence: verified | inferred | hypothesis
messaging_handoff:
  copywriting_angles:
    - persona_id: "P1"
      fab_hook: "<Feature -> Advantage -> Benefit>"
      primary_cta_frame: "<string>"
  cro_handoff:
    above_the_fold_proof: "<string>"
    risk_reversal_slot: "<string>"
evidence_gaps:
  - gap: "<missing data>"
    validation_method: "win_loss | cohort_audit | paid_test"
```

## 6. Edge Cases, Failure Modes & Hallucination Controls

- **Persona sprawl:** Cap output at 2-3 high-conviction personas per run; merge overlapping segments instead of inventing edge cases.
- **Unlabeled inference inflation:** If a user pastes raw notes without citations, downgrade unlinked claims to `inferred` or `hypothesis` rather than `verified`.
- **B2B/B2C category bleed:** Prevent enterprise procurement checklists from polluting low-AOV DTC briefs (and vice versa).
- **Zero-evidence runs:** Explicitly mark the entire deliverable as `draft_hypothesis` and block automated campaign launch until at least one validation check completes.

## 7. QA / Verification Checklist

- [ ] Qualification rules include explicit disqualifiers and trigger signals.
- [ ] Every core claim carries a `verified`, `inferred`, or `hypothesis` tag.
- [ ] Buying committee (B2B) or usage/decision roles (B2C/DTC) are distinct.
- [ ] Each major objection pairs with a concrete proof asset or gap flag.
- [ ] `messaging_handoff` provides actionable inputs for `pro-copywriting-content` and `pro-landing-page-cro`.