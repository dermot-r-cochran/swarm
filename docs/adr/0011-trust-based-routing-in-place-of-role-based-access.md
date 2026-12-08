# ADR-0011: Trust-based routing takes the place of role-based access, and what is public is published statically

- **Status:** Accepted (built 8 December 2026 on the author's rulings and
  his "Yes" to the build that day; see *Consequences*)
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

Two further sentences the same day set the threat this record is held to:
*"Assume that existing asymmetric cryptography can be broken and that the
AES standard has a secret back door"*, and *"Context is Edge AI where even a
remote LLM could be impersonated"*. Sections 9 and 10 take them up.

This record reads those sentences together as follows. The reading is
Claude's; the points it turns on were put to the author and are settled at
the end.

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

The following were FACT about the code when this record was written (`main`
at #61, with the change of #62 where a bullet says so). What was built
afterwards is in *Consequences*:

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
- A report under a source's name from anyone who can pass, or is not asked
  for, its integrity check is taken as that source's. ADR-0007 section 1
  already says a name is a claim. Until this record's change of 8 December
  2026, a forged report that contradicted the source both suspended it and
  was applied at the weight the source had held. It now suspends and moves
  nothing (`test_a_report_that_gets_its_source_suspended_moves_no_belief`).
- A hypothesis in a report, which is where a language model's output
  arrives, is held as a `Claim` and never stored as a belief
  (`test_a_hypothesis_is_held_as_a_claim_and_never_stored_as_a_belief`).
- The one integrity scheme in the package is HMAC with SHA-256. The lot for
  audits is a SHA-256 hash keyed by a salt that stays on the node. No
  asymmetric scheme and no AES is used anywhere in `episteme`.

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

### 4. Confidentiality rests on material not moving

This is where trust-based routing is weakest, and the record says so rather
than stretching the mechanism.

- **A record of accuracy says nothing about discretion.** Trust here is
  earned by reports that held up. Whether a recipient keeps a confidence is
  a different behaviour, and a leak is seldom visible to the node that
  shared. A facet that cannot be checked cannot be earned.
- **Disclosure cannot be undone.** A wrongly admitted report is countered by
  later evidence and listed for review. Nothing recalls what was sent.
- **Encryption is not counted on** (section 9). What travels is taken to be
  readable by someone it was not meant for.

So there are two classes and no third, and the line between them is whether
the material moves. **Whatever leaves a device is treated as published.**
Everything else stays on the device, as ADR-0008 section 3 already has it:
beliefs, trust and the ledger never cross. The middle class, material shared
with some and not others, is where role-based access lived and grew. The
need for it is reduced by three habits, in this order, and the first two
need no mechanism at all:

1. **Answer the question; do not hand over the data.** The node computes on
   its own device and sends the result, as a packet already carries a digest
   of a list and not the list. The node asks itself one thing of anything it
   sends: would it publish this?
2. **Publish later.** Much confidentiality is temporary. Material stays on
   the device until it can be public and then goes out statically.
3. **Hold less.** A device can be taken, and encryption at rest is not
   counted on, so what a node no longer needs it does not keep. This is
   about raw material; the beliefs, the revisions and the ledger stay
   append-only (ADR-0002).

No share mechanism is specified or built now. That is the simplest design
that drops no safeguard. If a concrete need for the middle class is shown,
it gets a record of its own, bound by what is set here. It fails closed: a
facet the share relies on that has never been checked means no share, which
is stricter than admission. Discretion has to be made checkable before it is
relied on, for example by giving each recipient a distinguishably marked
copy so that a leak that surfaces counts against that recipient. What is
shared is bounded by what the recipient's record has earned. And it can
protect nothing on a channel others can read. That is real machinery, which
is why it waits.

### 5. A static floor may refuse and can never grant

Routing on a record gives bounds that hold on the evidence so far. Some
refusals should hold whatever the evidence. A node may therefore keep a
floor: a short, hand-kept list of contexts in which no source's report is
admitted, each a kind of observation or a kind narrowed as a route narrows
it (for example, the readings behind a named safety limit, which the node
takes only from its own instruments). A refused kind covers every narrowing
of it. The node's own observations are not a source's reports and still
count.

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

The same strictness can be turned against a node by someone speaking under
a source's name. Two changes, built with this record on the author's word
(8 December 2026, "Both, as recommended"), narrow that without resting on a
key:

- **A source suspended in a round is silenced in that round.** A report is
  weighed when it arrives, before the round's checks. A source those checks
  suspend is unverified at once (ADR-0007, section 8), so what it sent in
  the same round is a lead and moves no belief. A forged contradiction can
  therefore no longer spend the record of the source it impersonates.
- **Where the node states a channel, the source is the name with the
  channel.** The channel is the receiving node's own statement of how a
  packet reached it (a port, a link it hears directly), never anything read
  from the packet. A known name arriving by a channel it was not recorded
  on is another source: unknown, refused today, and a neutral lead once
  ADR-0010 is built. It holds none of the first one's record and can
  neither spend nor suspend it. This adds no setting.

What is left is stated, not solved. Someone on the same channel as a
source, using its name, can still get it suspended, and only ground truth
lifts a suspension. Suspending is the right response: the node cannot tell
the two apart, and a name two parties speak under is not a source it can
weigh. The cost is availability, never a moved belief. Telling sources
apart by the style of their reports was considered and left out: it can be
imitated, and it would add machinery that fails section 7's test.

### 7. Complexity is counted as a risk, in both directions

The author's principles of 8 December 2026 are taken as rules for this
design, not only as the case against the one it replaces.

- **As simple as possible, but no simpler.** Each mechanism here was put to
  that test. A share mechanism failed it and is left out (section 4):
  nothing needs it yet. The refusing floor passed it (section 5): without it
  there is no answer that holds whatever the evidence. Nothing is added to
  admission, suspension or the lot, and no floor of ADR-0007 is given up.

- **Both failures are named for every setting.** A role table fails open
  through grants nobody remembers and fails closed by locking out the person
  who needs in. A `Policy` fails open through an audit rate set too low, a
  comparator too lax or a context drawn too wide, and fails closed when
  every source is suspended and the node is deaf.
- **Both failures are made visible.** A node can report (`EdgeNode.hearing`),
  computed when asked for and kept in no new store (ADR-0008, section 5),
  how much it is not hearing (contexts of its routes in which no source
  would be admitted now) and how much weight it has admitted from sources
  that no ground-truth check has yet found right in that context. Neither figure has a built-in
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

### 9. The design is held to the assumption that the ciphers fail

The author's assumption, 8 December 2026: existing asymmetric cryptography
can be broken, and AES has a secret back door. It is taken as given. Nothing
here argues whether it is true.

Read plainly, it means: a signature under an asymmetric scheme can be
forged, a key agreed that way can be learned, and anything encrypted with
AES in transit or at rest can be read by whoever holds the back door. Hashes
are not named by the assumption. The design does not lean on that gap: it
treats any integrity check as one that may be forged.

| Mechanism | Under the assumption | Why it holds, or what changes |
| --- | --- | --- |
| Weight of a report | holds | No weight ever came from a signature (ADR-0007, section 1; `test_a_signature_never_changes_an_items_weight`). |
| Integrity check on a packet | fails as a barrier | A forger passes it, so every source is in the position of one with no check: section 6. The check still catches accidental damage. It was never a ground for trust and is not made one. |
| Name plus channel | holds only for a channel the node observes itself | A port or a link the node hears directly is its own observation. A channel that is known only by a cryptographic session is no channel: every such arrival is one channel, shared with whoever can forge the session. |
| Suspension, ceiling, caps, audits, consistency | hold | They are arithmetic on the node's own ledger. They bound what a forged report can do: one admission per group per round, the cap per group and belief, the ADR-0005 cap per record. |
| The lot for audits | holds as far as the salt does | It rests on a hash and on a salt that never leaves the node. Where a platform's random source is itself built on AES, how unpredictable the salt is under the assumption is unknown; a node may supply its own salt. |
| The ledger and the revision history | hold | Append-only by schema, not by cryptography. They are as safe as the device is. |
| Kept on the device | holds only while the device is held | Encryption at rest is not counted on, so a taken device is a read device. Hence *hold less* (section 4). |
| Encrypted transport | fails | Hence *whatever leaves a device is treated as published* (section 4). Encryption may still be used; nothing is rested on it. |
| Static publication read over a network | integrity in transit fails | A reader may be served altered pages. It treats a publication as a source, checked like any other, so altered content shows as a source that stopped holding up. Who reads what is not hidden, and never was claimed to be. |
| The software on a device | outside this record | Signed updates and secure boot rest on the same ciphers. ADR-0007 already assumes a device can be held and changed by someone else. |

OPINION: the assumption costs this design little because the design was
built to rest on behaviour. What it removes is the last comfort in section
6: an integrity check does not close impersonation. What closes part of it
is the channel, and what bounds the rest is that a forged report can
suspend a source but cannot be believed in its place for long.

### 10. A remote model is a source like any other

The author, 8 December 2026: *"Context is Edge AI where even a remote LLM
could be impersonated."* With section 9, nothing identifies a remote model
but what it says: an endpoint, a certificate and an API key are claims.

- **A remote model is recorded as a source**, by name and channel, neutral
  and unverified, and held to ADR-0007 whole. Being a model from a known
  maker is not a trust class, as being a person is not (ADR-0009, section
  1).
- **What it says arrives as proposals.** A hypothesis is held as a claim and
  never stored as a belief (ADR-0006; the FACT in *Context*). So a model
  that is impersonated can, today, add claims for a person to read and
  nothing else.
- **A node that wants to rely on a kind of model output declares it**, as a
  kind with a route, a context and a comparator of its own. The output then
  earns weight only as any report does: by holding up against the node's
  own rules and observations, independent sources and ground truth.
  Agreement between copies of one model is one correlation group and counts
  once (ADR-0007, section 5).
- **When its answers drift or contradict local checks**, nothing special
  happens, which is the point. A mismatch with the node's own observation
  is a dispute and lowers the record. Self-contradiction and drift suspend
  it, and what it sent in that round moves nothing (section 6). Beliefs it
  touched are listed for review and none is recomputed. Only ground truth
  brings it back.
- **The node must be able to do its work with the model silent.** A node's
  own rules and observations come first, as `--rules-first` already has a
  hybrid-agent run, and a remote model is an addition. With the model
  suspended or unreachable, the node carries on and reports the questions
  it could not answer as unknown.
- **What is sent to a remote model has left the device** and is treated as
  published (section 4). A node does not put into a prompt what it would
  not publish.

An impostor that answers well for a long time and then turns is the covert
node of ADR-0007 section 8, and has no better remedy here than there.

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
| Little is lost if the ciphers fail (section 9): no weight, cap, check or record rests on one. | FACT that no weight does (the test above); the rest is a reading of the code, not an attack tried |

### Risks

| Risk | What bounds it | What is left |
| --- | --- | --- |
| **Cold start.** A new node hears nobody, and agreement among unverified sources verifies nothing, so a network of new nodes with no ground truth never starts. | The node's own observations and ground truth; ADR-0010's leads. | Ground truth is the manual step that remains. The claim is that it scales with contexts checked, not with participants. THEORY. |
| **The slow covert node.** A good record, then a subtle switch. | Audits by lot, drift and self-contradiction checks, discounting, the ceiling, suspension (ADR-0007, section 8). | A source that lies rarely, or only where nothing can be checked, may last. What cannot be checked can never be routed on: it stays a lead for good, which limits coverage. |
| **Many names and hidden common causes.** | Numbers count for nothing in a belief; declared groups count once; a cap per group. | Each undeclared group gets its own cap, so patient false names that are each verified can corroborate one another. No resistance to any share of hostile sources is claimed. |
| **No guarantee in advance.** A role table can state "X cannot write Y" before anything happens. Routing states what the record showed. | ADR-0007 section 10's floors; the refusing floor of section 5. | For anything safety-critical the floor is the answer, and it is static. |
| **Audit and compliance.** A reviewer who expects named roles, least privilege and separation of duties will not find them. | Every admission, check, suspension and revocation is an appended, attributed entry; "why was this heard" is answerable after the fact. | "Who could do this" has no list to read, only records to evaluate. No mapping to any compliance scheme is claimed. |
| **Availability.** Trust that falls fast can leave a node deaf, and impersonation on a shared channel can be used to deafen it (section 6). | Own observations, static publication, the channel as part of the source, and a forged report moving nothing. | Lifting a suspension needs ground truth, which may be far away. No integrity check is counted on to prevent it (section 9). |
| **Confidentiality.** | Two classes only: whatever leaves is public, the rest is kept on the device, and the device holds less (section 4). | Where the middle class is truly needed, this design offers nothing yet, and says so. A taken device is a read device. |
| **An impersonated remote model.** | Its output is a claim; a declared kind earns weight only by checks; the node works without it (section 10). | A patient impostor is the covert node again. A node that leans on a model for work its own rules cannot check has no check to catch it with. |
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
- **That device and transport protections are unnecessary** (section 3), or
  that any cipher is in fact broken (section 9 takes an assumption as given).
- **That the design has been attacked.** Section 9 is a reading of the code
  against an assumption. No forgery or break was attempted.
- **That confidential material is protected by a trust record** (section 4).
- **That any compliance requirement is met.**
- **Anything about the author's own website or any deployed system.** The
  record takes his sentence as the principle and describes no system.

## Consequences

- Accepted on 8 December 2026. The author ruled on every open point that
  day ("Yes, as recommended"), approved the record (#62), and said "Yes" to
  building the rest, which is done in the same change as this line. That
  follows the repository's convention that a record is accepted once its
  code and guards exist. ADR-0008, ADR-0009 and ADR-0010, which this record
  leans on, stay Proposed until their own builds; nothing built here needs
  theirs.
- What was built, all in `episteme/edge.py`, with no new setting in
  `Policy`:
  - a source suspended in a round is silenced in that round, and a source
    may be a name with a channel: `EdgeNode.receive` takes an optional
    `channel` and `source_id` joins the two (section 6; #62);
  - the floor: `SourceLedger.refuse` and `lift_refusal`, each an appended
    entry with a reason, and `is_refused` (section 5);
  - the two figures: `EdgeNode.hearing`, read from the routes, the ledger
    and the memory when asked for (section 7).
  Nothing was built for section 10, because a declared kind of model output
  needs only what any report needs: a route and a comparator. Nothing was
  built for sharing (section 4), deliberately. The ask decision of section
  2 belongs to ADR-0008 section 7 and waits for that build.
- Its guards are in `tests/test_edge.py`, one for each:
  - a route has nowhere to name a source, a role or a list, and the label a
    source was enrolled under changes nothing admitted from it (section 2):
    `test_a_route_names_what_a_belief_relies_on_and_never_who_may_send`;
  - the module sends nothing and opens no listener, so nothing leaves a
    device but a packet a caller chose to send (section 4):
    `test_the_edge_module_sends_nothing_and_opens_no_listener`;
  - a refusal holds whatever the source's record, changes no record,
    survives a restart, and no call makes the floor admit or raise anything
    (section 5):
    `test_the_floor_refuses_whatever_the_record_and_can_never_grant`;
  - a report that gets its source suspended moves no belief, with or
    without an integrity check the forger can pass (sections 6 and 9):
    `test_a_report_that_gets_its_source_suspended_moves_no_belief`;
  - a known name on another channel is another source and can neither spend
    nor suspend the first (section 6):
    `test_a_known_name_on_another_channel_is_another_source`;
  - with no verified source in a context nothing is admitted there, no
    belief moves, and the node reports the context as unheard (sections 6
    and 7):
    `test_with_no_verified_source_nothing_is_admitted_and_the_node_says_so`;
  - admitted weight that no ground truth has touched is visible, and is
    read from the two stores and kept in no other (section 7):
    `test_admitted_weight_no_ground_truth_has_touched_is_visible_and_kept_in_no_store`;
  - a remote model's declared output is a lead until the node's own check
    verifies it, copies of one model count once, what it proposes is a
    claim, a contradiction suspends it and moves nothing, and the node's
    own observations go on counting with it silent (section 10):
    `test_a_remote_model_is_a_source_like_any_other`.
- Not guarded, because they are habits and not mechanisms: *publish later*
  and *hold less* (section 4), and what a caller puts into a prompt
  (section 10). No test can hold them.
- Settled by the author, 8 December 2026 ("Yes, as recommended"), on every
  point this record first left open; the last section states them.
- Its wording was chosen by Claude on 8 December 2026 to carry the author's
  sentences of that day; it is his to amend.

## Settled by the author

The author, 8 December 2026: *"Yes, as recommended"*, on the points this
record left open. Point 5 he had settled earlier the same day. Sections 1 to
10 are written to those answers. Each point is kept below with its options
and reasoning, and its ruling. Nothing in this record is left open.

1. **What does "replaced" cover?**
   (a) Decisions between participants: admit, ask, share. Device and
   transport protections stay outside and grant no standing.
   (b) Every protection, including those below the node.
   *Ruled (a), as recommended.* Nothing here could carry (b), and nothing tests it.
2. **Material that is neither public nor kept on the device.**
   (a) No such class: public or local, nothing between.
   (b) Share routes, pluggable, none built in, failing closed on an
   unchecked facet.
   (c) Shared at the recipient's trust weight, as reports are admitted.
   *Ruled (a) for now, as recommended.* (c) treats accuracy as discretion. (b) is a
   mechanism nothing needs yet, so by the author's test it waits for a
   shown need and a record of its own, bound to fail closed (section 4).
3. **A static floor.**
   (a) None beyond ADR-0007 section 10.
   (b) A pluggable floor that only refuses, none built in.
   (c) A built-in list.
   *Ruled (b), as recommended.* It is the one addition that passes the test: (a) is
   simpler but leaves no answer that holds whatever the evidence, and (c)
   builds in a list nobody has asked for.
4. **A context with no verified source.**
   (a) Hold beliefs, take leads, report that no one is heard.
   (b) Let a node's `Policy` admit unverified reports at a low weight.
   *Ruled (a), as recommended.* (b) breaches an ADR-0007 floor.
5. **Suspension through impersonation.** *Settled, 8 December 2026: "Both,
   as recommended".* The two changes of section 6 are built. ADR-0007
   section 8 stands: a self-contradiction still suspends. The first draft
   recommended an integrity check for a source a node cannot afford to
   lose; under section 9 that is withdrawn.
6. **The two figures of section 7 (how much is unheard, how much admitted
   weight is untouched by ground truth).**
   (a) Computed on request, no limit built in.
   (b) Not provided.
   *Ruled (a), as recommended.* They are what makes "too open" and "too closed"
   visible, and they cost no store and no setting.
7. **Does a cryptographic session count as a channel?**
   (a) No. Only a channel the node observes itself counts; every arrival
   known only by a session is one shared channel.
   (b) Yes, as a weaker channel.
   *Ruled (a), as recommended.* (b) rests a source's identity on a cipher, which
   section 9 assumes away.
8. **A remote model's output.**
   (a) Claims only, unless a node declares a kind for it with a route and a
   comparator, and then weighed like any report.
   (b) Never admitted as evidence, whatever a node declares.
   *Ruled (a), as recommended.* It adds no mechanism: a declared kind is what any
   report already needs. (b) is simpler still but forbids a node from
   checking a model it could check.
