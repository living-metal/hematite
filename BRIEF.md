---
name: Hematite
portfolio: Living Metal
repo: https://github.com/living-metal/hematite
domain: livingmetal.dev/hematite
repo_status: proposed
priority: P1
---

# Project brief — Hematite, settlement reconciliation and exception review

Living Metal · P1 · Flagship · Go, CSV, JSON and PostgreSQL · 16 December 2026

## Summary

Hematite compares what a provider says should settle, what the ledger records and what reached the bank. A reviewer can start with three exports, reproduce the calculation and give the unresolved difference to a named owner. Its first demonstration ends with a five-cent shortfall and a clear next question for settlement review.

**Problem.** An engineer sees $23.75 expected from local history. The bank shows $18.70. A refund turns up in provider history and explains $5.00 of the discrepancy. Rounding away the remainder closes a case without evidence. Asking someone to trace the original $5.05 wastes time. A useful comparison must show what changed and why five cents remain open.

## Goals and non-goals

**Goals**

- Run a complete comparison from provider, external ledger and bank files independently of other Living Metal services.
- Show exactly which records contribute to each total and which evidence is missing or ambiguous.
- Preserve the original comparison, rule version and subsequent review actions across reruns.
- Let a reviewer assign, investigate, resolve and reopen an exception with a documented reason.

**Non-goals**

- Moving money, initiating a refund, adjusting books or writing to external systems.
- Backfilling a provider API, treating a webhook acknowledgement as a posting or guaranteeing event completeness.
- Guessing foreign exchange rates, inferring payout membership from similar amounts or automatically writing off small differences.

## Users and use cases

| User | Use case |
| --- | --- |
| Settlement analyst | Explain an unmatched deposit with a calculation and the exact source rows. |
| Payments engineer | Determine whether new provider evidence changes an existing exception. |
| Finance reviewer | Check an owner’s proposed resolution against independent evidence and retain the original result. |

## MVP scope and the comparison contract

For v0.1.0 support one provider account, one currency per comparison, an explicit payout identifier and one bank deposit. Use a provider membership report, a read-only ledger export and a bank statement. A collection of separately sourced rows may belong to the same payout. Require their relationship to be declared by the input or an explicit mapping file.

| Input | Required evidence | Stop or flag when |
| --- | --- | --- |
| Provider settlement | Account, payout ID, currency, period and signed contributions derived from named kinds | Batch membership is unknown or a revision conflicts. |
| External ledger | Export version, row IDs, direction, scope, period and payout references | A row is duplicated, reversed without a link or assigned to the wrong account. |
| Bank statement | Stable deposit reference, account mapping, value date, amount and currency | Two candidates share a reference or one deposit is claimed twice. |
| Comparison rules | Version, time zone, cutoffs, supported kinds, direction and matching policy | The same input could yield different answers under undeclared settings. |
| Coverage | Per-source windows, limitations and file fingerprints | A required window is missing or a source cannot establish completeness for this scope. |

**Outputs.** Emit a human-readable explanation and a JSON result with source fingerprints, included and excluded row IDs, three independent totals, pairwise differences, rule version, status and next action. Allow a file-only run. Add persistent review history when a team needs shared case management.

### Demo to build first

1. Start from the local inventory in [Payout 17](../../payout-17/README.md). The $24.50 sale less a $0.75 fee gives $23.75. The provisional gap against $18.70 is $5.05. Label the provider coverage incomplete and withhold a final exception.
2. Load the provider membership evidence for `rf_018`. The source confirms that this $5.00 refund belongs to `payout_17`. Display its original occurrence time and the later API observation.
3. Open the separate external export. Trace the refund to `row_431` and verify that the independent ledger total is $18.75. Keep the provider and ledger totals in separate columns.
4. Compare the bank deposit of $18.70. Under the exact rule, open `ex_005` for $0.05 short and assign it to **settlement review**. Ask the owner to check the deposit reference and any separately documented adjustments.
5. Repeat the comparison unchanged. Return the same case with its owner intact. Leave the cause unknown. Demonstrate resolution only in a separate variant with additional evidence.

## The calculation and decision rules

Use checked integer minor units throughout. For this fixture, sales add to the payout, refunds and fees reduce it. Each source computes its own total. Use the provider’s declared membership to select the rows and record the amount convention in the rule set.

```text
provider expected   2450 - 500 - 75 = 1875 USD minor units
ledger net          2450 - 500 - 75 = 1875
bank received                         1870
provider – ledger                      0
provider – bank                        5 short
ledger – bank                          5 short
```

A positive expected-minus-received difference is a shortfall. A negative value is an excess. The two five-cent comparisons describe one deposit discrepancy. Opening two independent cases would overstate the exposure.

| Evidence state | Decision | Operator action |
| --- | --- | --- |
| Missing coverage or unlinked refund | Incomplete | Request the missing interval or membership evidence. |
| Multiple plausible deposits | Ambiguous | Supply a reviewed mapping and retain the rejected candidates. |
| Provider and ledger disagree | Source disagreement | Display all three totals and investigate the conflicting rows. |
| All three totals agree with supported membership | Matched | Preserve the comparison and its scope. |
| Provider and ledger agree but bank differs | Short or excess | Open one deposit exception and assign an owner. |

