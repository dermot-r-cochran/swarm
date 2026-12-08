# Testing Strategy

How EPISTEME is tested, what each layer guards, and the policies that keep the
gates honest. Architectural decisions the tests enforce live in `docs/adr/`.

## The governing principle

The guards in `tests/` execute without anyone remembering to run them — a test
that only runs when someone types `pytest` is a convention, and conventions
lose to convenience (the CI workflow says this in its own header). That matters
most for the **invariant guards**: the tests that exist to fail the moment a
future change breaches an ADR, not to exercise a feature.

## Layer 1 — the test suite (`tests/`, pytest)

One test file per module (plus `test_public_api.py` for the package's
exported surface, `test_properties.py` for the property suite,
`test_edge_breaks.py` for the breaks of the edge node that got through and
`test_check_docs.py` for the doc check), 349 tests total:

- `test_models.py` — validation invariants on the dataclasses: reliability and
  confidence bounded to [0, 1] with boundary values, string→enum coercion,
  auto-generated ids, UTC timestamps, the sending node and kind in the id
  and a kind refused without a node; and **ADR-0005 (Beta posterior
  confidence)**: a new belief's prior at its confidence, and the guard
  `test_confidence_cannot_be_asserted_apart_from_counts` — a confidence that
  is not the mean of its counts is refused. Its twin on the store is
  `test_memory.py::TestBetaCounts::test_confidence_has_no_write_path_of_its_own`
  (revise_belief takes counts and no confidence parameter), and
  `test_core.py::TestBetaPosterior` checks the update and that one record never
  moves confidence beyond `max_confidence_delta` across a grid of priors.
- `test_core.py` — `EpistemicCore`'s update eligibility, counter-evidence
  handling, confidence revision arithmetic, and adversarial-pressure
  rejection (justifications resting on language/repetition/consensus rather
  than evidence are refused), and **ADR-0001 (side-effect-free core)**,
  enforced structurally since 2026-10-19 by the same AST walk as ADR-0003:
  `episteme.core` imports none of `episteme.memory`, `episteme.experience`
  or `sqlite3`, so a write path fails CI the moment it is imported, at any
  nesting depth. Its `FORBIDDEN` set is the place to widen.
- `test_memory.py` — the append-only store: idempotent evidence writes,
  an evidence record's node and kind round-tripped, and read back empty from
  a store written before they existed, with no row rewritten,
  duplicate-belief rejection, revision history appending with previous state
  preserved, and `test_beliefs_never_deleted` — the direct guard on
  **ADR-0002 (append-only revision memory)**. `TestOnDisk` (added
  2026-10-30) runs the store on a file under `tmp_path`, which `:memory:`
  cannot show: beliefs, evidence and revisions read back after close and
  reopen with the file still in WAL mode; a second `sqlite3` connection
  counting one more revision after each `revise_belief`, never fewer; and a
  revision that fails mid-write leaving the belief row, the revision table
  and the evidence table exactly as they were when the file is reopened.
  Since 2026-11-02 a stored revision cannot be altered: `memory.py`'s schema
  carries triggers refusing UPDATE and DELETE on `belief_revisions` and
  `evidence`, and `TestOnDisk::test_second_connection_cannot_alter_or_remove_the_trail`
  tries all four from a plain `sqlite3` connection and reads the rows back
  unchanged. `TestNoRewritePath` is the source half: it walks `memory.py`'s
  string literals for an UPDATE, DELETE or REPLACE against either table, and
  checks its own pattern against statements it must and must not catch.
  `TestBetaCounts` also opens a file built with the pre-ADR-0005 schema.
- `test_experience.py` — the observe→revise loop end to end (an
  observation's node and kind reach the stored evidence, and one without a
  node keeps the context hash it always had), including the
  anti-drift guards, each driven through the real loop path:
  `test_no_drift_without_evidence` (turns that record observations naming no
  belief leave its confidence byte-identical),
  `test_adversarial_repetition_does_not_drift_belief` (one observation
  submitted M times revises exactly once), the underlying `context_hash`
  dedup guard `test_duplicate_evidence_not_applied_twice`, and the
  cross-side guard that one evidence record cannot both support and dispute
  a belief.
