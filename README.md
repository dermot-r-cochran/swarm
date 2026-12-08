# swarm

EPISTEME is an epistemic foundation model architecture for representing beliefs,
evaluating evidence, and maintaining auditable revision history.

## Purpose

This repository provides a compact Python implementation of an epistemic system
where:

- beliefs are explicit typed objects with confidence and lifecycle state
  (`tests/test_models.py::TestBelief::test_valid_belief_creation`,
  `tests/test_core.py::TestBeliefStateResolution::test_both_yields_disputed`),
- confidence is the mean of a reliability-weighted Beta(α, β) posterior, so
  evidence against a belief lowers it by the same rule that evidence for it
  raises it, and the weight of evidence is kept beside it (ADR-0005:
  `tests/test_experience.py::TestBetaConfidenceInTheLoop::test_counter_evidence_lowers_confidence`,
  `::test_weight_of_evidence_is_kept_beside_confidence`; that one record moves
  confidence by no more than the cap and never against its direction, for any
  counts, searched by hypothesis:
  `tests/test_properties.py::test_one_record_never_moves_confidence_beyond_the_cap`
  and `::test_supporting_never_lowers_and_counter_never_raises`; that confidence cannot
  be written apart from its counts:
  `tests/test_models.py::TestBetaConfidence::test_confidence_cannot_be_asserted_apart_from_counts`
  and `tests/test_memory.py::TestBetaCounts::test_confidence_has_no_write_path_of_its_own`;
  whether the confidence is calibrated against outcomes is unknown, as the
  repository holds no outcome data),
- evidence is validated before it can influence beliefs
  (`tests/test_core.py::TestUpdateEligibility::test_ineligible_low_reliability`,
  `tests/test_experience.py::TestExperienceLoopBasic::test_low_reliability_does_not_revise`;
  that a record moves a belief at most once, from either side, however often and
  in whatever order it is resubmitted, searched by hypothesis through the loop:
  `tests/test_properties.py::test_repetition_never_compounds_through_the_loop`),
