# uor_kappa_mage - contribution lane to UOR-Foundation/kappa-registry

**Mission**: evaluate and use kappa-registry as a registry for verifiable
trust community credentials, on a path to trust graph formations. The
contributions upstream are convergence and overlap research notes -
source-verified comparisons between kappa-registry's shipped primitives
and the agentprivacy trust stack (VRC edges, KY-A admission, acceptance
registries, bilateral witness ceremonies) - written as the evaluation
proceeds.

The upstream clone lives at `../kappa-registry-main` (others' work,
vendored, never edited - attribution discipline). This directory is the
method layer: drafts, notes, and the record of what was actually verified
against the clone.

**What this repo is: an expansion, run as a mage process.** This is an
expansion of UOR-Foundation/kappa-registry - not a fork (no code is
changed here) but an expansion in the understanding dimension: research
notes, corpus sweeps, and convergence findings that grow around the
upstream repo. And it deliberately does NOT sit as a pile of
contributions in the upstream review queue. The reason is the mage
process (the *_mage pattern this repo's name carries): understanding is
built and PROVEN here first - fleet research runs against the whole
corpus, gated reviews before every publish, claim tiers on every
statement, chronicles of every session - until the lane holds a proof
of understanding. Only then does anything fold in, and only the pieces
the maintainers, having run over the work, decide are important. The
same shape as a gatehouse, and the principle has a name:
**understanding as key**. The key that opens a door is proven
understanding - not status, not a credential, not a pile of PRs. You
arrive with the understanding already done, the shared recognition
opens the door, and what enters is what the keeper admits. (This is
also what the lane proposes trust credentials should attest: the KY-A
gate issues only after a passed understanding challenge, the Trust
Tasks understanding ceremonies seal bilateral comprehension, and the
acceptance flow's publication rite binds understanding - not just
identity - to the act. Understanding as key is the mission sentence
read back at itself.)

**Publication shape**: this repo publishes whole under Mitch's account;
accepted pieces then fold into upstream kappa-registry through maintainer
review (see PATHWAY.md section 3, the fold plan), so the contribution
lands on what the maintainers decide is important.

## Contents

- `PATHWAY.md` - START HERE if you are an agent: boot order, findings
  index F1-F17, the upstream contract, the fold plan, the doors, the
  survey closure and the selection menu (sections 5-6).
- `CONNECTIONS.md` - nine mappings from the agentprivacy / trust-graph
  stack (VRC, KY-A, DTG acceptance flow, Trust Tasks, hearthold,
  embassies, the Programme, the harness) to this mission.
- `chronicles/` - session records, verdict-first, date-ordered (GR-7).
- `ISSUE_DRAFT.md` - the opening move: an issue proposing a research-notes
  lane, offered before any PR (no CONTRIBUTING.md exists upstream; ask
  first, then write).
- `notes/two-kappas-delegation-note.md` - note 01: identity and
  delegation convergence (anchors vs kappa-labels, DelegationScope vs
  VRC, server-authoritative vs self-certifying edges).
- `notes/trust-credential-registry-note.md` - note 02: the mission note.
  IdentityAssertion as a trust-credential primitive (basis ladder,
  FROST threshold attestation), assert_double_entry as the atomic
  bilateral mint the VRC spec calls for, the live trust-graph machinery
  (EdgeQuery, signed roots, absence proofs, set reconciliation), gaps
  both directions, and a minimal pilot design.
- `notes/countersigning-ceremonies-note.md` - note 03: the ceremony layer
  above the mint. The registry's three countersign layers (double-entry,
  FROST, dual-signed succession) against three worked ceremony designs
  (the co-present proverb rite that dissolves key custody, the KY-A
  bilateral producer, the notBilateral protocol rule), the artefact
  stack the countersignature is over (MyTerms IEEE 7012 record / RPP
  proverb / Lexon clauses / kappa address), plus the G.1 publication
  rite and the disclosure-norms boundary.
- `notes/federation-posture-note.md` - note 04: federation posture vs
  protocol. Signed epoch probing, equivocation-preserved disagreement,
  Standalone-is-valid, the Veilid overlay precedent, the embassy
  deployment shape, and the missing HTTP PeerProbe as the contribution
  seam. Upgrades note 02's federation citations to file-level VERIFIED.
