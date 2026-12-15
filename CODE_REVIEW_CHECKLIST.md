# Code Review Checklist for AI-Assisted Changes

Use this checklist before opening or approving any pull request (PR) that includes AI-generated or AI-assisted code. Every item requires human verification.

---

## 1. Human Ownership & Disclosure

- [ ] **AI Disclosure Included:** The PR description clearly states which AI tool was used and which files or functions were assisted (see [AI_USAGE_DISCLOSURE.md](./AI_USAGE_DISCLOSURE.md)).
- [ ] **Author Understanding Verified:** The PR author can explain every modified line, edge case, and architectural decision without relying on the AI prompt.
- [ ] **Reviewer Comprehension Confirmed:** As the reviewer, I understand the entire diff and have **not** rubber-stamped unfamiliar code.
- [ ] **No Confidential Leaks:** No proprietary secrets, PII, or internal credentials were exposed in prompts, comments, or test fixtures.

---

## 2. Code Quality Checks

| Category | Check Item | Verified |
| :--- | :--- | :---: |
| **Correctness** | Logic matches requirements and handles null/empty/boundary inputs | [ ] |
| **Correctness** | No hallucinated libraries, deprecated methods, or invented flags | [ ] |
| **Readability** | Clear variable/function names; matches repository style guide | [ ] |
| **Readability** | Comments explain *why* non-obvious decisions exist (not *what* the syntax does) | [ ] |
| **Performance** | No accidental N+1 queries, unnecessary loops, or unbounded memory loads | [ ] |
| **Maintainability** | No duplicated logic; reuses existing project helpers and patterns | [ ] |
| **Maintainability** | Dead code, unused imports, and debug print statements removed | [ ] |

---

## 3. Security & License Checks

- [ ] **Input Validation:** External inputs are validated against strict schemas and allowlists.
- [ ] **Injection & XSS:** SQL queries are parameterized; HTML/DOM output is properly escaped or sanitized.
- [ ] **AuthN & AuthZ:** Authentication and object-level permission checks are enforced on protected paths.
- [ ] **Secrets Protection:** Zero hardcoded keys, tokens, passwords, or `.env` files in the diff; `.env.example` uses placeholders only.
- [ ] **Dependencies:** Every newly added package exists on the official registry, has no unresolved critical CVEs, and uses an approved license (MIT, BSD, Apache 2.0—no unapproved GPL/AGPL).
- [ ] **Copyright & Attribution:** No large verbatim snippets copied from unknown or incompatible sources; required notices retained.

---

## 4. Testing Requirements

- [ ] **Automated Test Suite Passes:** All existing unit and integration tests pass locally and in CI.
- [ ] **New Edge-Case Tests Added:** Tests cover happy paths, invalid inputs, error handling, and boundary conditions (not just AI-generated trivial assertions).
- [ ] **Linters & Static Analysis Clean:** Formatting, type checks, and security/secret scanners (`gitleaks`, `npm audit` / `pip-audit`) pass with zero new errors.
- [ ] **Manual Smoke Check:** Where applicable, behavior was verified end-to-end (API response, CLI output, or UI state).

---

## 5. Approval Requirements

A pull request containing AI-assisted code may be approved and merged **only when**:

1. **All sections above are checked and verified** by at least one qualified human reviewer.
2. **All CI checks** (tests, linting, security/dependency scans) are green with no skipped or relaxed assertions.
3. **All review comments** are resolved with clear explanations—never with "AI wrote it."
4. **Reviewer Sign-Off Rule:** If you do not fully understand what a change does or why it is safe, **request changes** rather than approving.

---

## 6. Conclusion

Consistent human code review is the strongest safeguard against AI hallucinations, security flaws, and technical debt. Taking a few minutes to walk through this checklist protects both product reliability and team accountability.
