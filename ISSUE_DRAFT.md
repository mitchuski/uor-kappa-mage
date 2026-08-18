# Opening message draft - to the UOR contact (usable as issue or direct message)

Framing note (lane-internal): this is not a cold call and not a request
for permission. The shape is the Gatehouse pattern: arrive with the
understanding already done, find the shared proverb together, and that
recognition is what opens the door. The contribution lands wherever the
maintainers, having run over the work, say it matters.

---

Hey - I decided to just start the work, and contribute in my own way.

Some context first: this is not a cold approach. I have been building
on UOR canon for a while - my kappa-label convention descends from
UOR-ADDR ("the sha256 axis is canon upstream" is shipped in my public
instruments), the ARCH-1 line in my research came out of collaboration
with UOR research people, and my /star holospace work builds on the
holospaces substrate. kappa-registry is the newest expression of
ground I already stand on, so I read it closely.

I have been reading it at source level (cloned at 2af8656) and put
what I found into a public working repo:

https://github.com/mitchuski/uor-kappa-mage

The short version of why: I want to use kappa-registry as a registry
for verifiable trust community credentials, on a path to trust graph
formations - and reading your identity layer, I found we have been
walking the same path from opposite ends. The things I would call our
shared proverb, each verified at file and line in the notes:

- an identity anchor is a kappa of key material - and my stack lives
  on the same label convention ("sha256:" + hex over canonical bytes,
  never trusted, always re-derived, verify-by-recompute on both
  sides); your anchor and my kappa-labels are two instantiations of
  one convention, addressing different objects (your keys, my
  documents) - I state it at that precision because I checked;
- your AsserterAnchor can only be constructed through signature
  verification - the same admission-boundary law my auditor enforces
  ("a kappa is never trusted, only re-derived"); and your store now
  re-derives every claimed digest in-store, which is stronger than
  your own CLAUDE.md still says;
- assert_double_entry is the double-entry shape my trust-graph spec
  calls for - and here is the part my own adversarial review pass
  caught before I wrote to you: NEITHER of us has built the bilateral
  mint. Your function records a pair without verifying signatures or
  requiring reciprocity (its own test mints with empty signatures)
  and has no callers yet; my spec has the consent rule ("only the
  counterparty's signature mints the edge") and no mint. Same gap,
  reached from opposite ends - a better reason to talk than the
  overlap I first thought I had found.
- we both call the address kappa - and on my side that is not parallel
  invention: my shipped instruments tag the kappa-label "a UOR-ADDR
  content address; the sha256 axis is canon upstream". The name comes
  from shared canon, which is better than coincidence: UOR is upstream
  of both of us.

One substrate, two readings. My side brings ceremony semantics
(consent-first invitation, bilateral witness, human-held admission
doors, the DTG cred spec vocabulary I work on as DTGWG ZKP TF
co-chair); your side brings the registry mechanics (the mint, scoped
delegation with enforced narrowing, absence proofs, signed roots). The
notes in the repo map both directions honestly, including where your
side is simply ahead (DelegationScope) and where mine is (offline
self-certifying edges).

So rather than ask upfront what a contribution lane should look like:
the survey is done and adversarially tested - six convergence notes,
two fleet runs (the second one hostile to my own claims), and a priced
menu of concrete candidate pieces (PATHWAY.md, the selection section) -
and I am deliberately NOT choosing from that menu alone. When you have
had a chance to run over it, point me at whatever you consider
important: that is what gets built, in whatever form fits your repo. That is how my own
gatehouse works: understanding is the key, and I would rather show up
with it proven than ask for the door first. Small immediate
offers if useful: the README's docs/kappa-registry.md link currently
resolves nowhere public, and the tree has no LICENSE files despite the
MIT OR Apache-2.0 line - happy to PR either.

Reading the identity and federation layers closely - and then running
a hostile refuter fleet against my own conclusions before contacting
you (both run reports are in the repo; the second one defeated my
original headline claim, which is why the mint bullet above reads the
way it does) - surfaced concrete offers, each completing a seam your
code already defines (take or leave any):

- a gated caller for assert_double_entry: verify both signatures via
  asserter_from_signature, require the pair to be reciprocal, cover
  both asserters' namespaces - the shape is there, the gate is not,
  and the gate is exactly what my credential use case needs;
- signature verification on the revoke and succession paths, mirroring
  the check your assert path already enforces (both handlers currently
  accept absent signatures; IdentitySuccession would also need its
  signable bytes defined);
- wiring the existing merkle_proof into the /_root/proof/{name}
  response, so tag inclusion under a namespace root verifies at the
  wire (the primitive is shipped and tested in kappa-core; the
  endpoint currently returns index metadata without the path);
- emitting AbsenceProof.proof_bytes on the absence endpoint's negative
  branch, and distinguishing lookup errors from true absence (the
  struct defines the proof; the handler currently answers with a
  "nonmembership" literal on any Err) - absence proofs are
  load-bearing for the standing checks my credential use case needs;
- an HTTP PeerProbe implementation against your existing /_root
  endpoints, sitting parallel to the Veilid adapter on seam S6 - the
  one missing adapter between a small overlay-network deployment and
  working federation probing;
- one docs fix: CLAUDE.md's store contract ("the store does not
  compute digests") predates ingest_verified - the code is stronger
  than the doc now says.

House rules noted from AGENTS.md (conventional commits, no AI
attribution trailers, ASCII, under 500 lines) - anything that folds in
will follow them.
