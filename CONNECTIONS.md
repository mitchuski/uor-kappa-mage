# CONNECTIONS - how the agentprivacy trust stack supports this mission

The mission (PATHWAY.md) is to use kappa-registry as a registry for
verifiable trust community credentials, on a path to trust graph
formations. This file maps each piece of the existing agentprivacy work
onto that mission: what it contributes, what it gains, and what could
fold upstream. Each connection names its home repo so an agent can walk
to the source.

**What this file is - a disclaimer that governs how to read it.** This
map is the output of a research-fleet RUNTIME run over the whole
agentprivacy corpus. Its job was to work out the TOTAL ADDRESSABLE
SPACE of convergence between that corpus and kappa-registry: breadth
first, every plausible linkage surfaced, then adversarially tested
(runs 01 and 02 below). It is therefore deliberately WIDER than any
contribution should ever be. A section appearing here is a candidate,
not a commitment, and the map being wide is not the work being
unfinished - the width WAS the work, and it is done. The phase that
follows is honing: choosing the few linkages that make most sense to
actually build, ruled by the First Person against the maintainer's
read and the mission sentence. That selection lives in PATHWAY.md
sections 5-6; this file stays the survey it was built to be.

**How the map flows - one arc through the stack.** The twelve sections
are not a pile; they walk the mission in order:

- **the ground** (section 0): the shared UOR substrate both bodies of
  work stand on - why this lane exists at all;
- **the credential object** (sections 1-2): the holon/VRC layer and
  the trust-graph spec - what a credential IS (content-addressed
  identity, signed edges) and the bilateral gate still to build;
- **the ceremonies that earn it** (sections 3-5): the KY-A admission
  gate, the DTG acceptance flow, the Trust Tasks spec family - where
  credentials come from, and the human doors that stay outside any
  registry;
- **its lifecycle and travel** (sections 6-7): hearthold identity
  (binding, succession) and the embassy federation posture - how a
  credential persists, rotates, and crosses community boundaries;
- **the verification method** (sections 8-9): the Programme pipeline
  and the harness constitution - the discipline that produced these
  notes and would verify any pilot;
- **the public face** (section 10): the /star instruments - where
  minted trust state would render;
