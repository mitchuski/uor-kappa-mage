# Issue draft for UOR-Foundation/kappa-registry

Title: docs: would you accept grounded research notes under docs/?

---

Hi - I have been reading kappa-registry closely (cloned at 2af8656) and
would like to contribute research notes as part of the community. Before
writing a PR, I wanted to ask how you would like that shaped, since the
repo has no CONTRIBUTING.md yet and discussions are off.

The work in progress is public at
https://github.com/mitchuski/uor-kappa-mage - notes, findings index, and
the record of what was verified against which commit. The root of my
interest is not new: my stack and UOR's rest on the same
content-addressed substrate (we both independently call the address
kappa) and share the discipline of machine-checking the algebraic laws
we build on, so contributing here is a continuation, not a cold call.

**The context.** I am evaluating kappa-registry as a registry for
verifiable trust community credentials, on a path to trust graph
formations - communities minting signed admission/attestation records
about members and querying the resulting graph. I work on an
independently built content-addressed trust stack (kappa-labeled records,
ed25519-signed kappa-to-kappa delegation edges with did:key signers,
bilateral witness admission ceremonies), and reading your identity layer
at source level, the convergence is striking: IdentityAssertion is a
complete trust-credential primitive (signed, faceted, expiring, with the
self-asserted / peer-verified / threshold-attested basis ladder), and
assert_double_entry is exactly the atomic bilateral mint our edge rule
specifies ("only the counterparty's signature mints it") but never
implemented. Your machinery and our ceremony designs meet in the middle
without either side bending.

**What I have in mind.** Short, source-verified convergence and overlap
notes under `docs/notes/` (or `docs/research/`, your call), written as
the evaluation proceeds - each grounded in shipped behavior with file and
line citations, analysis and comparison rather than speculative
architecture. I read the arc of PR #7 and take its lesson: proposals that
race the implementation get superseded; notes anchored to what the code
actually does stay useful. Two are drafted (identity/delegation
convergence; the credential-registry assessment with a minimal pilot
design), with countersigning ceremonies, federation posture, and
admission gating as likely follow-ons. Happy to share drafts here first
if you prefer to see them before deciding on a docs lane.

**Two small housekeeping items I am also happy to PR separately:**

1. The README's design reference links to `docs/kappa-registry.md`, but
   that file is not on main or any public branch (your review on #7 also
   cites it). If you have it locally, committing it would fix the broken
   link; if useful I can help draft it from the README + code.
2. The README states "MIT OR Apache-2.0" but there are no LICENSE-MIT /
   LICENSE-APACHE files in the tree, so GitHub detects no license. I can
   PR the standard texts.

House rules noted from AGENTS.md: conventional commits, no AI
attribution trailers, ASCII punctuation, files under 500 lines. The notes
would follow all of that.

Is a `docs/notes/` lane something you would take? If yes, I will open a
draft PR with the first note.
