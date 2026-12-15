# Loom

Loom is a software development plugin that helps people and agents agree on product behavior and carry that agreement into code and tests. Users can change a design by describing a situation they know. After implementation, they can use the same terms to find who owns a decision, what should happen, and where to check it.

[English](README.md) | [한국어](README.ko.md)

## How does a request become product behavior?

Tell `work` what outcome you need. “Why did a result appear after I cancelled?” ends with an explanation of that incident. “Hide results that arrive after cancellation is confirmed” carries the same scenario through design and verification.

```mermaid
flowchart TD
  W[work · scope and outcome] --> U[understand · behavior and contracts]
  U -->|incident| D[diagnose · locate the deviation]
  U -->|new choice| A[architect · compare outcomes and agree]
  D -->|open expectation| A
  U -->|restore a contract| I[implement · behavior and checks]
  D -->|requested fix| I
  A -->|build requested| I
  I --> R[review · replay the agreed scenario]
  R -->|gap or extra restriction| I
  W -. knowledge gap .-> E[explorer · precedents and fit]
  W -. help a decision .-> V[visualize · compare or try]
  W -. reach readers .-> T[write · standalone document]
```

Follow an arrow when the next judgment is needed. Each skill returns evidence to the task that needed it. Users can make decisions without selecting skills or reading models.

## What carries over to the next session?

To drop a discussion, just close the session. Its notes stay in a [session-specific folder](skills/architect/references/design-artifacts.md). A new session skips those notes even if you bring up the same topic.

To resume, use the path Loom shows when it first saves the discussion. For example, ask “Continue the cancellation discussion from `…/grapgrap-shop/session-A/cancel/`.” You can switch between Claude Code and Codex on the same machine. Further changes apply only to a copy in the new session.

Once you agree to hide late results, the agent updates the temporary model immediately. If visibility of earlier results is still undecided, only that question stays on the agenda.

After implementation, the agent checks that late results stay hidden and identifies which check would fail if they reappeared. Code and checks then carry that agreement forward. The agent retires the corresponding temporary material and keeps open questions.

[work](skills/work/SKILL.md) · [understand](skills/understand/SKILL.md) · [diagnose](skills/diagnose/SKILL.md) · [architect](skills/architect/SKILL.md) · [implement](skills/implement/SKILL.md) · [review](skills/review/SKILL.md) · [explorer](skills/explorer/SKILL.md) · [visualize](skills/visualize/SKILL.md) · [write](skills/write/SKILL.md)

## Install and start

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

Start a new session and describe the task with `/loom:work` in Claude Code or `$loom:work` in Codex.

### Migrating from 2.x

Use `$loom:explorer` for reference research previously handled by `$loom:explore`. Start behavior changes with `$loom:work`. Use `$loom:diagnose` to investigate a defect, `$loom:implement` to restore an existing contract, and `$loom:architect` for a new product decision. Version 3.0 removed the standalone `$loom:verify`, `$loom:coordinate` and `$loom:orchestrate` skills.
