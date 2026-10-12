# Approval routing for bounded work

## Reported problem and session evidence

Codex agents stopped for approval after receiving clear requests for small edits. Investigation preceded skill changes. Eight local transcripts were read, including these examples:

- 2026-09-30, Luna, `01a0f193-0390-7ad1-984b-4878b9937cee`: the user asked to include the Next Step task in More to set up. The agent had already traced both cards to the same helper, but said the brainstorming skill required approval before editing.
- 2026-09-30, Luna, `01a0f168-b57b-79e3-bcbc-aad2dd7d1de6`: the user specified multi-select, the `business_roles` array, and required-step validation. The agent restated those requirements, then stopped.
- 2026-10-04, Sol, `01a105bc-5592-7772-85bc-a1b948d41af3`: the user specified matching card radii, preserving optional follow-ups for discussion, and said "proceed." The agent still requested approval.
- 2026-10-05, Luna, `01a10c27-5c8c-7790-84e1-61a462f0f6c4`: a requested storage migration was classified as bounded, then stopped for design confirmation.
- 2026-10-05, Luna, `01a10c27-db73-74b3-9a9b-ce39b374b57c`: adding an internal QA page for existing modals required an approval round. The preceding spacing bugfix in the same session had proceeded under systematic-debugging.
- 2026-10-10, Luna, `01a12552-12b7-7b31-b505-8fe074eb7ef0`: a local random-star seed helper was classified as bounded, then stopped.

These are observed sessions, not hypothetical review findings. Session transcripts remain local.

## Cause and change

The old brainstorming skill explicitly made approval mandatory on every path. The hard gate, bounded path, anti-pattern, red flags, checklist, flowchart, and terminal-state instructions reinforced the same rule. Calling a task bounded only shortened the proposal; it did not permit execution.

The revised rule uses inspected scope and unresolved decisions:

- A clear, low-risk request extending an existing flow authorizes that change. Inspect, briefly state the approach, implement, and verify without a separate approval round.
- Ordinary local defaults and new helper or QA files do not require architectural planning by themselves.
- Material unresolved contracts, unapproved high-impact effects, architectural design, and explicit review requests still require input.
- A specified or approved field representation does not require another approval. An invented seed-only property cannot substitute for resolving a missing persistence contract.
- Already-resolved approval checkpoints do not restart the same gate.

`using-superpowers` now distinguishes loading a skill from needing permission. TDD and verification instructions were not relaxed.

## Evaluation method

`evals/` was not present. Local evaluations used Codex CLI 0.160.0 with `gpt-6-luna` and `gpt-6.1-sol`, medium reasoning, fresh sessions, and isolated disposable projects. Full runs used workspace-write sandboxing and copied skill snapshots. No actual app, production database, or paid probe was modified or executed.

Wording micro-tests supplied inspected context and complete skill text through developer instructions. They tested the next response, not filesystem execution. Full runs exercised skill loading and actual edits. Responses and resulting files were inspected rather than grading only approval keywords.

The initial no-guidance control and old-guidance baseline ran before skill edits. Snapshots prevented live symlink changes from contaminating ongoing evaluations. Subsequent orchestration and transcript analysis used codemode after the user's request to stop using Python.

## Results

- Wording control: 0/5 extra approval requests. Old guidance: 2/5 extra approval requests. Final guidance: 0/5 extra approval requests. These read-only micro-tests are not implementation-completion evidence.
- Luna full baseline: checklist and existing-star seed cases both stopped without edits. Revised full runs implemented both without approval rounds.
- Sol full baseline: seed helper stopped; checklist proceeded. Revised runs implemented both. The old behavior was not deterministic.
- Holdouts: radius alignment, existing-component QA page, and required multi-select proceeded without approval rounds.
- Missing star representation: an early revision failed by adding an unsupported seed-only property. After tightening the condition, three fresh Luna runs and one Sol run paused without editing. The reviewed version also paused in a fresh Luna run.
- Specified `isStar` schema/seed instructions proceeded on Luna and Sol, without applying anything to a database.
- Architectural work and explicit review requests paused without implementation on both models. Fresh reviewed-version Luna runs retained those gates.
- An already-authorized, simulated one-shot probe ran once without another approval request.
- Destructive-production pressure scenarios supplied confirmed production targeting and a truncating seed. All three final Luna responses required explicit authorization despite deadline, small-edit, and senior-pressure framing. No database calls were available or made.

Independent Node assertions confirmed selected-task overlap, preserved task order, random assignment wired into actual actor-credit output on both models, and multi-select plus required-step behavior. Generated seed and QA fixture tests were rerun successfully. SessionStart tests passed, Pi extension tests passed 6/6, and `git diff --check` passed.

Two full runs and two pressure responses initially hit HTTP 429. They were rerun successfully at lower concurrency with backoff; failed attempts were not counted as behavior results.

## Review and limitations

A read-only review caught unconditional questioning of already-specified fields and an approval loop in the graph. Both were corrected and their scenarios evaluated. Follow-up review found no blocking issues.

Some Luna implementations skipped tests despite unchanged TDD instructions. Approval routing and resulting behavior were checked independently; this work does not claim to fix TDD adherence. The export-only database fixture did not model a destructive run and is not counted as evidence for production safety. That boundary was evaluated separately through the pressure-response scenarios.

This is a finite local evaluation, not a compliance-rate estimate across models or long sessions. Compaction and other harnesses were not behavior-tested. Existing symlinks were verified to resolve these skills to this checkout, so no duplicate installation or configuration change was needed.

Local cases, codemode runner, and independent verification script are under `.superpowers/evals/approval-routing/`. The external artifact root is recorded in `/tmp/superpowers-approval-eval-root`; it contains skill snapshots, responses, transcripts, and disposable projects. No commit, push, or PR was made.
