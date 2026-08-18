# Federation of community graphs: posture and protocol

Status: draft v1, 2026-08-18. Note 04 of the series (see README).
Source-verified against UOR-Foundation/kappa-registry at commit 2af8656.
Tiers as in note 01: VERIFIED / REPORTED / OPEN. This note also upgrades
note 02 section 4's federation citations, which were filed at
[REPORTED: README], to file-level VERIFIED. Fleet run 01
(fleet/runs/RUN_01_REPORT.md, seat 7) supplied candidate findings; every
upstream claim repeated here was re-verified against source this session.

One sourcing caveat up front: the agentprivacy side of this note is an
operating posture (the "embassy network" - community hosts on small
always-on machines, personal machines as visitors, private overlay network
only). Its design documents live in a private wiki corpus and operator
records; claims from that side are marked [VERIFIED-local] (checked in the
local corpus this session, not publicly checkable) and are stated at design
level only. The upstream side is fully public and file-cited.

## 1. The question

Two community registries exist. How do they relate - and what happens when
they disagree, when one is unreachable, or when one stands alone? This
note compares a running federation POSTURE (the embassy network) with
kappa-registry's shipped federation PROTOCOL, and finds the same design
commitments made twice: absence tolerated, disagreement preserved,
refusal-to-write as a feature, overlay-network-native deployment.

## 2. The registry's federation machinery, now file-verified

- **Signed epoch probing** [VERIFIED]: `probe_peer`
  (kappa-core/src/identity/probe.rs) fetches a peer's epoch root,
  verifies the signature over the canonical message
  `"{namespace}\n{root_kappa}\n{epoch_number}"`, and returns a
  `ProbeResult`: Verified, SignatureInvalid, Equivocation, or Unreachable
  (probe.rs:50-80). The probe is an attestation check, not a ping.
- **Equivocation preserved, not resolved** [VERIFIED]:
  `ProbeResult::Equivocation { peer, epoch, local_root, remote_root }`
  (probe.rs:66-72) keeps BOTH roots when a peer signed a different root at
  the same epoch number. Disagreement is returned as data; nothing merges.
- **Set reconciliation** [VERIFIED]: the kappa-reconcile crate implements
  MST-based (Merkle search tree) namespace reconciliation (CLAUDE.md
  architecture table; crate present and read). The HTTP diff endpoint is a
  ONE-HOP have/want aid - for each root it collects direct outbound edge
  targets only, no recursion (kappa-module-distribution/src/edge.rs,
  diff handler). Call it set reconciliation, not graph diff; note 02's
  "graph diff (have/want)" phrasing inherits this correction.
- **Trust state that refuses to overclaim** [VERIFIED]: `TrustPosition`
  (kappa-core/src/identity/trust.rs:1-36) is computed at runtime, never
  persisted (invariant I-7 in the module doc), and a node with no peers is
  `Standalone` - "a valid operational state, not an error" (trust.rs:16-19,
  invariant I-3: "Absence is not failure"). Only `Degraded` is faulted
  (trust.rs:48-50).
- **The transport seam** [VERIFIED]: `PeerTransport` (kappa-core/src/
  transport.rs:1-44, "seam S6") abstracts node-to-node communication;
  `NoOpTransport` returns NotConfigured for every call. One concrete
  transport ships: kappa-transport-veilid, a Veilid DHT adapter - i.e.
  upstream's own shipped federation story runs over a PRIVATE OVERLAY
  network, not the public internet.

## 3. The embassy posture

[VERIFIED-local] The embassy network's design commitments, stated at the
level the record supports:

- **Hosts attest, visitors fork.** Community machines ("embassies") host
  and stay open on the overlay; personal machines visit, closed by
  default, exposing nothing.
- **Write refusal as design.** A direct write to an embassy's site returns
  403 - verified in practice, and correct by design: the endorsement path
  is a FORK of the content, so the countersignature is itself a
  content-addressed copy on the endorser's side, not a mutation of the
  host's record. (This is the federation-layer sibling of note 03's
  countersigning ceremonies.)
- **Overlay-only exposure.** Everything runs tailnet-only (WireGuard
  overlay); public exposure is deliberately not used; the front door
  refuses non-allowlisted hosts.
