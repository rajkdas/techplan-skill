# Technical plan template

Fill every section. The plan must stand alone. A builder with zero context
must succeed. Use exact values, not vague descriptions.

## 0. How to use this document
State who builds from it and how. State the delivery expectation.

## 1. Objective
State the goal in a few sentences. State the primary purpose of the artifact.

## 2. Hard rules (non-negotiable)
List binding rules as numbered items. Include a subsection that marks
superseded or wrong approaches as forbidden, with the reason. Example:
a wrapper that calls a reference package is forbidden; an alias is also forbidden.

## 3. Roles of the references
Table: reference, role, use it for, do not use it for.

## 4. Verified facts
List facts already checked, with evidence. Examples: a dependency tree from
registry metadata; a valid parameter value from source code. Do not include
unverified claims here.

## 5. Repository or document layout
Show the exact file tree. State encoding and line endings.

## 6. Dependencies and runtime
Name exact packages and versions. State the allowlist. State install behavior
(local only, no global install, when required).

## 7. Technical specification
One subsection per component. Include constants, endpoints, request shapes,
response shapes, parsers, algorithms, and formulas with exact values.
State limits and defaults. State what to keep and what to reject.

## 8. Interface contract
Define the CLI or API: actions, flags, defaults, input and output shapes,
exit codes, and progress or logging behavior. Separate data output from
progress output.

## 9. Documentation shell
Define required documents and their sections. For a skill, define the
frontmatter fields and the agent instructions.

## 10. Data retention policy
For data tools: state that every data point is kept, including empty, zero,
and partial rows. Forbid silent truncation and summarization that replaces raw data.

## 11. Tests
List offline tests with fixtures. List each required coverage item.
Mark live tests as opt-in.

## 12. Packaging
State encoding, line endings, ignore rules, and the archive structure.
Require an archive verification step before delivery.

## 13. Acceptance checklist
Numbered pass/fail items. Each hard rule must map to at least one item.

## 14. Delivery instructions
State the required delivery method. List channels that already failed and
forbid them. Require the builder to verify the artifact before delivery.

## 15. Style rules
State the chosen standard and its writing rules. Apply them to all
user-facing text.