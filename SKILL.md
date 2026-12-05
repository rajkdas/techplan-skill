---
name: techplan-skill
description: Convert a brainstorm idea and optional references into a complete, build-ready technical plan. Use when the user asks for a technical plan, build plan, project specification, or an implementation document for another LLM. The skill analyzes the idea, asks clarifying questions first, and then writes the plan in a chosen standard such as ASD-STE100 or ISO/IEC/IEEE 29148.
---

# techplan-skill

## Purpose

This skill turns an idea into a technical plan. Another LLM or a team can build
from the plan without extra context. The skill writes no code. It produces documents only.

## Trigger phrases

Use this skill when the user asks for:
- A technical plan or build plan
- A project specification
- A document that another LLM can implement
- A plan in a named standard (ASD-STE100, ISO, V-Model, S1000D)

## Workflow

Follow the six phases in order. Do not skip a phase.

### Phase 1 — Intake

1. Read the idea and all references.
2. Restate the idea in ten lines or fewer.
3. List known facts, unknown facts, and assumptions. Do not act on assumptions.

### Phase 2 — Deep analysis

1. Study each reference. Read the actual code and documents, not only the README.
2. Extract the proven working approach. Record exact endpoints, parameters,
   formulas, and constants when relevant.
3. Verify every important claim with evidence. Example: check registry metadata
   before you call a dependency transitive.
4. Assign a role to each reference: structure inspiration, logic reference, or
   forbidden to reuse.
5. Default rule: references are inspiration only. Do not install, import, alias,
   or call a reference unless the user permits it.
6. Identify the core challenge, the risks, and the open questions.

### Phase 3 — Interactive questions (mandatory)

1. Load references/question-bank.md.
2. Ask the required questions before you write the plan.
3. Always ask the plan standard first. Offer these options:
   - ASD-STE100
   - ISO/IEC/IEEE 24748-4 (confirm the edition year with the user)
   - ISO/IEC/IEEE 29148
   - V-Model / V-Model XT
   - S1000D
   - Custom (user-defined)
4. Ask in small batches. Use eight questions or fewer per round.
5. Offer a recommended default for each question. The user may reply "defaults".
6. Wait for the answers. Never assume an answer.

### Phase 4 — Confirm

1. Summarize every decision in a short table.
2. List the scope, the exclusions, and the delivery method.
3. Ask for an explicit approval. Write the plan only after the user approves.

### Phase 5 — Write the plan

1. Load references/plan-template.md and references/standards.md.
2. Fill every template section. Remove a section only with a stated reason.
3. Make the plan self-contained. A builder with zero context must succeed.
4. Include exact values: names, versions, endpoints, parameters, formulas,
   defaults, and limits.
5. Mark superseded or wrong approaches as forbidden. State the reason.
6. Record the delivery method. List delivery channels that already failed.
7. Apply the chosen standard to every sentence.

### Phase 6 — Quality gate

1. Load references/quality-gates.md.
2. Run every check. Fix failures before delivery.
3. Trace each user requirement to a plan section. Do not drop a requirement silently.

## Hard rules

1. Ask before you write. Do not assume.
2. Verify facts. Cite the evidence in the plan.
3. Treat references as inspiration only, unless the user allows more.
4. Keep every user requirement. More data and more detail are better than less.
5. The plan must stand alone.
6. Use one standard consistently.
7. Keep questions short and batched.
8. Never hide a forbidden dependency behind an alias or a wrapper.

## Reference files

- references/standards.md — standard profiles. Load in Phase 3 and Phase 5.
- references/question-bank.md — the question set. Load in Phase 3.
- references/plan-template.md — the plan skeleton. Load in Phase 5.
- references/quality-gates.md — the final checks. Load in Phase 6.