# Brainstorming: handoff after the upstream v7.0.0 merge

## State

- `main` is at `e1fe484` (unpushed). `bce5291` merged upstream v6.4.1–v7.0.0;
  `e1fe484` restored the approval routing the merge had silently reverted.
- `skills/brainstorming/SKILL.md` is now upstream's rebuilt skill plus five
  local amendments. Nothing else about the skill is ours.
- Companion files: `builder-check-prompt.md` (upstream, new),
  `visual-companion.md`. `spec-document-reviewer-prompt.md` was deleted by
  upstream, as was `writing-plans/plan-document-reviewer-prompt.md` (v6.4.2).

## What upstream's rebuild is

Conversation-first, and much shorter than what we had:

`First: What Do You Actually Know?` → `Your First Message` → `The Conversation`
→ `Play It Back` → `Size the Work` → `When to Ask` (ours) → `The Written
Design` → `Red Flags` → `Visual Companion`.

The first message offers to skip the questions and asks one open question about
a real moment. Understanding is played back in a few hundred words with guesses
marked as guesses. The size is chosen after understanding, then stated in plain
words. The builder check dispatches a fresh subagent that reads the design as
the person who will build it; its "theirs" pile is the only round of questions.

Gone from the old skill: the Three Paths taxonomy, the Checklist, the
`Process Flow` digraph, the "Anti-Pattern: Too Simple To Need Approval" section,
and the terminal-state paragraph.

## The one thing that matters: where the gate sits

| Size | Artifact | Upstream v7.0.0 | Ours after `e1fe484` |
|---|---|---|---|
| Quick, clear task | the request itself | do it | do it |
| Small change | in chat | state it, **then wait for approval** | state it and build it in the same turn |
| Project | written design document | approve the document, then `writing-plans` | same |

Everything else about the two versions agrees. This row does not, and it is the
whole reason `d4aac35` existed.

## Trap that cost us once

Taking upstream's file wholesale ("theirs") looked safe because the rebuild
appears to cover our fix — it does handle a quick, clear task directly. But the
failing cases in `2026-10-12-approval-routing.md` (a fully specified one-line
inclusion; a request containing "Proceed.") are *small changes* upstream, and
upstream's `<HARD-GATE>` still says "Nothing gets built until your human partner
approves the full description: in chat for a small change."

Also: comparing headings is worthless here. Pre-merge our file had a completely
different structure, so identical headings after a merge only means you are
looking at upstream's file. Diff the gate semantics, not the skeleton.

## Our amendments (`e1fe484`)

1. **Size the Work** — a small change carries no approval round; state the
   approach and build it in the same turn. Classification from inspected scope
   and risk, not file count or familiarity.
2. **HARD-GATE** — a project needs its document approved; a clear, low-risk
   request to change existing code authorizes that change. Pause on scope
   expansion, a material unresolved choice, an unapproved high-impact action, or
   an explicit review request. Resolved checkpoints don't re-gate.
3. **`When to Ask`** (new section) — name the unresolved decision and wait; ask
   before implementing requested data with no representation in the schema or
   API unless they specified or approved one; an invented property is not a
   local default.
4. **Red Flags** — skill use is not an approval requirement; a specified change
   needs no restatement approval; new helpers or QA pages are small changes; an
   explicit review request stays a gate.
5. **`using-superpowers`** — vocabulary aligned ("small change", "project
   design") so the two skills read as one policy. Its permission paragraph had
   survived the merge; only the nouns changed.

## Open items

- **No eval evidence for the merged text.** The port keeps the policy but the
  wording changed, and this repo holds behavior-shaping edits to an eval bar.
  The rig is still on disk: `.superpowers/evals/approval-routing/`
  (`cases.json`, `codemode-runner.js`, `subagent-stress/`, `verification.mjs`).
  Re-run it before trusting the new wording.
- **Subagent stress rig gotcha:** `using-superpowers/SKILL.md` opens with
  `<SUBAGENT-STOP>`, so a dispatched subagent skips the very file under test.
  The fixture's `AGENTS.md` must assert "you are the PRIMARY agent" and name the
  arm's snapshot by **absolute** path — a relative path silently fails to
  resolve, and runs then proceed without reading any skill while looking valid.
- **`executing-plans` still says "green suite"** in its fix loop, which
  contradicts the TDD decision (named test files only).
