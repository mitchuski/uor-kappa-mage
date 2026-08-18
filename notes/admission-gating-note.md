# Admission gating: registering the outcome, keeping the door human

Status: draft v1, 2026-08-18. Note 05 of the series (see README). Companion
to note 02 (the mission note) and note 03 (countersigning ceremonies).
Source-verified against UOR-Foundation/kappa-registry at commit 2af8656.
Tiers as in note 01: VERIFIED / REPORTED / OPEN. Fleet run 01
(fleet/runs/RUN_01_REPORT.md, seats 3-5) supplied candidate findings; every
claim repeated here was re-verified against source this session.

## 1. The question

Communities gate admission: an agent (or member) passes challenges, a human
decides, a credential records the outcome, and standing can later be
checked or revoked. Can kappa-registry carry the RECORD layer of that
practice while the DECISION layer - the door - stays human and outside the
registry? This note maps a worked admission practice onto registry
primitives field by field, states the conventions the mapping needs, and
files the gaps on both sides.

The admission practice mapped here is the KY-A gatehouse (repo
mitchuski/kyra_gatehouse, disk name gatehouse-kya): a running
agent-admission gate with 214 automated assertions, interop proven in both
directions by a second implementation, and one independent external run of
the unmodified gate (33/33). Its vocabulary layer is the Trust Tasks
agent-admission spec family (six specs plus four understanding/consent
specs, trustoverip/dtgwg-trust-tasks-tf lineage). Its process-level sibling
is the DTG acceptance flow (note 02 section 6, note 03 section 4).

## 2. The practice: gates, verdicts, and two human doors

[VERIFIED, gatehouse-kya] The gate's shape:

- **Two gates before any credential**: a human supervisor approval on the
  record, and a passed understanding challenge
  (services/verify/gatehouse_verify/issuance.py:1-19; README rule 5).
- **A frozen, closed verdict lexicon**: VALIDATED (deploy), MIRAGE
  (sandbox), BLOCKED (hold) - three verdicts, consumers must reject
  unknowns (packages/contracts verdicts, frozen; Trust Tasks
  _shared/0.1/admission.schema.json Verdict enum). A credential issues
  ONLY at VALIDATED (issuance.py:10). Note the persona/verdict
  distinction the corpus itself is careful about: the demo agents are
  named VERA and MIRAGE; only the latter doubles as a verdict word.
- **Every state transition is a content-addressed audit event**: same
  bytes, same hash, chained to the prior event (README rule 4; the WP4
  ledger calls no clock and re-derives). Refusals are audit events too -
  which means MIRAGE and BLOCKED outcomes are registrable claims with the
  same standing as VALIDATED, not silent failures.

The registry side of the door discipline: kappa-registry stores outcomes
and never decides admissions - there is no admission or invitation
primitive in the tree (not_found_in(kappa-registry@2af8656, crates/):
any invitation/admission mechanism; the shipped analog for a consent-first
grant is the scoped, expiring Capability/Delegation edge, note 01
section 3.2). This absence is the design fit, not a gap: the door stays
outside by construction.

## 3. The mapping, field by field

An admission outcome as an `IdentityAssertion`
(kappa-core/src/identity/assertion.rs:1-53):

| Assertion field | Admission practice |
|---|---|
| asserter | the gate authority's anchor (supervisor / community) |
| subject | the agent's anchor, bound to its DID (section 3.1) |
| facet | the gate identifier (which admission, which version) |
| value | the content hash of the ledger's verdict event (section 3.2) |
| basis | the ceremony shape that produced it (section 3.3) |
| valid_from / valid_until | admission validity window - native expiry |
| signature | the authority's signature over fields 0-6 |

And the bilateral form: admission is a relationship, not a unilateral
stamp (note 03 section 3.3, the notBilateral rule), so the full expression
is an `assert_double_entry` pair - authority-asserts-admission about the
agent, agent-asserts-terms about the authority - minted atomically.

### 3.1 Subject: the DID-to-anchor bridge is mostly shipped

