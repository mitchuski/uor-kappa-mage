# Two kappas: convergent designs for content-addressed identity and delegation-as-edge

Status: draft v2, 2026-08-18 (v1 2026-08-17; v2 folds the refuter-fleet
corrections of fleet/runs/RUN_02_REPORT.md, sections 2.1, 2.3, and 3,
filed at the prominence of the original claims). Source-verified against
UOR-Foundation/kappa-registry at commit 2af8656 and
mitchuski/agentprivacy-harness (public; kappa/VRC layer landed 2026-07-13).
Written for a proposed docs/notes/ lane; every load-bearing claim carries a
file citation and a tier: VERIFIED (read in the cited source at the cited
commit), REPORTED (from a README or PR thread, not independently executed),
or OPEN (a question this note does not settle).

## 1. The observation

Two codebases with no code shared between them arrived at the same
three-part design:

1. an identity is the content address (kappa) of key material;
2. a delegation is a typed edge between two content-addressed identities;
3. an address is never trusted, only re-derived.

The lineage context matters and is stated up front: the agentprivacy
side stands on UOR canon deliberately - its kappa-label convention is
tagged in shipped code as "a UOR-ADDR content address; the sha256 axis
is canon upstream" (star/sigil), and the collaboration with UOR
research predates this note (First-Person record, 2026-08-17; see also
the ARCH-1 lineage in the agentprivacy research corpus). The shared
NAME kappa is therefore shared canon, not coincidence. What this note
claims as convergence is the MECHANISM layer: kappa-registry (Rust,
multi-protocol registry server) and the agentprivacy holon/VRC layer
(zero-dependency Node tooling for verifying AI-agent work) each built
delegation-as-signed-edge over that substrate for different purposes,
in different languages, with no cross-reference in either tree
(section 5). Same ground by lineage; same mechanisms by convergence -
and the divergence on enforcement posture is the useful datum.

## 2. The shared shape, side by side

### 2.1 Identity is a kappa of the key

kappa-registry [VERIFIED]: an anchor is computed as
`kappa_from_value(AnchorInput { algorithm, public_key })` over dCBOR with
permanent numeric keys (crates/kappa-core/src/crypto/anchor.rs:11-28).
Identity is not a registered name; it is the content address of the
algorithm-plus-key pair.

agentprivacy harness [VERIFIED]: a kappa-label is
`"sha256:" + sha256(canonicalJson(object minus its kappa field))`
(HOLONS.md; reference implementation tools/kappa.mjs), and the identity
application states it directly: "a did:cid identity is a holon
(content-addressed), a did:key is its signer" (HOLONS.md, section
"The identity application").

REVISED (run 02, T2): the v1 draft called this "same claim, two
vocabularies: identity = content address of key material." The refuter
narrowed it, correctly: only the REGISTRY content-addresses key
material. The harness content-addresses DOCUMENTS (key material and
edges are excluded from the preimage), and its did:key signer is an
invertible multicodec ENCODING of the key, not a hash - so key rotation
changes registry identity and leaves harness holon identity untouched.
What genuinely converges, one level down: both trees adopt the same
content-addressing LABEL convention - "sha256:" + hex over a canonical
serialization, never trusted, always re-derived, each with a paired
verify-by-recompute function - and the registry's anchor is one
instantiation of that shared convention.

### 2.2 Delegation is a typed edge

kappa-registry [VERIFIED]: `EdgeRelation::Delegation` is a first-class
edge relation (crates/kappa-core/src/types.rs:267), and a Delegation edge
carries a `DelegationScope { namespaces, operations, expires_at_ms,
delegation_depth }` serialized as metadata (types.rs:350-373). Identity
edge relations (Capability, Delegation, Assertion) reference anchor
strings rather than blob kappas
(crates/kappa-module-distribution/src/edge.rs:113-116).

agentprivacy harness [VERIFIED]: a relational edge (VRC) is
`{ target: <kappa>, relation, by: <did:key>, sig }` - an ed25519
signature over the exact tuple (source kappa, target kappa, relation),
and "a signed relational edge is exactly a delegation between agents"
(HOLONS.md; implementation tools/vrc.mjs).

Same claim: delegation = edge between content-addressed identities, with
the edge itself a typed, checkable record.

### 2.3 Re-derive, never trust

kappa-registry - REVISED (run 02, T3): the v1 draft cited the store
contract "does not compute digests; the caller provides the kappa"
from upstream's CLAUDE.md. That prose is STALE at 2af8656: the store
trait now verifies and computes digests IN-STORE (`ingest_verified`
re-derives every caller-claimed digest before accepting;
store/mod.rs:117-139), which makes the registry STRONGER at the
admission boundary than the v1 draft claimed - just not at the locus
the draft cited. `AsserterAnchor` still has its closed constructor:
the only way to obtain one is `asserter_from_signature()`
(anchor.rs:53-109) [VERIFIED].

agentprivacy harness [VERIFIED]: "a kappa-label is never trusted, only
re-derived" (HOLONS.md, Law L5); the mesh auditor re-derives every kappa
and re-hashes every content edge on every run (tools/holon_audit.mjs).

The honest scope of "same law" (run 02): both systems refuse a claimed
digest WITHOUT recomputation at the point of claim ADMISSION - that
much is mechanism-level and enforced on both sides. The equivalence
stops there: after admission the registry trusts stored state (the
re-derive-on-read primitive has no callers; anchors persist as plain
strings), while the auditor re-verifies everything on every run. An
admission-gate law shared; a lifecycle law not.

