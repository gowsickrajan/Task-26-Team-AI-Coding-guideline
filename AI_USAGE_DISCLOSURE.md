# AI Usage Disclosure Guidelines

Transparent AI attribution helps code reviewers focus their attention appropriately and maintains an accurate engineering record without shifting accountability away from the author.

---

## 1. When to Disclose AI Assistance

| Level of AI Assistance | Disclosure Required? | Examples |
| :--- | :--- | :--- |
| **Substantial Generation** | **Yes (Required)** | Generating functions, classes, API endpoints, SQL migrations, or full test suites |
| **Targeted Refactoring / Debugging** | **Yes (Required)** | AI-suggested bug fixes, regex rewrites, or performance refactors |
| **Documentation / Config Drafting** | **Yes (Recommended)** | Generating Markdown docs, CI YAML workflows, or `.env.example` templates |
| **Minor Autocomplete** | **No** | Single-line IDE tab completion of variable names or import statements |

---

## 2. Standard AI Usage Declaration Formats

### 2.1 Pull Request (PR) Description Template

Paste this block into your pull request description whenever AI assistance was used:

```markdown
### AI Usage Disclosure
- **AI Tool & Tier:** <e.g., GitHub Copilot Enterprise / Claude Team / None>
- **Files / Scope Assisted:** <e.g., `src/auth/validators.py`, `tests/test_validators.py`>
- **Purpose of Assistance:** <e.g., Drafted input validation helper and parameterized edge-case tests>
- **Human Verification Performed:** <e.g., Reviewed all lines, fixed boundary check for empty strings, verified no secrets exposed, ran `pytest` (all passing)>
```

### 2.2 Git Commit Trailer (Optional Team Standard)

When an entire commit or significant block was drafted with an AI assistant, include a commit trailer:

```text
feat(auth): add strict email and password schema validation

Refined AI-drafted Pydantic validators and added unit tests for invalid
character handling and length limits.

AI-Assisted-By: GitHub Copilot Enterprise
Verified-By: <Developer Name>
```

### 2.3 Inline Code Comment (Only for Complex Generated Algorithms)

For non-trivial generated algorithms or regular expressions that required careful verification, add a concise comment noting the logic and verification rather than dumping raw prompts:

```python
# Email validation regex drafted with AI assistance and verified for ReDoS safety
# against OWASP validation test cases before merge.
```

---

## 3. Sample Disclosure Statements

### Example 1: Python Utility Function
> **AI Usage Disclosure**
> - **AI Tool & Tier:** Claude Team (Zero-Data-Retention)
> - **Files / Scope Assisted:** `src/pricing/calculator.py` (`calculate_average_price`)
> - **Purpose of Assistance:** Generated initial price-parsing helper.
> - **Human Verification Performed:** Replaced `float` with `Decimal` to prevent rounding errors, added negative/empty input checks, and added 6 unit tests.

### Example 2: Security-Sensitive Refactoring
> **AI Usage Disclosure**
> - **AI Tool & Tier:** GitHub Copilot Business
> - **Files / Scope Assisted:** `src/routes/search.py`
> - **Purpose of Assistance:** Suggested refactoring legacy query builder.
> - **Human Verification Performed:** Rejected AI's initial string-formatted SQL draft, converted to parameterized queries, added `html.escape()` for output, and verified with security tests.

### Example 3: No AI Used
> **AI Usage Disclosure**
> - **AI Tool & Tier:** None (100% manually authored)

---

## 4. Human Verification Responsibilities

By submitting a pull request with or without AI assistance, the developer affirms that:

1. **Full Ownership:** I take complete responsibility for the correctness, security, performance, and maintainability of every line committed.
2. **Line-by-Line Comprehension:** I understand how the code behaves and can explain and defend it during code review.
3. **Privacy & Secrets Compliance:** No company secrets, credentials, customer PII, or proprietary business logic were sent to unapproved AI services.
4. **License & Security Verification:** All dependencies and snippets comply with our [AI_CODING_GUIDELINES.md](./AI_CODING_GUIDELINES.md) and [SECURITY_AND_SECRETS_POLICY.md](./SECURITY_AND_SECRETS_POLICY.md).

---

## 5. Conclusion

Disclosing AI usage is quick, honest, and practical. It signals to reviewers where extra scrutiny is valuable while reinforcing that human engineers remain the sole owners of production code.
