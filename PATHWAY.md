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
- **F4** `assert_double_entry` is the **atomic bilateral mint**
  (assertion.rs:75-134+): A-about-B and B-about-A assertions, edges both
  directions, ONE epoch advance. This implements the agentprivacy VRC
  edge rule ("only the counterparty's signature mints it") which is
  spec-only on the agentprivacy side. Strongest single overlap.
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

## 5. Next actions ladder

1. Mitch reviews notes 01+02 (note 02 section 5 characterizes VRC limits
   - needs his sign-off) and publishes this repo. [DOOR]
2. Mitch posts `ISSUE_DRAFT.md` upstream. [DOOR]
3. On maintainer reply: convert accepted notes to a draft PR from an
   `agent/` branch; file F9 fixes as separate small PRs. [agent work,
   PR = DOOR]
4. Notes 03-05 (countersigning / federation / admission gating) DRAFTED
   2026-08-18, folding fleet run 01 findings (re-verified against the
   clone before reuse). Remaining note work: 06 (the DTG cred spec
   mapping, seeded in CONNECTIONS section 11) and the
   cross-canonicalization bridge note (blob-layer coincidence, F14).
5. The pilot (note 02 section 6): one registry instance, one real
   credential class minted via `assert_double_entry`. Design exists;
   run when Mitch calls it.