- `test_interface.py` — **ADR-0003 (language-interface write isolation)**,
  enforced structurally: an AST walk asserts `episteme.interface` imports
  neither `episteme.core` nor `episteme.memory` at any nesting depth, so the
  invariant fails the moment the import appears, whatever the method is
  called. The `FORBIDDEN` set is the one place to widen if new writable
  modules appear.
- `test_population.py` — **ADR-0004 (population synthesis is cited
  structure, never interpretation)**: deterministic, order-independent
  clustering that keeps a minority of one; the later stance standing with
  the earlier kept as a citation and counted as a changed mind; every
  rendered position line carrying its citations; bridges; OPINION claims
  whose confidence is a share; the Rand-index `agreement` including its
  rejection of mismatched holder sets; a synthesis independent of input
  order; and the refusal of ambiguous input (a repeated holder id, or two
  stances at one holder's latest `at` on a topic). The two guards: an AST walk asserting
  no function in `episteme.population` returns an `Interpretation` and that
  the module imports neither `episteme.core` nor `episteme.memory`, and the
  refusal of an unsigned or empty `Interpretation`.
- `test_properties.py` (added 2026-10-30, Dermot's "Accept all four":
  `hypothesis` in `[dev]` with a small property suite) — two `hypothesis`
  properties of ADR-0005's update, searched rather than sampled at fixed
  points: one record never moves confidence beyond `max_confidence_delta`
  for any counts, reliability and cap, the result stays finite in [0, 1] and
  its counts are ones a `Belief` accepts; and supporting evidence never
  lowers confidence while counter-evidence never raises it. They generalise
  `test_core.py::TestBetaPosterior`'s grid; they are not ADR guards.
  The third (added 2026-11-12), `test_repetition_never_compounds_through_the_loop`,
  is a `hypothesis` stateful machine driving the real `ExperienceLoop`
  (a default `EpistemicCore`, a `:memory:` store) against a plain model of
  what each belief has admitted. It searches runs of observations from a
  small pool (three contents, each from two sources, one reliability per
  key below, at or above the threshold) sent for or against one to three
  beliefs at drawn priors, in any order and as often as it likes, and
  checks that a record revises a belief only if it is new to that belief on
  either side and meets the threshold; that a belief not revised reads back
  unchanged; that the same record at another reliability is refused with a
  `ValueError` and changes nothing; that each belief's evidence ids are the
  admitted records in order, with no repeat and none on both sides; that it
  has one revision per admitted record; that alpha and beta never gain more
  than the reliabilities of the distinct records admitted to each side; and
  that the revision trail runs from the prior to the current state citing
  each record in turn. It is AGENTS.md principles 3, 5 and 8 through the
  loop, not an ADR guard, and its limit is one loop, one store, one thread:
  it says nothing about concurrent observers (see Known gaps). FACT,
  measured 12 November 2026: eight single-line mutants of the dedup path,
  each of which survived the 223 tests before it at 100% coverage, are all
  killed by this test.
- `test_example_archipelago.py` — pins the shape `examples/archipelago_first_fork.py`
  reads from a `virtual-anthropology` export (a fixture with `dataset.json`
  and `governance_events.json` in that shape): votes cited to their
  `VoteCast` event where one exists and to the proposal where none does,
  petitions parsed or refused loudly, goals as utterances. The example is
  outside `--cov=episteme`, so this is a smoke test of the crossing, not a
  coverage contributor.
- `test_edge.py` (added 2026-11-22 as `test_example_edge_node.py`, moved with
  the code into `episteme/edge.py` on 2026-11-23) — the edge node, holding the
  guards of ADR-0006 and ADR-0007
  (accepted 23 November 2026; each ADR names its guard tests), and the author's rulings of 23 November 2026 on
  what trust may rest on, and since 2026-12-05 the guards of the Proposed
  ADR-0008 that hold against today's code: a peer's stated trust or belief
  changes nothing of the receiver's and is held only as a claim, and the
  node keeps no store beside its memory and its ledger, and since 2026-12-08
  the eight guards of ADR-0011 (accepted that day; it names them): a route
  names no source or role; the module sends nothing; the floor refuses
  whatever the record and never grants; a report that gets its source
  suspended moves no belief; a known name on another channel is another
  source; an unheard context and untouched admitted weight are visible; and
  a remote model is a source like any other. Admission: a hypothesis is held as a `Claim` and
  never stored as a belief; unenrolled, forged and revoked packets are
  refused whole. Trust from behaviour and consistency: a new source is neutral
  and unverified and sends only leads; no ledger method takes a figure, a
  vouch or a count; agreement among unverified peers verifies nothing;
  consistency with the node's own data verifies a source; a reference must be
  independent and verified; an inconsistency lowers the record and is kept as
  a dispute; consistency is a degree weighed into the record, so a near miss
  costs less than a wide one, and where a degree counts as agreement follows
  from the failure multiple; the p95 degree falls as reports part; ground
  truth outranks consistency; recent behaviour counts most,
  trust has a ceiling and falls faster than it rises; a failed ground-truth
  check suspends and lists beliefs for review, recomputing none, and only
  ground truth lifts a suspension; trust is held per context, so a source
  trusted by day is a lead at night; within a context each check moves only
  its own facet, a source accurate but late is relied on where lateness does
  not matter, timeliness neither verifies nor suspends, and the set of facets
  is the node's own. The covert node: audits are drawn by a
  keyed lot that ignores the record; a source that contradicts itself is
  suspended; a slow drift is caught while every single report still passes;
  a constant bias that each check accepts is caught; an honest noisy source is
  never flagged. Figures: the mechanism has none built in (`Policy`, `P95Check` and `SourceLedger` take every figure, with no defaults), `Policy` refuses settings that change what the mechanism means (ADR-0007 s. 10's floors), and the same reports judged under two policies give two outcomes. Signatures: a signed and an unsigned packet get the same
  weight; a node enrolled with a verifier must pass it; integrity sits behind
  `Signer` and `Verifier` (HMAC-SHA256 the only scheme written), a test-only
  second scheme runs unchanged, the scheme name is signed, and enrolment
  records a fingerprint, never the secret. Aggregation: one declared group
  counts once; one source, or an impostor using its name, cannot take a
  uniform prior past 0.75; independent groups each bring their own cap;
  weight is conserved exactly in any input order; revocation changes no
  belief; stored evidence names the node and the context it was weighed in. Refusals: malformed settings and records are refused, a finding
  on an unverified source suspends nothing, reports that cannot be compared
  or routed leave the record alone, and the same report at a new weight is
  refused, not rewritten. And the module never imports or runs hybrid-agent
  (an AST walk; ADR-0006). The author's rulings of 29 November 2026 on the
  open points of #53: the review lists the beliefs a source touched most
  recent first, by the last admission of its evidence on each, and those its
  evidence counted against as well as those it supported; the mark on a
  revoked node's evidence is the ledger entry and `Evidence.node`, with no
  stored record altered; and the ledger, on a file, is an append-only table
  that a second connection cannot alter or empty, so a suspension, a
  revocation, a group and a record survive a restart, a verifier must be
  supplied again (and only the enrolled one is taken) before that node's
  packets are admitted, and a record the policy cannot read is refused on
  open. These tests read a report recorded from
  hybrid-agent in `tests/fixtures/hybrid_agent_rules_first_report.json`
  (hybrid-agent at `65d5af6`), and count towards `--cov=episteme`.
- `test_edge_breaks.py` (added 2026-11-27) — sentences of ADR-0006 and
  ADR-0007 that could be broken in `episteme/edge.py` with every test
  passing. Each test quotes the sentence it holds and names the break it
  fails on. A proposed action never reaches a packet, even one shaped as an
  observation (the recorded report proposes none, so the packet test in
  `test_edge.py` could not tell); a check in one context leaves every facet
  of another as it was; two references from one declared group count once
  when a source is checked for consistency; reports on different beliefs are
  not compared with each other, by a source's own history or against a
  reference; a lean below the references is drift as much as a lean above.
  And by `hypothesis`: any figures `Policy` accepts keep the record meaning what
  ADR-0007 sections 4, 8 and 10 say (a pass raises trust and a failure lowers
  it, a failure weighs at least as much as a success, ground truth at least
  as much as consistency, the more recent failure is never the higher, trust
  stays above 0 and under a ceiling below 1), with four fixed examples so
  that the breaks it answers for fail on every run. These are not ADR
  guards, and `test_edge.py` is not touched. FACT, measured 27 November
  2026: of 83 single-change breaks made by hand in `edge.py`, 57 failed the
  325 tests before this file, and eight of the nine guard tests the two
  records name each failed on a break of its own rule (none was made for the
  ninth, which holds an absence: a packet has no field for a figure); 26
  passed all 325 at 100% line coverage. Four of the 26 change nothing a
  caller could see. Of the other
  22, these tests fail 10 on their fixed cases, without the search, and 12
  still pass (Known gaps). The breaks were chosen by hand, not generated, so
  the counts say nothing about breaks not tried; they were not kept as a
  script, all 83 are listed in the pull request that added this file, and
  each test's docstring names its own.
- `test_example_edge_node.py` — the edge node's worked example,
  `examples/edge_node.py`, run end to end from the recorded report; and live,
  running hybrid-agent with `--rules-first`, skipped where hybrid-agent is
  not installed (as in CI). Outside `--cov=episteme`, like the other
  examples.
- `test_example_first_belief.py` (added 2026-11-01) — pins the README's
  first run, `examples/first_belief.py`: its report shows two revisions
  and two refusals in the stated order with the core's reasons, the
  history is continuous (each revision starts where the last ended), and
  a store the example is pointed at holds the one DISPUTED belief, its two
  revisions and one evidence id on each side. Outside `--cov=episteme` for
  the same reason as the Archipelago example.
- `test_example_admit_claim.py` (added 2026-11-07) — pins the README's
  *Admitting a claim*, `examples/admit_claim.py`: a claim proposed at 0.9
  becomes a belief at the uniform prior of 0.5 (Beta(1, 1)) with no evidence
  weight and no revisions, keeps the claim's text, type and domain, and
  moves only on an eligible observation. Outside `--cov=episteme` for the
  same reason as the other examples.
- `test_check_docs.py` (added 2026-11-14) — the doc check's citation rule,
  loaded by path from `.github/scripts/check_docs.py`. On a small tree under
  `tmp_path`: every form of citation the Markdown here uses resolves; each
  kind of dangling one is refused with its file and line (a test or a test
  file renamed or removed, a class left out of the id, a helper or an
  uncollected class cited as a test, a continuation with nothing before it
  or outside the class before it, an id the check cannot read); code that is
  not a citation, and anything in a fenced block, is left alone; and a test
  in another repository is exempt only in the file `ELSEWHERE` lists it for.
  On the real tree (`TestThisRepository`): every cited test resolves, and
  with ADR-0002's guard `test_beliefs_never_deleted` taken out of the index,
  as a rename would leave it, the check reports the citation in `README.md`,
  `TestingStrategy.md` and `CLAUDE.md`. `tests/test_memory.py` itself is not
  touched. Outside `--cov=episteme`: the script is not part of the package.
  FACT, measured 14 November 2026: the index the check reads with `ast` is
  the same 192 test ids `pytest --collect-only` lists once parameters are
  folded. Measured once the same day and not kept as a script, so not
  reproducible from this repository: 28 small mutants of the citation rule
  (one condition or statement each) were all killed by this file; the list
  is in the pull request that added it. Its limit: it proves the rule on the
  forms listed, not that the rule reads every way a test could be cited.

Run: `pytest` (config in `pyproject.toml`; `testpaths = ["tests"]`).

## Layer 2 — CI (`.github/workflows/ci.yml`)

- **pytest on 3.11 / 3.12 / 3.13 / 3.14 / 3.15**, `fail-fast: false` — "fails on 3.15 only"
  and "fails everywhere" are different findings and both are worth seeing in
  one run.
- **Coverage ratchet**: the CI run is `pytest --cov=episteme
  --cov-fail-under=100`. Each figure is the *measured* coverage on the day it
  was set (95 at the gate's introduction, 2026-08-24, 369 statements, 18
  missed; 100 on 2026-08-27, 388 statements, 0 missed) — a ratchet, not a
  target: it can only be raised, never quietly fallen below. Raise it in the
  same change that adds the tests that earn it.
- **ruff lint job** — added only once the findings were fixed, per the
  workflow's original note: a permanently failing check teaches everyone to
  ignore checks, so lint arrived green on its first run. The standing policy:
  `ruff check .` stays clean; a `noqa` needs a written reason beside it (the
  one in the tree: `validate_belief` keeps raising `ValueError` because that
  is the documented contract, and changing the raised type is an API change,
  not a lint fix).
- **docs job** (added 2026-10-10, the README-proof convention) — runs
  `python .github/scripts/check_docs.py`, standard library only, nothing
  installed. It fails on a relative link in `README.md` or under `docs/` that
  resolves to nothing, a front-matter block below the top of any Markdown
  file, an ADR index (`docs/adr/README.md`) that does not list exactly the
  ADR files on disk, and a README repository layout that names a missing
  path, leaves out a module in `episteme/`, or claims tests for a module that
  has no `tests/test_<module>.py`. Since 2026-11-14 it also fails on a test
  cited in any Markdown file that `tests/` does not define: a test file, a
  full or continued test id, or a bare test or class name, read with `ast`
  from the test sources without importing them (the script's docstring gives
  the forms and the limits; `test_check_docs.py` proves the refusals). Its
  first run found one: `CLAUDE.md` cited ADR-0002's guard without its class,
  an id `pytest` does not find. What it cannot check is that a test the
  README cites still proves the claim beside it: every capability bullet in
  the README names its test or says "no test yet", and keeping that true is
  part of any change that renames a test or a capability.

Nothing in CI depends on a cloud provider, an LLM vendor, or an orchestration
framework (AGENTS.md principle 10).

## Extending

- **A new ADR gets a guard test in the same change** — the pattern is
  ADR-0002/`test_beliefs_never_deleted`, the AST import walk shared by
  ADR-0001, ADR-0003 and ADR-0004, and ADR-0005's pair of refusals:
  encode the decision so a breach fails CI, not a code review.
- New module → its own `tests/test_<module>.py`, and the coverage ratchet
  rises with it.
- Behavioural fixes land with the regression test that would have caught them.

## Known gaps (candidates for next)

- `TestOnDisk` covers one process writing a file and one other connection
  reading it. Two `EpistemicMemory` instances on the same file from two
  processes, each with its own lock, are untested: the process-wide
  `RLock` cannot serialise them, so what SQLite's own locking makes of two
  concurrent `revise_belief` calls on one belief is unknown.
- The property suite (`test_properties.py`) covers the confidence update
  (2026-10-30: in [0, 1], no NaN, bounded movement per record, and
  direction) and, since 2026-11-12, repetition never compounding through
  the loop, by a stateful machine over `ExperienceLoop`. Still fixed-case:
  `check_adversarial_pressure`.
- The doc check's citation rule has its tests (`test_check_docs.py`); its
  three older checks (links, front matter, the layout and ADR index against
  the disk) have none, so a slip in one of them would pass unseen.
- Eleven single-change breaks of the edge node (`episteme/edge.py`) still
  pass every test (27 November 2026; `test_edge_breaks.py` holds the ones
  now failed). Each of these could be made and nothing would fail: `Policy`
  accepting a negative `own_reliability` (it would fail later, in
  `aggregate`, as a negative weight); a reference from another context
  compared with a report; a source's history, or its drift window, kept
  across contexts instead of per context; a failed ground-truth check
  suspending a pair that was never verified; a group's cap counted when the
  core refused the record, or shared across beliefs; a source verified during
  a round used as a reference in that round; timeliness weighed as ground
  truth; the drift window not restarted after a finding; and a belief
  repeated in the review list. A twelfth of those found on 27 November,
  `resting_on` listing only the beliefs a source supported, is failed since
  29 November 2026 by
  `test_review_lists_beliefs_a_source_counted_against_as_well_as_supported`,
  on the author's ruling that both are listed. ADR-0007 section 6 (a
  report is ordered by when it was received, and being late neither raises
  nor lowers it) has no test either: the receiving side never reads
  `sent_at`, so there was no line to break.
- The ledger survives a restart; the edge node's map from an evidence id to
  the source that sent it (`EdgeNode._evidence_from`, which the review list
  is read from) does not. After a restart, a suspension lists only beliefs
  holding evidence admitted since. `Evidence.node` holds the same fact on
  disk; reading the list from it instead is untested and not done.
- Coverage sits at 100%, so the ratchet has no headroom left; the next
  raises come from new modules bringing their own tests, not from covering
  a backlog (`pytest --cov=episteme --cov-report=term-missing` confirms).
