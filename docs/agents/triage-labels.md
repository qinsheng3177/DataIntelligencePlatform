# Triage Labels

The skills speak in terms of five canonical triage roles. This file maps those roles to the actual label strings used in this repo's issue tracker.

| Label in mattpocock/skills | Label in our tracker | Meaning                                  |
| -------------------------- | -------------------- | ---------------------------------------- |
| `needs-triage`             | `needs-triage`       | Maintainer needs to evaluate this issue  |
| `needs-info`               | `needs-info`         | Waiting on reporter for more information |
| `ready-for-agent`          | `ready-for-agent`    | Fully specified, ready for an AFK agent  |
| `ready-for-human`          | `ready-for-human`    | Requires human implementation            |
| `wontfix`                  | `wontfix`            | Will not be actioned                     |

When a skill mentions a role (e.g. "apply the AFK-ready triage label"), use the corresponding label string from this table.

## Wayfinder labels

`/wayfinder` uses a separate label vocabulary. These labels are created in the tracker and are mutually exclusive in purpose:

| Label                 | Used for                                                   |
| --------------------- | ---------------------------------------------------------- |
| `wayfinder:map`       | The map issue — the destination plus Notes / Decisions-so-far / Fog |
| `wayfinder:research`  | A ticket answered by reading sources                        |
| `wayfinder:prototype` | A ticket answered by building a throwaway prototype         |
| `wayfinder:grilling`  | A ticket answered by grilling the user                      |
| `wayfinder:task`      | A ticket answered by just doing the work                    |

A map and its tickets carry only `wayfinder:*` labels — never a triage label like `ready-for-agent`. Wayfinder tickets are decisions, not implementation work.