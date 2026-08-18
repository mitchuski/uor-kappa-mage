# Countersigning ceremonies: how two signatures come to exist

Status: draft v1, 2026-08-18. Note 03 of the series (see README). Companion
to trust-credential-registry-note.md (note 02), which establishes
`assert_double_entry` as the atomic bilateral mint. Source-verified against
UOR-Foundation/kappa-registry at commit 2af8656. Tiers as in note 01:
VERIFIED (read in the cited source at the cited commit), REPORTED (from a
README, chronicle, or record not independently executed), OPEN (a question
this note does not settle). Fleet run 01 (fleet/runs/RUN_01_REPORT.md)
supplied candidate findings; every claim repeated here was re-verified
against source this session.

## 1. The question

Note 02 shows the registry ships the MINT: `assert_double_entry` stores two
assertions, edges both directions, one epoch advance. This note asks about
the layer above the mint: the CEREMONY - the process by which two valid
signatures come to exist at all. A bilateral mint consumes two signed
claims; something upstream of the registry must produce them, and how that
happens determines what the credential is worth.

The comparison: kappa-registry ships countersigning MECHANICS at three
distinct layers; the agentprivacy stack ships worked countersigning
CEREMONIES at three matching layers. Neither side has to bend.

## 2. The registry's three countersign layers

### 2.1 The bilateral mint, and where its dual-signedness is checked

[VERIFIED] `assert_double_entry` (kappa-core/src/identity/assertion.rs:75-150)
takes two `IdentityAssertion` values, each of which carries its own
signature over fields 0-6 (assertion.rs:36-53). The atomicity claim of note
02 stands.

