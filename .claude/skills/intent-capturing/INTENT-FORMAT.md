# Intent Format

Intents live in `docs/intents/` and use sequential numbering: `0001-slug.md`, `0002-slug.md`, etc.

## Template

```md
# {Short title of the change, in business terms}

## Problem

{What is currently impossible or inconvenient to do, and what pain points this creates.}

## Proposed outcome

{What "better" looks like: what should change after implementation.}

## Affected users and systems

- **{Role, team, or service}**: {how the change affects it}

## Constraints

- **{Boundary}**: {what any solution must respect} ({where this comes from})

## Open questions

- {Unresolved question} {What its answer affects, and who can answer it, if known.}
```

Keep all five sections, in this order. During the session, leave a section empty until some of its content is settled. If Constraints or Open questions turns out to have nothing to record, write "None." so readers know it was considered.

## Section rules

### Problem

- **Describe today, not the missing feature.** "There's no export button" is a solution in disguise. "Accountants retype every Invoice into the ledger" is a problem.
- **Say who feels each pain point and what it costs them**, such as lost time, errors, or lost Customers.
- **For a change to existing behavior, say how it works now** and why that is no longer good enough.

### Proposed outcome

- **Describe the result, not the solution.** Write "Invoices reach the ledger without retyping", not "Add a CSV export".
- **Make it observable.** Someone using the system should be able to tell whether it happened. "Checkout is easier" can't be checked. "A returning Customer can finish an Order where they left off" can. Include a target only if the user gives one.
- **Match it to the Problem.** Every pain point needs an outcome, and every outcome needs a pain point. If one has no match, ask the user about it. If they choose to leave a pain point unsolved, say so here.

### Affected users and systems

- **Give each role, team, and service its own bullet**, and say how the change affects it. A name alone doesn't help the next stage.
- **Look beyond whoever asked for the change.** Include the people who support or operate what's changing, and the systems that depend on it.
- **Stop at the system level.** Name services, interfaces, and integrations, not the modules or files inside them.

### Constraints

- **Include only what every solution must respect.** If a solution that breaks it could still be acceptable, it's a preference, so leave it out.
- **Consider every common source:** security and privacy, existing authentication mechanisms, legal and compliance, compatibility with existing behavior and data, performance and operations, deadlines and budget, and the project's own principles and ADRs.
- **Say where each constraint comes from**, such as a law, contract, policy, the current system, or the user's decision. Later stages need this to check whether it still applies.
- **Name a technology only when it's imposed.** "Sign-in must use the company SSO (security policy)" is a constraint. "Store drafts in Redis" is a design choice.

### Open questions

- **Write one specific question per bullet, and say what its answer affects.** "Refunds?" gives the next stage nothing to work with. "Can a Customer get a refund after paying the Invoice? Affects which Orders the outcome covers. Finance can answer." does.
- **Remove a question once it's answered.** If the answer changes the intent, update the sections it affects. If it's a design decision, record it in that stage's document instead.

## Rules for the whole intent

- **Write for the people who own the problem.** Someone who knows the business but not the code should be able to confirm or dispute every sentence. Leave out file paths, class names, schemas, and code.
- **Use the glossary's exact terms.** Never use a word listed under `_Avoid_`. Don't define terms in the intent: definitions belong in the glossary.
- **Record only what's known.** Every statement must be confirmed by the user or verified in the repository. Never fill a gap with a plausible number, role, or constraint: ask about it.
- **Keep it tight.** Use one or two short paragraphs or a short list per section, and state each fact only once.
- **Cover one change per intent.** If parts of the idea solve different problems and could be delivered separately, propose an intent for each.

## Numbering

Scan `docs/intents/` for the highest existing number and increment by one. Don't fill gaps. Always use four digits, starting from `0001`. The slug is a short kebab-case version of the title. An intent keeps its number even if its title changes, because other documents may refer to it.

## When an intent changes

Until the change is implemented, edit its intent in place. If the repository doesn't show whether it has been implemented, ask the user.

Once it's implemented, leave the intent as it is: it records why the change was made. Write a new intent for any further change, and link to the earlier one from the new Problem section.
