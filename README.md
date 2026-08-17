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
  index F1-F10, the upstream contract, the fold plan, the doors, the
  next-actions ladder.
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

## The note series (convergence and overlap, planned)

- 01 identity + delegation - DRAFTED
- 02 credentials + trust graph formation - DRAFTED (the mission note)
- 03 countersigning ceremonies: FROST threshold attestation vs bilateral
  witness / fork-as-countersign / co-present rites
- 04 federation of community graphs: epoch probes + set reconciliation +
  TrustPosition vs the embassy-network posture (hosts attest, visitors
  fork, write refusal as design)
- 05 admission gating: assertion basis ladder + absence proofs vs KY-A
  gates and acceptance-flow registries (human door outside the registry)
- 06 the DTG cred spec mapping: the ToIP DTGWG credential types (VMC /
  VIC / VPC / VEC / VWC / VRC + r-card) expressed on kappa-registry
  primitives - the vocabulary layer for the pilot, and the three-way
  reconciliation of the VRC (spec's bare relationship attestation,
  agentprivacy's promise bundle, registry's double-entry mint). See
  CONNECTIONS.md section 11.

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
