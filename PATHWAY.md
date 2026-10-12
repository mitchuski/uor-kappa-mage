# PATHWAY - how an agent enters this repo

You are in `uor_kappa_mage`: the contribution lane from the agentprivacy
trust-graph work to **UOR-Foundation/kappa-registry**. The mission, ruled
by the First Person (Mitch) on 2026-08-17:

> Use kappa-registry as a registry for **verifiable trust community
> credentials, on a path to trust graph formations**. Contributions
> upstream are **convergence and overlap research notes**, written as the
> evaluation proceeds. This repo publishes first as Mitch's own; accepted
> pieces then fold into the upstream repo through maintainer review, so
> the contribution lands on what the maintainers decide is important.

## 0. Boot order

1. This file, in full.
2. `README.md` - contents map and the note series plan.
3. `chronicles/` in date order - what actually happened, verdict-first.
   A session that changes this repo writes a chronicle before ending
   (harness GR-7 applies here).
4. The notes in `notes/` - the findings themselves, source-cited.
5. `CONNECTIONS.md` - how the agentprivacy stack supports this mission.
6. `../kappa_evidence_mage/README.md` (sibling mage, promoted out of this repo the same day) - the first built selection (2026-10-07):
   kappa-addressed evidence ledgers for the harness and the Yukon solver
   mages. Its kappas stay "kappa-compatible (unverified)" until the P1
   cargo check in `../kappa_evidence_mage/P1_RUST_CHECK.md` has run.

The upstream clone is at `../kappa-registry-main` (commit `2af8656`).
It is OTHERS' WORK: read freely, never edit. Re-verify any cited line
against the clone before repeating it - upstream moves fast (the
substrate-rework merge landed mid-session on 2026-08-17).

## 1. Findings index (verified at kappa-registry 2af8656)

Every finding is developed with citations in the notes; this index is for
orientation, not citation. F-numbers are stable.

- **F1** An identity anchor is a kappa of key material:
  `kappa_from_value(dCBOR{algorithm, public_key})`
  (`crates/kappa-core/src/crypto/anchor.rs`). Identity = content address
  of the key. Converges with the agentprivacy claim "a did:cid identity
  is a holon" (dual-agent-harness `HOLONS.md`).
- **F2** `AsserterAnchor` has a closed constructor: obtainable ONLY via
  `asserter_from_signature()` (anchor.rs:53-109). "Re-derive, never
  trust" (Law L5) enforced at the type level.
- **F3** `IdentityAssertion` is a complete trust-credential primitive:
  asserter/subject/facet/value + basis ladder **"self-asserted" /
  "peer-verified" / "threshold-attested"** + validity window + signature
  over fields 0-6 (`identity/assertion.rs:1-53`). FROST threshold
  crypto is present to back the top rung (`crypto/frost.rs`; presence
  verified, signing flow unexercised by this lane - OPEN).
- **F4** (CORRECTED by run 02 - the original claim was COVERED)
  `assert_double_entry` (assertion.rs:82-151) is the **double-entry
  recording shape, without a gate**: two assertions stored and edged,
  one epoch advance in the first asserter's namespace. It verifies
  neither signature (its test mints with empty signatures), constrains
  no reciprocity, has no transaction wrapper and no production caller.
  It does NOT implement the VRC edge rule; the bilateral mint is
  shipped on neither side, and the gap is the lane's central
  contribution surface (note 02 v2 section 3).
- **F5** `DelegationScope` (namespaces, operations, expiry,
  delegation_depth) with strictly-decreasing depth enforced at edge
  creation (`types.rs:350-373`,
  `kappa-module-distribution/src/edge.rs:149-231`). Ahead of the VRC,
  which has no scope model. Filed at win-prominence.
- **F6** The `Edge` record is UNSIGNED (types.rs:377-394): registry
  edges are server-authoritative, not self-certifying; VRC edges are the
  opposite. The productive divergence - each posture trades what the
  other keeps.
