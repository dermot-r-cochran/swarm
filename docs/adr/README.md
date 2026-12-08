# Architectural Decision Records

This directory stores architectural decision records (ADRs) for the EPISTEME
implementation in this repository.

## Status legend

- **Accepted**: Decision is active and implemented.
- **Superseded**: Replaced by a newer ADR.
- **Proposed**: Under discussion.

## Index

- [ADR-0001: Keep epistemic rule evaluation side-effect free](0001-side-effect-free-epistemic-core.md) — Accepted
- [ADR-0002: Use append-only revision logging in SQLite memory](0002-append-only-revision-memory.md) — Accepted
- [ADR-0003: Keep language interface write-isolated from belief storage](0003-language-interface-write-isolation.md) — Accepted
- [ADR-0004: Population synthesis is cited structure, never interpretation](0004-population-synthesis-is-structure-not-interpretation.md) — Accepted
- [ADR-0005: Belief confidence is the mean of a reliability-weighted Beta posterior](0005-beta-posterior-confidence.md) — Accepted
- [ADR-0006: A peer network, if one is built, has hybrid-agents as its nodes](0006-peer-network-of-hybrid-agent-nodes.md) — Accepted
- [ADR-0007: Trust in an edge node rests on its behaviour over time and its consistency with other data](0007-trust-in-edge-nodes.md) — Accepted
- [ADR-0008: The edge network is a knowledge graph mediated by trust, and each node holds its own view of it](0008-trust-mediated-knowledge-graph.md) — Proposed
- [ADR-0009: People and machines are sources alike, and a vote is a report, never a weight](0009-hybrid-network-of-people-and-machines.md) — Proposed
- [ADR-0010: A node may record an unknown source itself, neutral and unverified, and enrolment by hand is no longer required](0010-a-node-records-unknown-sources-itself.md) — Proposed
- [ADR-0011: Trust-based routing takes the place of role-based access, and what is public is published statically](0011-trust-based-routing-in-place-of-role-based-access.md) — Proposed
