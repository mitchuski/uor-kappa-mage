# AUTORESEARCH - running an agent fleet on the agentprivacy corpus

This document explains the method that produced, and will continue to
produce, the research in this repo. It is not abstract: every element
is illustrated with its concrete instance in the uor-kappa work, so a
reader (human or agent) can see the machinery and the output side by
side. The method is the agentprivacy autoresearch fleet - a
role-separated, gate-checked, adversarially-reviewed agent pipeline -
and the corpus it runs on is the agentprivacy document suite mapped in
`CORPUS.md`.

The claim this file makes is narrow and checkable: the notes in
`../notes/` were produced under this discipline, the record of each
session is in `../chronicles/`, and the first fleet run has been
EXECUTED: run 01 (2026-08-17, 12 seats, one per CONNECTIONS section,
all HOLDS_WITH_CORRECTIONS) - report at `runs/RUN_01_REPORT.md`, raw
seat returns at `runs/run-01-results.json`.

## 1. What an autoresearch fleet is

A fleet is many agent sessions with ONE brain each and NO shared
context except what the method routes deliberately. Each session holds
exactly one role, reads only what its role permits, and ends by writing
a chronicle. The fleet's output is not what any one agent says; it is
what survives the gates between them. The design target, taken from the
Programme pipeline that has run about a hundred such sessions: the
human principal faces three decisions or fewer per cycle, and the
completion gate is one no agent can pass.

## 2. The constitutional layer

Two documents govern every fleet session, and this lane inherits both:

- **The harness trusts (dual-agent-harness/TRUSTS.md, T1-T6).** The
  proposer and the verifier are held apart (T2: the verifier's
  witnesses are derived by hashing, never chosen by the proposer); a
  result that fails any hard constraint is worth zero at any score
  (T5); and outward actions - push, publish, post - belong to the First
  Person alone (T6).
- **The ground rules (GROUND_RULES.md, GR-1..GR-10).** Numbers cited
  only from the authoritative state file (GR-1); honest labels - a
  candidate is not a result (GR-5); negative results filed at
  win-prominence (GR-6); a session without a chronicle is unfinished
  (GR-7); trace or delete (GR-9).

**Instance in this lane:** the push to this repo happened only on the
First Person's explicit word after two classifier refusals (T6 working
as designed, recorded in the chronicle); the "same algebra" framing was
cut down to register-honest strength before publication because the
corpus's own prior assessment rated it low (GR-9 + honest labels); and
kappa-registry's DelegationScope being AHEAD of the agentprivacy VRC is
filed in note 01 at the same prominence as the convergences (GR-6).

## 3. The roles

The Programme pipeline (agentprivacy-docs, V6 Rehydration Pipeline)
names fourteen role cards, A0..A13. The ones a research lane like this
one exercises:

| Role | Mission | Instance in the uor-kappa work |
|---|---|---|
| A0 orchestrator | cuts task cards, owns the manifest | the session main thread: recon plan, clone, note sequencing |
| A10 prior-art scout | establish the landscape BEFORE claims | the cold review of kappa-registry: repo state, PR #7 arc, community process (F10) |
| A2/A3 producer | draft prose / formal core | notes 01 and 02 |
| A4 citation verifier | every citation against a primary record | the source spot-trace: every file-line claim re-read in the clone at 2af8656 |
| A5 adversarial reviewer | try to break the draft before anyone else can | the pre-publish gated review (3 findings, all fixed) |
| A9 consistency auditor | deterministic hygiene checks | the full-repo ASCII + leak scan (zero hits) |
| A13 standards cartographer | map adjacent standards | CONNECTIONS section 11: the DTG cred spec mapping |

One session may wear several of these hats in sequence (this lane's
opening day did); the fleet form separates them into parallel sessions
when the work is big enough to pay for the separation. The rule that
does not bend either way: the role that drafts never verifies its own
citations, never reviews its own draft.

## 4. The gates

Every artifact moves through gates, and the gate that matters most is
the one the machine cannot pass:

- **P0 extraction/citation fidelity** - claims trace to sources.
  *Instance:* the findings index F1-F10 in PATHWAY.md, each pinned to
  file and line at a named commit.
- **P1 genre review** - an adversarial review on file, no blocking
  findings outstanding. *Instance:* the gated review recorded in the
  chronicle.
- **P3 deterministic hygiene** - scripts, not judgement: encoding,
  vocabulary, consistency. *Instance:* the ASCII/leak scan; upstream's
  own quality gates (fmt, clippy -D warnings, conformance suites) play
  this role on their side, which is one reason the two methods
  recognize each other.
- **P4 completion, the First Person's read** - non-delegable, cannot be
  simulated, summarized, or assumed. *Instance:* Mitch's review order
  on the notes, and every push.

## 5. The adversarial loop

The corpus's literature-review runtimes (runs 02 and 03, 2026-07-15 and
2026-08-17) define the loop shape this lane adopts for verification at
scale:

1. **Sweep seats** search independent modalities; each is blind to the
   others.
2. **Refuter seats** - one per claim - are instructed to DEFAULT TO
   FINDING COVERAGE, receive the sweep digest but never the proposer's
   argument (discipline D3, structural isolation).
