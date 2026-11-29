# ProofGraph

**Checks a claim against documents that amend each other, and shows the line that governs, or says exactly why it can't.**

Selected submission, Meta Global AI Developer Hackathon. Baseten and Fireworks credits awarded for development.

AI made answers from documents cheap and checking them expensive: the reviewer still re-reads everything, because the citation came from the same model. When documents amend each other, the question is also which one governs. ProofGraph is the check. Give it a claim and its documents (a policy and its endorsements, a statute and its amendments). It boxes the governing line on the page and names the rule that decided, or a typed reason it can't. An amount claim gets a verdict; a wording claim gets the governing clause quoted.

**The model finds and quotes. Code verifies every quote against the source file and makes every decision.** Not a document chatbot, a coverage opinion or legal advice.

- **0 wrong answers in 30**, 0 in 19 on preregistered holdouts ([metrics](results/metrics.md))
- **20 of 20 refusals carry a typed reason**: unsettled is a result, not a silence
- **Every citation verified against the source file** by hash, page and region ([`checker.py`](proofgraph/checker.py))
- **No model in the decision path**, enforced by a test ([`test_arbiter.py`](tests/test_arbiter.py))
- **Tested on insurance, a cyber policy and US tax law**; replays with no API key; about $0.03 per live check

**Try it live: [proofgraph.jhanviarora.site](https://proofgraph.jhanviarora.site/)**, five worked examples with no sign-up, or [run it locally](#run-it) in two commands with no API key.

![The Gillette retention claim, unresolved: three documents state 1,000,000 and the Reliance binder states $500,000; no rule applies because only one document is issued under the policy in question; both lines are boxed in the raw SEC filing](docs/media/documents-disagree.png)

*Gillette's 1996 D&O program (SEC filing): three documents state a $1,000,000 retention, the Reliance binder states $500,000, and no rule can rank them, so it refuses to pick. Both lines are boxed in the raw filing.*

## Answers

| Answer | When |
|---|---|
| **supported** / **contradicted** | The governing document states the claim's amount / a different one (both shown) |
| **unresolved** | `documents_disagree` (no rule picks), `amounts_not_comparable` (currency or basis differs), `governing_instrument_absent` (an endorsement without its form) |
| **not found** | No document addresses the claim |
| **quoted** | A wording claim: the governing clause with its page. Judging meaning would put a model in the decision, so the reviewer judges it ([D9](DECISIONS.md)) |

Precedence: **an endorsement overrides the form it changes; a later effective date overrides an earlier one**, only within one instrument ([D3](DECISIONS.md)).

## Architecture

The design question was never "how good is the model" but "where is it allowed to be wrong, and what catches it." The pipeline is neuro-symbolic: the model extracts spans, a pure-function arbiter decides.

| Step | Model | Code |
|---|---|---|
| Atomise | picks a predicate from a closed set | validates every field; one repair, then fail |
| Retrieve | — | hybrid: BM25 + local embeddings + defined terms, reciprocal rank fusion; scoped admission |
| Support / attack | picks a passage, quotes it | id must be one it was shown; quote must occur once in that region; citation verified against the file |
| Verdict | — | integer minor units, typed currency and basis, two rules; `unresolved` unless one picks |

Claude is called only through JSON-schema structured output, with a timeout and bounded retries; embeddings are local and pinned ([`model.py`](proofgraph/model.py)).

## Guardrails

Each answers a failure seen in a run or expected of a model, and each has a test ([full table](docs/guardrails.md)).

| Guardrail | What it enforces | Key test |
|---|---|---|
| **Grounding** | Constrained decoding (passage id is an enum of those shown); exact-once quotes in one column; attribution verified by hash; pointers outside a quote discarded, never snapped | `test_span_id_guard_counterfactual` |
| **Fail-closed output** | Strict schemas, one repair then fail; "no predicate fits" is an outcome; null over imputation | `test_two_bad_attempts_fail_the_pass` |
| **Decision boundary** | No model in the arbiter; no model arithmetic; no basis equivalence without a cited span; typed abstention | `test_arbiter_imports_no_model_and_does_no_io` |
| **Context control** | Scoped admission to the claim's instrument; counter-evidence pass blind to support; prompt-leakage scan | `test_a_passage_from_an_unadmitted_document_never_reaches_the_model` |
| **Human oversight** | Every line confirmed or set aside with a reason; overrides recorded; provenance typing (read, derived, judgment) | `test_a_dropped_line_needs_a_reason_and_is_recorded_with_its_text` |

## Evals

Preregistered labels, committed before each run; the domain layer SHA-256 frozen before a holdout is labelled ([D8](DECISIONS.md)); runs made after seeing output reported apart. Sets: Gillette D&O (dev), [ISO homeowners](results/family_b.md) (8 of 8), [Chubb cyber](results/family_c.md), [US tax law](results/family_tax.md), [IRS uploads](results/live_irs.md).

| Answerable amount claims | Clean holdouts | All sets |
|---|---|---|
| **Answered right** | 19 | 30 |
| **Answered wrong** | **0** | **0** |
| **Declined**, with a typed reason | 13 | 14 |
| **Quoted** instead of a verdict | 3 | 3 |
| Total | 35 | 47 |

Where the documents genuinely can't settle a claim, it refused every time (5 of 5). The 16 declined on clean holdouts trace to 10 small fixes, 4 design gaps and 2 fixed since; none needed a better model ([error analysis](results/family_tax.md#what-broke-exactly)).

**Reproducible and observable:** responses content-addressed and committed for keyless replay; a JSONL trace per stage (model, tokens, latency, rejects); sources pinned by URL and SHA-256. Every design choice is a numbered decision record in [`DECISIONS.md`](DECISIONS.md), cited from the code.

## Limitations

- **Percentages** aren't yet compared as amounts, so they are quoted instead of judged.
- **Amending language** ("by striking '$10,000'", "from X to Y") isn't recognised; in one tax diagnostic it would have answered wrong.
- **Dates in claims.** A year in a claim ("the 2024 limit") isn't read, and a claim about a date with no amount is refused: there is no date comparator.- **Small sample:** counts, not rates. No CI; retrieval recall isn't gated by a test; only replay is deterministic.
- **Not built:** bulk claims, scans, a public API, a second confirmer.

## Run it

Needs [uv](https://docs.astral.sh/uv/). No API key.

```bash
git clone https://github.com/jhanvi0905/proofgraph.git && cd proofgraph && git checkout x/proofgraph-v2-arbiter && uv sync
```

```bash
uv run uvicorn app.server:app --port 8765
```

Open http://localhost:8765 (or the [live site](https://proofgraph.jhanviarora.site/)) for five worked examples (replayed, no cost), or upload your own PDFs with `ANTHROPIC_API_KEY` set. Every result has its own link, a print view and a sign-off. `SEC_USER_AGENT="Your Name you@example.com" uv run pgrun demo` runs it from the command line (SEC asks for a contact); [`render.yaml`](render.yaml) deploys it on Render's free plan (461 MB peak under a 512 MB cap).

More: [metrics and caveats](results/metrics.md) · [decisions](DECISIONS.md) · [deferred](DEFERRED.md) · [guardrails](docs/guardrails.md) · [sources](data/SOURCES.md)
