---
name: parallel-orchestration
description: Orchestrate subagents when a task splits into independent pieces, or one noisy step would flood the main context. Use for independent code changes, mirrored or bulk edits, multi-part research or exploration, and multi-dimension review, even if the user doesn't mention agents, and when deciding whether to split at all. Not for small tasks, sequential steps, or answering a question.
---

# Parallel orchestration

Plan the split, delegate the units, then integrate and verify yourself. Delegation buys wall-clock time, which needs two or more units where neither needs the other's output, and a lean main context, which needs only one noisy unit.

## Split or solo

**Split** a change mirrored across entities, modules or specs, bulk edits on one pattern, research or search across several subsystems, review along several dimensions, and independent verification runs.

**One noisy unit** earns an agent when it returns far less than it reads: thirty files in, a path list out. If it must return most of what it read, do it yourself.

**Solo** when the task is a couple of files, each step needs the previous result, the unit needs conversation context too expensive to restate, or the user wants your own answer or judgement.

## Model

Set `model` on every spawn. Omitted, it inherits the orchestrator's, which makes cheap units expensive. Pick the cheapest model that does the unit well.

- `sonnet`, the floor: searches, checklist reviews, mirrored or bulk edits, lint and test runs, anything with a mechanical contract.
- `opus`: implementation that needs judgement, cross-file correctness tracing, fixing what a verify pass found, design-sensitive edits.
- Fable stays in the main session to plan, write contracts, integrate shared files and make final calls.
- Spawn fresh agents. `subagent_type: "fork"` ignores `model` and inherits the parent's, and skills that fork in the background (`code-review`) do the same, so fold their dimensions into your own agents and restate needed context in the prompt.
- Codex resolves the spawn value, then the `[agents]` default, then the parent's.

## Dispatch

1. **Decompose before spawning.** List the units, their dependencies, who owns each file, and each unit's failure policy.
2. **Disjoint file sets.** No two agents touch the same file. Shared files (config, registries, wiring) have one owner, usually the main session, edited after the agents return. When the split can't stay disjoint, give editing agents their own copy (`isolation: "worktree"`).
3. **Contracts in every prompt.** Agents can't see each other's output, so whatever they must agree on is stated up front: exact names, signatures, interfaces, conventions. Each prompt also carries the goal, the exact files, what to leave alone, and the failure policy.
4. **A return budget in every prompt.** At most 15 lines: files changed, decisions made, blockers. Every returned line lands in your context. Past about ten agents, run waves and carry a short written state between them.
5. **One message, all independent spawns.** Read-only work goes to a read-only agent type (`Explore`, Codex `explorer`).
6. **Verify the composition yourself.** Agents verify their own piece, only you can verify the whole. Edit the shared files, then hand the lint, test or Playwright run to a `sonnet` agent that returns only failures, and decide the fixes in the main session. Browser checks follow the browser-check skill.
7. **Relay** what each agent accomplished, the model it ran on (say so if you can't tell), and the combined verification result.

## Failure policy

- **Retry** once, with the failure noted, when the unit is well specified and the failure looks transient.
- **Skip** a unit nothing depends on, and report what didn't land.
- **Abort** when later work depends on it or a partial result is worse than none: half a rename, half a migration.

An agent can report success having done two thirds of the job, so check each return against its contract.
