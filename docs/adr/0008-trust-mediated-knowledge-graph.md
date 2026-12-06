# ADR-0008: The edge network is a knowledge graph mediated by trust, and each node holds its own view of it

- **Status:** Proposed
- **Date:** 2026-12-05
- **Depends on:** ADR-0006 and ADR-0007 (both Accepted, 23 November 2026).

## Context

The author, 5 December 2026: *"The network of Edge AI nodes forms a kind of
knowledge graph mediated by trust."*

And the same day: *"A distributed knowledge graph and a distributed form of
intelligence."* Read with ADR-0006 and ADR-0007, that means the
following. Whatever intelligence there is belongs to the network, not to any
one node. Each node reasons only over its own view. Nodes cooperate by
sharing reports, never conclusions or trust. Disagreement between views is
kept, not averaged away, so there is no shared answer for a covert node to
capture. That the network as a whole reasons better than its nodes alone is
THEORY. Nothing here measures it (see *What this does not claim*).

ADR-0006 and ADR-0007 settle the parts one at a time: what a node contributes
(evidence, claims, unknowns), how the receiving node weighs it (its own record
per source, context and facet), and what a good record cannot buy. Neither
says what the whole network is. The author's sentence names it. This record
proposes what the sentence means for the design, so that a later change
reads it the same way, and maps how the account's two other knowledge stores,
`dermot-r-cochran/careful-memory` and `dermot-r-cochran/world-model`, could
hold such a graph.

