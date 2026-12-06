# ADR-0009: People and machines are sources alike, and a vote is a report, never a weight

- **Status:** Proposed
- **Date:** 2026-12-05
- **Depends on:** ADR-0006 and ADR-0007 (both Accepted, 23 November 2026),
  and ADR-0008 (Proposed, 5 December 2026). If ADR-0008 is not accepted, this
  record is revisited before it is.

## Context

The author, 5 December 2026, after naming the network a knowledge graph
mediated by trust and *"a distributed form of intelligence"* (ADR-0008):
*"Hybrid distributed intelligence network including both humans and machines,
through voting and other social signals."*

That sentence brings two things into the network that ADR-0006 to ADR-0008
did not design for: people as participants, and signals whose content is
what somebody thinks or wants (a vote, a rating, a like, a flag, a follow)
rather than what somebody observed.

It also meets a ruling head on. The author, 23 November 2026: *"Neither is
peer trust reliable."* ADR-0007 section 4 refuses "one node vouching for
another" and says consensus is not evidence; ADR-0008 section 3 refuses every
derived form of vouching. A vote for a claim is many peers vouching for it. A
like is the same with less thought. A follower count is vouching for a
source. So the plain reading of "through voting" is the thing already ruled
out, and this record has to say how voting enters without it.

The author added a principle the same day: *"Trust based on manual
configuration of cryptographic keys, role based access and network security
access rules is not scalable."* A network of people and machines is exactly
where that bites. The usual way to let people in is to give each an account,
a role and a place on an access list, each set by hand, and to trust what
the role allows. Nobody can keep such lists true for a network that grows
and changes, and a list that is out of date trusts the wrong things. So
this record may not let a person or a machine in by a hand-set role or
list. Whatever standing a participant has must be earned from its own
behaviour, by each node's own checks, and lapse the same way.

The following are FACT about the code and records as they stand (`main` at
#55, with ADR-0008 as proposed in #56):

- A person already has two parts to play, both local to one node. A person
  enrols and revokes that node's sources, and a person's inspection is one of the
  ground-truth checks (ADR-0007, sections 1, 4 and 7). Whether a person's
  direct observation is enrolled as a source is the node's setting (ADR-0007,
  section 10).
- ADR-0008 section 1 already lists "a node, sensor or person" as a source
  vertex. Nothing in `episteme.edge` distinguishes a person from a machine: a
  source is a name in `SourceLedger`.
- `episteme.population` (ADR-0004) already takes what many holders say and
  returns cited structure: clusters, positions, support and changed minds.
  It emits OPINION claims whose confidence is a share, "never a truth
  signal", and no belief.
- `episteme.edge.aggregate` counts a correlation group once per belief per
  round and conserves weight exactly.
- Nothing in the repository counts votes, holds a ballot or orders checks by
  anyone's preference.
