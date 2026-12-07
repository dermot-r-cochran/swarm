# Case study: the memory card that was right

- **Date:** 7 December 2026
- **Kind:** an illustrative case for ADR-0006 to ADR-0010. It records what
  happened between people and an AI assistant; it is not a test, a benchmark
  or a decision record, and nothing in `episteme/` was run on it.

Under [AGENTS.md](../../AGENTS.md), each section below says which kind of
claim it holds. The timeline and the checked citations are FACT about what
was said and found. The analysis and the design rules are THEORY: design
intent, with no test behind it yet.

## Summary

An AI assistant contradicted a camera shop's advice from memory, and was
wrong. The person held both claims open, found a third source, and settled the
question with the maker's own specification. The case shows why trust is kept
per source and per facet, why confidence belongs to a claim, and why a source
must say when it is guessing.

## The situation (FACT)

The decision was which SD card to buy for a wildlife trip, for a Nikon Z50 II
and a Nikon D7200. SD cards come in two bus types: UHS-I, and the faster and
dearer UHS-II, which only helps in a camera whose slot supports it.

The person asked a camera shop for a card for the Z50 II and was sold a 64 GB
UHS-II card. The price prompted a conversation with an AI assistant about
whether that was the right card.

## Timeline of claims (FACT)

The question was resolved in six steps over three days, December 2026.

| Step | Source | Claim or act | Effect on confidence in "the Z50 II takes UHS-II" |
| --- | --- | --- | --- |
| 1 | Camera shop | Sells a UHS-II card for the Z50 II | Moderate: one specialist source, no reason given |
| 2 | AI assistant | States from memory that the Z50 II is UHS-I, like the original Z50, and that the shop should have offered UHS-I | Falls: a generally trusted source contradicts the shop |
| 3 | Person | Keeps the card rather than exchanging it; hesitates to overrule the shop | Held open: the conflict is not settled by either source's standing |
| 4 | Specialist article (third party) | Found by search; recommends UHS-II for the Z50 II's fast bursts | Rises: an independent source agrees with the shop |
| 5 | AI assistant, on challenge | Searches; finds the maker's specification listing UHS-II, and a recommended write speed of 250 MB/s for the fastest bursts | High: the primary source settles it |
| 6 | Person and AI | Shop's advice accepted; card kept; AI states its error and changes its practice | Trust records updated (see Analysis) |

The "effect" column is the person's own grading, recorded after the event; it
was not computed. The article could not be opened from the AI's environment,
so step 5 rests on the maker's pages and retailer listings found by search.

## Terms

The case uses three terms, each for a different thing.

| Term | Belongs to | What it is | Revised by |
| --- | --- | --- | --- |
| Trust | A source, per context and facet | A record of how far the source has proved reliable on a kind of question | Outcomes: each claim later confirmed or refuted |
| Confidence | A single claim | How strongly the claim is held now | Trust in its sources, agreement between independent sources, and what depends on being wrong |
| Calibration | A source's stated confidence | How well the confidence a source expresses matches how often it is right | Comparing what the source said it was sure of with what turned out true |

These match the repository's own split: trust is the per-(source, context,
facet) record of [ADR-0007](../adr/0007-trust-in-edge-nodes.md), and
confidence is a belief's Beta mean under
[ADR-0005](../adr/0005-beta-posterior-confidence.md).

Niklas Luhmann, in *Familiarity, Confidence, Trust* (1988), uses the two words
differently: confidence as an expectation held without weighing alternatives,
trust as a choice made knowing one could be let down. This case uses them in
the per-source and per-claim senses above. (The Luhmann reference is cited
from memory and has not been checked.)

## Analysis (THEORY)

The AI's failure was one of calibration, not competence. It knew the original
Z50 is UHS-I and carried that over to the Z50 II without checking. It then
stated the guess as fact and used it to overrule a source with direct
knowledge.

**Why the shop deserved more weight on this facet.** The shop sells these
cameras and cards daily; the AI was recalling a specification. Trust weighted
by facet would have put the shop above the AI on "which card fits this body",
though the AI was trusted more in general.

**Why the person's check worked.**