3. A **judge seat** rules per claim: SURVIVES / NARROWED / COVERED.
4. Absence is reported as `not_found_in_corpus(n, scope)`, never as
   "no prior work does X" (discipline D2).
5. All seats run on the same model weights; the separation is context
   isolation, not weight diversity, and the run manifest says so
   (discipline D4b). The operating rule that keeps everyone honest: an
   all-VALIDATED result is treated as a FAILED enforcement of the
   adversarial discipline, not a success.

The runs that calibrated this: run 02 returned 0 VALIDATED / 5 MIRAGE
on its own headline claims (the search was adversarial, not
confirmatory); run 03 returned 1 COVERED / 4 NARROWED / 0 SURVIVES.
Under this loop, claims only ever get narrower - which is what
distinguishes it from a citation search run to decorate a fixed
conclusion.

**Instance in this lane:** run 01 (the connections corpus sweep) was a
VERIFICATION fleet, not yet a refuter fleet - each seat checked its
section against the corpus and returned corrections, which were folded
(see the chronicle and runs/RUN_01_REPORT.md). The adversarial run is
next: run 02, a refuter fleet over the convergence theses themselves
("is assert_double_entry really the VRC bilateral mint, or a surface
resemblance?"), one refuter per thesis defaulting to coverage, judge
verdicts SURVIVES / NARROWED / COVERED as candidates for the First
Person's assignment. DESIGNED AND EXECUTED 2026-08-18 on the First
Person's word: runs/RUN_DESIGN_02.md (ten theses T1-T10 over notes
01-06), report at runs/RUN_02_REPORT.md.

## 6. One boundary the corpus insists on

The corpus distinguishes a **harness** (adversarial verification of
claims too numerous to enumerate) from an **auditor** (exhaustive
deterministic checking of enumerable claims), and it has paid real
tokens for confusing them (the universe-builder retirement,
dual-agent-harness HARNESS_PATHS entry 10). Applied here: verifying
that this repo's citations resolve is AUDITOR work - a script could
walk every F-claim against the clone. Verifying that the convergence
THESIS survives hostile reading - "is assert_double_entry really the
VRC bilateral mint, or a surface resemblance?" - is HARNESS work, and
that is what the refuter fleet of run 02 exists to test.

## 7. Seat equipment: personas and skill sets for research folding

A fleet seat is not just a role card; it boots with EQUIPMENT - a
persona (how it reads) and a skill set (what it knows how to check).
The published skill family (github.com/mitchuski/agentprivacy-skills,
Apache-2.0, see CONNECTIONS section 12) supplies both, in exactly the
taxonomy the fleet needs: persona/ (reading stance), privacy-layer/
(domain knowledge), role/ (function). Equipment for this lane's
research seats:

| Research seat | Persona | Skill set | Built-in guard the equipment carries |
|---|---|---|---|
| root / algebra (CONNECTIONS 0) | agentprivacy-topologist | ring-algebra, atlas-geometry, uor-toroidal | ring-algebra guards against importing the non-abelian braid algebra as the ring; uor-toroidal marks its own claims speculative |
| identity / delegation (1, 6) | - | content-addressing, toroidal-witness | content-addressing carries the dedup-vs-existence-leak double reading (C93) |
| trust graph (2) | agentprivacy-topologist | network-topology, atlas-geometry | edges are VRCs, bilateral; an unsigned edge is a proposal |
| credentials / admission (3, 4, 5, 11) | - | content-addressing + the DTG cred spec (external) | the basis/tier travels WITH the claim |
| federation (7) | - | network-topology | absence is not failure (Standalone is valid) |
| method / register (8, 9) | - | the constitutional docs themselves | honest labels; MYTH quarantined from method docs |

Two rules govern equipment, both paid for by prior failures:

- **Equipment is affinity, not constraint.** The harness's own errata
  record (E-4) falsified the idea that a persona's alignment restricts
  which seat it may hold: "alignment is skill affinity, not seat
  constraint; separation is carried by the Gap and the algebra, never
  the costume." A persona sharpens reading; it never substitutes for
  the structural separation between proposer and refuter.
- **A speculative skill stays speculative in the output.** If a seat
  loads agentprivacy-uor-toroidal and uses its conjectured mappings,
  the conjecture tier travels into the seat's verdict (OPEN, never
  VERIFIED). Equipment cannot upgrade a claim's tier; only evidence
  does.

## 8. How to run one

1. Read `CORPUS.md` - which agentprivacy documents supply the method,
   which supply the substance, and which are read-only canon.
2. Read `runs/RUN_01_REPORT.md` - the executed first run, whose seat
   prompts (one per connection: verify / correct / new overlaps /
   directions / absences, D2 phrasing, read-only) are the template for
   the next run.
3. Boot each seat with: the constitutional layer (section 2), its role
   card (section 3), and its inputs ONLY. Route nothing else.
4. Every seat returns structured verdicts; the judge consolidates; the
   keystone folds survivors into the notes; the chronicle records the
   round; the First Person holds every outward door.