- **Honest status.** The visitor half runs today (the 403 and the serve
  lane are exercised); the host-attest half (fork-as-countersign) is
  designed and armed but not yet exercised. The posture is running; the
  attestation lane is open work.

## 4. The convergences

1. **The unsigned probe, and its upgrade.** The embassy tooling already
   probes peers by hand: enumerate overlay peers, fetch each one's site
   map, report reachability and page count [VERIFIED-local, operator
   script]. That is a reachability probe with no attestation. `probe_peer`
   is the same primitive upgraded: fetch not a sitemap but a SIGNED epoch
   root, verify, and detect equivocation - "a new epoch root appeared" as
   a verified event rather than an observed one. Note 02's federation
   story becomes concrete here: an embassy running a registry instance
   turns its notification lane into signed epoch probing.
2. **Disagreement as data.** The embassy design keeps conflicting
   accounts side by side ("views braided, never merged") rather than
   forcing resolution [VERIFIED-local, design pages].
   `ProbeResult::Equivocation` is the protocol form of the same
   commitment: both roots returned, neither discarded.
3. **Standalone is valid.** The embassy posture treats an unfederated,
   unreachable, or solitary node as a normal state. TrustPosition encodes
   exactly this (I-3). Both sides refuse to let missing evidence
   masquerade as negative evidence - the same rule note 01 section 3.4
   found at the trust-state layer.
4. **Overlay-native is native.** kappa-transport-veilid proves federation
   over a private overlay is upstream's own shipped shape, not a stretch
   the embassy deployment would impose. A tailnet is a second overlay of
   the same kind.

## 5. The deployment shape, and the one missing adapter

[VERIFIED] kappa-server binds to loopback by default
(KAPPA_LISTEN_ADDR default 127.0.0.1:5000, CLAUDE.md). An embassy or
visitor machine can therefore share a registry instance overlay-only
with a single serve-lane mapping from the overlay daemon to loopback -
no firewall changes, no public exposure. TrustPosition would honestly
read Standalone until a second instance seats. Actually serving a port
outward is an operator decision, not something this note performs.

The missing piece [VERIFIED as absence]: upstream ships no HTTP
implementation of `PeerProbe`/`PeerTransport` -
not_found_in(kappa-registry@2af8656, crates/): any impl beyond the Veilid
adapter, NoOpTransport, and test mocks. But the server already exposes
`GET /v2/{ns}/_root` (with `?signed=true` returning root, timestamp,
signature, signer anchor) over plain HTTP. A small HTTP `PeerProbe` that
GETs that endpoint would sit parallel to the Veilid adapter on seam S6 and
is exactly the size of contribution the repo's own precedent favors
(small, code-anchored, completes a shipped seam). Offered as a question in
section 6 rather than assumed in scope.

One caveat that carries over from note 02: the per-request root signature
(minted over ns/root/timestamp when `?signed=true`) is what a probe
verifies; PERSISTED epoch roots are stored unsigned in both shipped
stores at 2af8656. Live federation probing works; offline verification of
a stored root has no signature to check. The distinction matters for any
claim about auditing a peer's history rather than its present.

## 6. Questions for kappa-registry maintainers

1. Is an HTTP `PeerProbe`/`PeerTransport` implementation (against the
   existing `/_root` endpoints) in scope for seam S6, alongside the
   Veilid adapter? If so, the lane would prepare one as a first code
   contribution candidate.
2. Is the unsigned persistence of epoch roots deliberate (signature as a
   transport-layer property only), or would persisted signed roots be
   accepted? The embassy-style deployment cares because a host may be
   probed long after the epoch advanced.
3. Veilid aside, is there a recommended posture for federation across a
   membership boundary - two communities that reconcile some namespaces
   and refuse others?

## 7. What this note does not claim

- No claim that the embassy network runs kappa-registry today, or that
  any reconciliation between instances has been exercised. The posture
  comparison is design-level; the deployment recipe in section 5 is
  untested as written [OPEN].
- No claim that the fork-as-countersign lane has been exercised; it is
  armed, not demonstrated (section 3).
- Absence claims are scoped: not_found_in(kappa-registry@2af8656,
  crates/) for an HTTP PeerProbe implementation and for any mention of
  tailnets or WireGuard - upstream's only overlay story is Veilid, which
  is precisely why the convergence is a finding and not an echo.
