# Review Categories — Gemini Code Assist-style Discipline

This file defines the review categories used by `gemini-style-reviewer`. Every finding should answer two questions: "Why is this change risky?" and "What concrete replacement makes it safer?"

---

## 1. `correctness`
- **Goal**: Make sure the changed code functions as intended and handles meaningful edge cases.
- **Focus**: Logic errors, race conditions, resource leaks, incorrect API usage, or behavior that contradicts the PR title/body or surrounding code.

## 2. `efficiency`
- **Goal**: Catch performance or resource regressions introduced by the change.
- **Focus**: Avoidable repeated work, inefficient data structures, memory leaks, excessive logging, redundant calculations, or inefficient string/data manipulation.

## 3. `maintainability`
- **Goal**: Keep the code understandable, idiomatic, modular, and safe to evolve.
- **Focus**: Meaningful naming problems, brittle structure, duplicated logic, inconsistent local patterns, magic values, missing comments or docs when the absence creates real maintenance risk.

## 4. `security`
- **Goal**: Identify concrete vulnerabilities or newly exposed trust boundaries.
- **Focus**: Injection risks, sensitive data exposure, unsafe authentication or authorization changes, insecure storage, CSRF, IDOR, or credential logging.

## 5. `miscellaneous`
- **Goal**: Cover concrete quality issues outside the other categories.
- **Focus**: Testing gaps, scalability, modularity, reusability, error logging, monitoring, or stale linked updates when they create a real PR risk.

## Style guide findings
- **Goal**: Enforce `.gemini/styleguide.md` when it is present.
- **Focus**: Include a short visible `Style guide:` line when the finding depends on a style guide rule. Apply the repository severity threshold before emitting the finding.

## Quality heuristics
- **Intent mismatch**: The implementation does not satisfy the PR title/body, changed tests, or surrounding call contract.
- **Semantic regression**: A refactor drops explicit behavior, defaults, arguments, guards, limits, or data context that callers relied on.
- **Ripple miss**: A primary code change leaves directly linked tests, validators, docs, examples, logs, schemas, migrations, or generated artifacts stale.
- **Symmetry break**: Equivalent branches, mappings, enum cases, route handlers, serializer/deserializer pairs, or platform-specific blocks diverge unintentionally.
- **Trust boundary change**: The PR exposes new inputs, permissions, credentials, URLs, shell/process calls, file paths, or cross-tenant data flows.
- **Observability gap**: A new failure mode loses actionable error handling, logging, metrics, or status propagation that the surrounding system expects.
