# Security and Secrets Policy

**Applies To:** All repositories, branches, prompts, local environments, and CI/CD pipelines  
**Companion Policy:** [AI_CODING_GUIDELINES.md](./AI_CODING_GUIDELINES.md)

---

## 1. Security Guidelines for AI-Assisted Development

AI coding assistants optimize for plausible syntax, not threat modeling. Every AI-assisted change must enforce defense-in-depth before leaving a developer's machine.

### 1.1 Input Validation and Output Sanitization

- **Validate at System Boundaries:** Validate all HTTP parameters, request bodies, headers, file uploads, and webhook payloads using strict schemas (e.g., Pydantic, Zod, JSON Schema).
- **Prefer Allowlists Over Blocklists:** Explicitly define permitted characters, lengths, enums, and value ranges rather than trying to strip "bad" patterns.
- **Sanitize and Encode Outputs:** Always context-escape untrusted values before rendering into HTML (`html.escape`, framework auto-escaping), URLs (`encodeURIComponent`), or shell arguments (avoid `shell=True`).

### 1.2 Preventing SQL Injection and XSS

| Vulnerability | Unsafe Pattern Often Suggested by AI | Required Secure Practice |
| :--- | :--- | :--- |
| **SQL Injection** | `f"SELECT * FROM orders WHERE id = {order_id}"` | Parameterized queries (`cursor.execute("SELECT * FROM orders WHERE id = ?", (order_id,))`) or ORM bindings |
| **Reflected / Stored XSS** | `element.innerHTML = userInput` or `Markup(user_html)` | Use `.textContent`, auto-escaped templates, or sanitize rich HTML via DOMPurify + strict CSP |
| **Command Injection** | `subprocess.run(f"convert {filename}", shell=True)` | Pass argument arrays with `shell=False` and validate filenames against an allowlist |

### 1.3 Authentication and Authorization Checks

- **Fail Closed by Default:** Protect all non-public routes with authentication middleware. Require explicit opt-in for public endpoints.
- **Enforce Object-Level Authorization (BOLA/IDOR):** Never trust a client-supplied `user_id` or `account_id`; always verify `resource.owner_id == current_user.id` or an explicit RBAC role on the server.
- **Strong Cryptography & Passwords:** Use `Argon2id` or `bcrypt` for password hashing—never MD5, SHA-1, or unsalted SHA-256. Keep JWT validation strict (`algorithms` allowlist, expiration check, no fallback secrets).
- **Secure Defaults:** Never merge `debug=True`, `verify=False` (TLS bypass), or wildcard CORS (`Access-Control-Allow-Origin: *`) with credentials enabled.

---

## 2. Secret Management and Environment Variables

### 2.1 Zero-Exposure Rules

1. **Never Hardcode Secrets:** API keys, database passwords, OAuth client secrets, webhook signing keys, and TLS private keys must never appear in source code, unit tests, comments, or documentation.
2. **Never Paste Secrets into AI Tools:** Before prompting an AI assistant with error logs, config files, or cURL commands, strip all tokens, cookies, passwords, and internal URLs.
3. **Never Commit `.env` Files:** Local `.env` files hold machine-specific credentials and must remain untracked.

### 2.2 Local Configuration with `.env` and `.gitignore`

- Store local secrets in `.env` at the project root (ignored by [.gitignore](./.gitignore)).
- Maintain a sanitized [.env.example](./.env.example) in version control documenting required variable names using clearly fake placeholders (e.g., `replace_with_your_api_key`).
- Load variables through your runtime's environment loader (e.g., `os.environ`, `process.env`, `python-dotenv`) and **fail fast at startup** if a required secret is missing.

### 2.3 Secure Storage and Secret Rotation

| Environment | Approved Secret Storage | Rotation Policy |
| :--- | :--- | :--- |
| **Local Development** | Untracked `.env` file or local OS keychain; scoped dev-only keys | Rotate immediately if shared or exposed; expire sandbox keys every 90 days |
| **CI/CD Pipelines** | Encrypted repository/CI secrets (e.g., GitHub Actions Secrets, OIDC) | Rotate every 90 days; prefer short-lived OIDC tokens over static keys |
| **Staging & Production** | Managed vault (AWS Secrets Manager, GCP Secret Manager, HashiCorp Vault) | Automated rotation every 30–90 days; distinct credentials per environment |

**Golden Rule:** Staging and production secrets must **never** be stored on developer laptops or inside `.env` files.

---

## 3. Dependency and Supply-Chain Security

AI assistants occasionally invent non-existent package names ("slopsquatting") or suggest outdated libraries with known CVEs.

### 3.1 Dependency Verification Steps

1. **Verify Existence & Publisher:** Before running `pip install` or `npm install` on an AI-suggested package, inspect it directly on [PyPI](https://pypi.org/) or [npm](https://www.npmjs.com/) (check download count, maintainer history, source repo link, and recent releases).
2. **Audit for Vulnerabilities:** Run `pip-audit`, `npm audit`, or CI dependency scanners (Dependabot, Snyk, Trivy) before merging.
3. **Pin Versions & Commit Lockfiles:** Always pin dependency versions and commit lockfiles (`package-lock.json`, `poetry.lock`, `requirements.txt` with hashes) so builds remain reproducible.
4. **Verify License Compatibility:** Confirm the package uses an approved license (e.g., MIT, BSD, Apache 2.0) before adding it to proprietary software.

---

## 4. Secret Exposure Incident Response Steps

If a secret is accidentally pasted into an unapproved AI tool, logged, or committed to Git, treat it as **compromised immediately** and execute all five steps:

1. **Contain & Revoke (Within 15 Minutes):** Immediately revoke or disable the exposed key/token in the provider's console and issue a new credential via your secret manager.
2. **Notify the Team Lead / Security Owner:** Report what was exposed, where (Git commit, AI prompt, log file), and when it occurred.
3. **Remove from Repository & Scrub History:**
   - Remove the tracked file or secret from the working tree (`git rm --cached .env`) and confirm `.gitignore` blocks it.
   - If pushed to a repository, rewrite Git history using `git filter-repo` (or BFG Repo-Cleaner) and force-push—note that **history rewriting does not un-expose a key already scraped by bots; revocation in Step 1 is mandatory**.
4. **Audit Access Logs:** Review cloud/API audit logs for unauthorized usage, privilege changes, or data access during the exposure window.
5. **Document & Prevent Recurrence:** Add a brief blameless post-incident note and verify pre-commit secret scanning (`gitleaks` / `detect-secrets`) is active.

---

## 5. Security and Secrets Verification Checklist

### Security Checklist
- [ ] All user inputs validated against strict allowlist schemas.
- [ ] Database queries parameterized; zero dynamic SQL string interpolation.
- [ ] Output escaped or sanitized to prevent XSS and injection.
- [ ] Authentication and object-level authorization verified on all protected endpoints.
- [ ] New dependencies checked on official registries for legitimacy, CVEs, and license compliance.

### Secrets Protection Checklist
- [ ] No hardcoded API keys, passwords, tokens, or certificates in code, tests, or docs.
- [ ] `.env`, `.env.local`, `*.pem`, and `*.key` listed in `.gitignore`.
- [ ] `.env.example` updated with placeholder values only.
- [ ] Secrets stripped from AI prompts, error logs, and screenshots.
- [ ] Secret scanning checks pass before merge.

---

## 6. Conclusion

Security and secrets protection cannot be bolted on after an AI assistant generates code. Treating every generated snippet as untrusted until validated, keeping credentials strictly out of prompts and commits, and auditing every dependency ensures our team delivers secure software consistently.
