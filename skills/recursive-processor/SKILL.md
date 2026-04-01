---
name: recursive-processor
description: "Use when delegating large-list processing to RecursiveProcessor. Covers when to invoke it, which arguments to pass, and how to phrase prompts without restating the built-in recursive policy."
argument-hint: "A list of items to process, along with the current depth (default 1)"
---

# RecursiveProcessor Invocation Skill

Use this skill to invoke `RecursiveProcessor` correctly for list-processing workloads.

## When to use

Use `RecursiveProcessor` when the task is naturally list-based and benefits from divide-and-conquer fan-out/fan-in (especially for lists larger than 4 items).

Do not use it for unrelated, single-item, or purely sequential tasks.

## Arguments to pass

- `items` (required): array/list of items to process
- `depth` (optional): current recursion depth, default `1`

Callers should start root invocations at `depth: 1`.

## Contract-aligned behavior to remember

- The agent handles recursion, batching, and merging internally; callers should not restate that algorithm in prompts.
- Conceptually, odd-size splits keep the larger share on the left side.
- If `depth > 5`, processing is local/direct only (no subagent spawning).
- If nested subagents are disabled (`chat.subagents.allowInvocationsFromSubagents = false`), processing falls back locally, preserving correctness with reduced parallelism.

## Prompting guidance

Keep prompts focused on:
1. What to do per item
2. Expected output shape
3. Runtime arguments (`depth`, `items`)

Avoid repeating recursive policy, split math, or execution mechanics already defined by the agent.

If you provide per-child invocation descriptions, follow the English label prefix convention:
`Level {N} | Group {X}/{T}`.

### Minimal prompt template

{task-specific instructions and required output format}

Arguments:
- depth: {N}
- items: {items_array}
