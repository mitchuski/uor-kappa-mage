# kappa-registry as a registry for verifiable trust community credentials

Status: draft v2, 2026-08-18. Companion to two-kappas-delegation-note.md
(note 01, identity and delegation convergence). Source-verified against
UOR-Foundation/kappa-registry at 2af8656. Tiers as in note 01: VERIFIED /
REPORTED / OPEN. Design assessment only; no pilot has been run [OPEN].
v2: the refuter fleet (fleet/runs/RUN_02_REPORT.md) attacked this note's
core thesis and DEFEATED it as originally stated; section 3 is rewritten
to the verified shape, filed at the same prominence as the original
claim. The correction strengthens the contribution case rather than
ending it: what remains is a precisely-located gap on both sides.

## 1. The question

Can kappa-registry serve as the registry substrate for verifiable trust
community credentials - membership, admission, attestation, delegation -
on a path to trust graph formation? This note maps the registry's shipped
primitives onto the requirements of an existing community-credential
practice (agent admission gates, bilateral witness ceremonies, acceptance
registries with human-held doors) and reports the overlap, the
convergences, and the gaps in both directions.

## 2. The credential primitive is already there

[VERIFIED] `IdentityAssertion` (kappa-core/src/identity/assertion.rs:1-34)
is a signed claim with exactly the anatomy a trust credential needs:

| Field | Role in a trust credential |
|---|---|
| asserter | anchor of the credential issuer |
| subject | anchor or identifier of the credential holder |
| facet | what aspect the claim addresses (the credential type slot) |
| value | opaque claim content (bytes) |
| basis | HOW the asserter knows: "self-asserted", "peer-verified", "threshold-attested" |
| valid_from_ms / valid_until_ms | validity window (expiry is native) |
| signature | asserter's signature over fields 0-6 |

Three properties matter for community use:

1. **The basis ladder is an attestation-strength tier.** self-asserted <
   peer-verified < threshold-attested is a native encoding of how much
   community weight stands behind a claim - directly cognate to admission
   tier ladders (e.g. a PROVEN..MYTH pathway, or the KY-A gate's closed
   verdict lexicon VALIDATED / MIRAGE / BLOCKED) where the tier travels
   WITH the claim instead of being context a verifier must reconstruct.
   Run-02 caveat [VERIFIED]: at 2af8656 basis is unvalidated free text -
   the assert handler defaults it to "self-asserted" and no code path
   checks the string or binds "threshold-attested" to the FROST
   machinery; the ladder is a documented convention, not an enforced
   tier.
2. **threshold-attested is backed by real cryptography.** FROST threshold
   signatures ship in kappa-core (crypto/frost.rs; frost-ed25519 /
   frost-p256 / frost-secp256k1 in the dependency set) [VERIFIED
   presence; signing flow not exercised by this note - OPEN]. An N-of-M
   community countersignature on an admission credential is expressible,
   not aspirational.
3. **The signature excludes itself from the signed bytes**
   (assertion.rs:36-53), the same no-circularity move as excluding a
   kappa-label from its own preimage. Both codebases keep identity
   stable under attachment.

Supporting lifecycle, all shipped as endpoints
(kappa-module-identity/src/lib.rs:3-18) [VERIFIED]: revocation
(POST /identity/revoke), succession (key rotation with a resolvable chain
to the current anchor - community members can rotate keys without losing
credential continuity), bindings (external identifier to anchor - the
seam where did:key / did:cid identities attach), handles (human-readable
names), and absence proofs backed by an append-only directory (AKD) -
prove that NO revocation or NO assertion exists for a subject, which
admission gates need ("show me the absence of a strike"). Run-02
caveats on this lifecycle, each verified at 2af8656 and each a
contribution seam: the revoke and succession handlers perform no
signature verification (the assert path does - asserter_from_signature,
lib.rs:161-167 - so the asymmetry is visible in one file); revocations
are never published to the AKD (the only akd.publish site covers
assertion publishes), so AKD absence cannot attest non-revocation as
shipped; and the absence endpoint's negative branch returns a string
literal rather than proof bytes (note 05).

Disambiguation to avoid a false lead: the `credentials.rs` module in
kappa-store-redb is S3 SigV4 API access keys (operational auth), not
trust credentials [VERIFIED]. The trust-credential lane is
assertions + edges.

## 3. The double-entry primitive: the shape without the gate

REVISED in v2. The original section titled this "the bilateral mint:
the strongest single overlap" and claimed the double-entry pair was the
dual-signed edge, minted atomically. The refuter fleet defeated that
reading on source (RUN_02_REPORT.md, T1, judge-verified), and the
corrections are filed here at the same prominence the claim had.

The agentprivacy VRC edge rule states: *a validated round proposes an
edge; only the counterparty's signature mints it* - trust-graph edges
are bilateral, dual-signed, and an unsigned edge is a candidate, not a
fact. That rule is spec-only on the agentprivacy side (nothing mints
those edges today), and - the correction - it is NOT implemented by
`assert_double_entry` either.

[VERIFIED] What `assert_double_entry` (assertion.rs:82-151) actually
does: canonicalizes two caller-supplied assertions, stores both blobs,
tags each under its asserter's namespace, writes one Assertion edge per
assertion, and calls epoch_advance once. And, each verified at 2af8656:

- it verifies NEITHER signature - its own unit test mints with
  `signature: vec![]` on both assertions (assertion.rs:227, 237);
- nothing constrains the pair to be reciprocal: no check relates
  assertion_b.asserter to assertion_a.subject, and the unit test pairs
  two asserters about a shared THIRD subject, not A-about-B/B-about-A;
- the two edges are two unilateral records in two namespaces, not one
  dual-signed object;
