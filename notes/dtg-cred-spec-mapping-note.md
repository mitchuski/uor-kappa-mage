# The DTG credential types on kappa-registry primitives

Status: draft v2, 2026-08-18 (v1 same day; v2 folds the refuter-fleet
corrections of RUN_02_REPORT.md T9 and T10: the type mapping holds at
the DATA-STRUCTURE level with a THIRD load-bearing gap the v1 draft
denied - the spec's ZK presentation layer - and the trust-registry
candidacy narrows to a substrate claim). Source-verified against
UOR-Foundation/kappa-registry at commit 2af8656 and the DTG
Credentials Core Specification (ToIP Decentralized Trust Graph Working
Group, Working Draft v1.0,
https://trustoverip.github.io/dtgwg-cred-spec/). Tiers as in note 01:
VERIFIED / REPORTED / OPEN. Seeded from the candidate table in
CONNECTIONS.md section 11; fleet run 01 (seat 11) supplied corrections,
each re-verified against source.

Standing and boundary, stated up front: the author of this lane
co-chairs the DTGWG ZKP Task Force, so this mapping is a standing
commitment, not a citation of convenience - and precisely for that
reason the boundary is strict. The cred spec is another community's
working draft under ToIP governance. This note maps spec vocabulary
ONTO registry primitives (spec-to-registry direction only); any
contribution TO the spec routes through DTGWG process, not through
this repo.

## 1. The question

The mission sentence - a registry for verifiable trust community
credentials - implies a credential VOCABULARY. The DTG cred spec
defines one: a set of credential types for decentralized trust graph
communities, plus a relationship card. If those types express cleanly
on kappa-registry's shipped primitives, the registry gains a
standards-grade type system and the pilot (note 02 section 6) mints a
TYPED credential rather than an ad-hoc record. This note walks the
type set one by one.

The spec's vocabulary, expanded once here for readers outside ToIP
[REPORTED, cred-spec WD v1.0]:

- VRC - Verifiable Relationship Credential (a bilateral relationship
  attestation between two parties)
- VMC - Verifiable Membership Credential (membership in a Verifiable
  Trust Community)
- VIC - Verifiable Invitation Credential (authorizes a prospective
  member to join)
- VPC - Verifiable Persona Credential (links a persona DID to a
  relationship)
- VEC - Verifiable Endorsement Credential (skills/reputation assertion
  on an edge)
- VWC - Verifiable Witness Credential (third-party attestation of a
  relationship; requires a task context)
- r-card - the relationship card (self-updating vCard analog carrying
  a VRC, planned to sit on a verifiable data store)
- PHC - personhood credential; per the spec this is not a schema type
  but a GOVERNED VMC (a VMC from a community whose governance enforces
  real-human plus one-membership-per-person)

## 2. The mapping, type by type

Each row anchors to shipped registry code (F-numbers per PATHWAY.md);
divergences and gaps are stated in place, not smoothed over.

### 2.1 VRC - the bilateral relationship credential

[VERIFIED, v2-corrected] `assert_double_entry`
(kappa-core/src/identity/assertion.rs:82-151) is the storage-side
SHAPE: two assertions, two unilateral edges, one epoch advance in the
first asserter's namespace. Note 02 v2 carries the run-02 correction
in full: the function verifies neither signature, constrains no
reciprocity, and has no production caller - the bilateral MINT exists
on neither side, and building its gate is the join this mapping
assumes. Note 03 develops the ceremony layer that would produce the
two signatures. One further T9 finding belongs in this row: recording
both half-edges under one public epoch links the two directions
permanently - the exact correlation the spec's pairwise R-DIDs exist
to prevent - so a spec-conformant VRC recording needs a
privacy-conscious publication design, not just the gate (section 2.9).

One reconciliation this note owes both communities: THREE readings of
"VRC" are now in play, and they nest rather than conflict. The spec's
VRC is a bare relationship attestation (a signed edge; the ZK layer
proves possession and selective disclosure). The agentprivacy corpus
uses the same acronym for a richer object - a bilateral promise
bundle proving mutual comprehension. The registry's double-entry pair
is the minimal storage form both fit. The honest composition: the
spec's VRC is the base schema, the promise-bundle semantics are a
candidate EXTENSION the base schema can carry (routed through DTGWG
as an extension proposal, never a rewrite), and the registry stores
either without change since the assertion value is opaque bytes.
[OPEN as a spec conversation; the storage claim is VERIFIED]

### 2.2 VMC - membership

[VERIFIED] An assertion with facet = the membership class, subject =
the member's anchor, plus standing checks via AKD absence proofs per
subject+facet (F11; kappa-core/src/identity/absence.rs - whose own
test facet, "sanctions/ofac", is a standing check in the upstream
author's words). Note 05 section 3.4 states the facet publication
convention this requires and the current proof_bytes caveat.

PHC rides this row for free: since the spec makes PHC a governance
property of a VMC rather than a distinct schema, a PHC on the
registry is a VMC assertion whose issuing community's governance
enforces personhood - the registry stores it identically; the
governance lives outside, where it belongs.

### 2.3 VIC - invitation

Corrected from the CONNECTIONS section 11 candidate row, which mapped
VIC to a concept ("consent-first admission edge") rather than shipped
code. The registry has no invitation primitive
(not_found_in(kappa-registry@2af8656, crates/): any invitation
mechanism). The shipped analog is the scoped, expiring GRANT:
`EdgeRelation::Capability` (types.rs:242-243) or
`EdgeRelation::Delegation` (types.rs:266-267) carrying a
`DelegationScope` with namespaces, operations, expiry, and
strictly-decreasing re-delegation depth (F5). An invitation is then a
capability edge with a validity window: consent-first remains the
INTERPRETIVE gloss (the invitation is extended, never imposed - the
agentprivacy corpus's consent-first trust commitment), and the
mechanics are the scope grant. [VERIFIED for the mechanics; the gloss
is a design reading]

### 2.4 VPC - persona

[VERIFIED] `/identity/binding` attaches an external identifier string
to an anchor (kappa-module-identity routes; kappa-core
identity/binding.rs), with a trust_level ladder on the binding itself.
A persona DID binding to a relationship anchor is this endpoint's
native use. Note 05 section 3.1 covers the DID-to-anchor bridge
(did:key decoder shipped; registered resolver absent).

### 2.5 VEC - endorsement

[VERIFIED] An Assertion edge whose value_kappa points at the signed
claim blob (assertion.rs edge construction; F4's edge shape) - the
endorsement content is content-addressed, the edge is queryable via
EdgeQuery, and the endorsement therefore dereferences to a signed,
re-derivable claim.

### 2.6 VWC - witness, and a gap the mapping must not smooth over

The basis ladder rung "peer-verified" / "threshold-attested"
(assertion.rs:8-9, F3) carries the attestation-strength half of a
witness credential. Two honest complications:

1. **The task-context gap** [VERIFIED as absence; v2-corrected scope].
   `IdentityAssertion` has eight fields and no context or session
   field (assertion.rs:16-34, read in full). v2 correction (T9): the
   spec places taskContext in the BASE structure of all DTGCredentials
   (optional unless the type requires it, required for VWC), so the
   missing carrier affects every type, not just VWC. A registry
   credential must carry its task context inside the value bytes or
   via a convention (Edge.metadata is an untyped candidate carrier) -
   a real schema decision, not a free alignment.
2. **Two witness layers, one word** [VERIFIED]. The registry also
   ships `EpochWitness`/`WitnessReceipt` (kappa-core/src/witness.rs,
   seam S5; EdgeRelation::WitnessReceipt at types.rs:252-253): an
   external witness countersigning REGISTRY STATE (epoch roots). That
   is infrastructure witnessing (F13), deliberately distinct from the
   VWC's relationship witnessing. The two compose well - a VWC
   verified against a witnessed epoch root stacks third-party
   attestation on registry transparency - but conflating the two
   "witness" words would be exactly the drift this note series
   exists to catch.

### 2.7 Revocation - the row the candidate table was missing

[VERIFIED] kappa-registry ships a typed `Revocation`: a grow-only set
of voided assertions, each naming the revoked assertion's kappa and a
reason from a closed enum - key-compromise, superseded, erroneous,
privilege-withdrawn, cessation-of-operation
(kappa-core/src/identity/revocation.rs:1-50; F12), with
EdgeRelation::Revocation (types.rs:240-241) and revocation handlers in
kappa-module-identity. The cred spec explicitly defers its registry
revocation question to future work; a shipped, typed, reasoned
revocation set over content-addressed assertions is a concrete
candidate answer to the deferred layer. v2 caveats (T7/T10): the
shipped revoke handler verifies no signature at 2af8656, and
revocations never publish into the AKD - so the TYPE is the candidate,
while the write path needs authentication and the proof machinery
needs to see revocations before the deferred-layer answer is complete
(note 05 sections 3.4-3.5 carry both as contribution candidates).

### 2.8 r-card and the trust registry slot

Two structural rows rather than credential types, both v2-narrowed:

- **r-card**: v2 correction (T9) - the spec itself defines the r-card
  as a verifiable data structure, NOT a DTGCredential subtype, and
  defers its definition to a separate VDS specification, so this row
  has no normative content to map yet. Its one stated property
  (self-updating) rhymes with tag versioning. Entirely [OPEN].
- **Trust registry**: NARROWED in v2 (T10). The spec's trust registry
  is the authoritative source mapping DIDs to roles, determining
  acceptable issuers, and handling revocations. kappa-registry at
  2af8656 is a candidate transparency/storage SUBSTRATE beneath such
  a registry - real AKD membership proofs, a Merkle proof library,
  hash-chained epoch roots, a typed revocation record - and NOT a
  candidate for the registry object itself: no role or issuer-policy
  vocabulary exists in committed state (the only issuer-acceptability
  mechanism is a reader-local allowlist explicitly excluded from the
  Merkle commitment, wired allow-all), revocation writes are
  unauthenticated and invisible to the proof tree, and no endpoint
  emits a ZK-consumable witness (persisted roots unsigned, the proof
  endpoint returns no Merkle path, the absence response is a string
  literal). Substrate is still a real claim - a role/facet vocabulary
  could be layered as assertions - but the reader-local trust design
  would have to be deliberately reversed for "authoritative source",
  which is upstream's architectural call, not a gap to assume away.
  The ZK-layer conversation belongs to the task force, not this repo.

### 2.9 The third gap the v1 draft denied: ZK presentation

Added in v2 (T9, refuter-verified against the fetched spec). The v1
draft claimed "exactly two structural gaps" (VIC, VWC task context).
The refuter found a third, and it is load-bearing: the spec mandates
privacy-preserving PRESENTATION as the default mode for VRC/VMC -
Pairwise ZKP (disclose personas while hiding R-DIDs) and
Community-Anchored ZKP (prove cross-credential possession without
revealing DIDs) - and names simple schemas as chosen to enable those
predicates. The registry has no carrier for any of it, and says so by
design [VERIFIED]: its privacy mechanism is deterministic per-audience
pseudonyms, documented as working "without requiring BBS+ or
zero-knowledge proofs"; Merkle field disclosure cannot hide the issuer
without breaking signature verification; and the double-entry epoch
publication actively correlates what pairwise R-DIDs exist to unlink
(section 2.1). So the honest scope of this whole mapping is: the DTG
types express on registry primitives AT THE DATA-STRUCTURE LEVEL
(content, edges, windows, pairing, digests, revocation records); the
spec's presentation semantics are a third, undenied gap that belongs
to the task force's ZK layer - which is exactly the deferred
registry-ZK interaction the TF owns. The gap is not an argument
against the registry; it is the TF's deliverable meeting its
candidate substrate (section 2.8).

## 3. What this types, concretely

The pilot credential class (note 02 section 6: an acceptance-registry
entry as a double-entry assertion pair) gains spec names: the
community's leg is a VMC-shaped assertion (admission into the
community, standing via absence proof), the member's leg is the
relationship half of a VRC, the process witness (the publication rite
transcript, note 03 section 4) is VWC-shaped with its task context
carried in the value bytes, and revocation has a typed (not yet
authenticated - section 2.7) home. The pilot design gains one v2
requirement: the gated caller of note 02 v2 section 3, since no
shipped path enforces the bilateral property the types assume.

## 4. Questions this mapping leaves with each community

For kappa-registry maintainers (additive to notes 02-05's questions):
whether a facet naming convention for credential TYPES (e.g.
facet = "vmc/<community>/<class>") is something upstream would want
stated in docs, or left entirely to communities.

For the DTGWG side (routed through task-force process, recorded here
only): whether the deferred registry layer wants a candidate
implementation named, and whether the VWC task-context binding should
specify a carrier for registries whose assertion payloads are opaque.

## 5. What this note does not claim

- No claim that the cred spec endorses, references, or anticipates
  kappa-registry (not_found_in(cred-spec WD v1.0 as published): any
  mention of kappa or UOR), nor the reverse
  (not_found_in(kappa-registry@2af8656): any mention of DTG, ToIP, or
  the credential acronyms). The join exists only in this lane today.
- No claim that the promise-bundle VRC semantics belong in the spec;
  that is an extension conversation under ToIP governance (section
  2.1), and this repo is not its venue.
- The spec is a Working Draft; every spec-side claim here is
  [REPORTED] against WD v1.0 as published at the URL above, and a
  draft can move. Registry-side claims are [VERIFIED] at 2af8656.