[VERIFIED] The gate accepts did:key, did:web, and did:cid agent
identities, and enforces that a did:key binds its own multibase key
(issuance.py verify_identity; "Spoof Refusal"). On the registry side,
/identity/binding attaches an external identifier string to an anchor
(kappa-module-identity routes; kappa-core identity/binding.rs), and
kappa-server already ships a did:key DECODER - Ed25519 multicodec 0xED01
plus base58btc, plus P-256 and secp256k1 - with `anchor_from_key_str`
turning the decoded key into a registry anchor
(kappa-server/src/resolvers.rs:103-128 and the resolver registry around
it). A gate subject's did:key therefore maps to an anchor with shipped
upstream code; only a REGISTERED resolver for bare did:key is absent
(not_found_in(kappa-registry@2af8656, kappa-server/src/resolvers.rs): a
resolver registered for did:key as an id_type - the decoder is an
internal helper of the did:plc resolver).

### 3.2 Value: a content address into a re-derivable audit chain

The assertion `value` is opaque bytes (assertion.rs; note 02 gap 1). The
mapping sharpens it: set value to the CONTENT HASH of the ledger's verdict
event. The gate's audit ledger is an append-only hash chain where every
event carries its payload digest and prior hash [VERIFIED,
packages/audit + gatehouse_verify/ledger.py], and the issued credential's
evidence hashes already point into that ledger (issuance.py:5-7). The
registered credential then points into the same re-derivable chain -
same-bytes-same-hash on both sides, no adapter. This also gives the
registry a second use the practice currently lacks: anchoring ledger
chain heads as kappa blobs under epoch witnessing gives the audit chain
third-party anchoring.

### 3.3 Basis: rungs are ceremony shapes, not synonyms

The basis ladder (assertion.rs:8-9) maps to ceremony shapes, not to
interchangeable labels:

- "self-asserted": the agent's own application claims (pre-gate).
- "peer-verified": a single-supervisor ceremony - one human authority
  approved on the record (the gate's standard shape).
- "threshold-attested": multi-authority pooling. The practice has a
  corpus counterpart (the gate's two-authority pooling act), and upstream
  FROST backs the rung cryptographically [VERIFIED presence; signing flow
  unexercised - OPEN, note 03 section 2.2].

### 3.4 Standing: absence proofs, with the convention stated

[VERIFIED] The registry ships AKD-backed absence proofs per
subject+facet: GET /identity/absence/{subject}/{facet}
(kappa-module-identity/src/lib.rs, absence handler; kappa-core
identity/absence.rs defines AbsenceProof, whose own test facet is
"sanctions/ofac" - standing checks are the upstream author's own use
case). Two refinements the mapping needs:

1. **A facet publication convention.** The absence endpoint proves no
   ASSERTION exists at subject+facet. Revocations are stored under
   revocation-tags, not as subject+facet AKD labels - so "no strike
   exists for this subject" requires the community to publish strikes as
   assertions on a conventional facet (e.g. `strikes/<gate>`), and check
   absence there. The convention is cheap but must be stated, or the
   check proves the wrong absence.
2. **The negative branch is currently a string, not a proof** [VERIFIED].
   At 2af8656 the handler's absence branch returns
   `"proof": "nonmembership"` - a literal - rather than the
   `AbsenceProof.proof_bytes` the struct defines
   (kappa-module-identity/src/lib.rs:505-541 vs identity/absence.rs).
   The design is sound; the shipped negative proof is weaker than the
   type promises. Filed as a small upstream contribution candidate
   (section 6).

### 3.5 Revocation: the deferred object, shipped

[VERIFIED] kappa-registry ships a typed `Revocation` primitive: a
grow-only set of voided assertions with a reason enum (key-compromise,
superseded, erroneous, privilege-withdrawn, cessation-of-operation)
(kappa-core/src/identity/revocation.rs). The gate's practice requires
exactly this ("the supervisor can revoke it, which fails verification
everywhere, immediately" - issuance.py:7-8), and the DTG credential spec
work explicitly defers its registry revocation question. A shipped,
typed, reasoned revocation set over content-addressed assertions is the
strongest single "already there" in this note.

## 4. The external-anchor interface already exists in the spec family

[VERIFIED] The Trust Tasks admission schema defines `AnchorRef`
(_shared/0.1/admission.schema.json:86-100): a reverse-DNS namespace plus
an opaque ref, pointing at an EXTERNAL registry where the admission
outcome is anchored - with the discipline stated in the schema itself:
"Anchors are evidence, never authority: the verdict comes from the
ceremony; the anchor only makes the outcome discoverable, and carries
digests and tier only - no challenge content." The issue task's
`payload.ext` is the designated carry slot, and revocation MUST mirror to
the same registry.

kappa-registry fits this interface with shipped primitives and zero spec
changes: the anchored entry is the IdentityAssertion (digests and tier
only - which section 3.2's value convention already satisfies), the
mirror obligation lands on the Revocation set, and discoverability is
resolve plus EdgeQuery. The spec family, written without any reference to
kappa-registry (not_found_in(dtgwg-trust-tasks-tf specs/, grep kappa/UOR:
zero matches), independently specified the slot this registry can fill.

## 5. Gaps, both directions

On the registry side [each OPEN as a question, VERIFIED as an absence at
2af8656]:

1. **Per-facet schema enforcement does not exist yet.** The registry has
   schema validation, but `validate_schemas` is wired only into the OCI
   blob and manifest push paths and applies every namespace schema to all
   content; the identity assertion path performs no schema validation at
   all (not_found_in(kappa-module-identity/src, grep schema/validate)).
   "The community enforces its credential format at the door" - the Trust
   Tasks schemas governing assertion values per facet - requires new
   upstream wiring (a facet-to-schema-scope mapping), not just schema
   registration. The honest answer at 2af8656 is: not without a code
   change.
2. The absence handler's proof_bytes gap (section 3.4).
3. No registered did:key resolver (section 3.1).

On the practice side, filed with the same prominence:

4. **No key material where the pilot needs it.** The acceptance
   registry's seat records carry no keys or signatures at all
   (not_found_in(dtgwg-zkp-mage registry/, grep signature/pubkey): bare
   seat id strings) - so for the pilot credential class, seat-to-anchor
   binding via /identity/binding is step zero, before any assertion can
   be signed.
5. The gate's admission policy layer (WHEN an edge may mint: bilateral
   consent, no self-edge, freshness, idempotence) lives in a reference
   runtime beside the acceptance registry, tested but not yet expressed
   against registry mechanics; kappa-registry mints atomically but has no
   admissibility policy - the pairing is designed, unexercised [OPEN].

## 6. Questions for kappa-registry maintainers

1. Should the absence endpoint's negative branch emit
   `AbsenceProof.proof_bytes` (the AKD non-membership proof) instead of
   the "nonmembership" literal? The primitive exists; wiring it in is a
   small, conformance-testable change the lane would prepare if welcome.
2. Is per-facet schema governance of assertion values in scope - a
   facet-to-schema-scope mapping on the identity path, parallel to the
   existing OCI-path validation?
3. Is a registered did:key resolver (promoting the existing decoder to a
   first-class id_type) in scope? It would close the DID-to-anchor
   round-trip that community admission subjects need.
4. Is there an intended convention for standing checks - is
   "publish strikes as assertions on a conventional facet, prove absence
   there" the pattern the AKD design anticipates (the sanctions/ofac test
   facet suggests yes)?

## 7. What this note does not claim

- No claim that any admission credential has been registered; the mapping
  is design-tier end to end, though every ingredient on both sides is
  shipped, cited code [the pilot in note 02 section 6 remains OPEN].
- No claim that the registry should hold challenge content, ceremony
  transcripts, or assessment evidence. The AnchorRef discipline governs
  the whole mapping: digests and tier only; the verdict comes from the
  ceremony; the door stays human, outside, and prior.
- Absence claims are scoped to the cited trees at the cited commits:
  not_found_in(kappa-registry@2af8656) as itemized in sections 2, 3.1,
  3.4, 5; not_found_in(gatehouse-kya, grep kappa/dCBOR): the gate corpus
  has no existing registry integration - this mapping is prospective, and
  says so.
