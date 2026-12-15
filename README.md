# Team AI Coding Guidelines (Task 26)

A practical, reviewer-ready policy and documentation suite that helps a small software development team adopt AI coding assistants responsibly without compromising code quality, security, privacy, open-source license compliance, or developer accountability.

---

## 1. Objective

The goal of this project is to establish clear, actionable engineering standards for using AI coding assistants (such as GitHub Copilot, Claude, Gemini, and ChatGPT) in day-to-day software development. Rather than banning AI tools or trusting them blindly, these guidelines define:

- Which AI tools and configurations are safe for proprietary projects.
- How human developers must review, test, and verify AI-generated code.
- How to prevent security vulnerabilities, secret leaks, and license violations.
- How to transparently disclose AI assistance while preserving full human ownership.

---

## 2. Key Features

- **Comprehensive AI Usage Policy:** Covers tool governance, acceptable/unacceptable use cases, data privacy restrictions, and team roles ([AI_CODING_GUIDELINES.md](./AI_CODING_GUIDELINES.md)).
- **Actionable PR Review Checklist:** Step-by-step verification for code quality, security, testing, and merge approval ([CODE_REVIEW_CHECKLIST.md](./CODE_REVIEW_CHECKLIST.md)).
- **Security & Secrets Framework:** Defensive coding standards (SQLi, XSS, AuthN/AuthZ), slopsquatting defense, environment variable templates, and incident response ([SECURITY_AND_SECRETS_POLICY.md](./SECURITY_AND_SECRETS_POLICY.md)).
- **Transparent AI Attribution:** Ready-to-use PR disclosure templates, commit trailers, and sample statements ([AI_USAGE_DISCLOSURE.md](./AI_USAGE_DISCLOSURE.md)).
- **Real-World Scenarios:** Five practical Problem → Risk → Solution case studies covering Python helpers, authentication, leaked API keys, GPL/AGPL licensing, and SQLi/XSS remediation.
- **GitHub-Ready Repository Setup:** Includes a safe [.env.example](./.env.example), protective [.gitignore](./.gitignore), and an honest peer-review template ([DEVELOPER_FEEDBACK.md](./DEVELOPER_FEEDBACK.md)).

---

## 3. Folder Structure

```text
Task 26/
├── .env.example                    # Safe placeholder environment variables template
├── .gitignore                      # Excludes .env, private keys, IDE, and build artifacts
├── AI_CODING_GUIDELINES.md         # Master policy covering all 6 mandatory topics & scenarios
├── AI_USAGE_DISCLOSURE.md          # Disclosure formats, examples, and ownership rules
├── CODE_REVIEW_CHECKLIST.md        # Human PR review, quality, security, and test checklist
├── DEVELOPER_FEEDBACK.md           # Unfilled template awaiting real developer review
├── README.md                       # Project overview, setup, learnings, and limitations
└── SECURITY_AND_SECRETS_POLICY.md  # Vulnerability prevention, secrets, and incident response
```

---

## 4. How to Use These Guidelines

1. **Onboarding New Developers:** Read [AI_CODING_GUIDELINES.md](./AI_CODING_GUIDELINES.md) and [SECURITY_AND_SECRETS_POLICY.md](./SECURITY_AND_SECRETS_POLICY.md) before enabling an AI coding assistant on any repository.
2. **Configuring Local Environments:** Copy `.env.example` to `.env` for local development and confirm `.gitignore` keeps `.env` untracked.
3. **Opening Pull Requests:** Include the PR disclosure block from [AI_USAGE_DISCLOSURE.md](./AI_USAGE_DISCLOSURE.md) whenever AI assistance was used beyond trivial autocomplete.
4. **Reviewing Pull Requests:** Walk through [CODE_REVIEW_CHECKLIST.md](./CODE_REVIEW_CHECKLIST.md) before approving or merging any change.
5. **Collecting Peer Feedback:** Share this repository with a practicing developer and record genuine feedback in [DEVELOPER_FEEDBACK.md](./DEVELOPER_FEEDBACK.md).

---

## 5. What I Completed

- Created a complete 6-part documentation suite covering allowed AI tools, code review rules, security checks, open-source license compliance (MIT, Apache 2.0, GPL), secrets handling, and AI usage disclosure.
- Authored five real-world engineering scenarios with before/after code examples illustrating common AI pitfalls and verified fixes.
- Configured `.gitignore` and `.env.example` to enforce safe local secret management out of the box.
- Added a structured, non-fabricated peer review template (`DEVELOPER_FEEDBACK.md`) ready for real developer sign-off.
- Verified all internal Markdown links, file structure consistency, formatting, and absence of exposed secrets.

---

## 6. What I Learned

- **AI Optimizes for Plausibility, Not Safety:** Generated snippets frequently miss edge cases, use unsafe defaults (`float` for money, string-interpolated SQL, permissive JWT settings), or suggest unverified packages.
- **Privacy Starts at the Prompt:** Protecting secrets requires both technical controls (`.gitignore`, secret managers, pre-commit scanners) and prompt hygiene (never pasting `.env` values or PII into unapproved tools).
- **Licensing Cannot Be Assumed:** Even generated code can carry copyright or copyleft obligations; checking package licenses and enabling public-code filters prevents costly legal issues.
- **Transparency Reinforces Accountability:** Disclosing AI use helps reviewers focus on high-risk areas while making it clear that the committing engineer owns 100% of the code.

---

## 7. Project Limitations

- **Pending Real Developer Feedback:** `DEVELOPER_FEEDBACK.md` is intentionally left blank (`Pending Review`) until an external developer completes an authentic review.
- **Documentation-Only Scope:** This repository provides policy documents and checklists rather than automated CI workflow files (such as GitHub Actions `.yml` pipelines for `gitleaks` or `pip-audit`), which teams should add based on their tech stack.
- **Legal Disclaimer:** The license comparison (MIT, Apache 2.0, GPL) provides practical engineering guidance and does not replace formal legal counsel for complex commercial licensing decisions.

---

## 8. Conclusion

Responsible AI adoption depends on clear team standards, rigorous human review, and uncompromising security hygiene. Keeping these guidelines lightweight and practical ensures developers gain speed from AI tools without sacrificing software quality or trust.