Identify a case by scope, payout, currency and discrepancy class. Give each comparison revision a fingerprint of source inputs and rules. Record assignment, notes, evidence references, actor, time and state transitions as a history. If new evidence changes a result, retain the prior calculation and ask for review. Resolve with an explicit reason and supporting reference. A later contradiction can reopen the case. External corrections remain under the ledger owner’s authority.

## Architecture and tech stack

```text
provider report ─┐
ledger export ───┼→ validate scope → establish membership → compute totals
bank statement ──┘                                               ↓
                                     file report ← comparison revision
                                                                 ↓
                                            optional case history → review
```

| Layer | Choice | Why |
| --- | --- | --- |
| Input | Versioned CSV profiles and JSON manifest | Reproduce a comparison with ordinary exports. |
| Adapters | Beryl money and read-only ledger interfaces | Keep connector-specific row formats outside the comparison engine. |
| Core | Pure Go functions over sorted, scoped records | Test arithmetic and matching independently from storage. |
| Operator surface | Proposed `lm-hematite` CLI, JSON and readable output | Work offline and support scheduled comparisons. |
| Review | Optional PostgreSQL case store and a small review view | Preserve shared ownership and concurrent decisions. |
| Testing | Golden files, permutation tests and an independent arithmetic check | Detect changes to sign, grouping and precedence. |

The brand mockup uses the short command `hematite`. This plan proposes `lm-hematite` for distribution to reduce command-name collisions. Confirm the executable before packaging.

### Test the dangerous matches

Build negative fixtures before expanding matching coverage. Include same-value deposits in different bank accounts, duplicate IDs in different tenants, a refund after the cutoff, a repeated fee and a bank row carrying a different currency. Shuffle each file and require identical decisions. A rounding tolerance of zero applies to the first rule version. Any proposed tolerance must produce a visible, separately reviewed reason.

For split deposits and batched settlements, require explicit allocations whose sums conserve the original amounts. If the input lacks those links, preserve the ambiguity. Keep inferred allocation outside v1.

## Zero-cost operations plan

- Ship the comparison as a local command. Bundle synthetic files and expected results with the repository.
- Run shared review tests against disposable PostgreSQL. File users should need no server.
- Use static example reports for documentation. Keep real bank data, ledger extracts and reviewer details out of public demos.

## Milestones and roadmap to v1.0.0

Estimate **12 developer-weeks** at 8–10 hours per week for the file comparison and a narrow shared review workflow.

| Target | Work | Exit evidence |
| --- | --- | --- |
| Week 1 · v0.0.1 | Define input profiles, scope and direction. | A reviewer can recalculate each total by hand. |
| Weeks 2–3 · v0.1.0 | Implement the three-file comparison. | The fixture produces one five-cent exception without another service. |
| Weeks 4–5 · v0.4.0 | Add coverage, revisions, ambiguous links and cutoffs. | An incomplete source cannot yield a final match. |
| Weeks 6–8 · v0.7.0 | Add ownership, evidence, resolution and reopening. | Reruns preserve decisions and concurrent edits are detected. |
| Weeks 9–11 · v1.0.0-rc.1 | Exercise allocation fixtures, imports and review history. | An independent reviewer reproduces each decision from the report. |
| Week 12 · v1.0.0 | Publish profiles, examples and upgrade guidance. | A clean installation passes the reference corpus and exports a complete history. |

## Success criteria and portfolio signals

**v0.1.0 is done when** an operator can reproduce $18.75, identify $18.70 in a separate statement and explain why the remaining $0.05 is open. No other Living Metal binary or provider account is required.

**v1.0.0 release gate.** Prepare at least 60 labeled cases, including 20 incomplete or ambiguous inputs. Compare every result to independently reviewed expectations and run ten shuffled input orders per case. Require zero false matches, identical outcomes across permutations and one case per unchanged discrepancy. Publish a breakdown of incorrect, unresolved and correctly classified results.

**What a hiring manager sees**

- Financial arithmetic whose signs, scopes and source rows are directly inspectable.
- An explicit policy for refusing weak matches.
- Durable review history with a reproducible reason for every change.

## Risks and open questions

| Risk | Mitigation |
| --- | --- |
| Amount-only matching produces a convincing false positive. | Require scoped references and evidence for allocations. |
| A rerun erases a reviewer’s work. | Separate immutable comparison revisions from case history. |
| Two reviewers close the same case differently. | Check the expected case revision and present the competing update. |
| A late provider adjustment looks like a bank error. | Carry the period, cutoff and evidence availability into the report. |

**Open question.** Which second format should follow the reference CSV profile? Collect two independently structured synthetic exports from prospective integrators and choose the mapping that resolves the most recurring ambiguity.

**Implementation references** · [Stripe payout reconciliation](https://docs.stripe.com/reports/payout-reconciliation) · [Balance transaction list](https://docs.stripe.com/api/balance_transactions/list) · [Beryl contract brief](../Beryl/BRIEF.md)

[Suite overview](../../living-metal-overview.md) · [Flagship build guide](../../flagship-build-guide.md) · [Payout 17](../../payout-17/README.md)
