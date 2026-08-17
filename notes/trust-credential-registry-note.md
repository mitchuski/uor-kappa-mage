# kappa-registry as a registry for verifiable trust community credentials

Status: draft v1, 2026-08-17. Companion to two-kappas-delegation-note.md
(note 01, identity and delegation convergence). Source-verified against
UOR-Foundation/kappa-registry at 2af8656. Tiers as in note 01: VERIFIED /
REPORTED / OPEN. Design assessment only; no pilot has been run [OPEN].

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
admission gates need ("show me the absence of a strike").

Disambiguation to avoid a false lead: the `credentials.rs` module in
kappa-store-redb is S3 SigV4 API access keys (operational auth), not
trust credentials [VERIFIED]. The trust-credential lane is
assertions + edges.

## 3. The bilateral mint: the strongest single overlap

The agentprivacy VRC edge rule states: *a validated round proposes an
edge; only the counterparty's signature mints it* - trust-graph edges are
bilateral, dual-signed, and an unsigned edge is a candidate, not a fact.
The trust graph over sovereignty vertices is specified with exactly this
edge type, and, honestly filed: nothing mints those edges today
(spec-only on the agentprivacy side).

[VERIFIED] kappa-registry ships the bilateral mint, atomically:
`assert_double_entry` (assertion.rs:75-134+) stores TWO assertions -
"A asserts X about B" and "B asserts Y about A" - as kappa-addressed
blobs, tags each under its asserter's namespace, writes an Assertion
edge in each direction, and captures both mutations under ONE epoch
advance. The double-entry pair is the dual-signed edge, and the single
epoch advance makes the bilateral-ness atomic: there is no epoch in
which one side's assertion exists without the other's.

This is the convergence that motivates the whole lane: one side has the
ceremony design and the credential semantics (bilateral witness,
consent-first admission, human-held doors); the other has the minting
registry, the atomicity, and the audit substrate. Neither has to bend to
meet the other.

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
member asserts acceptance-of-terms about the community, minted via
assert_double_entry so the bilateral ceremony is atomic. Then answer
with queries: membership (resolve), standing (absence of revocation),
graph (EdgeQuery both directions). Success criterion: every credential
re-derives and the human door (admission decision) stays outside the
registry, which only records what was decided.

## 7. Summary

kappa-registry is not merely compatible with verifiable trust community
credentials; its identity layer appears to have been built by walking
the same path from the other end. The credential anatomy (signed,
faceted, expiring assertions with an attestation-strength basis), the
bilateral atomic mint (assert_double_entry), the graph machinery
(typed anchor edges with scoped delegation and queries), and the audit
substrate (signed roots, inclusion and absence proofs) cover the
requirements this note set out with. The open questions are seams, not
walls: claim-schema enforcement per facet, self-certifying edge export,
and DID round-tripping.
