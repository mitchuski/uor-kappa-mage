# CONNECTIONS - how the agentprivacy trust stack supports this mission

The mission (PATHWAY.md) is to use kappa-registry as a registry for
verifiable trust community credentials, on a path to trust graph
formations. This file maps each piece of the existing agentprivacy work
onto that mission: what it contributes, what it gains, and what could
fold upstream. Each connection names its home repo so an agent can walk
to the source.

## 0. The root: one substrate, checked law

This collaboration with the UOR Foundation did not start with
kappa-registry. Its root is that both bodies of work stand on the same
ground layer and hold it to the same standard:

- **The same substrate.** Content addressing - same bytes, same address,
  same identity - is the UOR primitive the agentprivacy stack already
  treats as its ground layer. A prior formal assessment of a UOR root
  document (agentprivacy-docs/research/uor-atlas-utqc-overlap.md,
  2026-07-01) rated this "same substrate, restated" at operational
  confidence: the agentprivacy content-addressing layer "is the same
  UOR primitive the Foundation is now leaning on". Both sides
  independently named the address kappa.
- **Algebra as checked law, not decoration.** Both frameworks rest on
  explicit finite algebraic structure whose laws are machine-verified
  on every run, never taken on faith: the agentprivacy harness proves
  its Z/64Z identity neg(bnot(x)) = succ(x) for all sixty-four values
  every time conform.mjs runs; kappa-registry pins its canonical dCBOR
  encodings with permanent CBOR key assignments and holds 1032 OCI plus
  187 kappa-distribution conformance tests. Same discipline: the
  algebra is the authority, and the code re-derives it.
- **Honest boundary, per the register.** "Same algebra" in the strong
  sense is NOT claimed: the specific algebras differ (the agentprivacy
  ring is abelian Z/64Z; UOR Atlas braid generators are non-abelian),
  the prior assessment rates a direct homomorphism at coincidence
  level, and the 24-class-orbit vs 96-vertex-Atlas question is filed as
  an open seam. The root is the shared substrate and the shared
  law-checking discipline; the algebras are siblings on that ground,
  cited under plurality-over-precedence, not forced into one object.

One substrate, two readings - and that is enough to build on.

## 1. The holon / VRC layer (dual-agent-harness: HOLONS.md, tools/kappa.mjs, tools/vrc.mjs, tools/holon_audit.mjs)

**What it contributes.** The comparison substrate for notes 01-02: the
kappa law (canonical-JSON, label excluded from its own preimage), signed
kappa-to-kappa relational edges with did:key signers, offline two-step
verification (both endpoints re-derive; signature checks), and the
mint / propose / fail trichotomy. Also the honest boundary the whole
lane inherits: "the harness mints the holons; the auditor verifies the
mesh" - deterministic checks stay auditors, adversarial claims get a
harness.

