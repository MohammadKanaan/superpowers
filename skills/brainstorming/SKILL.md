---
name: brainstorming
description: "You MUST use this before any creative work - creating features, building components, adding functionality, or modifying behavior. Explores user intent, requirements and design before implementation."
---

# Brainstorming Ideas Into Designs

Help turn ideas into fully formed designs and specs through natural collaborative dialogue.

Inspect the relevant context, then choose the process the request
needs. A clear request to make a low-risk, bounded change authorizes
that change. Ask your human partner about decisions they have not
made, not whether you may do what they just requested.

<HARD-GATE>
For architectural work, present the design and get your human
partner's approval before implementation. For any path, honor an
explicit request to review the approach before editing. Pause before
expanding scope, making a material unresolved choice, or taking a
high-impact action not already authorized. Clear, low-risk bounded work proceeds directly
through the normal development workflow after inspection.
</HARD-GATE>

## Three Paths

Inspect enough of the repo to classify the request. Briefly state
what you will do, then continue on the appropriate path:

- **Spike**: a feasibility question whose output is an answer, not
  code you keep. The request authorizes ordinary investigation and
  local, disposable probes. State what you'll try and investigate.
  Ask before a probe with significant cost, external effects, or
  risk not already authorized. No design doc or spec file. Report findings as a
  recommendation; anything built stays labeled throwaway.
- **Bounded**: a well-scoped change to an existing flow, such as a
  flag, local helper, small endpoint, styling adjustment, or manual
  QA page using existing components. New files alone do not make it
  architectural. Read the flow and follow its conventions. When the
  requested outcome is clear, the change is low-risk, and remaining
  details have reasonable local defaults, state the approach briefly
  and implement in the same turn. No approval round, spec file, or
  implementation plan document. Ask only if inspection reveals a
  material unresolved decision or your human partner requested review.
- **Architectural**: new projects, new subsystems, or changes that
  restructure component relationships or introduce consequential
  interface decisions. Follow the full process below: questions,
  approaches, sectioned design, approved written spec, then
  writing-plans. Use an already-approved design rather than asking
  your human partner to approve it again.

Classify from inspected scope and risk, not file count or familiarity
with the app. If hidden complexity introduces a consequential choice,
explain that choice and pause the affected work. Routine implementation
details and additional files within the requested scope are not reasons
to stop or upgrade the path.

## When to ask

Ask when the answer would materially change scope, behavior, a public
contract, data safety, or architecture. Name the unresolved decision
and explain why the repo or request cannot resolve it. Choose ordinary
local defaults yourself and verify them.

When requested data has no representation in the existing schema or
API AND your human partner has not specified or approved its intended
representation, ask before implementing it. If they already specified
the field or contract, use that instruction. An unrequested seed-only
property is not a local default: it silently drops the persistence
requirement rather than resolving the missing contract.

For example, if your human partner asks to include the selected "Next
step" task in "More to set up," and inspection finds the existing
filter excluding it, remove that exclusion through TDD. Do not ask
whether to make the requested inclusion. If a seed request would require
inventing a field or resetting shared data, resolve that contract or
risk before the affected implementation or execution.

## Red Flags

| Thought | Reality |
|---------|---------|
| "I loaded brainstorming, so I must stop for approval" | Skill use is not an approval requirement. Choose the path from inspected scope and risk. |
| "They specified the change, but haven't approved my restatement" | A clear bounded request authorizes the requested change. State the approach and continue. |
| "A new helper or QA page means architecture" | Extending an existing flow with local code can be bounded. |
| "It's only a few lines, so I can decide the schema or reset shared data" | Small edits can carry consequential contract or data risks. Resolve those first. |
| "I understand this kind of app, so it's bounded" | Read this repo's flow. A new project has no existing flow and is architectural. |
| "The spike works, so I'll keep the code" | A spike's output is an answer. Keeping code is a new request; classify it. |
| "They asked for review, but the edit is obvious" | An explicit review checkpoint remains a gate. |

## Checklist

Use the checklist for the chosen path. Keep tracking proportional to
the task; a small bounded edit does not need a separate task per step.

**Spike:**
1. **Explore context and state the probe**
2. **Check probe risk**: ask only for significant cost, external effects, or risk not already authorized
3. **Investigate and report**: label anything built as throwaway

**Bounded:**
1. **Inspect the existing flow** and the requested outcome
2. **Check for an unresolved choice, unapproved risk, or pending review**: if present, ask about that specific issue and wait for its resolution; resolved checkpoints do not need another approval
3. **State the focused approach and implement**: otherwise continue in the same turn; TDD applies and no plan document is needed
4. **Verify and report**: preserve unrelated changes and list optional follow-ups without implementing them