- `notes/admission-gating-note.md` - note 05: admission outcomes on
  registry primitives, field by field. Verdict events as assertion
  values, basis rungs as ceremony shapes, absence proofs with the facet
  convention stated (and the proof_bytes gap), the shipped Revocation
  primitive, and the Trust Tasks AnchorRef interface the registry fits
  without spec changes.
- `notes/dtg-cred-spec-mapping-note.md` - note 06: the DTG credential
  types on registry primitives, type by type, with the corrections the
  candidate table needed and the gaps stated in place.
- `../kappa_evidence_mage/` (its own mage since 2026-10-07; was `kappa_evidence/` here) - the first BUILT selection (2026-10-07): kappa-
  addressed evidence ledgers for the dual-agent harness, run as a
  harness-mage iteration shaped to merge into the Yukon solver mages
  (hashsmash first, sig_mage next). `kappa.py` mirrors kappa-core's
  `kappa_from_value` in pure Python (golden-tested against the upstream
  dCBOR vectors); the r32 search ledger is minted into a kappa graph
  with a run root and a bundle-only verifier. Every kappa is labelled
  "kappa-compatible (unverified)" until the P1 cargo check. START at
  `../kappa_evidence_mage/README.md`; findings F-E1..F-E3 there.

## The note series (the survey - COMPLETE, all six refuter-tested)

- 01 identity + delegation - DRAFTED
- 02 credentials + trust graph formation - DRAFTED (the mission note)
- 03 countersigning ceremonies - DRAFTED: FROST threshold attestation vs
  bilateral witness / co-present rites / the G.1 publication rite
- 04 federation of community graphs - DRAFTED: epoch probes + set
  reconciliation + TrustPosition vs the embassy-network posture (hosts
  attest, visitors fork, write refusal as design)
- 05 admission gating - DRAFTED: assertion basis ladder + absence proofs
  vs KY-A gates and acceptance-flow registries (human door outside the
  registry)
- 06 the DTG cred spec mapping - DRAFTED: the ToIP DTGWG credential
  types (VMC / VIC / VPC / VEC / VWC / VRC + r-card) expressed on
  kappa-registry primitives type by type - the vocabulary layer for the
  pilot, the three-way VRC reconciliation (spec's bare relationship
  attestation, agentprivacy's promise bundle, registry's double-entry
  mint), the missing-row fix (typed Revocation = the spec's deferred
  layer), and - post run 02 - the three named gaps (VIC re-anchored to
  scoped grants; the task-context carrier, base-structure-wide; and
  the spec's ZK presentation layer, which meets the TF's own deferred
  deliverable).

## Upstream house rules (from kappa-registry AGENTS.md / CLAUDE.md)

- Conventional commits, diff-derived bodies.
- NO AI attribution, no Co-Authored-By trailers, no PII.
- ASCII punctuation only (no em dashes, arrows, ellipsis).
- Files under 500 lines.
- Docs precedent: PR #7 (draft docs proposal from an agent/* branch);
  lesson from its fate: ground notes in shipped code, not speculative
  architecture - speculative proposals get superseded by implementation.

## Doors (Mitch's alone)

Fork, issue posting, PR creation, and any outward contact with the
maintainer (usrbinkat) are the First Person's. This lane prepares; it does
not send.

## State

- 2026-08-17: upstream cloned at 2af8656 (merge of
  usrbinkat/feat/substrate-rework). Issue draft + note v1 written,
  claims verified against the clone at that commit. Nothing posted.
- 2026-08-18: notes 03-05 drafted (upstream clone re-confirmed at
  2af8656; fleet run 01 findings re-verified against source before
  reuse). Nothing posted.
- 2026-08-18 (later): note 06 drafted; fleet run 02 (the refuter
  fleet) executed - 0 SURVIVES / 6 NARROWED / 4 COVERED, all notes
  corrected to v2 at full prominence. THE SURVEY PHASE IS CLOSED:
  the total addressable convergence space is mapped, refuted, and
  priced (CONNECTIONS.md carries the map and its disclaimer). What
  follows is selection - PATHWAY.md sections 5-6 - not more breadth.
  Nothing posted.
- 2026-10-07: first selection built, then promoted to its own dir `../kappa_evidence_mage/` (P0 of the
  kappa evidence-ledger plan, Windows only, no WSL). Upstream main
  re-checked: still 2af8656, clone current. Repo was level with
  origin/main before the directory was added. Nothing pushed.
