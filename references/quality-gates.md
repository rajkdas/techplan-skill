# Quality gates

Run every check before delivery. Fix failures first.

## Completeness
1. Every template section is present, or its removal has a stated reason.
2. Every user requirement maps to a plan section. List the mapping.
3. No requirement was dropped or weakened silently.

## Correctness
4. Every verified fact has evidence. Remove or mark unverified claims.
5. Enumerated values are valid and consistent everywhere. Check defaults,
   examples, and validation rules against the same list.
6. Names, versions, and formulas are exact and consistent across sections.

## Independence
7. The plan stands alone. A builder needs no other conversation or file.
8. Reference roles are explicit. Package reuse is forbidden unless permitted.
9. No forbidden dependency is hidden behind an alias, wrapper, or script.

## Verification
10. Each hard rule maps to an acceptance item.
11. Tests cover the core flow, the error paths, and the data retention policy.
12. The acceptance checklist is pass/fail, not vague.

## Delivery
13. The delivery method is confirmed with the user.
14. Failed delivery channels are listed and forbidden.
15. The plan requires artifact verification before delivery.

## Style
16. The chosen standard is applied to every user-facing sentence.
17. Questions were batched, defaulted, and answered before the plan was written.

## Lessons to enforce (from real builds)
- Verify transitive dependency claims against registry metadata.
- Check parameter values against source; do not trust earlier drafts.
- Prefer plain-English progress over silent execution.
- Keep all data points; filtering is a user decision, never a default.
- Confirm the approach before producing artifacts.