The following are FACT about the code as it stands (`main` at #55):

- A node's beliefs live in `EpistemicMemory`: each `Belief` has a free-text
  `statement`, a `domain`, Beta counts, and the ids of the evidence for and
  against it. Every change appends a `BeliefRevision` (ADR-0002).
- `Evidence` carries `node` and `kind` since 23 November 2026, so every record
  names the source it came from.
- The receiving node's record of each source is `episteme.edge.SourceLedger`:
  an append-only SQLite table, one Beta record per (source, context, facet),
  with enrolments, correlation groups, verifications, suspensions and
  revocations as entries.
- No belief refers to another belief. A dispute or a self-contradiction is an
  entry in the ledger, not a link between beliefs.
- What crosses between nodes is a `Packet` of items read from one node's
  report. No belief, no ledger entry and no trust figure crosses.

## Decision

### 1. What the graph is

Seen from one node, the graph has three kinds of vertex and three kinds of
edge.

| Element | What it is | Where it lives today |
| --- | --- | --- |
| Belief vertex | a belief this node holds, with its Beta counts | `EpistemicMemory` (`beliefs`) |
| Source vertex | a node, sensor or person this node has enrolled | `SourceLedger` (enrolment entries) |
| Lead vertex | a peer's claim, hypothesis or unverified report, held but not believed | `EdgeNode` (recorded, not admitted) |
| Evidence edge | source → belief, for or against, at the weight it was admitted at | `Evidence.node` and the belief's evidence ids |
| Trust edge | this node → source, per context and facet | `SourceLedger` (Beta record per pair and facet) |
| Correlation edge | source ↔ source, a declared common cause | `SourceLedger` (group entries) |

Trust mediates the graph in one place: an edge from a source to a belief
exists only if the trust edge for that source and context lets the report
through, and its weight is the least checked facet the belief relies on
(ADR-0007, sections 2 and 3). A lead has no edge to any belief. It becomes
one only through the node's own check. This is ADR-0006 and ADR-0007 read as
a graph; it adds no rule to them.

### 2. There is no global graph

Each node holds its own view: its beliefs, its sources, its trust edges and
its leads. No node, server or person holds the network's graph, and none is
computed. "The network's knowledge graph" names the set of these views, never
a store or an authority.

- **Two views may disagree, and the disagreement is kept.** Two nodes may hold
  the same belief at different confidence, or trust the same source
  differently. That is expected (ADR-0007, section 10), and neither view is
  evidence for the other (AGENTS.md 5).
- **A comparison between views is explicit, never silent.** Where two views
  are ever compared (for a person's review, or by a later design), the
  comparison is a record of its own with the reason it was or was not
  comparable, in the manner of world-model's ADR-004: different contexts or
  different policies make two figures not comparable, and that is said rather
  than averaged.

### 3. Beliefs, trust and graph structure never cross; only reports do

What a node sends is what ADR-0006 already allows: its report's evidence,
claims and unknowns. The rest of its view stays on the device.

- **Trust is not transitive.** If A trusts B and B trusts C, A holds nothing
  about C until C's own reports pass A's own checks. A never computes trust
  along a path, by propagation, by eigenvector or by any other walk over
  other nodes' edges. A peer's trust in a third node is vouching, which
  ADR-0007 section 4 already refuses; this record says that the refusal holds
  for every derived form of it too.
- **A peer's edges, if they ever arrive, are a claim about the peer.** A
  report that says "B trusts C" or "B believes X at 0.9" is a lead about B's
  view. It enters no trust edge and no belief of the receiver.
- **Belief vertices are not synchronised.** No node writes another's memory
  (ADR-0006), and no protocol merges two views into one.

### 4. Graph structure is never evidence

Shape in the graph is not a truth signal (AGENTS.md 8):

- many sources pointing at one belief raise it only as far as their
  independent correlation groups do, each group counting once (ADR-0007,
  section 5);
- a source with many edges, or many leads, is trusted no more for it;
- a densely connected cluster of sources that agree with one another verifies
  none of them unless one is checked against ground truth or an independent
  group (ADR-0007, section 4).

### 5. On a small device the view is bounded by what the node has received

The scarcer edge budget is memory, not time (the measurements of 22 and 23
November 2026 in this project, and the author's choice of a parse cache only
in a private agent repository). So the view holds only what the stores already hold;
derived structure, such as an index of which beliefs rest on a source, is
computed when asked for (as `EdgeNode.resting_on` does), not kept beside the
stores. A node never fetches another's view to complete its own. That the
view fits a small device is THEORY until measured on a stated machine.

### 6. Every figure stays the node's own

This record adds no figure. Anything a graph operation needs (a window, a
depth for a review list, a limit on how many leads are held) is a parameter
of the node's `Policy`, within the floors of ADR-0007 section 10, or is
fuzzy. None is built in.

### 7. Four points settled by the author

The author, 5 December 2026: *"All, as recommended"*, on the four points the
first draft of this record left open.

- **A belief may refer to another belief.** A typed relation, such as
  contradicts or supersedes, is appended as a record of its own and never
  edited (ADR-0002). A relation never changes either belief's confidence;
  confidence moves only by admitted evidence (ADR-0005). Relations exist to
  make review lists and self-contradiction checks traceable.
- **A belief may name what it is about.** It carries an optional stable
  identity for its subject, in the manner of world-model's ADR-002, so two
  beliefs, or two views, can be seen to be about the same thing. It is
  optional, so a belief without one, and every store written before it, stays
  valid and is not rewritten.
- **A source's record may order which of its leads are checked first, and
  never how much they count.** The order of checks is the node's own choice;
  the weight a lead is admitted at, once checked, is set only by ADR-0007.
  The audits drawn by lot (ADR-0007, section 8) are drawn independently of
  any record, so a source cannot tell which of its reports will be checked.
- **A node may infer correlation groups, in the lowering direction only.**
  An inferred group can only merge sources, so it can only lower the weight
  they add together (ADR-0007, section 5); it can never split a declared
  group or raise any source. The detector is pluggable and none is built in;
  any figure it needs, such as how often sources must agree to be merged,
  is the node's own `Policy` setting (section 6). An inferred group is an
  appended entry with what it was inferred from, like a declared one.

## How careful-memory and world-model could hold the graph

This section is analysis, not a decision. Each repository is read at its
`main` on 5 December 2026 (careful-memory at #34, world-model at #25). Nothing
is imported from either, and the account's rule that neighbouring
repositories share ideas and not code stands.

| Graph element | swarm today | careful-memory | world-model | Fit |
| --- | --- | --- | --- | --- |
| Belief vertex | `Belief`, free-text statement, Beta counts | `MemoryRecord`, a subject–predicate–object triple with Beta(α, β) (its ADR-0001, ADR-0002) | a claim event on an entity, with evidence (`create_claim`) | careful-memory's triple is the closest: it is already an edge between two entities, with the same confidence arithmetic |
| What a belief is about | a `domain` string | `EntityRef` (id, type, label) | an entity with a stable, prefixed id and versioned state (its ADR-002) | world-model's identity rules are the strongest; swarm has none |
| Belief–belief edge | none (disputes are ledger entries) | `contradicts` and `supersedes` lists on the record | `RelationRecord`, typed and checked against an ontology | both have it; swarm would need it as an appended record, never an edit |
| Evidence edge | `Evidence.node`, `kind`, and the belief's evidence ids | `MemorySource` (origin, evidence type) | `EvidenceRecord` (source, system, subject) | all three hold it |
| Trust edge | `SourceLedger`, per (source, context, facet), from checked outcomes | `AuthorityLevel`: a fixed order of source classes | `WorldViewProfile.trust_hierarchy`: a declared list | **misfit** in both: a fixed order is a person-set figure, which ADR-0007 sections 2 and 4 refuse |
| Context of trust | the context in the ledger key | `ContextScope`, scoping every read and write (its ADR-0004) | none | careful-memory's scoping is the right discipline, but it scopes per user, not per kind of observation |
| Policy of the view | `Policy`, the node's own figures | constants and arguments | `WorldViewProfile`, typed and enforced at runtime (its ADR-003) | world-model's split fits: the graph is what the node holds to be the case, `Policy` is how it reads it |
| History | append-only revisions and ledger, refused UPDATE and DELETE | append-only records; counters and status change in place (its ADR-0007) | an event log plus versioned entities | swarm's is the strictest; nothing here should loosen it |
| Ageing | discount per checked outcome (ADR-0007, section 8) | decay toward the Beta(1, 1) prior with wall-clock time (its ADR-0005) | none | **misfit for trust edges**: decay toward 0.5 would raise a distrusted source with time alone, which ADR-0007 section 4 forbids. It may suit belief vertices; that is a separate question |
| Comparing views | none | none | comparability decisions with reason codes (its ADR-004) | the model for section 2 above |
| Invariants | guard tests and schema triggers | gate and reviewer checks | invariants checked after every write | world-model's after-write check suits graph invariants, such as "no belief rests only on unverified sources" |

OPINION, from that reading: neither store could hold the graph as it stands,
because both fix trust by a declared order of sources. Each holds one piece
better than swarm does today: careful-memory the subject–predicate–object
shape and scoping, world-model stable entity identity, typed relations, the
typed worldview and explicit comparability. The graph stays in swarm's own
stores, and if any of those pieces is wanted it is built here, under
ADR-0001 to ADR-0007, by its own decision.

## How this meets AGENTS.md

- **Principle 3 (no silent updates):** no view is merged, synchronised or
  averaged into another; a comparison between views is a record with its
  reason.
- **Principle 5 (no drift by exposure):** trust does not flow along paths, so
  a node cannot be raised by being well connected.
- **Principle 8 (volume is not truth):** the number of edges into a belief or
  out of a source is not evidence; correlation groups count once.
- **Principle 10 (vendor neutrality):** no graph database, query language,
  transport or algorithm is named.

## What this does not claim

- **That any property of the network as a whole is measured or guaranteed.**
  Convergence of views, coverage, and resistance to a coordinated attack are
  neither claimed nor tested; ADR-0007's limits carry over unchanged.
- **That a graph shape is needed in code.** The decision is a reading of what
  exists, four refusals (sections 2 to 4) and the four rulings of section 7.
  No graph library, index or query is proposed.
- **That undeclared correlation is found.** Section 7 allows a node to plug
  in a detector that merges sources it finds always agree, but none is built
  in, so a correlation nobody declared and no detector found still counts
  twice.

## Consequences

- Nothing in `episteme` changes on acceptance alone. The vocabulary of
  section 1 becomes the way the README and ADR-0006 and ADR-0007 may describe
  the network.
- Guards. Like ADR-0006 and ADR-0007, the record is accepted once its code
  and guards exist (the author's choice, 5 December 2026: kept Proposed until
  section 7 is built). Those that hold against today's code are in
  `tests/test_edge.py`:
  - a report stating a peer's trust in a third source, or a peer's belief,
    leaves every trust edge and belief of the receiver as the same report
    without it would, and is held only as a claim (section 3):
    `test_a_peers_stated_view_changes_no_trust_and_no_belief_of_the_receiver`;
  - a cluster of sources that only agree with one another verifies none of
    them (section 4): `test_agreement_among_unverified_peers_verifies_nothing`,
    ADR-0007's guard, read here for the graph;
  - the node keeps no store beside its memory and its ledger (section 5):
    `test_the_node_keeps_no_store_beside_its_memory_and_its_ledger`.

  To land with the build of section 7, when it is accepted:
  - a relation between beliefs changes neither belief's confidence;
  - a source's record changes which of its reports are audited by lot no more
    than any other source's;
  - an inferred correlation group never raises the weight any source adds.
- Settled by the author, 5 December 2026 ("All, as recommended"), on the
  four points this record first left open; section 7 states them. Nothing
  in this record is left open.
