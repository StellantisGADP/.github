# StellantisGADP

Welcome to the **StellantisGADP** GitHub organization. Please review the onboarding steps below to get set up, and follow our Standard Operating Procedures (SOPs) for security, branching, and CI/CD.

## Getting Started / Joining the Organization

To gain access to StellantisGADP repositories, complete the following steps:

1. **Authenticate** using your Stellantis email ID and password.
2. **Sign in via Stellantis SSO:** [StellantisGADP SSO Portal](https://github.com/orgs/StellantisGADP/sso)
3. **Enable two-factor authentication (2FA)** on your GitHub account using a TOTP mobile app — see GitHub’s [2FA setup guide](https://docs.github.com/en/authentication/securing-your-account-with-two-factor-authentication-2fa/configuring-two-factor-authentication#configuring-two-factor-authentication-using-a-totp-mobile-app).

> **Note:** SSO authentication and 2FA are required before you can view or clone organization repositories.

https://github.com/orgs/StellantisGADP/sso

## SOP: Secrets Flagged in GitHub Security Scanning

Any credential, token, private key, connection string, or high-entropy secret flagged under **Security → Secret scanning** (or blocked by push protection) is treated as **compromised until proven otherwise**. Do **not** rely solely on `git revert` or force-pushing to clear exposure—rotation is mandatory for real secrets.

### Roles & Ownership
* **Author / Committer:** Revokes/rotates the secret (if owned), removes it from working branches, and opens the remediation PR.
* **Service / Secret Owner:** Owns rotation, IAM/audit log review, and downstream config updates if the committer does not own the credential.
* **Security / Delegated Reviewers:** Review push-protection bypass requests and delegated alert dismissal requests; manage org-wide security configurations.

### Severity & SLA Targets
| Finding Type | Examples | Response SLA |
| :--- | :--- | :--- |
| **Critical (Active / Public)** | Cloud keys, DB credentials, signing keys, active tokens (or public repo / bypassed push) | Immediate containment; revoke/rotate within **1–4 hours** |
| **High (Active / Private)** | Internal API tokens, service account keys, webhook secrets | Rotate within **24 hours**; audit access logs |
| **Medium / Low (Inactive or Verified False Positive)** | Expired/revoked credentials, test fixtures, AI/generic false positives | Triage and resolve within **5 business days** |

### Standard Remediation Workflow

1. **Contain & Triage (Do not delay)**
   * Open the alert in **Security → Secret scanning** and note the secret type, commit SHA, file path, and validity status (active vs. inactive, where supported).
   * If a push was **blocked by push protection**, do not bypass unless explicitly authorized; use a **delegated bypass request** only for verified false positives or emergency incidents with an incident ticket.
2. **Revoke & Rotate**
   * Revoke the exposed credential immediately in the provider console/vault and issue a replacement.
   * Update runtime secret stores (vault, CI/CD secrets, environment variables) and verify services recover cleanly.
3. **Remove from Current Code & Config**
   * Replace hardcoded values with environment/secret references and add/verify `.env*` or local secret patterns in `.gitignore`.
   * Merge the fix PR (note that branch rulesets may block merges while secret scanning alerts remain open).
4. **History Scrubbing (When Required)**
   * For high-risk leaks in active/internal repos—or prior to any public release—coordinate with repo admins/Security to purge the value from Git history (e.g., `git-filter-repo` or BFG) and notify contributors to re-clone/reset rather than rebase old local branches.
5. **Audit & Post-Incident Check**
   * Check provider/cloud audit logs for unauthorized usage between commit time and revocation.
   * Document root cause (missing secret manager usage, leaked fixture, AI-generated snippet, misconfigured scanner).
6. **Close / Resolve the Alert**
   * Resolve the alert in GitHub using the accurate resolution reason (**Revoked**, **Used in tests**, **False positive**, or **Accepted risk** with an expiry/owner).
   * If **delegated alert dismissal** is enabled, submit a dismissal request with justification rather than self-closing sensitive findings.

### Guardrails & Exceptions
* **No placeholders that look like real keys:** Use clearly non-functional examples (`EXAMPLE_...`, `changeme`) or secret-manager references.
* **Custom patterns & exclusions:** Request regex/custom patterns or path exclusions through Security so real leaks aren't silenced by overly broad ignores.
* **Bypass accountability:** Every push-protection bypass or alert dismissal must reference a ticket, PR, or incident ID.

## SOP: Branching Paradigms & `main` Branch Protection

Going forward, **`main` branch protection is enforced across all repositories** in the organization via GitHub Rulesets. Direct pushes, force-pushes, and branch deletions on `main` are disabled.

To avoid disruptive refactoring, teams may use **one of three approved branching paradigms**. Every repository must declare which paradigm it uses (e.g., in the repo `README.md` or custom properties) and apply the corresponding review and promotion rules.

### Universal Baseline (All Repositories)
The following protections apply to **`main`** in every org repository regardless of paradigm:
* **Require a pull request before merging** (no direct pushes to `main`).
* **Require at least 1 approving review** (2 approvals recommended for production-bound merges or high-risk repos).
* **Dismiss stale pull request approvals** when new commits are pushed.
* **Require conversation resolution** before merging.
* **Require status checks to pass** before merging (CI tests, linting, and security/secret-scanning checks where configured).
* **Block force-pushes and branch deletion.**
* **No bypasses** for standard developers; emergency/break-glass overrides are restricted to designated Repo/Org Admins and must reference an incident ticket.

---

### Approved Branching Paradigms

| Paradigm | Dev / Integration | Test / QA | Production | Key Protection Requirement |
| :--- | :--- | :--- | :--- | :--- |
| **1. Classic Three-Branch** | `dev` | `test` | `main` | Protect `main` (baseline + prod checks); optionally protect `test` & `dev` against force-push. |
| **2. PR-as-Test (GitHub Flow+)** | Feature branch (`branch=dev`) | Pull Request (`test=PR`) | `main` | Protect `main` (strict baseline); PR checks **must** execute full automated test/preview suite before merge. |
| **3. Release-Branch Prod** | Feature branch (`branch=dev`) | `main` | `release` / `release/*` | Protect `main` (baseline) **and** apply identical/stricter prod protection rules to `release` / `release/*`. |

#### Paradigm 1: `dev` → `test` → `main` (`main` = Prod)
* **Workflow:** Engineers branch from `dev`, merge into `dev` for integration, promote `dev` → `test` for QA validation, and merge `test` → `main` via PR for production deployment.
* **Protection Rules:**
  * `main`: Full universal baseline + production deployment approval/checks.
  * `test`: PR required before merging; automated integration tests required.
  * `dev`: Force-push and deletion blocked; lightweight PR checks recommended.
* **Rule of Thumb:** Avoid hotfixing directly on `main`—cherry-pick or back-merge fixes back into `test` and `dev` immediately after release to prevent drift.

#### Paradigm 2: `branch=dev`, `test=Pull Request`, `prod=main`
* **Workflow:** Short-lived feature branches are created directly off `main`. Opening a PR triggers ephemeral/CI test environments (`test=PR`). Once checks pass and reviews are approved, the PR merges directly into `main` to deploy to production.
* **Protection Rules:**
  * `main`: Full universal baseline + mandatory CI/preview environment checks on the PR prior to merge.
* **Rule of Thumb:** Keep feature branches short-lived and rebase/update from `main` frequently to minimize merge conflicts.

#### Paradigm 3: `branch=dev`, `main=test`, `release=prod`
* **Workflow:** Feature branches merge into `main` via PR, where `main` serves as the shared Test/Staging environment. Production deployments are cut from/promoted to `release` (or `release/*` branches / tags).
* **Protection Rules:**
  * `main`: Full universal baseline (ensures Test/Staging stays stable and deployable).
  * `release` (and `release/*`): **Same or stricter rules as `main`**—no direct pushes, require PR from `main` (or controlled hotfix branch), require production approval/sign-off, block force-push/deletion.
* **Rule of Thumb:** Do not leave `release` unprotected just because `main` is locked down—any production branch must carry equal or higher governance.

### Exception & Emergency Hotfix Process
* If a critical production incident requires bypassing a standard review gate, only **designated Org/Repo Admins** may execute a Ruleset bypass.
* Every bypass must be logged with: **(1) incident ticket ID**, **(2) brief justification**, and **(3) a follow-up review PR/retro** within 1 business day.
* Any repository deviating from the three paradigms above requires written approval from Engineering/Platform Leadership.


## SOP: Mandatory Use of Self-Hosted Runners

All GitHub Actions workflows in this organization must execute on **organization-managed self-hosted runners** rather than GitHub-hosted runners (`ubuntu-latest`, `windows-latest`, `macos-latest`), unless an explicit exception is granted. This keeps CI/CD workloads within our network boundary, preserves access to internal artifacts and private endpoints, and avoids unplanned hosted-minute costs.

### Standard Runner Assignment
* **Replace hosted labels:** Do not use `ubuntu-latest`, `windows-latest`, or `macos-latest` in `runs-on:`.
* **Use approved org labels / runner groups:** Reference the organization’s standard self-hosted labels (e.g., `runs-on: [self-hosted, linux, x64]` or your team’s assigned runner group label).
* **Use ephemeral runners where supported:** Prefer ephemeral (single-job) runner pools so each workflow starts with a clean filesystem and credentials are not left on disk between jobs.

### Security & Hygiene Requirements
Because self-hosted runners run inside our infrastructure and may have access to internal networks:
* **Never run untrusted code on self-hosted runners:** Public repositories and workflows triggered by external forks (e.g., `pull_request_target` checking out untrusted head SHAs) must **not** execute on internal self-hosted runners.
* **No persistent secrets on disk:** Inject credentials at runtime using GitHub Secrets, OIDC, or our secret manager. Clean up temporary files, build caches, and tokens in the job teardown/post step if using persistent runners.
* **Least-privilege permissions:** Always set explicit `permissions:` blocks in workflow YAML files (default to `contents: read`) and keep IAM/runner-group access scoped to only the repositories that need it.
* **Pin third-party actions:** Reference external actions by a full commit SHA (or approved org actions) to reduce supply-chain risk inside the private network.

### Example Workflow Configuration
```yaml
permissions:
  contents: read

jobs:
  build:
    # Required: use approved self-hosted runner labels instead of ubuntu-latest
    runs-on: [self-hosted, linux, x64]
    steps:
      - uses: actions/checkout@v4
      - name: Run build and tests
        run: ./scripts/ci.sh
