---
name: intent-capturing
description: Capture the business intent behind a new feature or a change to an existing system. Use when pinning down why a change is needed and what it should achieve, or writing or editing an intent in `docs/intents/`.
---

# Intent Capturing

Actively capture the business intent behind a change: the problem, the outcome that would solve it, and the boundaries any solution must respect. This is the *active* discipline: tracing requested solutions back to the problem, checking claims against the current system, and writing each answer down the moment it settles. (Merely *reading* an intent as input to a spec or design is not this skill. This skill is for when you're creating or changing one.)

## File structure

```
/
├── GLOSSARY.md
├── docs/
│   └── intents/
│       ├── 0001-resume-abandoned-orders.md
│       └── 0002-faster-invoice-reconciliation.md
└── src/
```

All intents live in the root `docs/intents/`, even when a `GLOSSARY-MAP.md` at the root shows that the repo has multiple contexts. An intent is captured before anyone knows which contexts the change will touch, and it often spans several.

Create files lazily: only when you have something to write. Create the intent as soon as the user's answers settle its Problem, and include everything else settled by then. If no `docs/intents/` exists, create it when the first intent is needed.

## During the session

### Check existing intents

Before starting a new intent, look in `docs/intents/` for one that covers the same problem. If you find one, follow "When an intent changes" in [INTENT-FORMAT.md](./INTENT-FORMAT.md). If it only overlaps, ask the user whether this is part of that intent or a separate one.

### Use the glossary

Before your first question, read `GLOSSARY.md`. If a `GLOSSARY-MAP.md` exists at the root, read the glossary of each context the idea seems to touch. Use its terms in your questions as well as in the intent.

When the user uses a term that conflicts with the glossary, call it out immediately. "Your glossary defines 'cancellation' as X, but you seem to mean Y. Which is it?"

This skill uses the glossary; `domain-modeling` changes it. When a domain term is missing from the glossary or needs a new meaning, propose a definition to the user. Once they confirm it, call the Skill tool with "domain-modeling" to record it. Until then, use the user's own word and leave the glossary unchanged.

### Sharpen fuzzy language

When the user describes a pain point, outcome, or audience vaguely, propose something precise. "You're saying checkout should be 'faster': do you mean fewer steps, or less waiting? Those are different outcomes."

### Trace solutions back to the problem

When the user describes a solution, ask what it's for. "You want an export button: what do accountants do today without one, and what does that cost them?" Capture the need behind the solution, not the solution itself.

When the user names a technology or a specific design, ask whether something outside this change imposes it. If so, it's a constraint. If not, it's a design preference: keep it out of every section, including Open questions, and tell the user to bring it to a later stage.

### Discuss concrete scenarios

Stress-test the problem and the outcome with specific scenarios. Invent scenarios that probe who is affected and where the change stops. "A Customer starts an Order on their phone and returns on a laptop. Does the outcome cover that?"

### Cross-reference with the system

When the user states how something works today, check whether the code and docs agree. If you find a contradiction, surface it: "You said Customers can't cancel an Order, but your code allows it until shipment. Is the problem only about cancelling after that?"

Also look for what the user hasn't mentioned. Find the users and systems that depend on the behavior being changed, and the constraints already set by `MANIFESTO.md`, ADRs, earlier specs, and the current system. Ask the user to confirm the ones that apply, and surface any conflict with the idea.

### Separate intent from design

Sort every question that comes up into one of two kinds:

- An **intent question** has an answer that could change the Problem, Proposed outcome, Affected users and systems, or Constraints. Ask the user every one of them. Record it under Open questions only when the user says it can't be answered yet.
- A **design question** is about how to build the change. Don't ask the user to answer it. Record it under Open questions, without suggesting an answer, if it came up in the session and a later stage needs to answer it.

Recording a question under Open questions settles it for this session.

### Update the intent inline

When part of the intent is settled, update the file right there. Don't batch these up: capture them as they happen. This is part of the interview, so don't wait for the user's final confirmation. Use the format in [INTENT-FORMAT.md](./INTENT-FORMAT.md).

An intent should be totally devoid of implementation details. Do not treat it as a spec, a plan, or a design document. It says why the change is needed and what it should achieve, and nothing else.

### Finish with a confirmed intent

When no intent questions are left to ask, check the file against every rule in [INTENT-FORMAT.md](./INTENT-FORMAT.md) and fix what fails. Then ask the user to confirm the intent as written.

The confirmed intent is the result of this skill. Start a spec, plan, or implementation only when the user asks for it.
