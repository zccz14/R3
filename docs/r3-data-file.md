# R3 Data File

An R3-using project should maintain a project-level R3 data file. The recommended path is:

```text
r3.system.yaml
```

The file records the project-specific R3 algebra system: nodes, residuals, combination spaces, observable rules, actions, expansion relations, and closure constraints.

The file is not a log of one investigation. It is the standing map of the reasoning system that future investigations use and update.

## Required Sections

| Section | Purpose |
| --- | --- |
| `system` | Name, version, boundary, target classes, observation capacity, maximum depth, and cost policy. |
| `nodes` | Atomic reasoning nodes and residual nodes. |
| `combination_spaces` | Interaction, ordering, priority, state, context, or feedback spaces. |
| `relations` | Parent-child, expansion, decomposition, conflict, and adjacency relations. |
| `stop_reasons` | Bounded ways to terminate unresolved residuals. |
| `trace_requirements` | Fields that every R3 analysis must record. |
| `open_residuals` | Residuals that are known but not yet expanded. |

## Node Fields

Each non-residual node should include:

| Field | Meaning |
| --- | --- |
| `id` | Stable identifier, such as `N1`, `N1.2`, or `X0`. |
| `label` | Human-readable name. |
| `type` | `atomic`, `combination`, `residual`, or `terminal`. |
| `parent` | Parent node or reasoning space. |
| `observable` | What can be observed. |
| `rule` | How the observable is judged. |
| `action` | What to do when the node is confirmed. |
| `not_handled` | Neighboring nodes intentionally not handled by this node. |
| `next_if_failed` | Where to recurse if the node does not explain the target. |
| `closed` | Whether the node is terminal. |

Residual nodes should include an expansion plan:

| Field | Meaning |
| --- | --- |
| `residual_name` | Concise name for the unresolved material. |
| `reason_unresolved` | Why the current space cannot explain it. |
| `expand_to` | Next reasoning space or planned node set. |
| `stop_reason_if_blocked` | Bounded stop reason if expansion cannot continue. |

## Relation Types

Use explicit relation types instead of prose-only links.

| Relation | Meaning |
| --- | --- |
| `contains` | A reasoning space contains a node. |
| `refines` | A child node makes a parent more specific. |
| `expands` | A residual generates a next reasoning space. |
| `decomposes` | A combination space decomposes into relation subspaces. |
| `conflicts_with` | Two nodes may both explain the same target. |
| `adjacent_to` | A node is nearby but intentionally not handled. |
| `closes_as` | A node terminates as a conclusion, action, formal closure, or stop reason. |

## Output Requirements

Every R3 analysis in the project should be able to produce or reference these fields:

| Field | Meaning |
| --- | --- |
| `r3_node` | Node hit by the current reasoning step. |
| `parent_node` | Parent node or reasoning space. |
| `observable` | Observable used for the step. |
| `rule` | Judgment rule used for the step. |
| `action` | Action or next move. |
| `evidence` | Evidence file, observation, measurement, citation, or record. |
| `next_if_failed` | Next residual, combination space, or node. |
| `closed` | Whether the trace has reached a terminal state. |

## Maintenance Rules

1. Add a node before claiming that a new class of issue is explained.
2. Add a residual before writing that something is unknown.
3. Add an expansion relation before using a residual as a next reasoning space.
4. Add a combination space before blaming an interaction.
5. Add a stop reason before ending recursion without resolution.
6. Keep node IDs stable after they are referenced by traces.
7. Prefer small, explicit nodes over broad catch-all nodes.

See `templates/r3.system.yaml` for a starter file.