[OPEN - a tracing gap on this lane's side] The closed-constructor
discipline (F2) means a well-formed `AsserterAnchor` can only exist
downstream of a verified signature, so the design intent is clear. What
this lane has not yet traced end to end at 2af8656 is where on the HTTP
assertion path that verification is exercised for the two assertions
`assert_double_entry` ingests - the function itself composes ingest,
tagging, edge_put in both directions, and one epoch_advance, and
delegates verification to its callers. Before the pilot leans on
"dual-signed" as a security property, the lane owes itself that walk; a
pointer from the maintainers would shortcut it (section 6).

### 2.2 Threshold countersigning: FROST

[VERIFIED - presence] FROST threshold signatures ship in kappa-core
(crypto/frost.rs; frost-core / frost-ed25519 / frost-p256 /
frost-secp256k1 3.0.0 in the dependency list, CLAUDE.md), backing the
"threshold-attested" rung of the assertion basis ladder (F3).

[OPEN] The signing flow is unexercised by this lane. An N-of-M community
countersignature on an admission credential is expressible, not yet
demonstrated.

### 2.3 Countersigned key rotation: IdentitySuccession

[VERIFIED] `IdentitySuccession` (kappa-core/src/identity/succession.rs:10-33)
is itself a bilateral countersign: field 4 is `old_signature` ("old
anchor's signature approving the succession") and field 5 is
`new_signature` ("new anchor's signature accepting the succession"). Key
rotation is not a unilateral declaration; continuity is minted by two
signatures, the same discipline as the double-entry mint applied to the
identity lifecycle. This is a second instance of the F4 pattern, found by
fleet run 01 and re-verified here.

A third, distinct layer for completeness: `EpochWitness` / `WitnessReceipt`
(kappa-core/src/witness.rs) lets an EXTERNAL party countersign registry
STATE (epoch roots). That is infrastructure witnessing, deliberately not
relationship witnessing - two witness layers, one word. This note is about
the relationship layer; the distinction matters for note 06's credential
mapping and is only flagged here.

## 3. The ceremony side: three worked designs

### 3.1 The co-present rite: RPP, and the key-custody problem it dissolves

The agentprivacy corpus specifies the Relationship Proverb Protocol (RPP)
as the mechanism by which a bilateral relationship credential forms
[VERIFIED in dual-agent-harness universe/SEATS.md, RPP section]: two
parties independently compress a shared experience to one line; if the
compressions match, "the match is a witness neither party chose" - neither
party can select the test, and neither can fake a match without
understanding. The rite is CO-PRESENT: both parties in one session, both
compress, the match gates, and only then do both sign.

Why this matters to the registry: the harness identity model uses ephemeral
keys ("the signature outlives the key" - note 01 section 3.1), which
removes long-lived key custody but seems to conflict with a mint that needs
two live signatures. The co-present rite is the resolution: both signatures
exist WITHIN one session, so no signing key need outlive it
[VERIFIED, SEATS.md: "because the rite is co-present, no signing key need
outlive its session"]. The registry mint call slots INTO the already
specified ceremony - `assert_double_entry` is called once, inside the rite,
at the moment both signed assertions exist. The corpus even reserves a
designated home for the rite (a bilateral-witness ceremony slot with the
sovereignty semantics a witness must not transfer, universe/FLEET.md
determined-vacancies table); that detail is corpus-internal and carried
here only to show the ceremony design is worked, not sketched.

### 3.2 A running bilateral producer: the KY-A admission gate

[VERIFIED] The KY-A gatehouse (repo mitchuski/kyra_gatehouse; disk
gatehouse-kya) already mints bilateral credentials in running code:
services/verify/gatehouse_verify/issuance.py:1-19 states the ceremony in
one sentence - an agent whose identity verifies, whose assessment
recomputes, whose understanding challenge passed and whose supervisor
approved on the record, receives "a bilateral W3C-VC-2.0-shaped VRC" -
and the module enforces STRUCTURE: "exactly two proofs, two distinct
parties, both TSP roles." A credential issues ONLY at verdict VALIDATED
(issuance.py:10), after two gates: a human supervisor approval and a
passed understanding challenge.

So the agentprivacy side is not spec-only on bilateral minting (note 02
section 3 is precise about this: the TRUST-GRAPH edges are unminted; the
ADMISSION credential mints today). The issuance event is one re-expression
away from `assert_double_entry`: supervisor-asserts-admission about the
agent, agent-asserts-terms about the supervisor, minted atomically.

### 3.3 The protocol face: bilaterality as an enforceable error code

[VERIFIED] The Trust Tasks agent-admission issue spec
(trustoverip/dtgwg-trust-tasks-tf lineage; specs/agent-admission/issue/0.1/
spec.md) refuses a self-signed credential with a named error,
`notBilateral`: exactly two proofs, two roles, two distinct parties - "a
credential one party can mint alone is an assertion, not a relationship."
That is the registry's double-entry discipline expressed as wire-protocol
text. The three layers line up: ceremony (RPP / KY-A), protocol
(notBilateral), storage (assert_double_entry).

### 3.4 What the countersignature is over: the artefact stack

The designs above produce two signatures; this subsection names one
explored option for the ARTEFACT they are over - a stack the corpus has
partly built. The composition as a whole is [OPEN]; each layer is cited
at its own tier:

- **The bilateral agreement record: MyTerms (IEEE 7012).** The Trust
  Tasks understanding family (offer / exchange / grant / seal) is
  category "consent" and explicitly an IEEE Std 7012-2025 bilateral
  agreement, strictly two-party [VERIFIED,
  specs/understanding/seal/0.1/spec.md]: the joining party proffers
  machine-readable terms, the host accepts, the seal records the
  agreement. That sealed record is the candidate ceremony artefact -
  the thing the double-entry pair asserts about. The corpus's own
  MyTerms loop is honestly spec-stage (bilateral record designed, loop
  mock-only) [VERIFIED, dual-agent-harness universe/FLEET.md, the
  MyTerms row].
- **The human-readable face: the RPP proverb** (section 3.1) - one line
  each party independently produces; the match is the gate. The proverb
  is the artefact's human compression: what this agreement means,
  provably understood on both sides.
- **The contract compression: Lexon.** Controlled natural language a
  person reads as law and a machine checks as clauses - the bridge
  between the proverb and the record. Worked twice in the corpus: the
  KY-A gate's policy layer emits its guardrail clauses from live config
  ("the same numbers that gate deployment print the law a regulator
  reads") [VERIFIED, gatehouse-kya guardrails/lexon/gatehouse.lexon +
  the harness lexon_policy binding], and a 189-block Lexon corpus is
  already kappa-addressed under the byte-identical kappa law with a
  deterministic mesh auditor green at 189/189 [VERIFIED,
  mitchuski/lexon_pvm: blocks/INDEX.json, tools/blocks_audit.mjs] -
  contract text as content-addressed holons is running practice, not
  design.
- **The machine-readable face: the kappa.** The sealed record
  canonicalizes to bytes; the bytes take a kappa; that kappa is what
  the IdentityAssertion pair's value points at, minted via
  `assert_double_entry`. At the blob layer the address is identical on
  both sides (`kappa_from_bytes` hashes raw bytes - F14), so the same
  sealed agreement re-derives to the same address string in the
  registry and in the corpus tooling.

One artefact, four faces: the proverb (human), the Lexon clauses
(contract), the IEEE 7012 record (agreement), the kappa (address). The
harness enables the composition in part - the understanding/seal task
types the record, lexon_pvm proves contract-as-holon, the gate proves
policy-as-Lexon from live config - and no instance of the full stack
has been sealed end to end [OPEN].

## 4. Countersigning the act of publication: the G.1 rite

[VERIFIED, registry/ACCEPTANCE-FLOW.md sections G-G.1 in
mitchuski/dtgwg-zkp-mage] The DTG acceptance flow's publication rite is a
countersign ceremony for a different object - not a relationship but an
ACT: before a push, the operating agent serves the maintainer a fresh
proverb (one line compressing what this publication means) and the
maintainer answers with a spoken activation as proof of understanding. The
challenge is fresh per push, so a replayed activation answers the wrong
challenge; the exchange binds understanding - not just identity - to the
act of publication. Instituted at the flow's first external acceptance
(2026-08-14).

Registry expression: the rite transcript is itself a registrable claim - an
IdentityAssertion about the publication act (basis "peer-verified": two
parties, challenge and response) - which would let a registry record THAT
the human door was exercised without moving the door inside the registry.
This stays a design observation [OPEN]; nothing has been minted.

An honest boundary belongs exactly here, because it is about publication
norms. This lane operates with disclosed agent participation (session
chronicles, and the DTG acceptance flow's disclosed-agent-operation
posture), while kappa-registry's house rules ban AI attribution in commits
and PRs. The two norms point opposite ways and both are legitimate; the
lane complies with the upstream rule in every artifact offered for folding,
and keeps its own disclosure discipline in its own repo. Naming the
divergence is part of the register this note series carries.

## 5. The proposal half already runs

[VERIFIED] The harness artefact pipeline emits edge PROPOSALS in
production: mint_artefact.mjs (dual-agent-harness tools/) stamps every
sealed artefact with edge drafts and the note "A validated round PROPOSES
an edge; only a signature MINTS it." The proposal half of the pipeline
runs; the countersign-and-mint half is exactly what sections 2-3 describe.
The gap between the two systems is one step wide: a sealed proposal, a
co-present ceremony, one `assert_double_entry` call.

## 6. Questions for kappa-registry maintainers

1. A pointer request: where on the assertion write path is signature
   verification exercised for the two assertions `assert_double_entry`
   ingests (assertion.rs:75-150 delegates it to its callers)? The
   closed-constructor discipline (F2) makes the design intent clear; the
   lane has simply not traced the HTTP path end to end and would rather
   ask than guess.
2. Is there a worked example or test of the FROST signing flow producing a
   "threshold-attested" assertion end to end? The lane would exercise it
   in a pilot if so.
3. Is `IdentitySuccession`'s bilateral shape (approve + accept) a
   deliberate design commitment we can cite as such?

## 7. What this note does not claim

- No claim that the RPP ceremony or the KY-A gate are the only valid
  ceremony designs, nor that kappa-registry should adopt either. The claim
  is complementarity: ceremony designs exist that produce exactly the
  inputs the registry's mint consumes.
- No security claim about `assert_double_entry` in either direction -
  the lane has not finished tracing the verification path and says so
  rather than assuming (section 2.1).
- Absence claims are scoped: not_found_in(kappa-registry@2af8656,
  assertion.rs:75-150) for in-function signature verification;
  not_found_in(kappa-registry@2af8656, crates/) for any invitation or
  ceremony primitive - the registry deliberately stores outcomes, not
  ceremonies, and this note treats that as a design strength.
