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

- an identity anchor is a kappa of key material - which is exactly the
  did:cid claim my stack makes ("identity is a content address");
- your AsserterAnchor can only be constructed through signature
  verification - my Law L5, "a kappa is never trusted, only
  re-derived", enforced in your type system;
- assert_double_entry is the atomic bilateral mint - "A about B" and
  "B about A" under one epoch advance. My trust-graph spec has exactly
  this rule ("only the counterparty's signature mints the edge") and
  never built it. You built it.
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
the work is there, it will keep growing (convergence and overlap notes,
and a small pilot design for minting a real community credential class
through assert_double_entry), and when you have had a chance to run
over it, point me at whatever you consider important - that is where I
will contribute, in whatever form fits your repo. That is how my own
gatehouse works: understanding is the key, and I would rather show up
with it proven than ask for the door first. Small immediate
offers if useful: the README's docs/kappa-registry.md link currently
resolves nowhere public, and the tree has no LICENSE files despite the
MIT OR Apache-2.0 line - happy to PR either.

Reading the identity and federation layers closely also surfaced three
slightly larger offers, each just completing a seam your code already
defines (the notes develop all three - take or leave any):

- wiring the existing merkle_proof into the /_root/proof/{name}
  response, so tag inclusion under a namespace root verifies at the
  wire (the primitive is shipped and tested in kappa-core; the
  endpoint currently returns index metadata without the path);
- emitting AbsenceProof.proof_bytes on the absence endpoint's negative
  branch (the struct defines the proof; the handler currently answers
  with a "nonmembership" literal) - absence proofs are load-bearing
  for the standing checks my credential use case needs;
- an HTTP PeerProbe implementation against your existing /_root
  endpoints, sitting parallel to the Veilid adapter on seam S6 - the
  one missing adapter between a small overlay-network deployment and
  working federation probing.

And one pointer request rather than an offer: where on the assertion
write path is signature verification exercised for the two assertions
assert_double_entry ingests? The closed-constructor discipline makes
the design intent clear; I would rather ask than guess before the
pilot leans on it.

House rules noted from AGENTS.md (conventional commits, no AI
attribution trailers, ASCII, under 500 lines) - anything that folds in
will follow them.
