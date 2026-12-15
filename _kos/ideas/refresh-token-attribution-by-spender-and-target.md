# Refresh token attribution: how to tell what beadle spends from what it spends it on

**Status:** idea (pre-hypothesis, no commitment)
**Born:** 2026-12-15, operator ask, relayed by director
**Feeds:** finding-007 (OTEL has no project attribution), finding-008 (measurement is critic's job), grader-fanout-algorithmics, question-grader-fanout-efficiency

## The operator's words

> "kos idea beadle how could we clearly differentiate token use spent updating beadle boards as beadle and by some grouping for the project (...)"

The operator added: "including in our ai reports and ai usage and ai cost reports and also by critic". A second note followed: "this relates to other prior art and ideas for 'like performance profiling but for ai and token use'".

## The problem in one paragraph

A board refresh spends tokens, and today those tokens land in one pile with every other thing the same account does. Two labels are missing. The first is the **spender**: this spend was beadle refreshing a board, as opposed to a seat doing other work. The second is the **target group**: this spend was for the board of one project, or one group of projects. Without both, a report can say that an account spent a lot, and cannot say that a refresh of one board cost this much, or that beadle in total cost that much.

## Where this sits: one span label in a profiling picture

Board-refresh attribution is one label in a larger picture the operator calls performance profiling, but for AI and token use. The same two questions (who spent it, on what piece of work) apply to any unit of agent work. Related ideas and findings, each read in its own graph:

- The orchestrator idea on token work profiling (cited by title only; it is in a private repository). It covers token use by section of work, clustering and hot-path detection. A refresh is one section of work in that picture, and the labels proposed here are the keys that picture needs.
- critic's idea on keeping harness transcripts past the harness's own retention (`_kos/ideas/transcript-archive-before-retention.md` in critic). It names the pressure this idea shares: a meter that reads transcripts after the fact reads a floor.
- critic's requirements C-05 (meter at write time), C-09 to C-11 (the cost meter, with billed and list-price columns kept apart) and C-12 (session-to-outcome links written at the time), in `sim/requirements.md` in critic. C-12 is the closest match: a join made at write time survives, and a join made later does not.
- beadle's finding-007: the harness's metrics carried a session id and no project dimension, and the attribution was recoverable only by an offline join that breaks once logs rotate. That was measured on 2026-06-28 for another tool, and it is not rechecked here for the refresh.
- beadle's finding-008: measurement across runs and over time is critic's job, and beadle surfaces. This idea keeps to that line. beadle would write labels; critic would do the arithmetic.
- beadle's grader-fanout-algorithmics idea, item 7: the store recorded no timings or token counts at the time of writing, and the idea names per-grader perf notes in the store as the cheap alternative to OTEL. That is out of date: the refresh now writes them (see the dispatch ledger below).
- marvel's finding-008 (harness-native telemetry) and finding-037 (Codex ignores OTEL environment variables but takes per-process config): they bound which harnesses can carry an attribute through OTEL at all.
- The fleet's token-audit work, cited by description (it is in a private repository): it measured tokens per seat and per role, and its files carry host, identity and account columns. It is the existing consumer of a per-role label, and it would need a target column to answer the question asked here.

## Facts about the refresh that shape the options

- Refreshes run as marvel scheduled roles on more than one cluster, under different accounts. There is one refresh per cluster today, and a weekly one exists on one cluster. So one board can be spent on from several accounts, and one account carries refreshes of several boards.
- The refresh already keeps a dispatch ledger. `.claude/commands/dashboard-refresh.md` (the dispatch ledger bullet) records per dispatch the grader id, mode, batch size, issue numbers, spawn and end timestamps, outcome and tokens if the harness reports them, plus per-phase timings, and appends them to the store as `beadle note <target> --topic perf` records. A note record has five fields (`ts`, `target`, `run`, `topic`, `text`, in `NoteRecord` in `crates/beadle-store/src/lib.rs`). The dispatch details, tokens included, are free text inside `text`, so the ledger's per-dispatch values are not fields today. `_kos/nodes/frontier/question-grader-fanout-efficiency.yaml` says every run writes these records, run 17 retroactively and run 18 live. The ledger carries no spender label and no session ids, and no target group is stored, though each record's `target` field is the key one would be derived from. So it says what each dispatch cost and cannot yet say whose spend it was or for which group. Nothing in this idea needs a second record if the ledger can carry those two labels.
- The refresh fans out to grader subagents (run-14 used 17). Spend sits in those subagent sessions as well as in the parent, so a label set only on the parent may not reach them. That is untested.
- A target is a repository with an intent manifest under `targets/`. Some targets are public and some belong to a private employer target. The grouping value for a private target must not be written in this public repository. A target group is derived from a record's `target` through a mapping, and the mapping for private targets would live outside this repository, in a private configuration the operator keeps, never in a file here.

## Candidate mechanisms

They may contradict each other. Each keeps its tradeoff.

1. **A target label on the role or firing.** The scheduled role (or each firing of it) carries `spender=beadle` and `target_group=<group>` as part of its identity or environment.
   - For: it is set once, outside the model, so it cannot be forgotten mid-run. A role name already reaches the per-role token audit, so the spender half may cost nothing.
   - Against: one role per target multiplies roles, and an environment value per firing needs the launcher to pass it. A refresh that covers several targets in one firing has no single value.
2. **Extend the dispatch ledger.** The `--topic perf` records the refresh already writes gain the labels they lack: spender and the session ids each dispatch used. The target group is not a new label: it is derived from each record's existing `target` field through the mapping above. The token totals the ledger already reads back stay as they are.
   - Two ways to carry the new labels. As fields on the record (`spender`, session ids): the cost is a change to the store schema and to every reader of it. As text inside `text`: nothing in the store changes, and the cost is parse fragility, since each reader must parse a free-text convention and a wording change breaks it silently. Both are open.
   - For: it is the join key that C-12 asks for, written at the time, on a record that exists today. It works for any harness.
   - Against: it is self-reported, so it is only as good as the refresh's own code. Token totals read back from the harness may be a floor, and the ledger's own wording is "tokens if the harness reports them".
3. **OTEL resource attributes.** Set `spender` and `target_group` as resource attributes at session start, as finding-007 recommended for project attribution.
   - For: the labels reach every metric the harness emits, with no join.
   - Against: only harnesses that honour them. marvel's finding-037 says Codex ignores the environment variables and needs per-process config. A subagent's session may not inherit them.
4. **An offline join.** Keep the harness records as they are, and join them to beadle's run records by session id, after the fact.
   - For: no change to the refresh or the roles.
   - Against: finding-007's own complaint. It breaks when logs rotate, it needs a manual merge, and C-05 says a meter that reads after the fact reads a floor.
5. **Two-level attribution.** Spender comes from the role name (mechanism 1 or the audit's existing role column). The target group comes from the ledger's `target` field through the mapping (mechanism 2). Each half uses the cheapest source that is reliable for it.
   - For: neither half carries a cost it does not need.
   - Against: two sources can disagree, and someone has to say which wins.

## What each consumer would read

These are proposed names, not existing fields.

- **The operator's AI usage and cost reports.** They would group by a `spender` value of `beadle`, then by a `target_group` value, and sum across accounts and clusters, since one refresh may be billed to several accounts. The group names for private targets stay in the reports and never in this repository. Whether the reports can take a new label depends on how they ingest, which this idea has not checked.
- **critic.** It would read the dispatch ledger records per firing (run id, spender, target group, session ids, tokens). Of those five inputs, the run id (`run`) and the target (`target`) are fields today, and the target group is derived from `target` through the mapping. Tokens are inside `text` today, and spender and session ids would be new labels (see mechanism 2). critic would parse them from text or read them as new fields, depending on that choice. It would join the records to its own ledger by session id. That would let critic put cost beside outcome for a firing, for example tokens per item whose classification a maintainer kept. critic's side was not checked: this names the fields critic would need, and leaves its input shape to critic.

## Diagnostic, not a gate

Cost per board is a vital sign. It informs the operator and critic and never blocks a refresh, and it is not a target. A refresh that gets cheaper by classifying less has lost quality, which is the failure that item 5, "No Goodhart", of the non-negotiable invariants in beadle's CLAUDE.md names. Each cost figure should sit beside an outcome.

## Open questions

- Does a label set on the scheduled role reach the grader subagents' sessions, or only the parent's?
- Is one value per firing enough, or does a refresh that spans several targets need a per-target split of its spend?
- Which group is the right grain for "the project": the repository, or a coarser group? Who names the groups, and where does the name of a private group live?
- Does the weekly refresh share the daily refresh's labels, or does it need its own `spender` value so the two can be compared?
- Which of the two halves must be written at the time (C-05 and C-12), and which could be joined later at an acceptable loss?
- What would show this was worth building: a refresh's cost per board that the operator could not get from the per-role audit, or a question critic could answer with the label and could not without it?