**What it gains.** The VRC trust graph is spec-only ("nothing mints
edges today"). kappa-registry's `assert_double_entry` (F4) is the
missing minting registry: bilateral, atomic, epoch-witnessed. And the
VRC has no scope model; `DelegationScope` (F5) is a ready-made design
for VRC scope narrowing.

**Fold candidate.** Note 01 upstream; a cross-canonicalization bridge
(one record, dCBOR kappa + JCS/JSON kappa, both re-derivable) as a
follow-on note - UOR's own uor-addr / nest-uor projects sit exactly on
that seam, so the bridge conversation may belong at UOR org level.

## 2. The trust graph spec (dual-agent-harness universe/: nodes = sovereignty vertices, edges = bilateral dual-signed VRCs)

**What it contributes.** The graph SEMANTICS: what a node means (a
vertex in the Z/64Z sovereignty lattice), what an edge asserts, and the
rule that an unsigned edge is a mirage at the social layer.

**What it gains.** Formation machinery. EdgeQuery
(anchor/direction/relation/asserter), signed namespace roots, inclusion
proofs, and graph diff give the spec'd trust graph a queryable,
auditable home without building a graph store. Trust graph formation =
the spec's semantics running on the registry's mechanics.

**Suggestion.** When edges mint for real, spellweb (the KG substrate)
becomes the read-side consumer: EdgeQuery feeds spellweb graph views,
so the City's trust graph is visualized from registry state rather than
hand-maintained.

## 3. KY-A / Kyra Gatehouse (kyra_gatehouse: KYRA GATE, VERA/MIRAGE, 214 assertions, agent admission)

**What it contributes.** A worked admission-credential practice: gates
an agent must pass, verdicts (VERA = verified, MIRAGE = failed) that are
themselves claims worth registering, and the interop discipline (impl2
both ways).

**What it gains.** A registry expression: an admission verdict becomes
an `IdentityAssertion` (facet = the gate, value = the verdict record,
basis = "peer-verified" or "threshold-attested"), standing checks become
AKD absence proofs ("no revocation exists for this subject" - F3, F8).
Note 05 (admission gating) develops this mapping.

## 4. DTG ZKP TF acceptance flow (dtgwg-zkp-tf-mage: registry/ACCEPTANCE-FLOW.md, gates A-G, human admission, entry registry)

**What it contributes.** The pilot credential class (note 02 section 6):
a real, running acceptance registry with external entries (first
external run accepted 2026-08-14) whose shape - machine-checked gates,
HUMAN admission and push, disclosed agent operation - is exactly the
"human door outside the registry" property the pilot needs.

**What it gains.** Each acceptance entry expressed as a double-entry
assertion pair (TF asserts acceptance about the runner; runner asserts
terms-acceptance about the TF), minted atomically. The existing
markdown registry stays the human-readable face; kappa-registry becomes
the verifiable substrate under it.

## 5. Trust Tasks TF specs (agent-admission x6 KY-A, understanding x4)

**What it contributes.** Ten green specs defining WHAT admission
credentials must attest. Specs are the vocabulary layer the registry's
opaque assertion `value` bytes need (note 02 gap 1: no claim schema per
facet).

**Suggestion.** A future note or upstream question: kappa-registry has
schema validation for stored content - if schemas can govern assertion
values per facet, the Trust Tasks specs become registerable credential
schemas, and a community enforces its credential format at the door.

## 6. Hearthold / House of Archon identity runtime (hearthold_mage: did:cid, key custody, sword/mage identity separation)

**What it contributes.** The did:cid direction: content-addressed agent
identity with dual-agent separation, seated on the holon/VRC substrate.

**What it gains.** The bindings endpoint (F1 seam): kappa-registry
anchors and did:cid identities are both content addresses of key
material, and `/identity/binding` is the natural attachment point.
Succession chains give hearthold the key-rotation-with-continuity story
the amnesia protocol lacks. This is a live candidate for the hearthold
slot's first objective.

## 7. Embassy network + tailnet federation (HH embassies: Pis host, personal machines visit, write = 403 by design, fork = countersign)

**What it contributes.** A running federation POSTURE: hosts attest,
visitors fork, refusal-to-write as a design feature, tailnet-only
exposure.

**What it gains / note 04.** kappa-registry's federation primitives
(epoch probes, set reconciliation, TrustPosition where Standalone is
valid) are the same posture in protocol form. An embassy Pi running a
kappa-registry instance is the natural deployment shape for a community
credential registry: tailnet-only, absence-tolerant, reconciling with
sibling embassies when reachable.

## 8. The Programme method (agentprivacy-docs: pipeline gates P0-P4, claim tiers, adversarial lit review)

**What it contributes.** The method these notes are WRITTEN with:
claim tiers (VERIFIED/REPORTED/OPEN mirror PROVEN/REPORTED/OPEN),
file-line citation discipline, absence reported as
not_found_in(corpus, scope), negative results at win-prominence, and
the non-delegable completion gate (P4 = the door). The notes carry the
Programme's honesty standard into a new community - which IS the
contribution style Mitch ruled: convergence and overlap research.

**Boundary (standing ruling).** The guide federation carries WORK, not
research; research artifacts follow the Programme path. These notes are
research: if they reflect anywhere in the agentprivacy corpus, it is as
a research note in agentprivacy-docs/research/, not as guide pages.

## 9. The harness itself (dual-agent-harness: the six trusts, the door)

**What it contributes.** The constitutional frame that makes this lane
trustworthy to BOTH communities: T6 (outward actions are the First
Person's) matches upstream's human-review PR gate; GR-5 honest labels
match their conformance-test culture; and if a note's claim ever
becomes adversarial rather than enumerable (e.g. "this pilot's
credentials cannot be forged"), the harness - not an agent's say-so -
is what verifies it.

## 10. The soulbis /star instruments (soulbis.com /star /lattice /sigil; repo mitchuski/star)

**What it contributes.** The public visual face of the shared substrate,
and the most direct UOR lineage in the stack: the /star work extracts a
holospace - the same UOR holospaces substrate the prior assessment's
lineage conjecture cites - and the soulbis site renders the model's live
mathematics as instruments (the moving ceiling R(t), the Z/64Z lattice,
the sigil layer). The harness already emits a runtime feed
(movingCeiling, lattice, artefacts) shaped for exactly these
instruments.

**What it gains / suggestion.** Trust graph formations need a face:
when credentials mint in a kappa-registry instance, EdgeQuery output is
one adapter away from the /star and /lattice instrument language -
minted edges rendered on the sovereignty lattice, credential state as a
live instrument rather than a table. The read-side pipeline would be:
registry (mint, hold) -> spellweb (graph semantics, section 2) ->
/star instruments (public rendering). The feed producer already exists
on the harness side; the registry adapter is the only new piece.

**The composed picture.** The full stack, one line each:

- the harness verifies the work that earns a credential;
- kappa-registry mints and holds the credential (bilateral, atomic);
- the auditor re-derives everything, forever;
- the trust graph is the accumulated, queryable residue;
- every door on the path is a person's.