## 3. Where they diverge: enforcement posture

This is the substantive difference, and neither side is simply ahead.

### 3.1 Server-authoritative vs self-certifying edges

kappa-registry [VERIFIED]: the `Edge` record has six fields - source,
target, relation, asserter, value_kappa, metadata - and NO signature
field (types.rs:377-394). Authority is enforced at creation time by the
server: delegation depth is checked when the edge is created, owners with
the _root capability have unlimited depth, a delegator at depth 0 gets
DELEGATION_DEPTH_EXCEEDED, and a new delegation's depth must be strictly
less than the delegator's remaining depth
(kappa-module-distribution/src/edge.rs:149-231). Signatures live
elsewhere in the system: identity assertions are signed, and epoch roots
can be signed [REPORTED: README; assertion signing VERIFIED via
asserter_from_signature usage].

agentprivacy harness [VERIFIED]: the signature travels IN the edge
record. Any party can verify an edge offline in two deterministic steps
(both kappa endpoints re-derive; the signature checks against the
signer's did:key) with no server present. A valid signature mints the
edge; no signature is a proposal; a bad signature is a failure
(HOLONS.md, "Edges: how holons compose").

Consequences, stated plainly:

- The registry's edges are only as authoritative as the registry that
  created them; export an Edge record from the store and it carries no
  self-contained proof of who authorized it. In exchange, the registry
  can answer queries, enforce narrowing arithmetically at write time, and
  revoke (POST /identity/revoke exists,
  kappa-module-identity/src/lib.rs:7; run-02 caveat: at 2af8656 that
  handler verifies no signature - the revocation set is writable by any
  caller, a seam note 05 develops).
- The harness's edges are portable and offline-verifiable, and the
  amnesia protocol (keys are ephemeral; the signature outlives the key)
  removes long-lived key custody. In exchange, there is no revocation
  story, and nothing enforces scope: the VRC relation is a free string.

### 3.2 Scope narrowing: registry is ahead

[VERIFIED] DelegationScope is a real narrowing model: namespaces,
operations, expiry, and a re-delegation depth that strictly decreases and
is enforced at creation (edge.rs:149-231). The harness VRC has no
equivalent; its edge carries a relation label and nothing constrains what
a delegate may re-delegate. Filed here with the same prominence as the
convergences: on scoped delegation, kappa-registry's model is simply
further along.

### 3.3 Canonicalization: an interop seam, not a wall

kappa-registry canonicalizes with dCBOR and PERMANENT numeric key
assignments (types.rs comments; CLAUDE.md: "dCBOR is the canonical format
for everything that participates in content-addressing"). The harness
canonicalizes with sorted-key, whitespace-free JSON. The same object
therefore has two different kappas in the two systems. Both agree the
caller computes the address, so a bridge record - one object carrying
both addresses, each re-derivable by its own law - is possible without
either side changing. [OPEN] Whether such a bridge is worth specifying;
UOR-ADDR / nest-uor (RFC 8785 JCS) appear to live near this exact seam
and may already be the answer.

### 3.4 Two details that rhyme

- Trust state: kappa-registry computes TrustPosition at runtime and never
  persists it, and "absence is not failure": a node with no peers is
  Standalone, a valid state, not Degraded
  (kappa-core/src/identity/trust.rs:1-36). The harness ecosystem's
  admission model similarly treats an unverified state as a labeled tier
  rather than a failure. Both refuse to let missing evidence masquerade
  as negative evidence.
- Self-addressing: the harness excludes the edges field from a holon's
  own kappa preimage so an address stays stable as edges accrue
  (HOLONS.md). kappa-registry sidesteps the same problem differently:
  blobs never self-address (the caller supplies the key), and EpochRoot
  addresses are computed from the Merkle root over entries 0-6 only, with
  the signature as an optional 8th entry outside the root (CLAUDE.md,
  EpochRoot persistence). Different mechanisms, same invariant: a
  record's address must not depend on what is later attached to it.

## 4. Questions for kappa-registry maintainers

1. Is the unsigned Edge record a deliberate server-authoritative design
   commitment, or would a self-certifying edge variant (signature in
   metadata, verifiable after export) be in scope for federation and
   bundle exchange? The set-reconciliation and bundle paths suggest edges
   will cross trust boundaries eventually.
2. Is there interest in a minimal cross-canonicalization statement (dCBOR
   kappa vs JCS/JSON kappa) so records from adjacent UOR projects can
   carry dual addresses?

## 5. What this note does not claim

- No priority claim in either direction. The SUBSTRATE is shared
  lineage, not convergence: the agentprivacy kappa convention descends
  from UOR-ADDR canon, and the collaboration with UOR research
  predates this note. "Independently converged" is asserted ONLY of
  the mechanism layer (delegation-as-signed-edge, the double-entry
  recording shape, the closed-constructor discipline), and only as far
  as the record shows: no cross-reference in either tree
  (not_found_in(kappa-registry@2af8656): agentprivacy/uor-addr
  references; not_found_in(dual-agent-harness): kappa-registry
  references). [OPEN]
- No claim that either enforcement posture dominates. Section 3.1 states
  the trade both ways.
- Absence claims (e.g. "no signature field on Edge", "no revocation in
  the VRC layer") are scoped to the cited sources at the cited commit:
  not_found_in(kappa-registry@2af8656, agentprivacy-harness HOLONS.md /
  tools). They are statements about these trees, not about intent or
  roadmap.