- the single epoch advance lands only in the FIRST asserter's namespace
  chain (epoch_advance(&ns_a), assertion.rs:130-148); the second
  asserter's chain never records the event;
- the store calls are six sequential fallible operations with no
  transaction wrapper, so the atomicity is not shipped either; and
- the function has no production caller
  (not_found_in(kappa-registry@2af8656, crates/): any caller outside
  its own test) - the registry's live path is single, self-signed
  assertion publication.

What the registry ships, precisely, is the STORAGE SHAPE of a
double-entry record. The consent gate - signature-verified,
reciprocity-constrained, minted only by both parties - exists on
NEITHER side as shipped code: the agentprivacy side has the rule
without a mint; the registry has a recording primitive without the
gate. The convergence this lane originally claimed reduces to a
precisely-located complementary gap, and that gap is the contribution
surface: a gated caller above `assert_double_entry` (verify both
signatures, enforce reciprocity, advance both namespaces or wrap the
sequence in the store's transactional path) is small, well-defined
work that would give both communities the object each one specified
and neither built.

## 4. Trust graph formation: the machinery is live

[VERIFIED] The graph layer needed for trust-graph formation exists as
shipped code, not roadmap:

- **Typed edges between anchors**: EdgeRelation includes Assertion,
  Capability, Delegation; identity relations reference anchor strings,
  not blob kappas (kappa-module-distribution/src/edge.rs:113-116).
- **Graph queries**: EdgeQuery by anchor, direction (inbound/outbound),
  relation, and asserter (kappa-core/src/types.rs:398-412) - "who
  attests for this member" and "whom does this member attest for" are
  one query each.
- **Scoped delegation with narrowing**: DelegationScope with enforced
  strictly-decreasing re-delegation depth (note 01, section 3.2) - the
  transitive-trust control every web-of-trust eventually needs.
- **Auditable graph state**: epoch roots as Merkle trees [VERIFIED,
  CLAUDE.md EpochRoot section]; root signing and inclusion proofs
  exist with two run-01-verified caveats: the root signature is minted
  per-request over (ns, root, timestamp) when ?signed=true - persisted
  epoch roots are stored UNSIGNED in both shipped stores - and the
  HTTP proof endpoint /_root/proof/{name} returns index metadata
  without the Merkle path, so tag inclusion is not client-verifiable
  at the wire at 2af8656 (the merkle_proof/merkle_verify primitives
  exist and are tested in kappa-core; wiring them into the endpoint is
  a small upstream contribution candidate).
- **Federation between communities**: epoch probes, set reconciliation,
  and graph diff (have/want) [REPORTED: README; kappa-reconcile crate
  present]. Two community registries can reconcile credential sets
  without a central authority.
- **Trust state that refuses to overclaim**: TrustPosition is computed
  at runtime, never persisted, and a node with no peers is Standalone -
  a valid state, not Degraded (identity/trust.rs:1-36) [VERIFIED].
  Absence of federation is not failure; missing evidence is not negative
  evidence.

## 5. Gaps, both directions

On the registry side [each OPEN as a question, VERIFIED as an absence at
2af8656]:

1. Assertion `value` is opaque bytes; nothing constrains a community's
   claim vocabulary. The registry has content filters and schema
   validation for stored objects - can schema validation govern
   assertion values per facet, so a community can enforce its credential
   format at the door?
2. The Edge record itself is unsigned (note 01, section 3.1): exported
   subgraphs are not self-certifying. For assertion-backed edges the
   value_kappa points at a SIGNED assertion blob, so the proof exists
   but requires dereferencing; a federated verifier must fetch the
   assertion to verify the edge.
3. Anchor-to-DID interop: bindings can hold external identifiers, but
   whether a did:key or did:cid binding round-trips with anything
   outside the registry is unexercised here.

On the agentprivacy side, filed with the same prominence:

4. The VRC trust graph mints nothing today; scope-narrowing does not
   exist in the VRC edge; there is no revocation and no succession
   story (ephemeral keys sidestep custody, not lifecycle).

The complementarity is almost exact: each side's gap is the other side's
shipped code.

## 6. What a pilot would look like [OPEN - design only, not run]

Smallest honest experiment: stand up one kappa-registry instance as a
community credential registry and mint one real credential class that
already exists as practice - e.g. an acceptance-registry entry (a
human-admitted, gate-checked acceptance with a machine-verifiable trail)
expressed as an IdentityAssertion pair: the community asserts admission
about the member (basis: peer-verified or threshold-attested), the
member asserts acceptance-of-terms about the community, recorded via
assert_double_entry BEHIND a gated caller the pilot must build (v2:
verify both signatures, enforce reciprocity, cover both namespaces -
the gate the run-02 refutation showed is shipped nowhere). Then answer
with queries: membership (resolve), standing (absence of revocation),
graph (EdgeQuery both directions). Success criterion: every credential
re-derives and the human door (admission decision) stays outside the
registry, which only records what was decided.

## 7. Summary

kappa-registry's identity layer carries much of the anatomy verifiable
trust community credentials need: signed, faceted, expiring assertions
with an attestation-strength basis convention, a double-entry recording
primitive, graph machinery (typed anchor edges with scoped delegation
and queries), and transparency primitives (epoch roots, Merkle proofs,
an AKD). The v2 read is more precise than the v1 read and, for a
contribution lane, more useful: the bilateral MINT the credential story
needs - signature-gated, reciprocity-constrained - is shipped on
neither side; the lifecycle paths (revoke, succession) do not yet
verify signatures; and the proof surfaces (persisted root signatures,
inclusion paths, absence proof bytes) stop one step short of the wire.
Every one of those is a seam, not a wall - small, precisely-located
work this lane can prepare, which is a better opening offer than the
overlap the v1 draft thought it had found.