- update rules are enforced by a side-effect-free core (the rules:
  `tests/test_core.py::TestUpdateEligibility::test_language_only_update_rejected`
  and `::test_confidence_delta_clamped`; the language-only guard,
  `EpistemicCore.check_adversarial_pressure`, is called by nothing in
  `episteme/`, so the experience loop does not consult it and a caller that
  wants it must call it; that the core writes nothing:
  `tests/test_core.py::TestSideEffectFree::test_core_does_not_import_storage`,
  ADR-0001's guard),
- revisions are persisted with immutable history for auditability
  (`tests/test_memory.py::TestBeliefRevision::test_beliefs_never_deleted`,
  ADR-0002's guard, and `::test_revision_previous_state_preserved`; that the
  history is on disk after the store is closed and reopened:
  `::TestOnDisk::test_beliefs_and_revisions_survive_close_and_reopen`; that a
  stored revision or evidence record cannot be altered or removed, by any
  connection: `::TestOnDisk::test_second_connection_cannot_alter_or_remove_the_trail`,
  and that `memory.py` issues no such statement:
  `::TestNoRewritePath::test_memory_module_issues_no_update_delete_or_replace_on_the_trail`).

## Repository layout

- `episteme/models.py` – core data models (tested in `tests/test_models.py`)
- `episteme/core.py` – epistemic rule engine (`tests/test_core.py`)
- `episteme/memory.py` – SQLite-backed memory layer (`tests/test_memory.py`)
- `episteme/interface.py` – language/LLM adapter (`tests/test_interface.py`)
- `episteme/experience.py` – observation-to-revision loop (`tests/test_experience.py`)
- `episteme/population.py` – population synthesis: cited structure over many holders' positions
  (`tests/test_population.py`)
- `episteme/edge.py` – the edge node of ADR-0006, ADR-0007 and ADR-0011: a hybrid-agent report's
  evidence (never its beliefs) received from a peer, weighted by the receiver's own
  per-context record of the source's behaviour over time and consistency with independent
  data, with audits, self-contradiction and drift checks against a covert node, aggregated
  exactly with each correlated group counted once and capped; never by signatures (an
  optional integrity check), vouching, a role or a set figure; a floor a person keeps may
  refuse a context and can never grant. Reached as `episteme.edge`, not
  re-exported from the root (`tests/test_edge.py`)
- `examples/first_belief.py` – the core flow on one belief, from a fresh install
  (`tests/test_example_first_belief.py::test_first_run_shows_the_flow_and_its_refusals`)
- `examples/admit_claim.py` – a Claim admitted as a belief at the uniform prior of 0.5
  (`tests/test_example_admit_claim.py::test_admitted_claim_starts_at_the_uniform_prior_and_moves_only_on_evidence`)
- `examples/archipelago_first_fork.py` – the synthesis run over a published Archipelago export
  (`tests/test_example_archipelago.py::test_example_reads_an_export_and_cites_the_record`)
- `examples/edge_node.py` – the edge node's worked example: hybrid-agent run locally with
  `--rules-first` (or its recorded report), two peers over two rounds, then a failed
  ground-truth check
  (`tests/test_example_edge_node.py::test_worked_example_from_the_recorded_report`)
- `tests/` – unit tests for all modules (`.github/scripts/check_docs.py` fails CI if a module
  in `episteme/` has no `tests/test_<module>.py`)
- `docs/adr/` – architectural decision records
- `docs/case-studies/` – illustrative cases read against the ADRs; not tests or decisions
  ([the memory card that was right](docs/case-studies/the-memory-card-that-was-right.md):
  trust per source and facet, confidence per claim, calibration)

## Population synthesis

`episteme/population.py` applies the same discipline to a population that the
rest of the package applies to one agent. Given holders with declared values
and their recorded utterances (a vote, a petition, a stated goal), each with a
citation to the record it came from, `synthesise` returns structure: clusters
of holders by value (deterministic farthest-first, no randomness), each
position with who holds it, its support per cluster, how many changed their
mind to reach it and every citation behind it, and the positions that bridge
every cluster that spoke. `agreement` compares two clusterings by the Rand
index, so a structure that survives a change of method can be told from an
artefact of one. `claims` turns positions into `Claim` proposals of type
OPINION whose confidence is a share, not a verdict; the module can produce no
`Belief`. It generates no interpretation: a `Synthesis` carries an
`Interpretation` only when a named author supplies one (ADR-0004).
Tested in `tests/test_population.py`: determinism by
`TestClustering::test_deterministic_and_order_independent`, support per cluster by
`TestSynthesis::test_support_is_reported_per_cluster`, changed minds by
`TestSynthesis::test_latest_stance_stands_and_change_is_counted`, bridges by
`TestSynthesis::test_bridge_is_shared_by_every_speaking_cluster`, the Rand index by
`TestAgreement::test_partial_disagreement_is_fractional`, OPINION claims by
`TestClaims::test_claims_are_opinions_with_share_and_citations`, and no generated
interpretation by `TestInterpretationNeverGenerated::test_module_defines_no_interpretation_producer`
and `::test_interpretation_must_be_signed`.

The design it serves is a chamber whose candidates are drawn by lot and
elected as normal (`dermot-r-cochran/Voting`, `docs/lot-then-vote.md`), where
the synthesis is a briefing to the drawn, who may dissent from it on the
record. The first population it reads is The Archipelago's simulated citizens
(`examples/archipelago_first_fork.py`, from a checkout of
`dermot-r-cochran/virtual-anthropology`), who have no privacy to lose and a
hash-chained record to check the synthesis against.

## Architectural overview

The system is organized as five collaborating layers:

1. **Models** define belief, evidence, and revision primitives
   (`tests/test_models.py::TestEvidence`, `::TestBelief`, `::TestBeliefRevision`).
2. **Core** applies deterministic eligibility and state-transition rules
   (`tests/test_core.py::TestUpdateEligibility::test_eligible_update`,
   `::TestBeliefStateResolution::test_counter_only_yields_undecided`).
3. **Memory** persists current belief state plus full revision history
   (`tests/test_memory.py::TestBeliefStorage::test_add_and_get_belief`,
   `::TestBeliefRevision::test_revision_history_appended`).
4. **Language Interface** allows claim extraction/formatting but does not write beliefs
   (`tests/test_interface.py::TestWriteIsolation::test_interface_does_not_import_belief_storage`,
   ADR-0003's guard, and `::TestLanguageInterface::test_llm_cannot_directly_modify_beliefs`).
   `format_belief_record` renders a belief with its type, state and evidence weight, so a
   FICTION at a high stated prior is not presented as established
   (`tests/test_interface.py::TestBeliefRecord::test_fiction_at_a_high_prior_is_not_established`).
5. **Experience Loop** transforms observations into evidence and requests revisions
   (`tests/test_experience.py::TestExperienceLoopBasic::test_supporting_observation_increases_confidence`).

### High-level flow

1. A claim or observation is produced
   (`tests/test_interface.py::TestLanguageInterface::test_extract_claims_returns_list`).
2. Evidence is generated (or deduplicated) from that input
   (`tests/test_experience.py::TestExperienceLoopBasic::test_evidence_persisted_in_memory`,
   `::test_duplicate_evidence_not_applied_twice`).
3. `EpistemicCore` validates whether an update is eligible
   (`tests/test_core.py::TestUpdateEligibility::test_eligible_update`).
4. `EpistemicMemory` applies the update and appends a revision record
   (`tests/test_memory.py::TestBeliefRevision::test_revise_confidence`,
   `::test_revision_history_appended`).
5. Consumers query current beliefs and/or revision history
   (`tests/test_memory.py::TestBeliefStorage::test_list_beliefs_filtered_by_state`,
   `::TestBeliefRevision::test_revision_history_appended`).

Each capability above names the test that proves it, or says it has no test yet
(the README-proof convention, 10 October 2026). `.github/scripts/check_docs.py`,
run in CI, fails on a relative link in this README or under `docs/` that resolves
to nothing, a second front-matter block in any Markdown file, an ADR index that
does not list exactly the ADRs in `docs/adr/`, a repository layout above that
names a path that is gone or misses a module, and a test cited in any Markdown file
that `tests/` does not define
(`tests/test_check_docs.py::test_a_citation_that_names_no_test_is_refused`,
`::TestThisRepository::test_renaming_a_cited_guard_fails_the_check_wherever_it_is_cited`).
Whether a cited test still proves the claim beside it is not something the check
can tell.

## Getting started

### Requirements

- Python 3.11+

### Install

```bash
cd <repository-root>
python -m pip install -e ".[dev]"
```

### Install from another project

To depend on a release from another project, pin its tag:

```bash
pip install "episteme @ git+https://github.com/dermot-r-cochran/swarm@v0.1.0"
```

or, in that project's `pyproject.toml`:

```toml
dependencies = ["episteme @ git+https://github.com/dermot-r-cochran/swarm@v0.1.0"]
```

The tag shown is an example: no release is tagged yet, so until one is, put a commit SHA in place of `v0.1.0`.

### First run

```bash
python examples/first_belief.py
```

One belief, four observations, and the trail they leave: a reliable
supporting observation raises confidence; the same observation again is
refused, because it is not new evidence; a rumour below the reliability
threshold is refused; reliable evidence against lowers confidence and marks
the belief DISPUTED; the report ends with every revision, the confidence
before and after it, and the core's reason. Pass a file path to keep the
store on disk and read it back with `EpistemicMemory`
(`tests/test_example_first_belief.py::test_first_run_shows_the_flow_and_its_refusals`,
`::test_first_run_on_disk_leaves_the_store_the_report_describes`).

### Admitting a claim

```bash
python examples/admit_claim.py
```

A `Claim` from the language interface or the population synthesis is a proposal,
and its `confidence` is advisory. Admitting one is the caller's act: create a
`Belief` from the claim's text, type and domain at a stated prior, here the
uniform 0.5 (Beta(1, 1) under ADR-0005), and leave the claim's own confidence
behind, because a model that sounds sure is not evidence. From then on only
evidence the core finds eligible moves the belief, and each move is a recorded
revision. The example admits a claim proposed at 0.9, shows the belief at 0.500
with no evidence weight and no revisions, then one reliable observation raising it
(`tests/test_example_admit_claim.py::test_admitted_claim_starts_at_the_uniform_prior_and_moves_only_on_evidence`,
`::test_admit_keeps_text_type_and_domain_but_not_the_claims_confidence`).

## Development workflow

Run tests:

```bash
cd <repository-root>
python -m pytest
```

Run lint checks:

```bash
cd <repository-root>
ruff check .
```

## Architectural decision records (ADRs)

Design decisions are tracked in markdown under:

- `docs/adr/README.md`

## Related

- [careful-memory](https://github.com/dermot-r-cochran/careful-memory) is the nearest in subject: a per-user belief store with Beta(α, β) confidence, an append-only record and evidence-gated writes, implemented independently. ADR-0005 here follows its ADR-0001, and its `tests/test_bayesian_properties.py` cites the same two properties `tests/test_properties.py` pins.
- [virtual-anthropology](https://github.com/dermot-r-cochran/virtual-anthropology) (The Archipelago) publishes the export `examples/archipelago_first_fork.py` reads; data crosses one way and no code is shared. [Voting](https://github.com/dermot-r-cochran/Voting) holds the design note, `docs/lot-then-vote.md`, that the population module serves.
- How these and the author's other public repositories relate is kept in one map: [RELATED-REPOSITORIES.md](https://github.com/dermot-r-cochran/star-rangers/blob/main/RELATED-REPOSITORIES.md).