- `dermot-r-cochran/Voting` (at its `main`, #32, tagged v0.1.0) allocates a
  fixed number of discrete slots among candidates from voters' graded
  preferences, in exact rational arithmetic, deterministically. Its design
  note `docs/lot-then-vote.md` already names `episteme/population.py` as the
  reference implementation of its synthesis rules.

## Decision

### 1. A person is a source like any other

A person who takes part in the network is recorded at a receiving node as a
source (today by enrolment, ADR-0007 section 1; once ADR-0010, which amends
that section, is built, by the node itself on the source's first report: the
sixth point settled below) and held to ADR-0007 whole: neutral and
unverified at first, a record per (source, context, facet) built only from
the receiving node's own checks, audits by lot for life, suspension on a
failed check, self-contradiction or drift, a ceiling below 1, and no
transfer between contexts.

- **Being human is not a trust class.** It adds no weight and removes none.
  Whether a source is a person is itself a claim, which a machine can make
  and no key can prove (ADR-0007, section 1). So nothing in the mechanism
  rests on it. Where a rule below treats some signal differently, it does so
  by the kind of report, never by who or what is said to have sent it.
- **Machines may cast the same signals.** A node may vote, rate or flag as a
  person may, under the same rules.
- **The node's own person is not a network role.** The person who looks
  after a node and carries out its inspections acts for that one node, on
  that node's own behaviour, and stays as ADR-0007 has them. They hold no
  standing at any other node. A person who reports to a node from outside is
  a source. One human may be both, for different nodes.
- **No role, group membership or list confers standing.** There is no
  moderator, verified account, administrator or trusted voter anywhere in
  the network. Nothing a participant may do (have a report admitted, have a
  ballot counted) is granted by an entry somebody made by hand. Each follows
  from the receiving node's own record of that participant, and is lost when
  the record says so (sections 3 and 6).

### 2. Four kinds of report, and what each may do

What arrives from a source, person or machine, is one of four kinds. The
kind is declared for the item, as a `Route` declares what an item bears on
today.

| Kind | What it says | Examples | What it may do at the receiving node |
| --- | --- | --- | --- |
| Observation | what the source saw or measured | a reading, an eyewitness report, a photograph's description | everything ADR-0007 allows a report, and nothing more |
| Judgement | what the source holds to be true of a claim it did not itself observe | a vote for or against a claim, a rating, a like, a "this is false" flag | be a lead; be scored when the claim is later checked; be tallied as a fact about the voters (section 4) |
| Vouching | what the source thinks of another source | a follow, an endorsement, a reputation score, a "this node lies" flag | be a lead about the source named; nothing else (ADR-0007, section 4; ADR-0008, section 3) |
| Preference | what the source wants done | "check this first", a ranking of options, a graded ballot | be counted, by a declared rule, in a choice the node has opened to a count (section 5) |

A wrongly declared kind buys nothing. A judgement declared as an observation
is held to ADR-0007 as an observation: unverified until checked, counted once
per correlation group, capped, audited by lot.

### 3. A social signal never weighs a belief or a trust record

This is the floor that answers the tension in *Context*.

- **No judgement moves a belief.** A vote for a claim is a lead: it can put
  the claim on the list of things to check, and it can be compared with the
  outcome once the node's own check is in. A belief moves only on evidence
  admitted under ADR-0007. One vote and a million votes add the same weight
  to the belief they are about: none.
- **No vouching moves a trust record, up or down.** Endorsements do not
  raise a source. Flags do not lower one. The second half matters as much as
  the first: a rule that let complaints lower trust would let a crowd silence
  an honest source it dislikes. A flag is a lead to check the source named,
  and only the check's outcome is recorded.
- **A judgement builds the judge's own record, by being checked.** When a
  claim a source judged is later checked against ground truth or independent
  data, the judgement is scored as any report is, in the context of judging
  that kind of claim. That is behaviour over time, the ground the author
  named, and it is the judge's own behaviour, not anyone's opinion of the
  judge. A record earned judging one kind of claim gives nothing in another
  (ADR-0007, section 2).
- **What that record may buy** is what ADR-0008 section 7 allows any record:
  the order in which the source's leads are checked, never how much they
  count. A verified judge's judgement is never admitted as evidence for the
  claim it judges (the first point settled below).

### 4. Popularity is a fact about the voters, never about the world

A tally is knowledge, but of a different thing. "Sixty of the hundred
enrolled sources hold X" is a statement about those sources. A node may hold
it as a belief of its own, with the ballots as its evidence, and it is as
checkable as any count. It is not X, and it is no evidence for X
(AGENTS.md 3 and 8).

- A tally is never written into the belief the votes are about.
- A tally is reported as ADR-0004 reports a population: how many, how
  stable, how contested, with the minority positions kept beside the
  majority's and every figure traceable to the ballots behind it.
- The number of votes, likes or followers a claim or a source has enters no
  weight anywhere.
- A minority judgement is kept. If the later check finds the minority right,
  its members' records rise and the majority's fall, each by its own
  judgement.

### 5. Where a count of votes does decide: choices, not truths

Some questions have no ground truth to check against: which of several leads
to check first with a limited budget, which contexts deserve more of a
node's attention, what a group of people want done. For those a count of
preferences is not a proxy for anything. It is the datum. That is where
voting belongs in the network, and where the Voting repository fits.

- **A node may open a choice to a count.** It declares the question, the
  options, the context the question belongs to, the counting rule and when
  the count closes. Each is appended with who or what declared it. Nothing
  is open to a count unless the node declared it so. These are settings of
  the node's own behaviour; none grants any participant anything.
- **A count decides only the order and share of checks beyond the lot.**
  That is the one choice a node may open to a count: which leads, contexts
  or topics its checks beyond the audits drawn by lot go to first, and in
  what share. It is where ADR-0008 section 7 already lets an order be set,
  and a wrong count there costs attention, not truth. Opening any other
  choice to a count would be a new decision with its own record (the third
  point settled below).
- **The roll is derived, never written.** A source's ballot is counted if,
  when the count closes, the source is verified at this node in the count's
  context (ADR-0007, section 3). The roll is therefore read from the node's
  own record: nobody adds a name to it, a source comes onto it by passing
  the node's checks, and a suspended or revoked source is off it at once.
  Verification is a gate and not a weight: every source on the roll has one
  voice, whatever the size of its record.
- **A count never touches a belief or a trust record.** Its result is a
  record of its own: the question, the roll, the ballots, the rule, the
  result. Because the rule is deterministic, the same ballots under the same
  rule give the same result, so two nodes that differ can see whether they
  differ in ballots, roll or rule (ADR-0008, section 2).
- **A count cannot vote the checks away.** The audits drawn by lot stay
  independent of every vote, as they are of every record (ADR-0007,
  section 8; ADR-0008, section 7). Only checks beyond those are a node's to
  order by a count, and how many of those there are is the node's setting.
- **There is no network-wide result.** Each node counts the ballots it
  received on its own roll. No node, server or person holds the network's
  count, for the reason there is no global graph (ADR-0008, section 2). A
  count that binds several nodes would be a new design with its own record.
- **The counting rule is pluggable and none is built in.** Proportional
  rules are preferred to winner-takes-all, as OPINION: a proportional
  allocation gives a minority its share of the checks, which is what
  AGENTS.md 8 asks for, and it bounds what any bloc can take to its share.

### 6. Many accounts and organised crowds

Names are cheap, and a crowd can be organised. Four separate defences, none
resting on a key or on proof that an account is a person:

- **For beliefs, numbers already count for nothing.** Section 3 gives every
  judgement zero weight, so a thousand false accounts add what one adds.
  Observations from them are unverified until checked, and a declared or
  inferred correlation group counts once (ADR-0007, section 5; ADR-0008,
  section 7).
- **For counts, a voice has to be earned one account at a time.** The roll
  is the sources verified in the count's context (section 5), one ballot
  each per question, so each false account must first pass the node's own
  checks there, and loses its voice when it fails one. That makes many
  accounts costly; it does not make them impossible, and a patient covert
  source can earn a voice as it can earn trust. A copied name is not assumed
  away either (ADR-0007, section 1). What bounds the damage is that a count
  orders checks and moves no belief, that the lot is outside it, and that a
  proportional rule holds a bloc to its share.
- **Voters who move together may be counted together.** A node may declare,
  or infer in the merging direction only, that a set of voters is one
  correlation group. How a group is then counted is the node's electorate
  rule, which is pluggable; the default is one ballot for the group (the
  second point settled below).
- **A hard claim may be judged by a panel drawn by lot.** When a node wants
  people's judgement on a claim it cannot easily check, it may draw a panel
  by lot from its roll rather than take whoever turns up, because a crowd
  that organises itself is the crowd that turns up. The draw is a pluggable
  policy and none is built in; a panel's size is the node's own figure
  (section 8), and a small node may have no roll large enough to draw from
  (the fourth point settled below).

A crowd can still waste a node's attention by raising leads. How many leads
a node holds, and how many it takes from one source or group, are its own
settings (ADR-0008, section 6).

### 7. Drift, switching and changed minds

ADR-0007 section 8 holds for people as for machines: a source that judged
well for a year and then steers is caught by the same lot, the same recency
discount and the same suspension, and its good year cushions nothing.

One difference is in the kind of report, not in who sends it. Two
observations of the same thing that contradict each other are a failure. A
judgement or a preference may honestly change. So a later judgement or
preference that says it replaces an earlier one is recorded as a change of
mind: both are kept, in order, and it is no failure. A reversal that does
not say so is a self-contradiction as ADR-0007 has it. Many changes of mind
in a short span are reported, as `episteme.population` already reports
changed minds, and are not a failure in themselves (the fifth point settled
below).

### 8. Every figure is the node's own

This record adds no figure. How many checks are open to a count, how long a
count stays open, how many leads one source may raise, the size of a panel
and the electorate rule are parameters of the node's `Policy` or of the
count's own declaration, with no default built in. The floors are refusals,
not figures: a judgement's weight on a belief, and vouching's weight on a
trust record, are not small numbers a node may raise. They are absent.

## How the Voting repository could plug in

This section is analysis, not a decision. `dermot-r-cochran/Voting` is read
at its `main` on 5 December 2026 (#32, v0.1.0). Nothing is imported from it,
and the account's rule that neighbouring repositories share ideas and not
code stands.

| Need of section 5 | What Voting has | Fit |
| --- | --- | --- |
| A ballot of graded preferences over options | `Voter` holding a `Score` per `Candidate`; a `Score` is exact and cannot be negative | fits |
| One voter weighs one, however large the scores they write | normalisation: each voter's weights sum to exactly 1, and the total is asserted to equal the number of voters | fits: shouting on a ballot buys nothing |
| A limited number of checks shared out among options | `allocate_slots(voters, candidates, n_slots)`: quota phase, then largest remainder; slots are conserved exactly | fits, with the options as contexts or topics. One candidate may take several slots, which suits "how many checks does each context get" better than "which single lead" |
| A minority keeps its share | proportional by construction | fits |
| Two nodes can compare their counts | deterministic: ordered collections, ties broken by candidate id, the same input always giving the same output | fits ADR-0008 section 2 |
| Fail loudly rather than return a wrong count | invariants are `assert!` in every build; a ballot scoring everything zero is refused | fits AGENTS.md 4 |
| A correlation group of voters counted once | nothing. `Group` there labels candidates, is reported and never affects allocation | **gap**: the node would merge a group's ballots before the count, by its electorate rule |
| A roll, one ballot per voter | nothing: `voters` is whatever the caller passes | **gap**, and rightly the node's: the roll is read from its own record of each source (section 5), which no counting engine could know |
| Ties that nobody can steer | ties go to the lowest candidate id | **caution**: an option's id must be assigned by the counting node. If the sender could choose it, a sender could choose to win ties |
| Voters weighted by their record | nothing: every voter weighs one | not a gap. Weighting a preference by a trust record would spend trust earned in one context in another, which ADR-0007 section 2 forbids |
| The quota | `floor(voters / slots) + 1`, the engine's own formula and not classical Droop, ruled by the author on 24 August 2026 | taken as it is |
| A way in from Python on a small device | a Rust library with no command line, no file format and no binding; GPL-3.0-or-later, where this repository is EPL-2.0 | **gap**. A ballot file in and a result out, run as a separate program, would keep the two apart. That is a new surface in Voting and its own decision there. Whether the two licences allow anything closer is unknown and is not judged here |

Three ideas in `docs/lot-then-vote.md` carry over as ideas, as OPINION:

- **Lot, then vote.** The note's answer to self-selection is that the lot
  chooses who stands and the vote chooses among them. The same order answers
  the organised crowd here: when a node wants people's judgement on a hard
  claim, it draws a panel by lot from its roll rather than taking whoever
  turns up, because a crowd that organises itself is the crowd that turns
  up. A node may do so, as a pluggable policy (the fourth point settled
  below).
- **Synthesis as a briefing.** The note's rules for machine synthesis (every
  claim cited, disagreement kept as structure, interpretation a signed human
  act, dissents published beside it) are the rules section 4 puts on a
  tally, and `episteme.population` already implements them.
- **Sizing.** Where a node wants a size for a panel, the note's cube-root
  rule is one a node could choose. It is the node's figure either way
  (section 8).

`foundation_model/voting.py` in `dermot-r-cochran/foundation-model` weights a
vote by a contributor's tracked reputation. It decides how model updates are
merged, a different question from any here, and this record takes nothing
from it. It is named only so that a reader does not take it for the plug-in.

## How this meets AGENTS.md

- **Principle 2 (belief separation):** a judgement is OPINION about its
  claim and FACT only as "this source said so"; a tally is FACT about the
  voters; neither is recorded as the other.
- **Principle 3 (no silent updates):** popularity updates no belief; a count
  is a record with its roll, ballots and rule.
- **Principle 5 (no drift by exposure):** repetition of a vote, or a
  campaign's momentum, moves nothing; a changed mind is recorded as one.
- **Principle 8 (volume is not truth):** the number of votes never enters a
  weight, and minority judgements and a minority's share of checks are kept.
- **Principle 9 (independence):** standing comes from records any reader
  can trace to checks, not from a list held by an operator.
- **Principle 10 (vendor neutrality):** no platform, identity scheme,
  counting rule or transport is named as required.

## What this does not claim

- **That a hybrid network reasons better than its parts.** That people and
  machines together are a form of intelligence is the author's framing and
  THEORY. Nothing here measures it.
- **Proof of personhood, or resistance to many false accounts in a count.**
  A voice is earned by passing checks, and a patient source can pass them.
  No share of hostile voters is claimed to be tolerated.
- **That the design scales.** That standing earned from behaviour scales
  where hand-set keys, roles and access rules do not is the author's
  principle and THEORY here. No network of any size has been run.
- **A secret ballot.** A ballot is a report and stays on the node that
  received it (ADR-0008, section 3), but that node sees who cast it: the
  roll check needs the name, and a judgement can only build a record if it
  is attributed. Secrecy from the counting node is not offered.
- **That people's reports may be collected.** Whether a person consents, and
  what law applies to holding their ballots and judgements on a device, is
  outside this record and is not settled by it.
- **That undeclared correlation among voters is found.** As in ADR-0007 and
  ADR-0008, a crowd nobody declared and no detector merged counts as many.
- **Anything about elections of people.** `docs/lot-then-vote.md` is about a
  legislature. This record borrows its shape for a node's choices and says
  nothing about public elections.

## Consequences

- Nothing in `episteme` changes on acceptance alone, and nothing changes in
  Voting.
- Settled by the author, 6 December 2026 ("All as recommended"), on the six
  points this record first left open; sections 1 to 7 state them.
- The record stays Proposed until its code and guards exist. That is this
  repository's convention (ADR-0006 and ADR-0007 were accepted once built,
  and ADR-0008 stays Proposed after its rulings), not a ruling of 6 December.
