# Admission gating: registering the outcome, keeping the door human

Status: draft v2, 2026-08-18 (v1 same day; v2 folds the refuter-fleet
corrections of RUN_02_REPORT.md T7 and T8 - the mapping is now stated
WITH its losses, several of which are the note's best contribution
candidates). Companion to note 02 (the mission note) and note 03
(countersigning ceremonies). Source-verified against
UOR-Foundation/kappa-registry at commit 2af8656. Tiers as in note 01:
VERIFIED / REPORTED / OPEN.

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
stamp (note 03 section 3.3, the notBilateral rule), so the full
expression is a reciprocal assertion pair - authority-asserts-admission
about the agent, agent-asserts-terms about the authority - recorded via
the double-entry shape behind the gated caller note 02 v2 specifies
(the run-02 correction applies here in full: nothing ships that gate).

The mapping's LOSSES, enumerated (v2, RUN_02_REPORT.md T7 - filed
before the field table so no reader takes the table as lossless):

1. **Bilaterality**: the issued VRC is well-formed only with exactly
   two proofs by two distinct parties over the SAME bytes; an
   IdentityAssertion carries one asserter and one signature, and the
   double-entry pair is two parties signing DIFFERENT bytes. The
   agent's counter-signature over the same credential has no slot.
2. **Immediate revocation**: the gate's revocation "fails verification
   everywhere, immediately" via a live status check; on the registry
   side revocations never reach the AKD and the revoke handler is
   unauthenticated at 2af8656 (section 3.5).
3. **The two-gate evidence conjunction**: the VRC schema requires both
   gate evidences; a facet/value pair has one slot, and the ledger
   event the value points at stores payloadDigest - a hash of the
   payload - so vrcDigest, status index, and the evidence hashes are
   not recoverable from the pointer chain alone.
4. **Verdict polarity**: refusal events (vrc.refused, sandbox
   manifests) are audit events too, so an assertion pointing at "the
   verdict event" is shape-identical for admitted and refused agents -
   existence of the assertion must never be read as admission without
   dereferencing.

What survives cleanly [VERIFIED]: the validity-window leg
(valid_from_ms / valid_until_ms map exactly), the facet-as-gate-id
convention, and the audit-chain anchoring use (section 3.2's second
use). The mapping is a lossy projection with named losses - useful
precisely because the losses are named.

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

### 3.3 Basis: a convention to be built, not a correspondence to cite

REVISED in v2 (T7): the v1 draft mapped rungs to ceremony shapes as if
the correspondence existed on both sides. The corrected state:

- [VERIFIED] basis is unvalidated free text at 2af8656 - the assert
  handler defaults it to "self-asserted" and nothing checks the string
  or binds "threshold-attested" to the FROST machinery.
- The "single supervisor = peer-verified" reading needs care: basis
  states how the ASSERTER knows, and a supervisor asserting the
  outcome of a ceremony it conducted is attesting its own act - closer
  to self-attestation in the registry's own semantics. An honest
  convention would reserve "peer-verified" for a second authority's
  verification of the ceremony record.
- "threshold-attested" has NO current ceremony counterpart: the gate's
  Act II pooling is bundle EXCHANGE between independent
  single-supervisor ceremonies, not joint issuance
  (not_found_in(gatehouse-kya, any threshold or multi-authority
  issuance path)); FROST presence upstream remains unexercised.

The rungs are therefore a vocabulary a community must DEFINE (which
ceremony shape earns which rung, enforced at its own door), not a
shipped correspondence. Filed as convention design, tier [OPEN].

### 3.4 Standing: absence proofs, with the convention stated

[VERIFIED] The registry ships AKD-backed absence proofs per
subject+facet: GET /identity/absence/{subject}/{facet}
(kappa-module-identity/src/lib.rs, absence handler; kappa-core
identity/absence.rs defines AbsenceProof, whose own test facet is
"sanctions/ofac" - standing checks are the upstream author's own use
case). Two refinements the mapping needs:

1. **A facet publication convention - necessary but NOT sufficient
   (v2 sharpening, T7).** The absence endpoint proves no ASSERTION
   exists at subject+facet. Revocations are stored under
   revocation-tags AND never published to the AKD at all
   (not_found_in(kappa-registry@2af8656, crates/): any akd.publish of
   a revocation - the sole publish site covers assertion publishes),
   so on shipped code no facet convention can make AKD absence attest
   non-revocation. The convention (publish strikes as assertions on a
   conventional facet, e.g. `strikes/<gate>`) fixes the addressing
   half; publishing revocation-class events into the AKD is an
   upstream change the mapping needs (section 6).
2. **The negative branch is currently a string, not a proof**
   [VERIFIED]. At 2af8656 the handler's absence branch returns
   `"proof": "nonmembership"` - a literal - rather than the
   `AbsenceProof.proof_bytes` the struct defines, AND it treats any
   lookup error as absence (the Err branch is the absence branch), so
   a storage failure reads as good standing. AbsenceProof itself is
   constructed nowhere outside its own test. The design is sound; the
   shipped negative proof is weaker than the type promises. Filed as a
   contribution candidate (section 6).

### 3.5 Revocation: the deferred object, shipped

[VERIFIED] kappa-registry ships a typed `Revocation` primitive: a
grow-only set of voided assertions with a reason enum (key-compromise,
superseded, erroneous, privilege-withdrawn, cessation-of-operation)
(kappa-core/src/identity/revocation.rs). The gate's practice requires
exactly this ("the supervisor can revoke it, which fails verification
everywhere, immediately" - issuance.py:7-8), and the DTG credential spec
work explicitly defers its registry revocation question.

v2 caveat (T7/T8/T10, judge-verified): the TYPE is the strong part;
the shipped WRITE PATH is not. At 2af8656 the revoke handler takes the
asserter from the request body and never verifies the optional
signature - where the assert path cryptographically derives the
asserter from a verified signature in the same file - so revocation
marks are third-party writable, and permanent in a grow-only set with
no repair route. The asymmetry against the assert path makes this
read as not-yet-built rather than intended; wiring
`asserter_from_signature` into the revoke path is the note's sharpest
contribution candidate (section 6).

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

NARROWED in v2 (T8): kappa-registry can HOST this interface with zero
Trust Tasks spec changes - as a promise-discipline deployment, not an
enforced one. The distinction, each leg verified at 2af8656:

- The anchored entry is the IdentityAssertion with value bytes
  VOLUNTARILY limited to digests+tier: the identity path has no filter
  or schema hook (the OCI blob path does), so "digests and tier only"
  is a discipline the gate authority keeps, not one the registry can
  enforce.
- The mirror obligation lands on the Revocation set - but the shipped
  revoke endpoint is unauthenticated (section 3.5), so mirror marks
  are forgeable by third parties and permanent in a grow-only set; and
  the mandatory RevocationReason enum carries MORE than the spec's
  "mark and digest only" clause allows, so compliance needs a pinned
  constant reason.
- Reverse-DNS namespace binding to a registry instance is pure
  out-of-band convention - nothing ships it on either side.
- Discoverability works through a composite path (the blob GET ignores
  its namespace segment, plus edge listing); the resolve endpoint
  returns neither the assertion value nor its kappa, so a relying
  party cannot match an AnchorRef.ref against resolve output directly.

"Anchors are evidence, never authority" survives - precisely because
the Trust Tasks status endpoint stays authoritative and the kappa
anchor stays evidence. The spec family, written without any reference
to kappa-registry (not_found_in(dtgwg-trust-tasks-tf specs/, grep
kappa/UOR: zero matches)), independently specified a slot this
registry can host today and could enforce with the section-6 changes.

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
   the "nonmembership" literal - and distinguish lookup errors from
   true absence? The primitive exists; wiring it in is a small,
   conformance-testable change the lane would prepare if welcome.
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
5. (added in v2) Is signature verification on the revoke and
   succession paths planned? The assert path verifies via
   asserter_from_signature in the same file; mirroring that check into
   revoke_handler (and defining signable bytes for IdentitySuccession)
   would authenticate the revocation set and is work the lane would
   prepare.
6. (added in v2) Should revocation-class events publish into the AKD,
   so absence proofs can attest non-revocation? Today only assertion
   publishes reach the AKD, which limits standing checks to
   assertion-absence.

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
