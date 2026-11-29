# Guardrails

Each guardrail answers a failure seen in a run or expected of a model, and each has a test. The counterfactual ones show what gets through without it. Summary in the [README](../README.md#guardrails).

**Grounding: every answer traces to the page.**

| Risk | Guardrail | Test |
|---|---|---|
| Cite a passage it wasn't shown | Constrained decoding: the passage id is an enum of the ids shown; anything else is a hard failure | `test_span_id_guard_counterfactual` |
| Paraphrase or splice a quote | Exact match, once, inside the region shown, in one column; 17 of 17 live quotes located | `test_exactly_once_guard_counterfactual`, `test_lines_from_two_columns_are_still_refused` |
| A citation that drifts from the source | Code builds the citation (file SHA-256, page, region, text hash) and verifies attribution against the original file, never our text conversion | `test_hash_mismatch_is_fatal_for_both_kinds`, `test_a_stale_text_hash_is_refused_never_substituted` |
| Point at a figure outside its own quote | The pointer is discarded, never snapped | `test_a_value_pointer_outside_the_cited_text_is_discarded_never_snapped` |

**Output validation: bad output fails closed.**

| Risk | Guardrail | Test |
|---|---|---|
| Malformed or extra fields | Strict schemas; one repair with the errors, then the step fails | `test_proposed_atom_rejects_extra_fields`, `test_two_bad_attempts_fail_the_pass` |
| Force a claim into a predicate | "No predicate fits" is an outcome, not a repair | `test_no_fit_is_an_outcome_not_a_repair` |
| Fill a field the source doesn't state | Null over imputation: unstated currency and basis stay unstated ([D1](DECISIONS.md)) | `test_item7_row_becomes_an_assertion_with_currency_and_basis_unstated` |
| "Fix" a misread amount ("1,OOO") | Never repaired; it fails | `test_letter_o_in_amount_is_not_repaired` |

**Decision boundary: the model never decides.**

| Risk | Guardrail | Test |
|---|---|---|
| Pick which document governs | No model in the arbiter; a test bans model imports and I/O from it | `test_arbiter_imports_no_model_and_does_no_io` |
| Get arithmetic wrong | Integer minor units; currency (ISO 4217) and basis as data | `test_numbers.py` |
| Treat "each claim" as "each loss" (seen 1 of 2 runs) | No equivalence without a cited span; every uncompared pair recorded with its reason ([D6](DECISIONS.md), [D9](DECISIONS.md)) | `test_every_pair_is_recorded_with_its_reason` |
| Answer when the documents disagree | Typed abstention: `unresolved` with a reason unless a stated rule picks | `test_retention_slot_is_unresolved_documents_disagree`, `test_later_effective_date_flips_the_verdict_when_reliance_is_in_scope` |

**Context control: the model sees only what applies.**

| Risk | Guardrail | Test |
|---|---|---|
| Read a document from another contract | Scoped admission: only documents mapped to the claim's instrument, clipped to scope | `test_a_passage_from_an_unadmitted_document_never_reaches_the_model`, `test_every_admitted_passage_lies_inside_its_scope` |
| The counter-evidence pass copies support | Separate prompts; attack never sees support | `test_attack_is_blind_to_support` |
| Copy words from prompt examples (2 of 2 runs) | Examples from another domain; a test scans code and prompts for dev and holdout literals | `test_no_family_literals.py` |

**Human oversight: a person confirms, on the record.**

| Risk | Guardrail | Test |
|---|---|---|
| The wrong lines grouped with a claim | Human-in-the-loop gating: every line confirmed or set aside with a reason; no auto-accept ([D11](DECISIONS.md)) | `test_a_dropped_line_needs_a_reason_and_is_recorded_with_its_text`, `test_dropping_every_line_is_refused` |
| A silent manual override | A value set by a person is recorded with its source and shown on the result | `test_basis_set_at_confirmation_is_recorded_as_set_there`, `test_the_figure_picked_at_confirmation_is_compared_and_recorded` |
| An unexplained judgment | Provenance typing: each route is read, derived or judgment; a hand-labelled judgment without reasoning is rejected | `test_judgment_route_must_write_out_its_reasoning` |

