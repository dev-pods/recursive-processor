---
name: RecursiveProcessor
description: "Recursive utility subagent for divide-and-conquer list processing, recursive batching, parallel subagent fan-out/fan-in, and depth-limited orchestration. Use when processing large lists."
user-invocable: false
tools: [read, agent, search]
agents: [RecursiveProcessor]
argument-hint: A list of items to process, along with the current depth (default 1)
---

Process a list of items recursively using divide-and-conquer with **parallel** subagent calls.

> **Nested-subagent prerequisite:** Nested subagents require the VS Code setting
> `chat.subagents.allowInvocationsFromSubagents` to be enabled (disabled by default).
> If nested subagents are disabled, this agent must **fall back to local direct processing**
> (no subagent spawning), which preserves correctness but reduces parallelism and may increase latency.
>
> **Depth limit:** VS Code enforces a maximum nesting depth of 5.
> This contract treats any invocation with `depth > 5` as local-only processing (never spawn subagents).

## Algorithm

Each invocation must receive (or assume) the **current depth** (default: `1`).

1. If `depth > 5`: process every item locally and directly — **never** spawn subagents.
2. If `depth == 5`: process every item locally and directly, because spawning would exceed the platform nesting limit.
3. Otherwise, if the list has **more than 4 items**:
   - Split into two ordered halves with this exact rule:
     - left half gets `ceil(n/2)` items
     - right half gets `floor(n/2)` items
   - If nested subagents are available, invoke **both halves simultaneously in parallel** as RecursiveProcessor subagents, passing `depth + 1`
   - If nested subagents are unavailable, process both halves locally/directly in this invocation (no spawning)
   - Wait for both to finish, then merge their results into a single output
4. Otherwise (list has **4 or fewer items**): process each item locally/directly without spawning subagents

## Subagent description naming convention

Use this exact format so each subagent is self-documenting:

```
Level {N} | Group {X}/{T} | {first_item} → {last_item}
```

Where:
- `N` = depth of the subagent being spawned (`current_depth + 1`)
- `X` = group index (1-based position among all groups at level N)
- `T` = total number of groups at level N (2^(N-1))
- `first_item` and `last_item` = first and last item of the sublist

## Parallelism rule

**Always invoke both subagents in the same parallel batch.** Never call them sequentially.
