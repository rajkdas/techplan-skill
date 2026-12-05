# Plan standard profiles

Present these options in Phase 3. Apply the chosen profile in Phase 5.
If the user names an edition or year, confirm it. Do not guess an edition.

## ASD-STE100 (Simplified Technical English)

Best for: build plans read by LLMs and by non-native engineers.
Writing rules:
- Keep sentences to 20 words or fewer in procedures.
- Use the active voice and the imperative mood.
- Use one meaning per word. Prefer common words.
- Write one instruction per sentence. Avoid idioms.
Structure: numbered sections, short sentences, tables for values.
Verification: each acceptance item is a simple pass/fail check.

## ISO/IEC/IEEE 29148 (Requirements engineering)

Best for: software requirements specifications (SRS).
Structure:
1. Introduction: purpose, scope, definitions, references.
2. Overall description: product perspective, functions, users, constraints, assumptions.
3. Specific requirements: functional, non-functional, interfaces, verification.
Writing rules:
- Give each requirement a unique ID.
- Use "shall" for binding requirements.
- Make each requirement unambiguous, verifiable, and traceable.
Verification: a verification method per requirement (test, analysis, inspection, demonstration).

## ISO/IEC/IEEE 24748-4 (Systems engineering planning)

Best for: project-level engineering plans (SEMP style). Confirm the edition year.
Structure: scope, objectives, technical approach, schedule and milestones,
resources, risk management, verification and validation strategy, deliverables.
Writing rules: define roles, decision gates, and measurable outcomes.
Verification: each milestone has entry and exit criteria.

## V-Model / V-Model XT

Best for: projects that pair each build stage with a test stage.
Structure:
- Requirements -> acceptance tests
- Architecture -> integration tests
- Detailed design -> unit tests
- Tailoring: state which modules or stages apply (XT is configurable).
Writing rules: define artifacts, roles, and decision gates per stage.
Verification: every left-side artifact has a right-side test level.

## S1000D (Technical publications)

Best for: maintenance, procedure, and fault documentation.
Structure: modular data modules by information type (descriptive, procedural,
fault, process). Use controlled identifiers and a data module requirements list.
Writing rules: controlled language, one topic per module, strict applicability.
Verification: business rules exchange (BREX) style consistency checks.

## Custom (user-defined)

Ask the user for: required sections, writing rules, an example document, and
forbidden patterns. Record the answers as an explicit profile. Apply it exactly.