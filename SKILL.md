---
name: recursive-residual-reasoning
description: >-
  Use this skill when a task involves hard reasoning, unclear causes, unexplained observations, failed hypotheses, ambiguous diagnoses, complex systems, emergent behavior, investigation planning, or any situation where the current explanation space is incomplete. This skill applies Recursive Residual Reasoning: preserve what cannot yet be explained as an explicit residual, expand that residual into the next reasoning space, and produce a traceable path from observation to conclusion, action, or bounded stop reason.
---

# Recursive Residual Reasoning

Use Recursive Residual Reasoning, R3, when ordinary reasoning reaches an unexplained remainder. R3 treats that remainder as a first-class residual, not as a failure, vague unknown, or discard pile.

## Core Idea

Reasoning does not stop at the unknown. The residual becomes the object and generator of the next reasoning space.

R3 is a reasoning paradigm for transforming confusion into a traceable path:

```text
observation
→ current reasoning space
→ explained part + residual
→ residual expansion
→ next reasoning space
→ conclusion, action, or bounded stop reason
```

## Minimal Formal Model

R3 can be modeled as:

```text
R3 = (U, Ω, X, τ, T)
```

Where:

| Symbol | Meaning |
| --- | --- |
| `U` | Universe of reasoning objects: observations, hypotheses, evidence, nodes, conclusions, actions, stop reasons, and traces. |
| `Ω` | Closed operations over `U`, such as classify, explain, decompose, combine, test, expand, close, and trace. |
| `X` | Residual elements: explicit parts not explained by the current reasoning space. |
| `τ` | Residual expansion operator: maps a residual into a new reasoning space. |
| `T` | Terminal set: conclusions, actions, formal closures, or bounded stop reasons. |

The important move is:

```text
unknown → residual → next reasoning space
```

## R3 Principles

1. Keep the reasoning space explicit.
   State what concepts, hypotheses, rules, evidence, or models are currently allowed to explain the observation.

2. Separate explained parts from residuals.
   Do not compress the unexplained part into phrases like "unclear", "miscellaneous", "edge case", or "probably noise". Name it as a residual.

3. Expand residuals recursively.
   A residual should become the entry point to a new reasoning space with its own candidate explanations, evidence needs, tests, and stop criteria.

4. Treat interactions as first-class.
   If components or hypotheses are individually plausible but jointly produce a new phenomenon, place the issue in an interaction space rather than blaming either part alone.

5. Preserve the trace.
   The output should show the path from observation to reasoning space, residual, expansion, and terminal state. The trace is part of the result.

6. Stop explicitly.
   If the residual cannot be expanded now, close with a bounded stop reason such as insufficient evidence, insufficient model, insufficient sample, excessive cost, or out-of-scope boundary.

## Workflow

Follow this workflow when applying R3.

1. State the observation.
   Write the phenomenon or problem in neutral terms before assigning cause.

2. Define the current reasoning space.
   List the candidate explanations, components, hypotheses, rules, or models currently allowed.

3. Map the explained part.
   Identify which parts of the observation are explained by the current space, and cite the evidence or rule used.

4. Name the residual.
   State what remains unexplained. Give the residual a concise name.

5. Choose the residual route.
   Route the residual to one of these spaces:
   - missing evidence
   - missing concept or model
   - interaction between known parts
   - temporal or ordering issue
   - boundary or scope issue
   - insufficient sample
   - excessive reasoning cost

6. Expand the residual.
   Define a new reasoning space for the residual: candidate explanations, needed evidence, tests, and possible terminal states.

7. Close or recurse.
   End at a conclusion, action, formal closure, or bounded stop reason. If still unresolved and worth pursuing, repeat the workflow at the next layer.

## Output Template

When the user asks for an R3 analysis, use this structure unless a different format is more useful:

```markdown
## Observation
<neutral statement of the phenomenon>

## Current Reasoning Space
<candidate explanations, concepts, rules, or models currently considered>

## Explained Part
<what the current space explains, with evidence>

## Residual
<what remains unexplained, named explicitly>

## Residual Expansion
<next reasoning space generated from the residual>

## Trace
<observation → current space → explained part/residual → expansion → terminal state>

## Closure
<conclusion, action, formal closure, or bounded stop reason>
```

## Handling Emergent Behavior

When two parts are individually normal but jointly produce a new phenomenon, do not force the explanation into either part alone.

Use this form:

```text
P(A) = not observed
P(B) = not observed
P(A, B) = observed
```

Then route the residual to an interaction space:

```text
emergent phenomenon
→ interaction residual
→ timing, ordering, coupling, feedback, shared state, threshold, or context dependency
→ testable next reasoning space
```

## What To Avoid

- Do not treat "unknown" as a terminal answer when the task needs reasoning.
- Do not hide residuals inside generic buckets like "other" or "misc".
- Do not blame a single component when the evidence only supports an interaction.
- Do not expand forever. Use explicit stop reasons when evidence, model, sample, scope, or cost prevents useful recursion.
- Do not use domain-specific assumptions unless the user provides them. R3 is domain-neutral.

## Compact Response Mode

For quick conversations, use a shorter form:

```markdown
Observation: ...
Current space: ...
Residual: ...
Next expansion: ...
Trace: ...
Closure: ...
```

## Name

Recursive Residual Reasoning is abbreviated as R3. Prefer the full name on first use because it is clearer for agents and avoids overloaded abbreviations.
