# CORPUS - the agentprivacy documents this lane runs on

An autoresearch fleet is only as honest as its source discipline: a
claim that cannot be traced to a corpus document or to the upstream
clone is removed, not softened (GR-9). This file is the lane's source
registry - which agentprivacy documents feed it, what each supplies,
and which are read-only. Paths are given relative to the home directory
of the workstation the lane runs on; external readers should treat this
as a map of WHAT the corpus contains, with the public pieces linked.

## Method layer (how the fleet works)

| Document | Supplies | Access |
|---|---|---|
| dual-agent-harness/TRUSTS.md + GROUND_RULES.md | the constitutional layer: T1-T6, GR-1..GR-10 | PUBLIC - github.com/mitchuski/agentprivacy-harness |
| dual-agent-harness/ADOPTION.md | the harness-vs-auditor boundary test (step 0: count your claims) | PUBLIC - same repo |
| dual-agent-harness/RESEARCH.md | the honesty standard for research framing (borrowed-vs-assembled, limits as credibility) | PUBLIC - same repo |
| agentprivacy-docs Programme pipeline (GROUND_RULES, role cards A0-A13, autoresearch companion) | roles, gates P0-P4, fleet-cycle shape, lit-review runtime disciplines D2/D3/D4b | private; described in fleet/AUTORESEARCH.md |

## Substance layer (what the notes draw on)

| Document | Feeds | Access |
|---|---|---|
| dual-agent-harness/HOLONS.md + tools/kappa.mjs + tools/vrc.mjs + tools/holon_audit.mjs | notes 01-02: the kappa law, VRC edges, the mint/propose/fail trichotomy, the auditor | PUBLIC |
| agentprivacy-docs/research/uor-atlas-utqc-overlap.md | CONNECTIONS section 0: the collaboration root - shared substrate at operational confidence, algebra homomorphism quarantined at coincidence level | private research note; conclusions summarized in section 0 |
| agentprivacy-docs/CRED-SPEC-COHERENCE-NOTES.md | CONNECTIONS section 11 / note 06: the DTG cred spec type expansions and the VRC concept-drift finding | private; the spec itself is public (trustoverip.github.io/dtgwg-cred-spec/) |
| dtgwg-cred-spec-main_mage registry/ACCEPTANCE-FLOW.md (run 01 correction: NOT dtgwg-zkp-tf-mage, which is the trustoverip/dtgwg-zkp-tf clone and has no registry/) | the pilot credential class (note 02 section 6): gate-checked acceptance with human admission; runtime 07 edge-admissibility policy | mage repo mitchuski/dtgwg-zkp-mage; flow shape described in CONNECTIONS section 4 |
| gatehouse-kya (KY-A specs; verdicts VALIDATED/MIRAGE/BLOCKED) | note 05 (admission gating) | PUBLIC - github.com/mitchuski/kyra_gatehouse (disk dir: gatehouse-kya) |
| the upstream clone at ../kappa-registry-main | every F-claim in PATHWAY.md; all note citations | PUBLIC - github.com/UOR-Foundation/kappa-registry, pinned at 2af8656 |

## Register layer (rulings that bind the lane)

- **Canon is read-only.** The Programme's papers and conjecture
  register are never edited by fleet sessions; findings route as
  proposals to the pipeline, not as edits.
- **Research follows the Programme path** (standing First-Person
  ruling): these notes are research artifacts; if they reflect into
  the agentprivacy corpus it is as research notes through the
  pipeline's gates, not as guide/wiki work pages.
- **The clone is others' work.** ../kappa-registry-main is read and
  cited, never edited. Contributions to upstream go only through the
  fold plan (PATHWAY.md section 3), review-gated.
- **Claim tiers travel with claims.** VERIFIED / REPORTED / OPEN in
  the notes; the fleet's judge verdicts SURVIVES / NARROWED / COVERED
  in run outputs. A tier is part of the claim, not decoration.

## What is deliberately NOT in the corpus for this lane

Filed per GR-6, so absence reads as decision rather than oversight:

- The agentprivacy tomes, cast, and mythic register: MYTH-tier material
  is quarantined from method documents by GR-2; this lane's upstream
  audience gets the engineering register only.
- Credentials, cookies, and key material of any kind: the corpus's
  credential stores are out of scope for a publishable lane by
  construction, and the hygiene gate scans for leakage before every
  push.
