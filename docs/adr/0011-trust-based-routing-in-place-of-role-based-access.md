# ADR-0011: Trust-based routing takes the place of role-based access, and what is public is published statically

- **Status:** Proposed
- **Date:** 2026-12-08
- **Depends on:** ADR-0007 (Accepted, 23 November 2026), and ADR-0008,
  ADR-0009 and ADR-0010 (all Proposed).

## Context

The author, 5 December 2026: *"Trust based on manual configuration of
cryptographic keys, role based access and network security access rules is
not scalable."*

The author, 8 December 2026: *"Replaced a static security architecture and
role based access with trust based routing"*. Then: *"That being said. I use
a static website by default, but role based access can get complicated and
hard to scale."* Then: *"So excess complexity is itself a vulnerability and
can fail both ways; either too open or too closed."* And, as the test for
the design: *"as simple as possible but no simpler than that"* (he gave it
as a quote from Einstein; the wording is the common paraphrase). He asked
that the risks and the benefits both be considered.

This record reads those sentences together as follows.

The reading is
Claude's, and the points it turns on are put to the author at the end.

- **Static publishing is the default and stays.** What is meant for anyone
  is published as fixed, read-only content. Reading it needs no account, no
  role and no decision, so there is nothing there to administer.
- **Trust-based routing replaces the access decisions roles used to make.**
  Where a decision is needed (whose report is heard, who is asked, what is
  sent to whom), the deciding node makes it from its own record of how a
  source has behaved, never from a role, a list or a network rule.
- **Complexity is weighed on both sides.** It is the charge against
  role-based access, and it applies just as much to what replaces it. A
  mechanism is kept only if it earns its place, and a safeguard that is
  needed is not dropped to look simple.

A static security architecture does three jobs with one tool, an assignment
made in advance by a person. It says who may contribute to what (integrity),
who may read what (confidentiality), and who may administer (authority).
Network rules add a fourth: who may connect at all. This record takes each
job in turn, because trust-based routing answers them unequally.

