# Question bank

Ask in batches of eight or fewer. Offer a default for each question.
Mark each question required or optional. Never assume an answer.

## Round 1 — always ask

1. Plan standard or style? Options: ASD-STE100, ISO/IEC/IEEE 24748-4,
   ISO/IEC/IEEE 29148, V-Model / V-Model XT, S1000D, Custom.
   Default: ASD-STE100.
2. Who builds from the plan: another LLM, a human team, or both?
   Default: another LLM with zero context.
3. What is the final deliverable and its format? Examples: repository zip,
   single document, API service, CLI tool. Default: repository zip.
4. Target environment: OS, runtime, versions? Default: state the idea's implied
   environment and ask to confirm.
5. Project name and short name? Any forbidden names in user-facing output?
   Default: propose one name; ask to confirm.

## Round 2 — ask when references exist

6. What is the role of each reference: structure inspiration, logic reference,
   or forbidden to reuse? Default: inspiration only.
7. May any reference be used as an installed package? Default: no.
8. Which techniques from the references are proven and must be kept?
   Default: the working data or core flow, reimplemented as original code.

## Round 3 — scope and constraints

9. Dependency allowlist and denylist? Default: minimal; ask for explicit names.
10. Must-have scope versus nice-to-have? Explicit exclusions?
11. Data policy for data tools: keep all data points, or allow filtering?
    Default: keep all points, including empty and partial rows.
12. Reliability needs: rate limits, retries, proxies, offline mode?
13. Security or privacy constraints?
14. User-facing behavior: silent, or plain-English progress? Default: progress.

## Round 4 — verification and delivery

15. Testing expectations: offline fixtures, live smoke tests, coverage?
    Default: offline tests plus one opt-in live check.
16. How will the user receive the artifact? Which delivery channels already
    failed? Default: attach a real file; list failed channels in the plan.
17. What proves the work is done? Ask for acceptance criteria.
    Default: propose a checklist and ask to confirm.
18. Documentation language and sentence rules? Default: the chosen standard.

## Rules

- Skip a question only when the answer is already explicit in the conversation.
- Record every answer in the Phase 4 decision table.
- If the user replies "defaults", restate the defaults and ask to confirm.