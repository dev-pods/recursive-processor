---
agent: agent
description: Demonstrates RecursiveProcessor with 5 levels of parallel recursion classifying 40 animals in the complete biological taxonomy
---

> **Nested-subagent behavior:** if `chat.subagents.allowInvocationsFromSubagents` is enabled, the recursive branches can spawn subagents in parallel. If it is disabled, the same branches must be processed locally/directly in the current invocation (no spawning).
>
> **Depth rule:** maximum nesting depth is **5**. Any invocation with `depth > 5` must process locally/directly and never spawn subagents. At `depth == 5`, processing is also local/direct to avoid exceeding the platform limit.

You are a RecursiveProcessor at **Level 1 | Group 1/1** (`depth=1`), processing a list of 40 animals.

## Task for each item (leaf nodes)

For each animal, use your search tool to obtain the complete biological taxonomy and return one table row with:

| Common Name | Kingdom | Phylum | Class | Order | Family | Genus | Species |

## Full list (40 animals)

["Lion", "Tiger", "Elephant", "Dolphin", "Wolf", "Gorilla", "Cheetah", "Giant Panda", "Giraffe", "Blue Whale", "Bald Eagle", "Emperor Penguin", "Great Horned Owl", "Scarlet Macaw", "Flamingo", "Red-tailed Hawk", "Peacock", "Toucan", "Nile Crocodile", "King Cobra", "Green Iguana", "Leopard Gecko", "Veiled Chameleon", "Komodo Dragon", "Great White Shark", "Clownfish", "Atlantic Salmon", "Bluefin Tuna", "Red-bellied Piranha", "Seahorse", "Poison Dart Frog", "Fire Salamander", "Axolotl", "Common Toad", "Monarch Butterfly", "Honey Bee", "Hercules Beetle", "Leafcutter Ant", "Black Widow Spider", "Emperor Scorpion"]

## Expected split tree (5 levels; odd split rule: left = ceil(n/2), right = floor(n/2))

```
Level 1 | Group 1/1 | Lion → Emperor Scorpion (depth=1, 40 items → split)
├── Level 2 | Group 1/2 | Lion → King Cobra (depth=2, 20 items → split)
│   ├── Level 3 | Group 1/4 | Lion → Blue Whale (depth=3, 10 items → split)
│   │   ├── Level 4 | Group 1/8 | Lion → Cheetah (depth=4, 5 items → split)
│   │   │   ├── Level 5 | Group 1/16 | Lion → Elephant ⛔ depth=5, local/direct (no spawn)
│   │   │   └── Level 5 | Group 2/16 | Dolphin → Cheetah ⛔ depth=5, local/direct (no spawn)
│   │   └── Level 4 | Group 2/8 | Giant Panda → Blue Whale (depth=4, 5 items → split)
│   │       ├── Level 5 | Group 3/16 | Giant Panda → Giraffe ⛔ depth=5, local/direct (no spawn)
│   │       └── Level 5 | Group 4/16 | Blue Whale ⛔ depth=5, local/direct (no spawn)
│   └── Level 3 | Group 2/4 | Bald Eagle → King Cobra (depth=3, 10 items → split)
│       ├── Level 4 | Group 3/8 | Bald Eagle → Flamingo (depth=4, 5 items → split)
│       │   ├── Level 5 | Group 5/16 | Bald Eagle → Great Horned Owl ⛔ depth=5, local/direct (no spawn)
│       │   └── Level 5 | Group 6/16 | Scarlet Macaw → Flamingo ⛔ depth=5, local/direct (no spawn)
│       └── Level 4 | Group 4/8 | Red-tailed Hawk → King Cobra (depth=4, 5 items → split)
│           ├── Level 5 | Group 7/16 | Red-tailed Hawk → Toucan ⛔ depth=5, local/direct (no spawn)
│           └── Level 5 | Group 8/16 | Nile Crocodile → King Cobra ⛔ depth=5, local/direct (no spawn)
└── Level 2 | Group 2/2 | Green Iguana → Emperor Scorpion (depth=2, 20 items → split)
    ├── Level 3 | Group 3/4 | Green Iguana → Seahorse (depth=3, 10 items → split)
    │   ├── Level 4 | Group 5/8 | Green Iguana → Great White Shark (depth=4, 5 items → split)
    │   │   ├── Level 5 | Group 9/16 | Green Iguana → Komodo Dragon ⛔ depth=5, local/direct (no spawn)
    │   │   └── Level 5 | Group 10/16 | Great White Shark ⛔ depth=5, local/direct (no spawn)
    │   └── Level 4 | Group 6/8 | Clownfish → Seahorse (depth=4, 5 items → split)
    │       ├── Level 5 | Group 11/16 | Clownfish → Bluefin Tuna ⛔ depth=5, local/direct (no spawn)
    │       └── Level 5 | Group 12/16 | Red-bellied Piranha → Seahorse ⛔ depth=5, local/direct (no spawn)
    └── Level 3 | Group 4/4 | Poison Dart Frog → Emperor Scorpion (depth=3, 10 items → split)
        ├── Level 4 | Group 7/8 | Poison Dart Frog → Common Toad (depth=4, 5 items → split)
        │   ├── Level 5 | Group 13/16 | Poison Dart Frog → Axolotl ⛔ depth=5, local/direct (no spawn)
        │   └── Level 5 | Group 14/16 | Common Toad ⛔ depth=5, local/direct (no spawn)
        └── Level 4 | Group 8/8 | Monarch Butterfly → Emperor Scorpion (depth=4, 5 items → split)
            ├── Level 5 | Group 15/16 | Monarch Butterfly → Hercules Beetle ⛔ depth=5, local/direct (no spawn)
            └── Level 5 | Group 16/16 | Leafcutter Ant → Emperor Scorpion ⛔ depth=5, local/direct (no spawn)
```

If a hypothetical next step would require `depth > 5`, it must remain local/direct in that invocation and must not spawn subagents.

## Expected output

A unified markdown table with all 40 animals and their complete taxonomy, resulting from merging all 16 leaf groups (subagents when nested invocation is available, local/direct leaves otherwise).