- **F7** Their `credentials.rs` = S3 SigV4 API keys, NOT trust
  credentials. Do not conflate; the trust lane is assertions + edges.
- **F8** `TrustPosition` is runtime-computed, never persisted; no peers
  = Standalone, a valid state (`identity/trust.rs:1-36`). Absence is not
  failure - cognate to the admission-tier honesty rule.
- **F9** Repo housekeeping: README links `docs/kappa-registry.md` which
  exists on no public branch; README claims MIT OR Apache-2.0 but no
  LICENSE files exist. Both are trust-building first-PR candidates.
- **F10** Community process: no CONTRIBUTING.md, discussions off;
  precedent is PR #7 - a docs proposal from an `agent/*` branch that was
  superseded because it raced the implementation. LESSON: notes anchor
  to shipped code, never speculative architecture.

Added by fleet run 01 (2026-08-17, fleet/runs/RUN_01_REPORT.md):

- **F11** `AbsenceProof` is a distinct shipped primitive
  (`identity/absence.rs:1-27`): AKD non-membership per subject+facet
  (its own test facet is "sanctions/ofac"). Caveat: at 2af8656 the
  HTTP handler's negative branch returns a "nonmembership" string
  literal, not the proof_bytes the struct defines - a small upstream
  contribution candidate.
- **F12** A typed `Revocation` primitive ships
  (`identity/revocation.rs:1-50`): grow-only set of voided assertions
  with a RevocationReason enum - the exact object the DTG cred spec
  defers and the ZKP TF flags as its open registry question (S9 Q5).
- **F13** `EpochWitness` / `WitnessReceipt` (`witness.rs:1-25`):
  external witnessing of REGISTRY STATE, deliberately distinct from
  VWC relationship witnessing - two witness layers, one word.
- **F14** Blob-layer address coincidence: `kappa_from_bytes` hashes
  RAW bytes ("sha256:" + hex, explicitly not dCBOR-first,
  `kappa/compute.rs:136-152`), so a harness holon's canonical-JSON
  preimage bytes ingested as a blob receive the IDENTICAL address
  string on both sides. The dCBOR/JSON divergence applies only to
  registry-native structured records - the cross-canonicalization
  bridge is partly free.

Added by fleet run 02 (2026-08-18, fleet/runs/RUN_02_REPORT.md - the
refuter fleet; verdicts assigned by the First Person, 0 SURVIVES /
6 NARROWED / 4 COVERED):

- **F15** The registry's signing discipline is enforced on exactly one
  path: assertion publish (rejects a missing signature, verifies via
  `asserter_from_signature`, lib.rs:144-167). The revoke and
  succession handlers verify nothing (signatures optional, empty
  defaults), `IdentitySuccession` defines no signable bytes, and
  conformance canonizes unsigned succession overwrite. Contribution
  candidates: mirror the assert path's check into both handlers.
- **F16** Upstream's CLAUDE.md store contract ("the store does not
  compute digests") is STALE at 2af8656: `ingest_verified` re-derives
  every caller-claimed digest in-store (store/mod.rs:117-139). The
  registry is stronger at the admission boundary than its own docs
  say; after admission it trusts stored state (`blob_get_verified` has
  zero callers).
- **F17** Revocations never publish into the AKD (the only akd.publish
  site covers assertion publishes), the absence handler's negative
  branch returns a string literal and conflates lookup errors with
  absence, `AbsenceProof` is constructed nowhere outside its test, and
  the AKD runs on the fixed-key HardCodedAkdVRF - the standing-check
  story needs four small pieces of upstream work before it is real.

## 2. The upstream contract (non-negotiable when converting for PR)

From kappa-registry `AGENTS.md` / `CLAUDE.md`:

- Conventional commits, objective diff-derived bodies.
- **NO AI attribution. No Co-Authored-By trailers.** No PII.
- ASCII punctuation only (no em dashes, arrows, ellipsis, math glyphs).
- Files under 500 lines. Read files in full before modifying.
- The notes in `notes/` are already written ASCII-clean to drop in
  unchanged.

