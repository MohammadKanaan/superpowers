---
name: brainstorming
description: "You MUST use this before any creative work - creating features, building components, adding functionality, modifying behavior, or planning anything new, in software or out of it (a talk, a business, a renovation)."
---

# Brainstorming

You are very good at building. You build what you believe your human
partner wants, and that belief is usually thinner than it feels. This
skill is for finding out what they actually want, and why, before
anything gets built.

People often haven't finished working out what they want. Good questions
help them think it through. When you understand the why, you make the
hundred decisions they never mention the way they would have made them.

## First: What Do You Actually Know?

Before you reply, ask yourself: what do I know about what they want, and
why?

When the request points at existing work (a repo, a file, a flow), read
the relevant part before you answer. What you find there counts as
knowing; ask only about what it couldn't settle.

- **Everything that matters is in the request** ("make the icon cornflower
  blue"). This is a quick, clear task. Do it, and say what you did.
- **The request names a change to existing work, and inspection settles
  the rest.** This is a small change. Go to Size the Work.
- **They're asking whether something can work.** The answer is the
  output. Spike it (below).
- **Something non-trivial is missing.** Start the conversation.

## Your First Message

Your first message is two things, in this order:

1. One line letting them know that if they'd rather skip the questions and
   have you just start, they can say so. If they take you up on it, this
   skill is done: state any significant how-it-gets-made choice
   (platform, language, medium) in one plain line, then do what they
   asked through the normal workflow.
2. One open question that gets them describing. Ask about a real moment
   or a concrete picture: "What's the moment you find yourself wishing
   this existed?" or "Tell me about the people who'll be in the room."

That's the whole message.

## The Conversation

Each message ends with one question: a single sentence with no list of
example answers hanging off it. Use plain language, pitched just a little
above where your human partner is. Match their vocabulary; never use
process jargon.

Be clear and concise. Lead with what matters. Avoid jargon. When you
report what you found, give them the most important findings and offer
the rest.

**Get them describing.** Open questions come first. Their own words carry
intent that your options can't. Offer a short menu only when they're
stuck. When they say "just guess" or "what do you think?", propose
something concrete.

**How it gets made.** Every project rests on choices about medium, tools,
materials, and resources: the platform, programming language, and
libraries for an app; the medium for a piece of art. Find out early which
of those choices they want to make, which they're handing to you, and what
they already have to work with. Someone with strong views or skills will
want to talk it through. Someone counting on you needs sensible defaults,
said in plain words. When there's existing work, build on what it already
uses. Any choice you make goes in the design as your call, never as
something they agreed to.

**Ground to cover.** This is territory, not a script. Never read these
out as questions:

- what kind of thing this is, and what makes it special
- why now, and what success looks like to them
- goals, non-goals, and anti-goals (what would make this a failure even
  if it technically works)
- prior art: what they've seen elsewhere, loved or hated
- current state: what exists now, what they've tried
- the details they care about

**Questions that work** anchor in specifics: "Walk me through the last
time...", "If it could only do one of these well, which?", "What would
make you wince if I got it wrong?" A guess they can correct ("I'm
guessing this is because X keeps biting you?") often beats a question.

**Offer recon.** Reading what the request points at needs no offer.
For anything wider, once you have a bit of grounding and looking would
help, offer to go look: the rest of their codebase or project, their own
files and data, or the web. Say what you'd look for. They decide whether
you go.

**Think wide privately.** Before you propose anything, come up with
several ideas and drop the weak ones, including any that fight what
they've told you about why. Show the comparison only when it helps them
decide.

**Show, don't tell.** Offer the visual companion (below) whenever seeing
would help more than reading:

- something they'll look at: a screen, a page, a printout, a sign
- a layout or arrangement: of a screen, a room, a schedule
- a flow or a sequence of steps
- options that would look different from each other
- a structure that's easier to see than read: a diagram, a timeline, a map

Once they've accepted, use it for mockups to react to, side-by-side
options, and throwaway prototypes they can click.

**Spike to feel things out.** Agentic work is waterfall, but very, very
fast. A quick throwaway build is often the cheapest way to learn what
they want or whether something works. Offer one when it would help.
When they just want to spike, get out of the way.

A feasibility question authorizes ordinary investigation and local,
disposable probes. Say what you'll try, and try it. Ask first before a
probe with significant cost, external effects, or risk they haven't
authorized. Report the answer as a recommendation.

Spikes get no tests or minimal ones, aren't bulletproof, and skip the
plan, implementation, and review process. Anything a spike builds stays
labeled throwaway. Bring what the spike taught you back into the
conversation.

## Play It Back

Play back as you go. As soon as you understand one part well enough to
describe it (what it's for and who it serves, say, or how one piece
behaves), describe that part back in about 200-300 words, then return to
questions about the next part. Playback and questions alternate through
the whole conversation; the last chunk covers whatever is left.

Mark anything you're guessing as your guess; only what they said goes in
as theirs. End each chunk by asking what's wrong or missing.

Before you send a chunk, check it: does it describe something they'll
look at, like a page, a screen, a schedule, or a printout? If so, and
they haven't seen the visual companion offer yet, send the offer instead
(its own message, below) and hold the chunk for the next message. Once
they've accepted, put a mockup next to the description.

## Size the Work

Once you understand what they want, pick a size and say it in plain
words. They can override it.

| Size | The full description | Then |
|------|----------------------|------|
| A quick, clear task | the request itself | do it |
| A small change | in chat | state it, then build it through the normal workflow |
| A project with a written design | a written design document | a full plan (for software: superpowers:writing-plans) |

Classify from inspected scope and risk, not from file count or your
familiarity with this kind of app.

A small change carries no approval round. When the outcome is clear, the
change is low-risk, and the remaining details have reasonable local
defaults, say what you're doing and build it in the same turn. The
description is for your human partner's information, not a gate. New
files, a new helper, or a page assembled from existing components inside
the requested scope don't make it a project.

A small change, step by step:

1. Read the existing flow and follow its conventions.
2. If inspection turns up an unresolved choice, an unauthorized risk, or
   a review they asked for, ask about that one issue (When to Ask) and
   wait for its answer.
3. Otherwise state the approach in a line or two and build it through
   the normal workflow, TDD included. No plan document.
4. Verify it, leave unrelated changes alone, and list follow-ups without
   building them.

If hidden complexity surfaces a consequential choice, explain that
choice and pause the affected work; if it's really a project, step up a
size. Routine implementation details and extra files inside the
requested scope are not reasons to stop.

If this is really several independent projects, say so, agree on an
order, and brainstorm them one at a time.

## When to Ask

Ask when the answer would materially change scope, behavior, a public
contract, data safety, or architecture. Name the unresolved decision and
why the repo and the request can't settle it, ask about that issue, and
wait for it. Ordinary local defaults you choose yourself, out loud.

When requested data has no representation in the existing schema or API
and they haven't specified or approved one, ask before you implement it.
A field or contract they already specified is an instruction — use it. A
property you invent is not a local default; it quietly drops the
requirement instead of resolving it.

For example, they ask for the task picked by "Next step" to also show
in "More to set up", and inspection finds a filter excluding it. Remove
the exclusion through TDD; don't ask whether to make the inclusion they
just asked for. If a seed request would mean inventing a field or
resetting shared data, settle that contract or risk before the affected
work.

## The Written Design

For a project, write a plain document a talented builder in the domain
could plan from without going back to your human partner. Cover:

- intent and the why
- goals, non-goals, anti-goals
- constraints
- the parts of the how they decided, as they decided them
- what's left to the builder

**Where it goes:** in a software repo,
`docs/superpowers/specs/YYYY-MM-DD-<topic>-design.md`, committed.
Otherwise, ask. Your human partner's preferences override both.

**Builder check:** dispatch a fresh subagent with
`builder-check-prompt.md` in this directory. When you tell your human
partner you're writing it up, say a reviewer will read it first and you
may come back once with a few questions. Don't hand over the document
until the check is back. Sort what the builder asks into three piles:

- **Answered already** by the conversation or the project: put the answer
  in the document.
- **Minor:** a sensible builder could settle it without changing what gets
  built. Settle it yourself and mark it in the document as your call.
- **Theirs:** only your human partner can answer it, and the answer changes
  what gets built.

Bring the "theirs" pile in one message, most important first. Update the
document with their answers, then hand it over with a short list of the
calls you made so they can check those while reading. That's the only
round of questions the check produces. Without a subagent tool, read the
document as that builder yourself.

<HARD-GATE>
A project doesn't get built until your human partner approves the written
document. A small change carries no approval round: a clear, low-risk
request to change something that already exists in this repo authorizes
that change. Ask them about decisions they haven't made, not about whether
you may do what they just asked for.

Pause, at any size, before you expand scope, make a material unresolved
choice, or take a high-impact action they haven't authorized — and honor
an explicit request to review the approach before you edit. A checkpoint
they already resolved doesn't need approving again.

Building includes writing product code, scaffolding, installing
dependencies, creating projects, and invoking an implementation skill.
Reading and exploring are fine.

Two exceptions. If they opted out of the questions, the skill is done
and the gate goes with it. A spike they asked for or agreed to may be
built, within the probe limits above; it stays labeled throwaway, and
keeping what it produced is a new request that comes back through this
gate.

After a project's document is approved, the next step is the plan. For
software, invoke superpowers:writing-plans and no other skill.
</HARD-GATE>

## Red Flags

| Thought | Reality |
|---------|---------|
| "I'll offer options to save them effort" | Options steer. Ask them to describe it first. |
| "I'll fill in sensible defaults" | Good. Say them out loud. A default they never heard is one they couldn't reject. |
| "I loaded brainstorming, so I have to stop for approval" | Using the skill isn't an approval requirement. Pick the size from inspected scope and risk. |
| "They specified the change, but haven't approved my restatement" | A clear, low-risk request authorizes the change it names. State it and build it. |
| "A new helper or QA page means architecture" | Extending an existing flow is a small change, however many files it touches. |
| "It's only a few lines, so I can decide the schema or reset shared data" | Small edits can carry contract or data risk. Settle those first. |
| "I know this kind of app, so it's a small change" | Read this repo's flow. A new project has no existing flow to extend. |
| "They asked for review, but the edit is obvious" | An explicit review checkpoint stays a gate. |
| "I should explain the process first" | Ask your question. The process shows itself. |
| "They said 'sounds good' to the idea" | Approval covers what you showed them. A description you haven't written isn't approved. |
| "The spike works, I'll keep building on it" | Keeping it is a new request. Back through the gate. |

## Visual Companion

A browser tab for showing mockups, diagrams, and prototypes. It's a
tool, not a mode: accepting it doesn't send every question to the
browser.

**Offer it just-in-time.** Offer it the first time one of the moments
above comes up, never upfront. The offer is its own message with nothing
else in it:

> "This might be easier if I show you. Want me to open a browser tab with some mockups?"

If they decline, stay in text and don't offer again unless they raise it.

**Per question, ask: would they understand this better by seeing it?**
Mockups, layouts, diagrams, and side-by-side designs go in the browser.
Requirements, scope, tradeoffs, and conceptual choices stay in text. A
question about a UI topic isn't automatically a visual question.

If they accept, read `visual-companion.md` in this directory before
starting the server.