- Guards, to land in `tests/test_edge.py` with the build, as ADR-0006 and
  ADR-0007's did:
  - any number of judgements for a claim leaves the belief it is about
    unchanged (section 3);
  - an endorsement of a source and a flag against one each leave every
    trust record unchanged (section 3);
  - a judgement declared as an observation is admitted no more easily than
    any observation from that source (section 2);
  - a tally is never written into the belief the votes are about
    (section 4);
  - a count's result changes no belief and no trust record, and changes
    which reports the lot draws no more than no count would (section 5);
  - a ballot from a source not verified in the count's context is not
    counted, a source suspended before the count closes is not counted, and
    no call adds a name to a roll (section 5);
  - no role, label or list attached to a source changes what is admitted
    from it or whether its ballot counts (section 1);
  - a stated change of mind is not recorded as a failure, and an unstated
    reversal is (section 7).
- On acceptance, the *Related* sections here and in Voting each gain a line
  for the other, and Voting's note may point here as it points to ADR-0004.

## Settled by the author

The author, 6 December 2026: *"All as recommended"*, on the six points the
first draft of this record left open. Sections 1 to 7 are written to those
answers. Each point is kept below with its options and reasoning, and its
ruling. Nothing in this record is left open.

1. **May a judgement from a verified judge ever be admitted as evidence for
   the claim it judges?**
   (a) Never: a judgement is a lead and builds only the judge's record.
   (b) Yes, at the judge's earned trust in that judging context, once per
   correlation group and under the cap.
   (c) The node's `Policy` chooses, with never as the default.
   *Ruled (a), 6 December 2026, as recommended.* A judge's record is behaviour over time, so (b) is
   not vouching in the strict sense. But judges usually form their view from
   the same public material, a common cause nobody declared, so many good
   judges are less independent than their records suggest.