The following are FACT about the code as it stands (`main` at #61):

- Nothing in `episteme` holds a role. The only labels a person can attach to
  a source are the free-text reason it was enrolled and a correlation group,
  and neither changes what is admitted from it
  (`test_a_route_names_what_a_belief_relies_on_and_never_who_may_send`).
- `episteme.edge.Route` is a person's declaration that items of one kind
  bear on one belief, in a context, relying on named facets of trust. It
  names no source. The weight an item is admitted at is the receiving
  node's own record for that (source, context), the least of the relied-on
  facets that have been checked (ADR-0007, section 2).
- Routing today runs one way: inward. Nothing in `episteme` sends a packet
  or chooses a recipient, and the module opens no listener. There is no
  code that decides what a node sends to whom.
- `Policy` has ten fields and no defaults. A node also supplies a comparator
  and a drift measure per kind of observation, and its routes.
- Where no integrity check is enrolled for a source, a report under its name
  from anyone is admitted once at that source's weight, within the caps, and
  one that contradicts the source's earlier report suspends it
  (`test_a_name_with_no_verifier_can_be_spent_and_suspended_by_whoever_claims_it`).
  ADR-0007 section 1 already says a name is a claim; the test shows what the
  claim can cost.

## Decision

### 1. What is public is published statically, and reading it is no decision

Material a node or its person means for anyone is published as static,
read-only content. No trust is needed to read it and none is gained by
publishing it: a reader node that takes a static publication as a source
holds it to ADR-0007 like any other, neutral and unverified until its own
checks say otherwise. Trust is needed to be believed, never to read what is
public.

A static publication depends on no trust state, so it stays readable when
every source a node hears is suspended. That is the availability floor on
the reading side.

### 2. Trust-based routing: a route says what a decision relies on, never who may

Every decision a role would have settled in advance is made by the deciding
node, at the time, from its own record per (source, context, facet). There
are three such decisions.

| Decision | What a role-based design asks | What routing asks | State |
| --- | --- | --- | --- |
| **Admit**: whose report bears on a belief, at what weight | is the sender in a role that may write here? | which facets does this belief rely on, and what has this source's behaviour earned on them in this context? | built (`Route`, ADR-0007) |
| **Ask**: which source a node turns to first for a check or a question | who is the designated authority? | whose record suggests the check is most worth making? Order only, never weight; the lot stays independent (ADR-0008, section 7) | ruled, not built |
| **Share**: what that is not public a node sends, and to whom | is the reader in a role that may read this? | nothing by default: public or kept on the device (section 4) | deliberately not built; the weakest case |

A route names a kind, a context and the facets relied on. It names no
source, role or group, so nobody holds a place in it and nobody can be given
one. Standing is the current state of a record and is lost when the record
says so. This extends ADR-0009 section 1 (*no role, group membership or list
confers standing*) from people to every source and every decision.

### 3. Reaching a node is not standing with it

A network rule decides who may connect. Here, being able to reach a node
earns a source nothing: an unknown name is refused, or recorded as a lead
only once ADR-0010 is built. Protections below the node (transport
encryption, the device's own file permissions, who can alter the ledger
file) are outside this record. They may be used, they protect a channel or a
device, and they grant no standing. This record does not claim to replace
them, and nothing in this repository tests them.

### 4. Confidentiality: the answer is two classes, and the middle is kept small

This is where trust-based routing is weakest, and the record says so rather
than stretching the mechanism.

- **A record of accuracy says nothing about discretion.** Trust here is
  earned by reports that held up. Whether a recipient keeps a confidence is
  a different behaviour, and a leak is seldom visible to the node that
  shared. A facet that cannot be checked cannot be earned.
- **Disclosure cannot be undone.** A wrongly admitted report is countered by
  later evidence and listed for review. Nothing recalls what was sent.

So the default has two classes and no third. What is public is published
statically (section 1). Everything else stays on the device, as ADR-0008
section 3 already has it: beliefs, trust and the ledger never cross. The
middle class, material shared with some and not others, is where role-based
access lived and grew. It is not given a mechanism by default.

No share mechanism is specified or built now. That is the simplest design
that drops no safeguard, since keeping material on the device is the safe
side. If a concrete need for the middle class is shown, it gets a record of
its own, and that record is bound by one constraint set here: sharing fails
closed. A facet the share relies on that has never been checked means no
share, which is stricter than admission, where an unchecked facet neither
raises nor lowers.

### 5. A static floor may refuse and can never grant

Routing on a record gives bounds that hold on the evidence so far. Some
refusals should hold whatever the evidence. A node may therefore keep a
floor: a short, hand-kept list of refusals by kind of item, context or
action (for example, that no report from the network is ever taken as
ground truth for a named safety limit).

- **It only refuses.** No entry admits anything, raises a weight or lifts a
  suspension, so the floor cannot become a role table by another name.
- **No record lifts it.** However long a source's good run, a floor entry
  stands until a person removes it, by an appended entry with a reason.
- **It is pluggable and none is built in**, beyond what already cannot be
  set away: ADR-0007 section 10's floors and the refusal of a revoked name.
- **Its size is a cost.** A floor that grows is the static architecture
  returning, with its complexity (section 7).

### 6. When trust drops, a node hears less and says so

A node with no verified source in a context keeps its beliefs where they
are, goes on taking its own observations, and holds what arrives as leads.
It never falls back to admitting unverified reports. Asked about that
context it can say that it is hearing no one there, which is the honest
answer and not a fault.

The same strictness can be turned against a node. Suspension is lifted only
by ground truth, which may be scarce at the edge, and the last FACT in
*Context* shows a source can be suspended by someone else speaking under its
name. An integrity check for that source closes this, which is exactly the
part ADR-0007 section 1 leaves to a signature: it protects the source's
record from impersonation and adds no weight. A node chooses, per source,
between that key to look after and that exposure.

### 7. Complexity is counted as a risk, in both directions

The author's principles of 8 December 2026 are taken as rules for this
design, not only as the case against the one it replaces.

- **As simple as possible, but no simpler.** Each mechanism here was put to
  that test. Share routes failed it and are left out (section 4): nothing
  needs them yet. The refusing floor passed it (section 5): without it
  there is no answer that holds whatever the evidence. Nothing is added to
  admission, suspension or the lot, and no floor of ADR-0007 is given up.

- **Both failures are named for every setting.** A role table fails open
  through grants nobody remembers and fails closed by locking out the person
  who needs in. A `Policy` fails open through an audit rate set too low, a
  comparator too lax or a context drawn too wide, and fails closed when
  every source is suspended and the node is deaf.
- **Both failures are made visible.** A node can report, computed when asked
  for and kept in no new store (ADR-0008, section 5), how much it is not
  hearing (contexts with no verified source) and how much it has admitted
  that no ground truth has yet touched. Neither figure has a built-in
  limit; they exist so that a drift toward either side is seen.
- **Every admission can be explained from one node's own ledger.** If
  answering "why was this heard, and that not" needs more than the appended
  entries for that source and context, the mechanism has grown too far
  (AGENTS.md 6).
- **A new setting has to earn its place.** A setting that can be derived
  from one already there is derived, as the cut for agreement is derived
  from `failure_multiple` (ADR-0007, section 4).

### 8. Authority stays local, and every figure is the node's own

One role is left, and it is deliberately small: the person who looks after a
node. They set its `Policy`, record ground truth, revoke, and keep its floor,
for that node only (ADR-0009, section 1). They hold no standing at any other
node. Whoever supplies a node's ground truth shapes its trust; that is a
concentration of authority this design keeps and confines, and does not
remove.

This record adds no figure. Anything it needs is a setting of the node's
`Policy`, within ADR-0007 section 10's floors, or is fuzzy.

## Benefits and risks

Each line says what kind of claim it is (AGENTS.md 2). Nothing here is
measured unless a test is named.

### Benefits

| Benefit | Kind |
| --- | --- |
| No standing credential to steal. A copied key or an assumed role grants no weight; signed and unsigned reports weigh the same (`test_a_signature_never_changes_an_items_weight` in `tests/test_edge.py`). | FACT for weight; THEORY as a security property |
| Nothing is kept per pair of participants. No role table, key roll or rule set grows with who knows whom; what a person sets grows with nodes and kinds of observation. | THEORY; no scaling measurement exists (ADR-0009 says the same) |
| Standing is current. It falls within a few failed checks and is suspended on one ground-truth failure, where a role lasts until someone remembers to remove it. | FACT for the mechanism (ADR-0007's guards) |
| A compromised insider is not trusted on the strength of its place. Checks never stop, and a good record buys no exemption from the lot. | FACT for the lot; THEORY for what it catches |
| Weight is a degree per context and facet, so a source can be relied on for a survey and not for an alarm without a role for each case. | FACT |
| People and machines are held to one rule. | Design intent (ADR-0009) |
| Static publishing has no access decision to get wrong and no trust state to depend on, and suits intermittent links and small memory. | THEORY; not measured here |

### Risks

| Risk | What bounds it | What is left |
| --- | --- | --- |
| **Cold start.** A new node hears nobody, and agreement among unverified sources verifies nothing, so a network of new nodes with no ground truth never starts. | The node's own observations and ground truth; ADR-0010's leads. | Ground truth is the manual step that remains. The claim is that it scales with contexts checked, not with participants. THEORY. |
| **The slow covert node.** A good record, then a subtle switch. | Audits by lot, drift and self-contradiction checks, discounting, the ceiling, suspension (ADR-0007, section 8). | A source that lies rarely, or only where nothing can be checked, may last. What cannot be checked can never be routed on: it stays a lead for good, which limits coverage. |
| **Many names and hidden common causes.** | Numbers count for nothing in a belief; declared groups count once; a cap per group. | Each undeclared group gets its own cap, so patient false names that are each verified can corroborate one another. No resistance to any share of hostile sources is claimed. |
| **No guarantee in advance.** A role table can state "X cannot write Y" before anything happens. Routing states what the record showed. | ADR-0007 section 10's floors; the refusing floor of section 5. | For anything safety-critical the floor is the answer, and it is static. |
| **Audit and compliance.** A reviewer who expects named roles, least privilege and separation of duties will not find them. | Every admission, check, suspension and revocation is an appended, attributed entry; "why was this heard" is answerable after the fact. | "Who could do this" has no list to read, only records to evaluate. No mapping to any compliance scheme is claimed. |
| **Availability.** Trust that falls fast can leave a node deaf, and section 6's impersonation can be used to deafen it. | Own observations, static publication, an integrity check where a source matters. | Lifting a suspension needs ground truth, which may be far away. |
| **Confidentiality.** | Two classes only: public, or kept on the device (section 4). | Where the middle class is truly needed, this design offers nothing yet, which is less than a role table does, and says so. |
| **Complexity moved, not removed.** Ten `Policy` fields without defaults, comparators and routes per kind, and one node's settings can be wrong silently. | Section 7; `Policy` refuses settings that change what the mechanism means (ADR-0007's guard). | A setting inside the floors can still be too lax or too strict for its context, and only use will show it. |
| **A record about a person is personal data, and it is append-only.** | Nothing here. | Consent and erasure are unanswered, as ADR-0009 already states. |

OPINION, from that table: the exchange is a good one for the admit decision,
which is the one this repository has built and guards. It is unproven for
the ask decision and absent for the share decision. The design is strongest
when most material is either public or kept on the device, and it should
not be stretched to cover the middle by adding machinery.

For orientation only, and not re-read for this record: per-request decisions
from current signals are the idea behind zero-trust architectures, which
still rest on authenticated identity; the growth of roles past what anyone
can review is commonly called role explosion; cheap false identities are the
Sybil attack; a source that behaves well and then switches is called an
on-off attack in the trust-management literature. No result from that work
is relied on here.

## How this meets AGENTS.md

- **Principle 3 (no silent updates):** standing changes only by appended,
  attributed entries; the floor changes the same way.
- **Principle 5 (no drift by exposure):** time in a role, or time online,
  earns nothing.
- **Principle 6 (minimal, auditable):** section 7 makes the size of the
  mechanism a thing to be watched.
- **Principle 7 (tests over claims):** each benefit and risk is marked FACT
  with its test, or THEORY.
- **Principle 10 (vendor neutrality):** no identity provider, policy engine,
  host or transport is named.

## What this does not claim

- **That trust-based routing is more secure than role-based access.** The
  two fail differently. No comparison has been measured.
- **That it scales.** The argument is about what has to be kept by hand.
  Nothing has been run at any size.
- **That device and transport protections are unnecessary** (section 3).
- **That confidential material is protected by a trust record** (section 4).
- **That any compliance requirement is met.**
- **Anything about the author's own website or any deployed system.** The
  record takes his sentence as the principle and describes no system.

## Consequences

- Nothing in `episteme` changes on acceptance alone. As ADR-0008 to ADR-0010
  do, the record stays Proposed until what it adds is built. That is the
  repository's convention, not a ruling.
- Tests that hold against today's code, in `tests/test_edge.py`:
  - a route has nowhere to name a source, a role or a list, and the label a
    source was enrolled under changes nothing admitted from it (section 2):
    `test_a_route_names_what_a_belief_relies_on_and_never_who_may_send`;
  - the limit of section 6, as it stands:
    `test_a_name_with_no_verifier_can_be_spent_and_suspended_by_whoever_claims_it`.
    This pins a known limit, not a wanted property. A change that closes the
    limit changes this test in the same pull request.
- Guards to land with the build:
  - a floor entry refuses whatever the source's record, and no call makes a
    floor entry admit, raise or lift anything (section 5);
  - nothing but a packet of ADR-0006's items leaves a node (section 4);
  - with no verified source in a context, no report is admitted there and no
    belief moves (section 6);
  - the two figures of section 7 are computed from the memory and the ledger
    and add no store.
- Its wording was chosen by Claude on 8 December 2026 to carry the author's
  sentences of that day; it is his to amend.

## Points for the author's ruling

Sections 1 to 8 are written to the recommended answer in each case.

1. **What does "replaced" cover?**
   (a) Decisions between participants: admit, ask, share. Device and
   transport protections stay outside and grant no standing.
   (b) Every protection, including those below the node.
   *Recommended: (a).* Nothing here could carry (b), and nothing tests it.
2. **Material that is neither public nor kept on the device.**
   (a) No such class: public or local, nothing between.
   (b) Share routes, pluggable, none built in, failing closed on an
   unchecked facet.
   (c) Shared at the recipient's trust weight, as reports are admitted.
   *Recommended: (a) for now.* (c) treats accuracy as discretion. (b) is a
   mechanism nothing needs yet, so by the author's test it waits for a
   shown need and a record of its own, bound to fail closed (section 4).
3. **A static floor.**
   (a) None beyond ADR-0007 section 10.
   (b) A pluggable floor that only refuses, none built in.
   (c) A built-in list.
   *Recommended: (b).* It is the one addition that passes the test: (a) is
   simpler but leaves no answer that holds whatever the evidence, and (c)
   builds in a list nobody has asked for.
4. **A context with no verified source.**
   (a) Hold beliefs, take leads, report that no one is heard.
   (b) Let a node's `Policy` admit unverified reports at a low weight.
   *Recommended: (a).* (b) breaches an ADR-0007 floor.
5. **Suspension through impersonation where no integrity check is enrolled.**
   (a) Leave ADR-0007 section 8 as it is, state the limit, and let a node
   enrol an integrity check for a source it cannot afford to lose.
   (b) Let a `Policy` have an unverifiable self-contradiction lower a record
   without suspending.
   *Recommended: (a).* (b) fails open: it gives a real covert source a way to
   contradict itself cheaply. The cost of (a) is a key to look after for
   that source, which is the cost the author's principle warns about, so it
   is his to weigh.
6. **The two figures of section 7 (how much is unheard, how much admitted
   weight is untouched by ground truth).**
   (a) Computed on request, no limit built in.
   (b) Not provided.
   *Recommended: (a).* They are what makes "too open" and "too closed"
   visible, and they cost no store and no setting.
