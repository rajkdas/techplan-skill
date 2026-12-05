# techplan-skill

**A code-free agent skill that turns a brainstorm idea into a complete, build-ready technical plan.**
It asks before it writes. It verifies before it claims. It delivers a plan another LLM can build from with zero extra context.

![License](https://img.shields.io/badge/license-MIT-green)
![Code](https://img.shields.io/badge/code-none-brightgreen)
![Dependencies](https://img.shields.io/badge/runtime%20deps-0-brightgreen)

---

## What it is

`techplan-skill` is a skill made of documents only. It contains no scripts and no runtime code.

Give it an idea and, optionally, some reference material. It returns a full technical plan:
objective, hard rules, verified facts, layout, exact specifications, interface contracts,
tests, packaging, and an acceptance checklist.

The plan stands alone. A builder with no other context can succeed with it.

## What it is not

- It does not write code.
- It does not build or package artifacts.
- It does not guess. It asks.

---

## Why this skill exists

Technical plans fail for predictable reasons:

1. The writer assumed an answer and never asked.
2. The writer trusted a README instead of the code.
3. The writer reused a reference package and called it "inspiration".
4. The writer hid a forbidden dependency behind an alias or a wrapper.
5. The writer used an invalid value and never checked the source.
6. The writer dropped requirements silently.
7. The plan needed extra context that the builder never received.

This skill blocks each failure with a process rule. See [Design rules](#design-rules).

---

## How it works

The skill runs six phases in order. It never skips a phase.

| Phase | Name | What happens |
|---|---|---|
| 1 | Intake | The skill reads the idea and references. It restates the idea in ten lines or fewer. It lists known facts, unknown facts, and assumptions. |
| 2 | Deep analysis | The skill studies the real code and documents of each reference. It extracts the proven approach. It verifies claims with evidence. It assigns a role to each reference. |
| 3 | Interactive questions | The skill asks the required questions in small batches. It offers a default for each question. It waits for answers. |
| 4 | Confirm | The skill summarizes every decision in a table. It asks for explicit approval. |
| 5 | Write the plan | The skill fills the plan template. It applies the chosen standard to every sentence. |
| 6 | Quality gate | The skill runs the final checks. It traces every requirement to a plan section. |

### The first question is always the plan standard

The skill asks which standard the plan must follow:

- **ASD-STE100** — Simplified Technical English. Short sentences, active voice, common words.
- **ISO/IEC/IEEE 24748-4** — Systems engineering planning. Confirm the edition year.
- **ISO/IEC/IEEE 29148** — Requirements engineering. Numbered, verifiable requirements.
- **V-Model / V-Model XT** — Each build stage pairs with a test stage.
- **S1000D** — Modular technical publications with controlled identifiers.
- **Custom** — The user supplies sections, rules, and an example.

Each profile lives in `references/standards.md`.

---

## What a produced plan contains

Every plan follows the same skeleton. A section may be removed only with a stated reason.

```
0.  How to use this document
1.  Objective
2.  Hard rules, including forbidden approaches
3.  Roles of the references
4.  Verified facts with evidence
5.  Repository or document layout
6.  Dependencies and runtime
7.  Technical specification
8.  Interface contract
9.  Documentation shell
10. Data retention policy
11. Tests
12. Packaging
13. Acceptance checklist
14. Delivery instructions
15. Style rules
```

Section 2 always names the superseded or wrong approaches and forbids them.
Section 4 holds only facts with evidence.
Section 14 lists delivery channels that already failed and forbids them.

---

## Example session

User:

> I want a skill that checks package license health across my monorepo.
> Reference: https://example.com/some-scanner

Skill, phase 3, round 1:

> 1. Plan standard? Options: ASD-STE100, ISO/IEC/IEEE 24748-4, ISO/IEC/IEEE 29148,
>    V-Model / V-Model XT, S1000D, Custom. Recommended default: ASD-STE100.
> 2. Who builds from the plan: another LLM, a team, or both? Default: another LLM.
> 3. Final deliverable and format? Default: repository zip.
> 4. Target environment? Default: Node 20 on Windows, macOS, Linux. Confirm.
> 5. Project name and forbidden names? Recommended: license-health-skill. Confirm.

User:

> Defaults. Name it lhskill.

Skill, phase 4:

> Decisions: standard ASD-STE100; builder another LLM; deliverable repository zip;
> Node 20; name lhskill; reference role inspiration only. Approve?

User:

> Go.

The skill then writes the full plan and runs the quality gate.

---

## Requirements

- An agent that supports the Agent Skills standard. Examples: Claude Code, Codex, OpenClaw.
- Nothing else. No runtime. No dependencies. No build step.

## Install

Copy the folder into the skills directory of your agent:

```
.claude/skills/techplan-skill/
.agents/skills/techplan-skill/
```

There is no install command. The skill is ready when the files are in place.

## Use

Start a conversation with an idea. Add references if you have them. Examples:

> Create a technical plan for a CLI that audits cron drift across servers.

> Plan a skill that summarizes CI failures. Reference: https://example.com/ci-tool

> I need a build plan in ISO/IEC/IEEE 29148 style for a config sync service.

The skill takes it from there.

---

## Project layout

```
techplan-skill/
  SKILL.md                     the skill: purpose, workflow, hard rules
  references/
    standards.md               profiles for each supported standard
    question-bank.md           the batched question set with defaults
    plan-template.md           the 16-section plan skeleton
    quality-gates.md           the final checks and encoded lessons
  README.md
  LICENSE
```

The skill loads reference files on demand:

| File | Loaded in |
|---|---|
| `references/question-bank.md` | Phase 3 |
| `references/standards.md` | Phase 3 and Phase 5 |
| `references/plan-template.md` | Phase 5 |
| `references/quality-gates.md` | Phase 6 |

---

## Design rules

1. Ask before you write. Never assume an answer.
2. Verify facts. Cite the evidence inside the plan.
3. Treat references as inspiration only, unless the user allows more.
4. Keep every user requirement. Never drop one silently.
5. Make the plan stand alone.
6. Use one standard consistently.
7. Keep questions short and batched. Eight or fewer per round.
8. Never hide a forbidden dependency behind an alias or a wrapper.

## Lessons encoded in the quality gate

These rules come from real builds that went wrong:

- Check registry metadata before you call a dependency transitive.
- An alias for a forbidden package is still package reuse.
- Validate enumerated values against the source. A draft can carry an invalid value.
- Silent execution confuses users. Prefer plain-English progress.
- Keep all data points. Filtering is a user decision, never a default.
- Record delivery channels that failed, and forbid them in the plan.
- Confirm the approach before producing artifacts.

---

## Contributing

Improve a reference file, not the workflow. Keep sentences short. Keep rules testable.
Every new lesson must become a check in `references/quality-gates.md`.

## License

MIT. See [LICENSE](LICENSE).