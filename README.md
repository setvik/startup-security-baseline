# AI-Era Security Baseline for Startups

Practical principles for technical founders and engineering leads at AI-focused startups.

## AI changes the calculus

Every startup security guide — from [YC's 2022 HN checklist](https://news.ycombinator.com/item?id=32662385) to the [Seed-to-Series C roadmaps](https://www.techcompass.us/blog/saas-startup-security-roadmap-seed-to-series-c) still being published today — stages its advice around effort and expertise: "do the easy things now, do the hard things later, hire a security person eventually." The prevailing wisdom is still "almost anything goes pre-PMF."

That calculus has changed. AI coding agents can scaffold your infrastructure-as-code, configure OIDC federation, write least-privilege IAM policies, set up vulnerability scanning, and configure WAF rules — and you can deploy it all — in days, not weeks. The effort excuse is gone, and you get version history, code review, and AI-auditable configuration for free.

Put everything in code, everything in git. Security configuration in a web console is invisible to AI agents. Configuration in git is in the context window — AI can review your IAM policies, catch drift, and enforce your standards on every commit. Your security posture is alive, not a one-time setup.

Most startup breaches still trace back to credential theft, misconfigured IAM, and supply chain compromise. These principles eliminate the mundane failure modes by default.

But AI is collapsing the offensive side of the equation too. Frontier models can discover novel vulnerabilities, and agents can weaponize them faster than any human team. The layered defenses below are what buy you time when a zero-day drops.

The 16 principles are staged by **what you have to protect**, not what you have time to set up.

---

## At a glance

**Pre-seed (all feasible in days with AI):**

1. Identity is the perimeter
2. Short-lived credentials, never on disk
3. Everything in code, so AI can defend it
4. Encrypt everything at rest and in transit
5. Secure by default, not secure by policy
6. Log everything from the start
7. Pin everything, trust nothing mutable
8. Simplicity is a security strategy
9. Blast radius of one
10. Defense in depth with hard barriers

**With real users and data:**

11. Least privilege, continuously validated
12. Scan continuously, patch immediately
13. Third-party access as attack surface
14. Plan for failure, test the plan

**Scaling the team:**

15. Alert on what matters
16. AI for defense — and defend your AI

---

### 1. Identity is the perimeter

Choose a provider, federate everywhere, and treat IdP compromise as the extinction-level event.

- **Single identity provider, federated everywhere.** Google Workspace (or Okta, or Entra ID) as the single source of truth. SAML/SCIM to AWS Identity Center or GCP Workforce Identity Federation, OAuth for SaaS, OIDC for CI. No IAM users, no service account key files.
- **MFA at the IdP layer.** TOTP or passkeys everywhere, never SMS. For admin accounts (cloud admin, IdP admin, GitHub org owner), passkeys only — phishing-resistant, origin-bound, no hardware logistics.
- **Short sessions for privileged access.** ≤1 hour for admin, with re-authentication for sensitive operations. Browser sessions are credentials — treat them like API keys.
- **Offboarding is as critical as onboarding.** If everything is federated, disabling the IdP account revokes access everywhere. Anything *not* federated is a zombie account risk — audit quarterly.

### 2. Short-lived credentials, never on disk

No static API keys, no permanent access tokens, no SSH keys in `~/.ssh`. If a credential can't expire on its own within hours, it shouldn't exist.

- **Developer machines — keep credentials out of files and environment variables.** On AWS, [Granted](https://github.com/fwdcloudsec/granted) stores short-lived STS tokens in the system keychain and serves them to SDKs — nothing lands in `~/.aws/credentials`. On GCP, `gcloud auth login` stores refresh tokens on disk; not as clean, but still far better than static service account JSON. 1Password SSH agent holds keys in the vault — no private key files on disk.
- **Production — use your platform's secrets injection.** Container runtimes (ECS, Kubernetes, Lambda) pull from managed stores (SSM Parameter Store, Secrets Manager, GCP Secret Manager) at runtime. The enemies are `.env` files in git, secrets hardcoded in `docker-compose.yml`, and static credentials exported in shell profiles.
- **VM access — no SSH keys, no open ports.** AWS SSM Session Manager and GCP OS Login + IAP give you shell access through IAM, every session logged, no port 22, no bastion.
- **CI/CD — OIDC to cloud roles directly.** GitHub Actions OIDC works with AWS (`aws-actions/configure-aws-credentials`) and GCP (`google-github-actions/auth`). No static secrets in your CI.

### 3. Everything in code, so AI can defend it

Don't click-configure anything into existence. All infrastructure, configuration, and security controls in code. If it's not in git, AI can't review it.

- **Dedicated security repo from day one.** IAM permission sets, network policies, access controls — all in Terraform/OpenTofu/CDK with code review. Click-configure only for bootstrap (account creation, state backend), then codify everything.
- **Encode conventions for AI agents.** `AGENTS.md` and rule files that instruct AI agents to run vulnerability scans, check for credential leaks, and enforce security standards automatically.
- **Validate AI-generated IaC before it lands.** Agents write confident but sometimes wrong IAM policies and network config. Use `terraform plan`, `aws accessanalyzer validate-policy`, and OPA as CI gates.
- **Document what can't be codified.** Some tools don't have Terraform providers. Document current state in the repo anyway — AI can audit documentation against reality and flag drift.

### 4. Encrypt everything at rest and in transit, from creation

Encryption is a creation-time decision. Retrofitting ranges from painful to impossible.

- **AWS: enable what's still opt-in.** EBS encryption by default is per-region — toggle it in every region before creating your first volume. RDS encryption at rest can only be set at creation; retrofit requires snapshot-and-restore. S3 encryption and block-public-access are now default for new buckets.
- **GCP: verify defaults, enable what's not covered.** Encryption at rest is automatic across Cloud Storage, Cloud SQL, and Persistent Disk. Uniform Bucket-Level Access is default for new orgs — verify it on older ones.
- **TLS everywhere.** `rds.force_ssl` / `require_ssl` on databases, TLS 1.3 minimum on load balancers, HTTPS-only with HSTS. Trivial at setup, painful after services expect plaintext.

### 5. Secure by default, not secure by policy

If security depends on engineers remembering to do the right thing, it will fail. Make the insecure path harder than the secure path.

- **Structural guardrails.** Branch protection on main (required reviews, status checks, no force-push). Exact dependency pinning (`save-exact=true` in `.npmrc`, `==` in `pyproject.toml`). IaC so every change requires review.
- **CI enforcement, not PR template reminders.** Fail the build when scans regress, lockfiles drift, or IaC lints break. Reminders and checklists are secure-by-policy; enforcement is secure-by-default.
- **AI agent guardrails.** Configure agents (via `AGENTS.md`, Cursor rules, or equivalent) to run security scans in their self-verification loop. An auto-run agent with broad repo write access and cloud credentials is functionally an insider — scope its permissions the same way you'd scope an engineer's, and default to human-in-the-loop for destructive operations.

### 6. Log everything from the start — you can't retroactively capture what happened

Every day without logging is a day you can never investigate.

- **Cloud audit logs.** AWS: CloudTrail as an organization trail in all regions — 10 minutes, costs nearly nothing. GCP: Admin Activity logs are on by default; enable Data Access logs for sensitive services. Threat detection (GuardDuty, Security Command Center) is worth baseline enablement, but be selective — GuardDuty S3 data event monitoring on high-volume buckets gets expensive fast.
- **Structured application logs from the first line of code.** JSON structured logging from day one. Retrofitting structure across an app that's been doing `console.log("something happened")` for a year is weeks of work.

### 7. Pin everything, trust nothing mutable

Every dependency is code you didn't write running with your permissions. Every artifact an attacker can silently overwrite is an artifact your pipeline will trust tomorrow.

- **Exact version pinning in manifests, not just lockfiles.** `save-exact=true` in `.npmrc`, `==` pins in `pyproject.toml`. Commit lockfiles, review lockfile diffs in PRs.
- **Immutable or SHA-pinned GitHub Actions.** Prefer Actions with [immutable releases](https://docs.github.com/en/code-security/concepts/supply-chain-security/immutable-releases) (tags cryptographically locked to a commit). For Actions without them, pin to commit SHA — mutable tags can be silently redirected to malicious code.
- **Immutable container tags, deploy by digest.** Enable tag immutability on ECR / Artifact Registry. Deploy by digest or immutable version tag, never `latest`.
- **Immutable releases for your own artifacts.** Enable GitHub immutable releases on your repos and generate build provenance attestations (`actions/attest-build-provenance`). SBOMs and SLSA-style attestation are nearly free on GitHub now — take them.

### 8. Simplicity is a security strategy

Every resource you create is something to secure, audit, patch, and monitor. The most secure infrastructure is the infrastructure that doesn't exist.

- **Consolidate aggressively.** Fewer repos means fewer sets of branch protections, CI pipelines, and security configurations to keep consistent. A platform monorepo (app + infrastructure + CI) gives AI agents a single context window to audit holistically. If you do split, enforce the same branch protection, `CODEOWNERS`, and CI security checks across every repo. The anti-pattern is sprawl — 15 repos, 15 configurations, no one maintaining consistency.
- **Monolith until you need otherwise.** At a small team, a monolith is one auth boundary, one deployment, one thing to scan and patch. *Premature microservices add network hops, service-to-service auth, and lateral movement paths — complexity that is attack surface masquerading as architecture.*
- **Managed services over rolling your own.** RDS/Cloud SQL, not Postgres on a VM. Fargate/Cloud Run, not Docker on an instance. The provider handles patching and hardening.
- **Containers over VMs, with hardened base images.** No OS to patch, no SSH daemon, immutable by design. Use Chainguard/Wolfi, Distroless, or Docker Hardened Images instead of stock `node:22` or `python:3.13` — a standard base ships hundreds of packages you don't need. Rebuild nightly or weekly so they don't go stale.
- **Internal by default.** Backend APIs behind internal load balancers, accessible only through zero-trust networking (Tailscale, Cloudflare Access, GCP IAP). Compute and databases in private subnets. Public subnets only for load balancers.

### 9. Blast radius of one

Assume every credential is already compromised. A single stolen token should not enable lateral movement, privilege escalation, or access to unrelated systems.

- **Environment-gated deploy roles.** Separate roles for PR, staging, and production with different OIDC subject filters. A compromised PR workflow can't deploy to prod.
- **Database-layer tenant isolation.** Row-level security enforced at the database, not just middleware. If an API bug bypasses an auth check, the database still blocks cross-tenant access.
- **Network segmentation.** Security groups and firewall rules scoped to specific service-to-service flows.

### 10. Defense in depth with hard barriers

Every layer should independently prevent compromise. AI-assisted attackers grind through tedium effortlessly — every layer must be a hard stop, not just friction.

- **RLS from the first schema migration.** Design tenant isolation into your data model from the start. Bolting RLS onto 50 tables later is one of the most expensive security retrofits a startup can undertake.
- **CSP enforcement, not just input sanitization.** Content Security Policy with nonce-based script allowlisting blocks XSS even when sanitization has a bug.
- **WAF on every public endpoint.** AWS WAF, GCP Cloud Armor, or Cloudflare — independent of application-level validation. When a zero-day drops and there's no patch, a WAF rule buys you time.

### 11. Least privilege, continuously validated

Don't just set permissions — automate periodic access reviews so drift gets caught without relying on human memory.

- **IAM as code.** Permission sets and role policies in Terraform/OpenTofu. Changes require code review; the repo is the audit trail.
- **Per-environment, per-service scoping.** CI roles scoped by OIDC subject filter. Task/service account roles scoped to specific buckets and secret paths, never wildcards.
- **Break-glass, not standing access.** Admin access through documented escalation with MFA, not permanently assigned admin permissions.

### 12. Scan continuously, patch immediately, mitigate what you can't patch

The time between vulnerability disclosure and weaponized exploit is shrinking from weeks to hours.

- **Automated patch PRs.** Dependabot or Renovate with auto-merge for patch bumps. The single highest-leverage thing you can do to shrink your patch window.
- **Lockfile and container image scanning.** Trivy (or Grype, Snyk) on every lockfile and built image. Run locally, in CI, and on a cron schedule. Pin your scanner binary by checksum.
- **Secret scanning.** Enable GitHub secret scanning (or run TruffleHog) to catch credentials that slip into commits, PR descriptions, or CI logs. Secrets spread faster than code — Slack pastes, screenshots, `.env` files, debug logs. Scanning is the safety net.
- **Mitigation playbook for unpatched vulnerabilities.** WAF rules, feature flags, network isolation. Document tradeoffs with justification comments. SLA: critical CVEs patched within 24h, deployed within 48h.

### 13. Third-party access is attack surface

Every SaaS integration, OAuth connection, and webhook endpoint is attack surface.

- **Webhook signature verification.** Every incoming webhook cryptographically verified. A public POST endpoint without signature verification is an open door.
- **Vendor access inventory.** Know what third parties can access what data. When a vendor is breached, you need to know within hours what they could reach.
- **Sanctioned AI tooling, logged and scoped.** Provide approved AI tools with enterprise data controls. Assume personal-account usage will paste customer data into unsanctioned chat UIs — this is the non-human-identity problem at the human layer. Restrict egress where you can.
- **Prefer short-lived tokens.** Choose vendors that support OIDC/OAuth over those requiring permanent API keys.

### 14. Plan for failure, test the plan

The worst time to figure out who gets called, what to rotate, or whether your backups work is during the actual incident. Write it down, then rehearse it. An untested plan is not a plan; an untested backup is not a backup.

- **Escalation contacts and credential rotation runbook.** A short list of who to call at 3am, plus pre-written steps for rotating credentials. Keep it in the security repo, not a Google Doc that might be inaccessible during the incident.
- **Account isolation procedure.** How to disable compromised roles, revoke sessions, and snapshot evidence — before wiping and rebuilding.
- **Vulnerability disclosure policy.** Publish a `security.txt` ([RFC 9116](https://datatracker.ietf.org/doc/html/rfc9116)) with contact info and triage SLAs. Give researchers a defined intake path.
- **Define RTO and RPO.** Recovery Time Objective and Recovery Point Objective drive every other decision — storage tier, backup frequency, multi-region posture.
- **Test restores and rebuilds on a schedule.** Restore from backup to a test environment regularly. If your infrastructure is in CDK/Terraform/Pulumi, test that you can actually recreate it from scratch. Your staging environment is proof your IaC works — treat it that way.

### 15. Alert on what matters, build triage workflows, retain for investigation

Logging without alerting is a write-only database.

- **Automated alerting.** Threat detection findings (GuardDuty, Security Command Center) routed to Slack/PagerDuty. Don't let findings sit in a console no one checks.
- **Sentinel event alarms.** Root/super-admin account usage, API calls from unexpected regions, storage bucket policy changes.
- **Retention.** 90 days minimum for application logs, 1 year for cloud audit logs. Cheaper than you think in object storage with lifecycle policies to cold tiers.

### 16. Use AI for defense — and defend your AI

Frontier models can already find authentication bypasses, authorization logic flaws, and injection vulnerabilities. If you're building AI products, your models and agents are also attack surface.

- **Proactive auth/authz scanning with frontier models.** Point a current model at your auth middleware and authorization logic and ask it to find bypasses. Specific workflows that pay off today: paste your RLS policies and ask for tenant isolation bypasses, feed your IAM policy JSON and ask for privilege escalation paths, give it your API route handlers and ask for broken access control. AI is strongest exactly where traditional static analysis is weakest. Build a repeatable scanning setup you can re-run as models improve — today's model finds the easy bugs, next quarter's finds the subtle ones.
- **Treat MCP servers and agent tools as dependencies.** The Model Context Protocol and agent tool integrations are a new supply chain. Pin the servers you run, review what they expose, and restrict network egress. Default to human-in-the-loop approval for destructive operations (writes, deletes, shell commands, outbound network calls). An auto-approving agent with a compromised MCP server is a credential-exfiltration worm with your permissions.
- **Every document your agent reads is untrusted input.** Indirect prompt injection — instructions hidden in PR bodies, issue comments, fetched web pages, customer-uploaded files, emails — is the 2026 version of XSS. Treat the boundary where agent-consumed content crosses into agent actions with the same rigor as any other trust boundary. Sanitize, constrain tool access, and never let untrusted content drive privileged operations without human review.
- **Defend your own LLM-backed systems.** If you expose models to users, your system prompts, tool definitions, and model outputs are attack surface. Validate and sanitize LLM outputs before they reach databases or downstream systems, scan outputs for PII leakage, and treat user input crossing into the system prompt the way you'd treat user input crossing into a SQL query.
- **Model and training data supply chain.** Verify provenance of pre-trained models and open-weight downloads. Fine-tuning datasets and embedding stores belong behind the same tenant isolation and access controls as production data. Keep customer data out of eval sets unless consent and handling are explicit.

---

## How startups actually get breached

If the principles above feel abstract, these are the concrete failures they prevent. Every item is a real pattern from real startups.

- **Shared accounts with broad permissions** — root accounts, admin IAM users, or "shared-dev" roles with no MFA, no federation, credentials known by "everyone on the team." A skeleton key, by design.
- **No offboarding process** — the contractor who left six months ago still has access because it's spread across 12 SaaS tools, none federated to the IdP.
- **Security awareness training instead of structural controls** — teaching people not to click phishing links instead of deploying phishing-resistant auth. If security depends on human vigilance, it has already failed.
- **Long-lived credentials everywhere** — API keys in `.env` files committed to git, service account JSON downloaded "temporarily," tokens pasted in Slack. Non-human identities rarely have MFA, rarely rotate, and usually have broad permissions.
- **Infrastructure click-configured in the console** — no code, no review, no history. When the one person who set it up leaves, no one knows what's running or why.
- **No audit logs enabled** — the breach was three months ago, but there's no CloudTrail, no access logs, no way to know what was touched or by whom.
- **GitHub Actions pinned to `@v3`** — a mutable tag the maintainer (or an attacker) can silently redirect to arbitrary code running in your pipeline with your secrets.
- **Mutable container tags in production** — `latest` or `v1` silently overwritten. One compromised push replaces your known-good image across every deploy.
- **"Temporary" public S3 bucket** — created for a demo, forgotten for a year, indexed by GrayhatWarfare.
- **CI pipeline with production credentials** — a PR build can deploy to prod, read production secrets, or modify infrastructure. No environment gating.
- **Unencrypted database created on day one** — RDS encryption is creation-time only. The instance you spun up in week one is still running unencrypted two years later.
- **SSH and admin ports open to the internet** — port 22 or 3389 on `0.0.0.0/0` "just for debugging." Among the most common cloud misconfigurations, and among the easiest to exploit.
- **Wildcard IAM permissions** — `Action: "*", Resource: "*"` because "we'll scope it down later." You won't.