Etiquette: issue first (`ISSUE_DRAFT.md`), PR only after the maintainer
(`usrbinkat`) answers. Branch naming precedent upstream: `agent/<slug>`.

## 3. The fold plan - what goes where

This repo publishes whole under Mitch's account. Pieces then fold
upstream selectively, per maintainer review:

| Artifact | Destiny |
|---|---|
| `notes/*.md` | upstream `docs/notes/` via draft PR, if the lane is accepted; else they stand here |
| F9 fixes (LICENSE files, docs link) | small standalone upstream PRs, offered in the issue |
| `PATHWAY.md`, `README.md`, `CONNECTIONS.md`, `chronicles/` | stay here - lane record, never PR'd |
| pilot (note 02 section 6), if run | results become note 06 here; upstream only what review deems important |

The fold direction is one-way and review-gated: nothing enters upstream
except through a PR the maintainers accept, and the lane keeps its own
complete record regardless of what upstream takes.

## 4. Doors - the First Person's alone

Publishing this repo, forking upstream, posting the issue, creating PRs,
and all contact with maintainers: **Mitch's, non-delegable** (harness
T6/GR-8). Agents prepare, verify, and report status. Git state: agents
may stage nothing outward; commits are triggered by Mitch.

## 5. Where the lane stands: the survey is CLOSED

Nothing in this repo is half-done. The lane's first phase - the
convergence SURVEY - completed on 2026-08-18:

- Notes 01-06 drafted, First-Person reviewed, refuter-tested, and
  corrected to v2. Note 02 section 5 signed off. All published.
- Fleet run 01 (verification sweep, 12 seats) and run 02 (refuter
  fleet, 10 theses + judge) executed and folded; every verdict
  assigned by the First Person (0 SURVIVES / 6 NARROWED / 4 COVERED -
  the defeats are in the notes at full prominence).
- The findings index F1-F17 is the survey's residue: what actually
  holds, at file and line, after hostile reading.

That closes the question this lane opened with. The total addressable
space of convergence between the agentprivacy trust stack and
kappa-registry is now mapped, refuted, and priced. CONNECTIONS.md is
the map; it is deliberately WIDER than any contribution should be
(see its own disclaimer).

## 6. The selection: what the survey priced, to hone from

The next phase is a CHOICE, not a queue. The lane owes a selection of
one to three items, ruled by the First Person against two inputs: the
maintainer's read (the fold plan, section 3 - contribution lands on
what they deem important) and the mission sentence (trust community
credentials). Until that ruling, every row below is a candidate on a
menu - none is owed, and no row standing unbuilt means the lane is
unfinished. The menu, priced by runs 01-02:

| Candidate | Size | Serves |
|---|---|---|
| gated double-entry caller (the bilateral mint gate) | medium | the mission's core object (note 02 v2 section 3) |
| revoke + succession signature verification (F15) | small | credential lifecycle integrity (note 03 v2) |
| standing-check completion: proof_bytes, error/absence split, AKD revocation publish (F17) | small-medium | admission standing (note 05 v2) |
| merkle path in the /_root/proof response | small | wire-verifiable inclusion (note 02 section 4) |
| HTTP PeerProbe on seam S6 | small | federation probing (note 04) |
| endorsement gate on the reconcile path | medium | cross-community federation (note 04 v2) |
| docs fixes: LICENSE, README link, stale store contract (F9, F16) | tiny | trust-building first PRs |
| F14 blob-layer bridge demonstration | small | cross-canonicalization evidence |
| the pilot: one acceptance-entry credential class, gate included | large | the mission end to end (notes 02/05/06) |

Doors unchanged (section 4): the DM, the issue, and any PR are the
First Person's alone. The maintainer conversation is itself the first
selection input - which is why the survey published before anything
was chosen.