- **the vocabulary and the equipment** (sections 11-12): the DTG cred
  spec type system and the published skills family - the names the
  credentials take, and the loadable knowledge that lets any agent
  (including upstream's) read this stack.

Ground, object, ceremony, lifecycle, verification, rendering,
vocabulary, equipment: one arc, and the registry is the missing middle
it converges on.

**Walkable homes (public).** Where a section's source is public, walk
to it:

| Work | Home |
|---|---|
| holon/VRC layer, trust-graph spec, harness constitution (1, 2, 9) | github.com/mitchuski/agentprivacy-harness |
| KY-A admission gate (3) | github.com/mitchuski/kyra_gatehouse |
| DTG acceptance registry (4) | github.com/mitchuski/dtgwg-zkp-mage |
| Trust Tasks spec family (5) | github.com/trustoverip/dtgwg-trust-tasks-tf |
| hearthold seat (6) | github.com/mitchuski/hearthold_mage |
| /star instruments (10) | github.com/mitchuski/star + github.com/mitchuski/soulbis (live at soulbis.com) |
| spellweb read-side (2, 10) | github.com/mitchuski/spellweb |
| DTG cred spec (11) | trustoverip.github.io/dtgwg-cred-spec |
| skills family (12) | github.com/mitchuski/agentprivacy-skills |
| lexon_pvm second consumer (1) | github.com/mitchuski/lexon_pvm |
| upstream | github.com/UOR-Foundation/kappa-registry |

The embassy network (7) and the Programme pipeline (8) are private
infrastructure and method records; their claims here are held to
design level, as note 04's sourcing caveat states.

**Run 01 sweep (2026-08-17).** Every section below was researched by a
12-seat fleet run against the whole corpus
(fleet/runs/RUN_01_REPORT.md). All twelve returned
HOLDS_WITH_CORRECTIONS. The hard factual corrections are applied
inline; the per-section refinements, new overlaps, and sharpened
directions live in the run report, which is the authoritative
deepening of this file until they are folded into notes.

**Run 02 refuter fleet (2026-08-18).** The lane's ten convergence
theses then faced a hostile fleet (fleet/runs/RUN_02_REPORT.md):
0 SURVIVES / 6 NARROWED / 4 COVERED, verdicts assigned by the First
Person. The headline defeat: `assert_double_entry` is NOT the VRC
bilateral mint - it verifies no signatures, constrains no reciprocity,
advances one namespace's epoch, and has no production caller; the
bilateral mint exists on neither side, and the gap is the contribution
surface. The notes carry the corrections in their v2 drafts
(win-prominence, GR-6); this file's worst lines are corrected inline
below, and where a section leans on the old mint claim, the note's v2
supersedes it.

## 0. The root: one substrate, checked law

This collaboration with the UOR Foundation did not start with
kappa-registry - it is a standing relationship, not a discovery. The
agentprivacy kappa-label convention descends from UOR-ADDR canon
("the sha256 axis is canon upstream", shipped in star/sigil and
spellweb); the ARCH-1 line in the agentprivacy research corpus came
out of collaboration with UOR research people; the /star holospace
work builds on the UOR holospaces substrate; and the UOR-convergence
skill family (section 12) has encoded the overlap since early 2026.
kappa-registry is the newest UOR expression of a substrate the
agentprivacy stack already stands on, and this lane continues that
relationship. The root is that both bodies of work stand on the same
ground layer and hold it to the same standard:

- **The same substrate.** Content addressing - same bytes, same address,
  same identity - is the UOR primitive the agentprivacy stack already
  treats as its ground layer. A prior formal assessment of a UOR root
  document (agentprivacy-docs/research/uor-atlas-utqc-overlap.md,
  2026-07-01) rated this "same substrate, restated" at operational
  confidence: the agentprivacy content-addressing layer "is the same
  UOR primitive the Foundation is now leaning on". Both sides call the
  address kappa - and run 01 corrected the lineage: this is shared
  canon, not independent invention. The agentprivacy instruments tag
  the kappa-label "a UOR-ADDR content address; the sha256 axis is
  canon upstream" (star/sigil, spellweb cityKey.ts), while
  kappa-registry@2af8656 carries no uor-addr reference, so the
  registry-side lineage is untraceable on disk [OPEN]. The naming
  observation is note 01's (2026-08-17), not the 2026-07-01
  assessment's.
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
edges today"). Run-02 correction: kappa-registry does not ship the
missing mint either - `assert_double_entry` (F4, corrected) is the
storage SHAPE of a double-entry record with no consent gate (no
signature verification, no reciprocity constraint, no production
caller). What the harness gains is precisely a well-defined join to
build: a gated caller over that shape (note 02 v2 section 3). And the
VRC has no scope model; `DelegationScope` (F5) is a ready-made design
for VRC scope narrowing - that gain stands.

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

## 3. KY-A / Kyra Gatehouse (disk: ~/gatehouse-kya; remote: mitchuski/kyra_gatehouse. KYRA GATE, 214 assertions, agent admission)

**What it contributes.** A worked admission-credential practice: gates
an agent must pass, a frozen closed verdict lexicon (VALIDATED = fly,
MIRAGE = sandbox, BLOCKED = hold - run 01 correction: VERA and MIRAGE
are the demo-agent PERSONAS, not verdicts) whose verdicts are
themselves claims worth registering, and the interop discipline (impl2
both ways). Run 01 also found the gate already MINTS bilateral
credentials: a W3C VC 2.0 VRC with exactly two proofs, two distinct
parties, issued only at VALIDATED after human approval - a running
bilateral producer one re-expression away from the double-entry
recording shape (run 02: the re-expression must include the consent
gate the registry function lacks - the gate's own two-proof discipline
is the stronger side of that pairing).

**What it gains.** A registry expression: an admission verdict becomes
an `IdentityAssertion` (facet = the gate, value = the verdict record,
basis = "peer-verified" or "threshold-attested"), standing checks become
AKD absence proofs ("no revocation exists for this subject" - F3, F8).
Note 05 (admission gating) develops this mapping.

## 4. DTG ZKP TF acceptance flow (disk: ~/dtgwg-cred-spec-main_mage; remote: mitchuski/dtgwg-zkp-mage. registry/ACCEPTANCE-FLOW.md, gates A-G, human admission)

Run 01 correction: the acceptance registry lives in
dtgwg-cred-spec-main_mage, NOT dtgwg-zkp-tf-mage (that is the clone of
trustoverip/dtgwg-zkp-tf and has no registry/).

**What it contributes.** The pilot credential class (note 02 section 6):
a real, running acceptance registry with the first external entry
(0006-gg-affinidi, accepted 2026-08-14) whose shape - machine-checked
gates A-G, HUMAN admission (gate C) and publication (gate G), disclosed
agent operation - is exactly the "human door outside the registry"
property the pilot needs. Run 01 found the double-entry pair already
latent in each submission record: the runner's "position: ratify" leg
and the TF's "verdict" leg sit in one JSON file - the pilot conversion
is a split-and-sign of an existing record, not an invention. And
runtime 07-trust-graph-formation (same repo, G1-G8, 11/11 tests) is
the edge-admissibility POLICY layer the registry's mint mechanics lack.

**What it gains.** Each acceptance entry expressed as a double-entry
assertion pair (TF asserts acceptance about the runner; runner asserts
terms-acceptance about the TF), recorded behind the gated caller of
note 02 v2 (run 02: the shipped function records without gating). The JSON records
(x10-submission/v0) are the machine face that canonicalizes into
assertion value bytes; the built site stays the human-readable face;
kappa-registry becomes the verifiable substrate under both. True first
step (run 01): seats.json carries no key material, so seat-to-anchor
binding via /identity/binding is step zero.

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
an epistemic tier ladder (the notes' VERIFIED/REPORTED/OPEN maps to
the HARNESS's GR-2 ladder PROVEN/DERIVED/REPORTED/OPEN/MYTH - run 01
correction: the Programme's own "claim tiers" are its AUDIENCE tiers
S|A|G|P|D, a different object), file-line citation discipline, absence
reported in the notes' commit-scoped form
not_found_in(tree@commit, scope) (the Programme runtime's
canonical form is not_found_in_corpus(n, scope)), negative results at
win-prominence, the litreview judge vocabulary
SURVIVES/NARROWED/COVERED with verdicts as candidates only, and the
non-delegable completion gate (P4 = the door). The notes carry the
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

## 11. The DTG Credentials Core Specification (ToIP DTGWG, Working Draft v1.0)

**What it contributes.** The credential VOCABULARY the mission sentence
implies: the DTG cred spec (trustoverip.github.io/dtgwg-cred-spec/)
defines the verifiable trust community credential types - VMC
(membership), VIC (invitation), VPC (persona), VEC (endorsement), VWC
(third-party witness attestation), VRC (relationship) - plus the r-card,
with a ZK layer for possession proofs and selective disclosure. Mitch
co-chairs the DTGWG ZKP Task Force, so this connection is a standing
commitment, not a citation of convenience.

**The mapping (candidate, to be developed as a note).**

| DTG cred spec | kappa-registry primitive |
|---|---|
| VRC (bilateral relationship) | assert_double_entry - the double-entry recording shape; gate unbuilt (F4, run-02-corrected; note 06 section 2.1) |
| VWC (witness attestation, taskContext) | assertion basis "peer-verified" / "threshold-attested" (F3) |
| VMC (membership) | assertion facet + AKD absence proof for standing (F3, F8) |
| VIC (invitation) | consent-first admission edge (T4: invitation, not attack) |
| VPC (persona to relationship) | /identity/binding - external identifier to anchor (F1 seam) |
| VEC (endorsement on an edge) | Assertion edge with value_kappa pointing at the signed claim |
| r-card (self-updating, planned VDS) | kappa-registry as the verifiable data store under the card |
| ZK possession / selective disclosure | open seam: registry signed roots + inclusion proofs meet the TF's ZK layer |

**What each side gains.** The cred spec gains a candidate registry
substrate whose bilateral mint and absence proofs are shipped code; the
lane gains a standards-grade type system for the pilot (the acceptance
entry of section 4 becomes a typed credential, not an ad-hoc record);
and the agentprivacy VRC's richer promise-bundle semantics - already
flagged in the corpus coherence review as a contribution surface toward
the spec - get a place where all three readings can be reconciled.

**Boundary.** The cred spec is another community's working draft under
ToIP governance; this lane cites the public draft and maps to it. Any
contribution TO the spec routes through DTGWG process, not through this
repo - same review-gated fold discipline, different upstream.

## 12. The agentprivacy-skills UOR family (PUBLISHED - github.com/mitchuski/agentprivacy-skills, Apache-2.0)

**What it contributes.** A published, licensed skill family that already
encodes the UOR convergence as loadable agent equipment
(agentprivacy-skills-v5/):

| Skill | Layer | UOR relevance |
|---|---|---|
| agentprivacy-content-addressing | privacy-layer | the shared substrate itself - assessed as "the same UOR primitive" in the corpus overlap review (CONNECTIONS section 0) |
| agentprivacy-uor-toroidal | privacy-layer | explicitly a UOR correspondence skill: toroidal manifold mapping, 96 vs 192 edge structures, the conjectured ZKP reduction - and it marks its own claims speculative, which IS the register discipline |
| agentprivacy-atlas-geometry | privacy-layer | the 96-vertex Atlas side of the open 24-vs-96 seam |
| agentprivacy-ring-algebra | privacy-layer | the Z/64Z ring - carries the guard against importing the non-abelian braid algebra as if it were the ring |
| agentprivacy-topologist | persona | the boundary-reading persona; the seat equipment for algebra/geometry research |
| agentprivacy-toroidal-witness | role | the topological-ZK witness role |
| agentprivacy-dihedral-sovereignty, agentprivacy-network-topology | privacy-layer | adjacent structure skills, loaded as needed |

**What it gains / suggestion.** Two directions. Inward: these skills
are the persona-and-skill EQUIPMENT layer for the research fleet
(fleet/AUTORESEARCH.md section 8) - a seat researching the algebra root
boots the topologist persona plus ring-algebra plus atlas-geometry, and
inherits their built-in guards. Outward: because the family is
published under Apache-2.0, the UOR community can load the same
equipment - a kappa-registry contributor could boot
agentprivacy-content-addressing and read the registry with the same
conceptual toolkit, which makes the skills themselves a contribution
surface, not just an internal asset.

**The composed picture.** The full stack, one line each:

- the harness verifies the work that earns a credential;
- kappa-registry records and holds the credential (the bilateral gate
  above its double-entry shape is the join still to build - run 02);
- the auditor re-derives everything, forever;
- the trust graph is the accumulated, queryable residue;
- every door on the path is a person's.
