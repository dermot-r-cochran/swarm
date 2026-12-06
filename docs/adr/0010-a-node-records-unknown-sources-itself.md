# ADR-0010: A node may record an unknown source itself, neutral and unverified, and enrolment by hand is no longer required

- **Status:** Proposed
- **Date:** 2026-12-06
- **Amends:** ADR-0007 section 1 (Accepted, 23 November 2026), and the lines
  of its section 9 and *What this does not claim* that rest on enrolment.
- **Depends on:** ADR-0009 (Proposed), whose sixth open point this settles.

## Context

ADR-0007 section 1 has a person enrol each source by recording its name, who
enrolled it and when, and refuses a report from a source nobody enrolled.
Enrolment gives no trust (ADR-0007, section 3). It is a hand-kept list at the
door.

The author, 5 December 2026: *"Trust based on manual configuration of
cryptographic keys, role based access and network security access rules is
not scalable."* ADR-0009 put the enrolment list to him as its sixth open
point, with a recommendation to replace it by a short record of its own. The
author, 6 December 2026: *"All as recommended"*. This is that record.

The following are FACT about the code as it stands (`main`, 6 December 2026):

- `SourceLedger.enrol` in `episteme/edge.py` is the only way a source's name
  enters a node's ledger, and `EdgeNode` refuses a packet from a name not
  enrolled, recording the refusal as "not enrolled".
- `test_unenrolled_forged_and_revoked_packets_are_refused_whole` pins that
  refusal. It stays true until this record is built.

## Decision

### 1. A node may record an unknown source itself

When a report arrives from a name the node holds no entry for, the node may,
under its own `Policy`, record that name itself as a new source: an appended
ledger entry saying it was recorded by the node on its first report, and
when. No person needs to act first. Enrolment by hand is no longer required.

### 2. It starts exactly as an enrolled source does

A source the node recorded itself is neutral and unverified (ADR-0007,
section 3): its trust in every context starts at the uniform Beta(1, 1), and
its reports are recorded and held as leads only. They move no belief. It
becomes verified by the node's own checks, as any source does, and from then
on is held to ADR-0007 whole. Nothing marks it as a lesser class once
verified: how a source first came onto the ledger never changes the weight
its reports are admitted at, which ADR-0009 section 1 requires.

### 3. What stays as it was

- **A person may still enrol a source**, for example to attach a verifier
  (ADR-0007, section 1). A source enrolled with a verifier must still pass
  it; a report under that name that fails it is refused as damaged or
  tampered, and is never taken as a new, unknown source.
- **A person may still revoke a source** (ADR-0007, section 7). A revoked
  name stays refused and is never recorded again by the node itself. A
  revoked source that returns under a new name is a new, unknown source:
  neutral, unverified, its reports leads only, and its old record lost to it.
- **The node's own id is never recorded** as a source.
- **Correlation groups, audits by lot, suspension and the ceiling** are
  unchanged.

### 4. Every figure is the node's own

Whether a node records unknown sources at all, how many unknown sources it
holds, and how many leads it takes from each are settings of its `Policy`,
within ADR-0007 section 10's floors. No figure is built in. A node that
records none keeps today's behaviour: only enrolled sources are heard.

### 5. What this changes in ADR-0007

- Section 1: "A report from a node nobody enrolled ... is refused" becomes:
  refused unless the node's `Policy` lets it record the source itself
  (section 1 here). The rest of section 1 stands.
- Section 9: the state behind an admission is the ledger's entries, whether
  a person or the node made them, rather than an enrolment table.
- *What this does not claim*: "Enrolment by people" no longer bounds an
  attack. It bounded nothing that the rest did not: a name was always a
  claim, enrolled or not (ADR-0007, section 1). What bounds the damage is
  unchanged: trust only from the node's own checks, the ADR-0005 cap,
  correlation groups, and the cap on what one group adds to a belief.

ADR-0007's text is left as it is while the code still matches it, with a
pointer to this record in its header.

## How this meets AGENTS.md

- **Principle 3 (no silent updates):** recording a source is an appended
  ledger entry with who made it and when; it changes no belief.
- **Principle 8 (volume is not truth):** many new names add leads, never
  weight; a crowd of unknown sources verifies none of them (ADR-0007's guard
  `test_agreement_among_unverified_peers_verifies_nothing`).
- **Principle 9 (independence):** standing comes from the node's own record,
  not from a list somebody keeps.

## What this does not claim

- **That many false names cost nothing to the node.** Each new name costs it
  a ledger entry and its leads cost attention. The limits are the node's
  settings (section 4); no figure for them, and no resistance to a flood of
  names, is claimed or tested.
- **That leaving the door open is safe on every device.** A node whose
  context cannot afford unknown leads keeps them off (section 4).

## Consequences

- Nothing in `episteme` changes on acceptance alone. As ADR-0006 and
  ADR-0007 were, this record is accepted once its code and guards exist;
  until then it stays Proposed, as ADR-0008 and ADR-0009 do. That is the
  repository's convention, not a ruling.
- Guards, to land in `tests/test_edge.py` with the build:
  - a report from a source the node recorded itself moves no belief until
    the source is verified by the node's own check;
  - once verified, such a source's reports are admitted at the same weight
    as an enrolled source with the same record;
  - a revoked name is refused and not recorded again;
  - a report under a name enrolled with a verifier that fails it is refused,
    and does not create a new source;
  - a node whose `Policy` records no unknown sources refuses them as today.
- With the build, the refusal test named in *Context* is narrowed to the
  case where the node's `Policy` records no unknown sources.
- Its wording was chosen by Claude on 6 December 2026 to carry the author's
  ruling; it is his to amend.
