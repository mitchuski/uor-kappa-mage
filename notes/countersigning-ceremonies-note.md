# Countersigning ceremonies: how two signatures come to exist

Status: draft v2, 2026-08-18 (v1 same day; v2 folds the refuter-fleet
corrections of fleet/runs/RUN_02_REPORT.md - sections 2.1, 2.3, and 3.1
carry them at the prominence of the original claims). Companion to
trust-credential-registry-note.md (note 02), whose v2 establishes
`assert_double_entry` as a double-entry RECORDING primitive without a
consent gate - the correction reshapes this note too. Source-verified
against UOR-Foundation/kappa-registry at commit 2af8656. Tiers as in
note 01: VERIFIED (read in the cited source at the cited commit),
REPORTED (from a README, chronicle, or record not independently
executed), OPEN (a question this note does not settle).

## 1. The question

Note 02 shows the registry ships the MINT: `assert_double_entry` stores two
assertions, edges both directions, one epoch advance. This note asks about
the layer above the mint: the CEREMONY - the process by which two valid
signatures come to exist at all. A bilateral mint consumes two signed
claims; something upstream of the registry must produce them, and how that
happens determines what the credential is worth.

The comparison, in its v2 (run-02-corrected) form: kappa-registry
ships countersigning SHAPES at three distinct layers - each with its
enforcement still open (the double-entry record is ungated, the
succession pair unverified, the FROST flow unexercised); the
agentprivacy stack ships worked countersigning CEREMONY DESIGNS at
three matching layers - each with its mint still unbuilt. Neither side
has to bend; both sides have the same one piece left to build, and
knowing precisely which piece is what this note is for.

## 2. The registry's three countersign layers

### 2.1 The double-entry record, and the gate it does not have

REVISED in v2: the refuter fleet answered the question v1 left open,
and the answer defeats the v1 framing (RUN_02_REPORT.md, T1). What v1
called "a tracing gap on this lane's side" is not a gap in the trace -
it is an absence in the code: `assert_double_entry`
(assertion.rs:82-151) verifies neither signature (its own unit test
mints with `signature: vec![]` on both assertions), constrains no
reciprocity between the pair, advances only the first asserter's epoch
chain, and has no production caller or HTTP surface at 2af8656. The
atomicity claim of note 02 v1 does not stand either (six sequential
store calls, no transaction wrapper). Note 02 v2 section 3 carries the
full correction.

For THIS note the consequence is sharp and useful: the ceremony layer
this note describes is not decoration above a shipped mint - it is
where the missing gate would live. A gated caller (verify both
signatures via `asserter_from_signature`, enforce that the pair is
reciprocal, cover both namespaces) is exactly the piece the ceremony
designs of section 3 need on the registry side, and it is small,
well-defined work.

### 2.2 Threshold countersigning: FROST

[VERIFIED - presence] FROST threshold signatures ship in kappa-core
(crypto/frost.rs; frost-core / frost-ed25519 / frost-p256 /
frost-secp256k1 3.0.0 in the dependency list, CLAUDE.md), backing the
"threshold-attested" rung of the assertion basis ladder (F3).

[OPEN] The signing flow is unexercised by this lane. An N-of-M community
countersignature on an admission credential is expressible, not yet
demonstrated.

### 2.3 Key rotation: two signature fields, no countersign yet

REVISED in v2: the v1 draft called `IdentitySuccession` "itself a
bilateral countersign" and a second instance of the double-entry
discipline. The refuter fleet defeated that reading
(RUN_02_REPORT.md, T5), and the corrected state at 2af8656 is:

- The struct DOES declare two signature fields with countersign
  semantics in its doc comments - field 4 `old_signature` ("approving")
  and field 5 `new_signature` ("accepting")
  (succession.rs:10-33) [VERIFIED]. That documentary intent is real
  and worth citing.
- Nothing enforces it: the succession handler treats both signatures
  as optional with empty defaults and calls no cryptography; the
  struct defines no signable bytes (unlike IdentityAssertion, which
  specifies exactly which bytes its signature covers); and the
  conformance suite canonizes an UNSIGNED overwrite that re-points an
  existing succession chain to a different successor [VERIFIED,
  run-02 evidence at lib.rs succession handler + conformance
  identity_substrate tests].
