# Loom

Loom is a plugin for Claude Code and Codex. It helps you and an agent work out how your product should behave and who is responsible for each decision. You explore concrete scenarios together, then check the design and the running product against what you agreed.

[English](README.md) | [한국어](README.ko.md)

## Install and start

Run the commands for your tool, then open a new session.

**Claude Code**

```bash
claude plugin marketplace add grapgrap/loom
claude plugin install loom@loom-marketplace
```

**Codex**

```bash
codex plugin marketplace add grapgrap/loom
codex plugin add loom@loom-marketplace
```

Start with `/loom:work` in Claude Code or `$loom:work` in Codex. Ask “Why did I see an email delivery result after cancellation?” and Loom explains what the records establish. Ask “Find and fix the bug that lets new emails go out after cancellation” and the request includes a fix, verification and review.

## When does Loom need your judgment?

> Once I archive a conversation, nobody should be able to post a new question.

Loom first shows how it understands your goal. Suppose you start typing a question on one device and archive the conversation on another. You try to post the question after archiving finishes. Loom expects the post to be rejected. You can correct that interpretation before building on it.

Now suppose **a reply is already being sent** when you archive the conversation. Blocking new questions leaves the fate of that reply open.

| What happens on archive | What the user experiences                                                                 |
| ----------------------- | ----------------------------------------------------------------------------------------- |
| Let the reply finish    | The user receives the whole reply. The conversation can still change after archiving.     |
| Stop delivery           | The conversation stays as it was at archive time. The user may miss the end of the reply. |

Loom shows where outcomes differ and asks about one choice at a time before relying on it. “Keep exploring” invites more scenarios. If you have already agreed that replies must finish, Loom checks for interrupted delivery.

To [turn a goal into rules](skills/architect/SKILL.md#목적에서-규칙까지), Loom tests expectations against scenarios, identifies each role’s responsibilities and works out what must always hold. The existing implementation reveals constraints. Loom leaves the choice of product technology open.

## How do I use a previous discussion?

Each discussion belongs to its session. When you work on another aspect of the same system in that session, Loom adds decisions and counterexamples to the existing model. A new session starts without automatically importing earlier discussions or delegated decisions.

| Try this in a new session                                                                               | What Loom does                                                                                                                                                                     |
| ------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| “Our direction has changed. Let’s start over with the purpose of archiving.”                            | Starts from your current goal.                                                                                                                                                     |
| “Look up why we allowed reading archived conversations in the inbox discussion.”                        | Searches the current project by topic. If several discussions match, Loom shows how they differ and asks which one you meant. A lookup leaves files untouched.                     |
| “Build on that model. Keep the ban on new questions and reopen the decision about replies in progress.” | Copies the model and required verification settings into this session. Only decisions you choose to keep carry over. Open questions stay visible. Further edits use the same copy. |

You can also give Loom the folder path or the session ID and topic. Earlier conversations and models are the first sources Loom consults for context when available. Loom does not automatically save transcripts. The original stays intact, and models and verification settings remain available after implementation and review.

[Find discussion materials](skills/architect/references/design-artifacts.md) · [Resume a discussion](skills/work/SKILL.md#어디서-이어갈-것인가)

## How does Loom check the design and the product?

- **Design.** Try allowed and forbidden actions in the same model. TypeScript can check inputs, outcomes and who can call an operation. TLA+ can check event order and intermediate states. An assumption remains open even when checks pass.
- **Changes.** Compare the current and target behavior in the same scenario. For example, if you update the web client first, can the existing app still uphold the same guarantee? A request for tests alone leaves product code untouched.
- **Review.** Look for decisions outside the agreement and for missing behavior or responsibilities. Code and tests can agree on the same wrong result, so Loom compares each with the agreement separately.

## Which skill should I use?

[work](skills/work/SKILL.md) identifies the scope, surfaces decisions that need your input and connects the skills needed for your request. You can also call each skill directly.

| Task                                                                   | Skill                                    |
| ---------------------------------------------------------------------- | ---------------------------------------- |
| Trace current behavior and the contracts other roles rely on           | [understand](skills/understand/SKILL.md) |
| Investigate a specific incident and distinguish possible causes        | [diagnose](skills/diagnose/SKILL.md)     |
| Compare examples from other products or methods and their assumptions  | [explorer](skills/explorer/SKILL.md)     |
| Turn goals into responsibilities and rules, then check them in a model | [architect](skills/architect/SKILL.md)   |
| Check consistency and identify open decisions across the design        | [tidy](skills/tidy/SKILL.md)             |
| Decide how far to go and what to preserve during a transition          | [evolve](skills/evolve/SKILL.md)         |
| Implement agreed behavior, fix a defect or write tests                 | [implement](skills/implement/SKILL.md)   |
| Compare product behavior and tests with the agreement                  | [review](skills/review/SKILL.md)         |
| Compare scenarios with tables, diagrams or prototypes                  | [visualize](skills/visualize/SKILL.md)   |
| Draft, summarize, edit or review a document that stands on its own     | [write](skills/write/SKILL.md)           |

## Get an explanation or write for another reader

The [Loom response style](output-styles/loom.md) keeps the terms you use and explains what the evidence shows. For example, if you ask “Does a missing acknowledgment mean delivery failed?” you might get this reply.

> We can’t tell from that alone. An **acknowledgment** is the server’s reply confirming receipt. The request may have reached the server even if the reply never arrived.

In the Claude Code terminal, open `/config` and select `loom:Loom` under **Output style**. Installing the plugin leaves your current style in place.

For a document someone else will read, use `/loom:write` in Claude Code or `$loom:write` in Codex. The skill works independently of the response style. See how the same incident leads to different openings in [a developer issue and a user notice](skills/write/references/framing.md). When editing, Loom [checks the revision against the source](skills/write/references/clarity.md) to preserve the author’s position and the limits of the evidence.

## Migrating from 2.x

Use `$loom:explorer` for research previously handled by `$loom:explore`. Start behavior changes with `$loom:work`. Use `$loom:diagnose` to investigate a defect, `$loom:implement` to restore an existing contract, and `$loom:architect` for a new product decision. Version 3.0 removed the standalone `$loom:verify`, `$loom:coordinate` and `$loom:orchestrate` skills.