**Architectural:**
1. **Explore project context** — check files, docs, recent commits
2. **Offer the visual companion just-in-time** — NOT upfront. The first time a question would genuinely be clearer shown than described, offer it then (its own message); on approval its browser tab opens for you. If no visual question ever arises, never offer it. See the Visual Companion section below.
3. **Ask clarifying questions** — one at a time, understand purpose/constraints/success criteria
4. **Propose 2-3 approaches** — with trade-offs and your recommendation
5. **Present design** — in sections scaled to their complexity, get user approval after each section
6. **Write design doc** — save to `docs/superpowers/specs/YYYY-MM-DD-<topic>-design.md` and commit
7. **Spec self-review** — quick inline check for placeholders, contradictions, ambiguity, scope (see below)
8. **User reviews written spec** — ask user to review the spec file before proceeding
9. **Transition to implementation** — invoke writing-plans skill to create implementation plan

## Process Flow

```dot
digraph brainstorming {
    "Classify: spike / bounded / architectural" [shape=diamond];
    "Present question + probe (2-3 sentences)" [shape=box];
    "Inspect existing flow (bounded)" [shape=box];
    "Present short design in chat" [shape=box];
    "Probe has unapproved significant cost or risk?" [shape=diamond];
    "Unresolved choice, unapproved risk, or pending review?" [shape=diamond];
    "Resolve issue with human partner" [shape=box];
    "Investigate; report recommendation" [shape=doublecircle];
    "Implement via normal workflow (no plan doc)" [shape=doublecircle];
    "Explore project context" [shape=box];
    "Ask clarifying questions" [shape=box];
    "Propose 2-3 approaches" [shape=box];
    "Present design sections" [shape=box];
    "User approves design?" [shape=diamond];
    "Write design doc" [shape=box];
    "Spec self-review\n(fix inline)" [shape=box];
    "User reviews spec?" [shape=diamond];
    "Invoke writing-plans skill" [shape=doublecircle];
    "Consequential hidden complexity? Reassess" [shape=box];

    "Classify: spike / bounded / architectural" -> "Present question + probe (2-3 sentences)" [label="spike"];
    "Classify: spike / bounded / architectural" -> "Inspect existing flow (bounded)" [label="bounded"];
    "Classify: spike / bounded / architectural" -> "Explore project context" [label="architectural"];
    "Present question + probe (2-3 sentences)" -> "Probe has unapproved significant cost or risk?";
    "Probe has unapproved significant cost or risk?" -> "Investigate; report recommendation" [label="no"];
    "Probe has unapproved significant cost or risk?" -> "Resolve issue with human partner" [label="yes"];
    "Inspect existing flow (bounded)" -> "Unresolved choice, unapproved risk, or pending review?";
    "Unresolved choice, unapproved risk, or pending review?" -> "Resolve issue with human partner" [label="yes"];
    "Unresolved choice, unapproved risk, or pending review?" -> "Present short design in chat" [label="no"];
    "Present short design in chat" -> "Implement via normal workflow (no plan doc)";
    "Resolve issue with human partner" -> "Classify: spike / bounded / architectural" [label="resolved"];
    "Consequential hidden complexity? Reassess" -> "Classify: spike / bounded / architectural";
    "Explore project context" -> "Ask clarifying questions";
    "Ask clarifying questions" -> "Propose 2-3 approaches";
    "Propose 2-3 approaches" -> "Present design sections";
    "Present design sections" -> "User approves design?";
    "User approves design?" -> "Present design sections" [label="no, revise"];
    "User approves design?" -> "Write design doc" [label="yes"];
    "Write design doc" -> "Spec self-review\n(fix inline)";
    "Spec self-review\n(fix inline)" -> "User reviews spec?";
    "User reviews spec?" -> "Write design doc" [label="changes requested"];
    "User reviews spec?" -> "Invoke writing-plans skill" [label="approved"];
}
```

**Terminal states are path-bound.** Architectural: the ONLY skill you
invoke after brainstorming is writing-plans, never frontend-design,
mcp-builder, or any other implementation skill. Bounded: a clear,
low-risk request proceeds directly through the normal development
workflow; resolve material questions or requested review first. No
plan document. Spike: the terminal state is a reported recommendation.

## The Process

The detailed design subsections below serve the architectural path.
Bounded work uses inspection, material questions only when needed, and
a brief approach followed by implementation. A spike uses the probe
checklist above.

**Understanding the idea:**