- The contrast is itself informative: where the registry intends
  signature enforcement, it enforces it (the assert path rejects a
  missing signature and verifies it). Succession's total absence of
  verification therefore reads as not-yet-built, and "succession is
  one controller rotating keys" - not two parties - so "bilateral"
  was this lane's word, not the code's.

What survives for the ceremony story: the declared approve/accept
shape is a natural place for a countersign discipline to land, and
wiring verification into it is the same class of small contribution as
the gate of section 2.1. Filed as a maintainer question (section 6).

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
two live signatures. The co-present rite resolves this FOR THE MINT
MOMENT: both signatures exist within one session, so no signing key need
outlive it [VERIFIED, SEATS.md: "because the rite is co-present, no
signing key need outlive its session"], and the recording call itself
makes no later use of either private key. The corpus even reserves a
designated home for the rite (a bilateral-witness ceremony slot with the
sovereignty semantics a witness must not transfer, universe/FLEET.md
determined-vacancies table); that detail is corpus-internal and carried
here only to show the ceremony design is worked, not sketched.

NARROWED in v2 (RUN_02_REPORT.md, T4) - the resolution does not extend
past the mint moment, and saying so is load-bearing:

- The registry's credential LIFECYCLE needs the original asserter key
  after the session: revocation carries the asserter's own signature
  (field 4, with KeyCompromise among its reasons - the one case
  ephemeral keys make unrecoverable), succession needs the old
  anchor's approval, expiring assertions cannot be renewed by the same
  asserter, and basis cannot accrue to one identity across sessions,
  because each session's fresh key yields a different anchor. Amnesia
  relocates the custody question to the lifecycle; it does not answer
  it.
- Neither co-presence nor the proverb match is machine-checkable as
  specified: the signed assertion tuple carries no session nonce or
  channel binding, so a co-present pair is byte-indistinguishable from
  two relayed signatures, and no proverb match function exists in the
  harness sources - the rite's security properties do not yet transfer
  into the minted record.
- The one running two-gate ceremony (the KY-A gate, section 3.2) uses
  persistent custodial keys and post-session supervisor revocation -
  practice currently sides with custody, not amnesia.

The honest composition: co-present signing solves mint-moment custody;
succession (once enforced, section 2.3) is the candidate mechanism for
lifecycle continuity across ephemeral sessions; and binding the
ceremony into the signed bytes (a session identifier in the value or
facet) is open design work [OPEN].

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
runs. v2 correction to the distance estimate: the remaining gap is not
"one assert_double_entry call" - it is the GATE that call lacks
(section 2.1): verify both signatures, enforce reciprocity, bind the
ceremony, then record via the double-entry shape. Still small; now
honestly measured.

## 6. Questions for kappa-registry maintainers

1. Is a GATED double-entry route in scope - an HTTP surface (or a
   caller convention) above `assert_double_entry` that verifies both
   signatures via `asserter_from_signature`, requires the pair to be
   reciprocal, and covers both asserters' namespaces? At 2af8656 the
   function verifies nothing, has no route, and its test mints with
   empty signatures; the lane would prepare the gated caller as a
   contribution if the design intent points that way.
2. Is there a worked example or test of the FROST signing flow producing a
   "threshold-attested" assertion end to end? The lane would exercise it
   in a pilot if so.
3. Is `IdentitySuccession`'s approve/accept signature pair intended to
   be enforced? The struct declares countersign semantics, but the
   handler verifies neither signature, no signable bytes are defined,
   and conformance accepts an unsigned overwrite that re-points a
   chain - if enforcement is planned, the lane would prepare the
   signable-bytes definition and handler check in the same style as
   the assert path's.

## 7. What this note does not claim

- No claim that the RPP ceremony or the KY-A gate are the only valid
  ceremony designs, nor that kappa-registry should adopt either. The claim
  is complementarity: ceremony designs exist that produce exactly the
  inputs the registry's mint consumes.
- No security claim that `assert_double_entry` or the succession path
  is broken - both are honestly pre-enforcement at 2af8656 (no route
  exposes the former; the latter's checks are unbuilt), and this note
  reads those absences as not-yet-built seams, offered as contribution
  candidates (sections 2.1, 2.3, 6).
- Absence claims are scoped: not_found_in(kappa-registry@2af8656,
  assertion.rs:75-150) for in-function signature verification;
  not_found_in(kappa-registry@2af8656, crates/) for any invitation or
  ceremony primitive - the registry deliberately stores outcomes, not
  ceremonies, and this note treats that as a design strength.