- Two trusted sources disagreed, so neither was accepted on standing alone.
  Conflict lowered confidence instead of being settled by picking a favourite.
- A third, independent source was sought. It agreed with the shop.
- The primary source, the maker's specification, settled the claim. The shop,
  the article and the AI were all second-hand.
- The person's hesitation to contradict the shop was itself a signal: a felt
  mismatch between the AI's confidence and the shop's expertise.

**The point the person supplied.** UHS-I is fine for single stills; UHS-II
matters for video. Burst shooting of fast wildlife behaves like video, because
the card must sustain a stream of writes while the buffer drains. The AI's
framing, stills against video, missed that bursts sit on the video side.

**Trust updates after the outcome.**

| Source | Facet | Change |
| --- | --- | --- |
| AI assistant | Camera specifications stated from memory | Down |
| AI assistant | Working through options and arithmetic | Unchanged |
| Camera shop | Which card suits a given body | Up |
| Specialist article | Card recommendations for this camera | Up |
| Maker's specification | Hardware facts | Confirmed as the settling source |

## Calibration in machine-learning models (FACT, as cited)

No kind of model gives a trustworthy confidence for free. A classifier's
confidence must be calibrated on held-out data, and a generative model has no
built-in confidence for a claim at all.

| Model type | Confidence signal | Known problem | Remedy |
| --- | --- | --- | --- |
| Classifier (softmax output) | Probability of the predicted class | Deep networks are overconfident: a 0.95 score is right well under 95% of the time ([Guo et al., 2017](https://arxiv.org/abs/1706.04599)) | Temperature scaling, one parameter fitted on held-out data |
| Language model, token level | Probability of each next token | Says little about whether a whole claim is true; post-training reduced GPT-4's calibration ([OpenAI, GPT-4](https://openai.com/research/gpt-4); [GPT-4 Technical Report](https://arxiv.org/abs/2303.08774)) | Rarely usable directly for claims |
| Language model, stated in words | "I'm fairly sure", "possibly" | Tends to run high and tracks accuracy loosely (OPINION: no source checked) | Treat as weak evidence |
| Language model, sampled | Agreement in meaning across several answers to the same question | Costs several generations per claim | Semantic entropy ([Farquhar et al., *Nature*, 2024](https://www.nature.com/articles/s41586-024-07421-0)) flags likely confabulation |
| Language model, grounded | Whether a retrieved source supports the claim | Only as good as the source and the retrieval | Cite the source beside the claim |
| Ensemble or Monte Carlo dropout | Spread of predictions across passes | Several passes; captures uncertainty from unseen cases, not noise | Separates epistemic from aleatoric uncertainty |

**Provenance is the cheapest signal, and it was the one missing here**
(THEORY). A tag saying "recalled, unchecked" or "looked up, source X" costs
nothing to emit. It tells the person which claims to verify. Here it would
have prompted a check before the AI's claim was used to overrule the shop.

## The research gap (OPINION)

Measuring a model's confidence is well studied; connecting that confidence to
a person's reliance on it, claim by claim and over time, is less so. The first
is a modelling problem. The second is a systems problem, and it is where the
edge-node ADRs sit.

**Well studied:** classifier calibration (Guo et al., above); uncertainty
quantification by ensembles, Monte Carlo dropout and semantic entropy;
conformal prediction, which returns answer sets with guaranteed error rates;
and selective prediction, where a model declines to answer when unsure.

**Less studied:**

| Gap | Why it matters | What this case shows |
| --- | --- | --- |
| Incentives against calibration | Accuracy-only benchmarks score an abstention like a wrong answer, so guessing pays ([Kalai et al., 2025](https://arxiv.org/abs/2509.04664)) | The AI answered from recall rather than saying it was unsure |
| Provenance per claim | Most methods give a probability; few say whether a claim was recalled, looked up or inferred | "Recalled, unchecked" would have prompted a check |
| Calibration on the human side | Whether a person's trust matches the system's accuracy, not only the system's own confidence; human-factors research calls this appropriate reliance ([Lee and See, 2004](https://journals.sagepub.com/doi/10.1518/hfes.46.1.50_30392)) | The person's hesitation was well calibrated; generic trust in the AI was not |
| Trust per facet | Evaluations report one accuracy figure per model; a user needs to know where it is reliable | High for working through options, lower for recalled specifications |
| Revision over time | Evaluations are snapshots; reliance should be revised from outcomes, with the record kept | Trust in the shop rose and trust in the AI's recall fell after one outcome |

## Design implications (THEORY; no test yet)

The case supports six rules for a trust model in which people and machines
are sources alike, as [ADR-0009](../adr/0009-hybrid-network-of-people-and-machines.md)
(Proposed) has it. Rules 1 and 6 are already in
[ADR-0007](../adr/0007-trust-in-edge-nodes.md), and rule 3 is close to its
consistency checks against independent data; rules 2, 4 and 5 are not
implemented here.

1. **Keep trust per source, per context, per facet.** One figure per source
   would have ranked the AI above the shop on a question where the shop knew
   more.
2. **Compute confidence per claim; never store it as a source property.**
   Confidence in "UHS-II" moved four times in six steps while the sources'
   standing barely moved.
3. **Treat disagreement between trusted sources as a reason to look further,
   not a tie to break.** The resolution came from a third source and then a
   primary one.
4. **Rank the primary source above all second-hand ones on facts it owns.** A
   maker's specification settles a hardware fact; it does not settle a
   judgement such as whether a card is worth its price.
5. **Require each source to state its basis and its confidence.** "From
   memory, unchecked" would have told the person to verify before acting. A
   source that states a guess as fact is miscalibrated, whatever its general
   competence.
6. **Revise trust from outcomes, per facet, and keep the record.** The AI's
   record for recalled specifications falls; its record for other facets does
   not.

The person's hesitation fits as a weak signal in its own right: an expert's
direct knowledge against a generalist's recall. It should never override a
primary source.

## Open questions

- How much should one refuted claim lower trust in a facet, and does a
  stated-as-fact error count more than a flagged guess?
- How should a person's hesitation be recorded: as evidence, as a prior, or
  not at all?
- When no primary source is reachable, how many independent second-hand
  sources should agree before confidence counts as high?
- Should an AI's facets be drawn by subject (camera hardware) or by method
  (recalled against looked up)? This case suggests method matters as much as
  subject.
- How should a model guard against agreement that only looks independent,
  such as several articles copying one source? ADR-0007's correlation groups
  are the nearest existing answer.

## Sources

- [Nikon Z50II product page](https://imaging.nikon.com/imaging/lineup/mirrorless/z50_2/)
- [Nikon Z50II Specifications, online manual](https://onlinemanual.nikonimglib.com/z50II/en/15-08.html)
- [Nikon Z50II Approved memory cards, online manual](https://onlinemanual.nikonimglib.com/z50II/en/15-09.html)
- [Nikon Z50 II memory card recommendations, Have Camera Will Travel](https://havecamerawilltravel.com/nikon-z50-ii-memory-card-recommendations/)
- [Guo, Pleiss, Sun and Weinberger, *On Calibration of Modern Neural Networks*, ICML 2017](https://proceedings.mlr.press/v70/guo17a.html)
- [OpenAI, *GPT-4 Technical Report*, 2023](https://arxiv.org/abs/2303.08774) and [GPT-4 research page](https://openai.com/research/gpt-4)
- [Farquhar, Kossen, Kuhn and Gal, *Detecting hallucinations in large language models using semantic entropy*, Nature 630, 2024](https://www.nature.com/articles/s41586-024-07421-0)
- [Kalai, Nachum, Vempala and Zhang, *Why Language Models Hallucinate*, 2025](https://arxiv.org/abs/2509.04664)
- [Lee and See, *Trust in Automation: Designing for Appropriate Reliance*, Human Factors 46(1), 2004](https://journals.sagepub.com/doi/10.1518/hfes.46.1.50_30392)

How the sources were checked: the Nikon pages, the article and the five papers
were found and checked by web search on 7 December 2026; none could be opened
from the AI's environment. The GPT-4 calibration claim was confirmed on
OpenAI's research page, not in the report's own text.