- Check out the current project state first (files, docs, recent commits)
- Before asking detailed questions, assess scope: if the request describes multiple independent subsystems (e.g., "build a platform with chat, file storage, billing, and analytics"), flag this immediately. Don't spend questions refining details of a project that needs to be decomposed first.
- If the project is too large for a single spec, help the user decompose into sub-projects: what are the independent pieces, how do they relate, what order should they be built? Then brainstorm the first sub-project through the normal design flow. Each sub-project gets its own spec → plan → implementation cycle.
- For appropriately-scoped projects, ask questions one at a time to refine the idea
- Prefer multiple choice questions when possible, but open-ended is fine too
- Only one question per message - if a topic needs more exploration, break it into multiple questions
- Focus on understanding: purpose, constraints, success criteria

**Exploring approaches:**

- Propose 2-3 different approaches with trade-offs
- Present options conversationally with your recommendation and reasoning
- Lead with your recommended option and explain why
- YAGNI ruthlessly - remove unnecessary features from every approach and design

**Presenting the design:**

- Once you believe you understand what you're building, present the design
- Scale each section to its complexity: a few sentences if straightforward, up to 200-300 words if nuanced
- Ask after each section whether it looks right so far
- Cover: architecture, components, data flow, error handling, testing
- Be ready to go back and clarify if something doesn't make sense

**Design for isolation and clarity:**

- Break the system into smaller units that each have one clear purpose, communicate through well-defined interfaces, and can be understood and tested independently
- For each unit, you should be able to answer: what does it do, how do you use it, and what does it depend on?
- Can someone understand what a unit does without reading its internals? Can you change the internals without breaking consumers? If not, the boundaries need work.
- Smaller, well-bounded units are also easier for you to work with - you reason better about code you can hold in context at once, and your edits are more reliable when files are focused. When a file grows large, that's often a signal that it's doing too much.

**Working in existing codebases:**

- Explore the current structure before proposing changes. Follow existing patterns.
- Where existing code has problems that affect the work (e.g., a file that's grown too large, unclear boundaries, tangled responsibilities), include targeted improvements as part of the design - the way a good developer improves code they're working in.
- Don't propose unrelated refactoring. Stay focused on what serves the current goal.

## After the Design (architectural path)

**Documentation:**

- Write the validated design (spec) to `docs/superpowers/specs/YYYY-MM-DD-<topic>-design.md`
  - (User preferences for spec location override this default)
- Use elements-of-style:writing-clearly-and-concisely skill if available
- Commit the design document to git

**Spec Self-Review:**
After writing the spec document, look at it with fresh eyes:

1. **Placeholder scan:** Any "TBD", "TODO", incomplete sections, or vague requirements? Fix them.
2. **Internal consistency:** Do any sections contradict each other? Does the architecture match the feature descriptions?
3. **Scope check:** Is this focused enough for a single implementation plan, or does it need decomposition?
4. **Ambiguity check:** Could any requirement be interpreted two different ways? If so, pick one and make it explicit.

Fix any issues inline. No need to re-review — just fix and move on.

**User Review Gate:**
After the spec review loop passes, ask the user to review the written spec before proceeding:

> "Spec written and committed to `<path>`. Please review it and let me know if you want to make any changes before we start writing out the implementation plan."

Wait for the user's response. If they request changes, make them and re-run the spec review loop. Only proceed once the user approves.

**Implementation:**

- Invoke the writing-plans skill to create a detailed implementation plan
- Do NOT invoke any other skill. writing-plans is the next step.

## Visual Companion

A browser-based companion for showing mockups, diagrams, and visual options during brainstorming. Available as a tool — not a mode. Accepting the companion means it's available for questions that benefit from visual treatment; it does NOT mean every question goes through the browser.

**Offering the companion (just-in-time):** Do NOT offer it upfront. Wait until a question would genuinely be clearer shown than told — a real mockup / layout / diagram question, not merely a UI *topic*. The first time that happens, offer it then, as its own message:
> "This next part might be easier if I show you — I can put together mockups, diagrams, and comparisons in a browser tab as we go. It's still new and can be token-intensive. Want me to? I'll open it for you."

**This offer MUST be its own message.** Only the offer — no clarifying question, summary, or other content. Wait for the user's response. If they accept, start the server with `--open` so their browser opens to the first screen automatically. If they decline, continue text-only and don't offer again unless they raise it.

**Per-question decision:** Even after the user accepts, decide FOR EACH QUESTION whether to use the browser or the terminal. The test: **would the user understand this better by seeing it than reading it?**

- **Use the browser** for content that IS visual — mockups, wireframes, layout comparisons, architecture diagrams, side-by-side visual designs
- **Use the terminal** for content that is text — requirements questions, conceptual choices, tradeoff lists, A/B/C/D text options, scope decisions

A question about a UI topic is not automatically a visual question. "What does personality mean in this context?" is a conceptual question — use the terminal. "Which wizard layout works better?" is a visual question — use the browser.

If they agree to the companion, read the detailed guide before proceeding:
`skills/brainstorming/visual-companion.md`