2. **In a count, how do voters in one correlation group count?**
   (a) One ballot for the group, merged by the node's electorate rule.
   (b) One ballot per voter on the roll, whatever the group.
   (c) Pluggable, with (a) as the default.
   *Ruled (c), 6 December 2026, as recommended.* Copies of one model are one voice. A family or a
   party is arguably several people who agree, and a node whose voters are
   people may reasonably choose (b).
3. **What may a count decide?**
   (a) Only the order and share of a node's checks beyond the lot.
   (b) Any choice the node's person declares open to it.
   (c) Nothing yet: counts are recorded and decide nothing.
   *Ruled (a) first, 6 December 2026, as recommended.* It is the one place ADR-0008 already allows an
   order to be set, and a wrong count there costs attention, not truth.
4. **Who judges a hard claim: whoever turns up, or a panel drawn by lot?**
   (a) A node may draw a panel by lot from its roll, as a pluggable policy
   with none built in.
   (b) Always whoever turns up.
   (c) The lot is required for any judgement that is scored.
   *Ruled (a), 6 December 2026, as recommended.* It is the author's own lot-then-vote order and the
   strongest answer here to an organised crowd, but a small node may have no
   roll large enough to draw from.
5. **Is a changed mind a failure?**
   (a) A stated change of a judgement or preference is recorded and is no
   failure; an unstated reversal is a self-contradiction.
   (b) Every reversal is a failure, as for observations.
   (c) No reversal of a judgement or preference is ever a failure.
   *Ruled (a), 6 December 2026, as recommended.* Under (b) nobody could learn; under (c) a covert
   source could say both things and be held to neither.
6. **ADR-0007 section 1 has a person enrol each source by hand, and refuses
   a report from a source nobody enrolled. Enrolment grants no trust, but
   it is a hand-kept list at the door, which the author's principle of
   5 December says does not scale. What becomes of it?**
   (a) A node may record a new source by itself on its first report, under
   its own `Policy`. The source starts neutral and unverified exactly as an
   enrolled one does, its reports are leads only, and how many unknown
   sources and leads a node holds is its own setting. A person may still
   revoke.
   (b) Keep enrolment by hand, as a limit on a node's attention rather than
   a grant of trust.
   (c) Pluggable, with (b) as the default until (a) is built and guarded.
   *Ruled (a), 6 December 2026, as recommended, by a short record of its
   own that amends ADR-0007: ADR-0010.* Since enrolment gives nothing,
   admitting unknown sources as leads gives nothing away, and it removes
   the last hand-kept list. This record does not depend on the answer: its
   roll is read from verification either way.
