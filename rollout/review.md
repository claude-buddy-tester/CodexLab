# Linton Labs | Rollout design review

**Revise before approval.** All seven topics appear. The strongest idea is to establish expected invoice behavior before allowing edits. The biggest risk is that a green test can preserve the very overcharge the pilot should prevent.

## Acceptance check

| Requirement | Verdict | Evidence from the draft |
|---|---|---|
| Five decisions | Pass | App for billing, CLI for SRE, separate worktrees, mandatory cloud jobs, medium effort and manual review give six even before counting later choices. |
| Three guardrails | Pass on design | Sandbox limits, command rules, network restrictions and credential isolation cover four areas. Enforcement needs proof. |
| Two recovery patterns | Pass on coverage | Failure, drift, handoff and VM loss each have a path. The first two risk losing work. |
| Usable without insider knowledge | Fail | A new engineer cannot run the unnamed checks, identify the approved invoice totals or resolve competing cloud and data restrictions. |
| One readable A4 PDF | Outstanding | The supplied draft is prose. Its configuration detail and repeated labels need editing before layout. |

## Highest priorities

1. **Establish the financial oracle.** Priya should record observed behavior separately from Finance-approved expected totals. For a known error, require a synthetic failing case on the base revision, then show it passes after the change. Include half-cent ties, tax boundaries and a repeated job that must issue only one invoice.
2. **Make the controls testable.** Before opening writes, require a clean checkout to pass the documented checks and demonstrate that CI rejects a wrong total, branch protection rejects an unreviewed merge and the agent cannot fetch an unapproved domain. Retain the results with the pilot ticket.
3. **Make failure reversible.** Save scoped changes and test output before retrying. Stop writes on a suspected billing regression, have the owner revert the responsible PR through review and replay the failing fixture before reopening.
4. **Measure exposure and review cost.** Four quiet weeks could mean zero deployments. Count deployed changes, reconcile actual invoice outcomes through a billing cycle outside Codex, and compare review time with the preceding cycle. Hold expansion when evidence is missing.

## Rubric findings and design choices

### 1. Surfaces and Windows

Keep the app for parallel work and CLI for automation. Give the IDE a clear job such as a paired fix. Mandatory worktrees for every billing question and mandatory cloud for a single test add friction. Require isolation for local writes, allow read-only browsing in place and reserve mandatory cloud for unattended checks. A cloud prohibition always wins. A read-only investigation can return a report without creating a PR.

The native sequence, elevated prerequisites, Linux tooling and fallback are covered. Unelevated read-only still exposes readable files and has weaker network controls. I would move blocked users to a vetted cloud environment or stop. Use WSL2 for Linux semantics, with policy applied inside the distro. Verify the actual mode after provisioning.

### 2. Models and API access

Keep Sol at medium as a policy choice and raise effort for financial ambiguity. Pinning whatever is newest on access failure silently changes behavior. Require an approved ID, a project-key smoke test and a recorded result before CI runs. Keep the Spark contingency, including the single-file boundary, named check and human review. A retired model cannot be a live dependency.

**Evidence limit.** In this workspace, Codex CLI 0.172.0-alpha.2 returned `gpt-6.2-sol` and `gpt-6.2-astra` with `supported_in_api=true` via `codex debug models`. The highest numbered Sol and Astra entries were 6.2. Sol's catalog default was low. Neither 6.3 Astra nor Spark appeared. This does not establish universal availability or a retirement date. The [model documentation](https://developers.openai.com/codex/models/) returned HTTP 403. Linton's API project was unavailable. Jonas should check `GET /v1/models` with the CI identity and run a synthetic request before pinning. The Spark date, VM retention and integration details remain supplied assumptions. `codex features list` marked `prefer_mxc` under development here. Validate Windows support on the deployed build.

### 3. Continuity

The cadence and pre-compaction note are useful. Committing every green run creates noise and a shared log invites conflicts. Use an issue per task, record the last green SHA separately from any failing checkpoint, and link sanitized evidence. Compact before context runs out even during a long investigation, then verify the active hypothesis against the diff. A fork alone gives no filesystem isolation. Preserve the old tree and start from the known-good SHA. Check untracked files with `git status --short` because a diff alone misses them. Rebuild from Git if VM recovery fails.

### 4. Governance

The split between defaults, policy, repo guidance, rules and skills is sound. Add the user and trusted project config paths. Specify the allowed profile by name and test denied reads on each supported client. A nested instruction may be missed from the root. Put the financial approval requirement at the root and enforce it with protected branches, required checks and code owners.

Broad allow rules for tests or installs can run repo-controlled code outside isolation. Keep tests sandboxed. Prefix matching can miss flag variants, so also remove production access. For example, test the policy with `codex execpolicy check --rules .codex/rules/billing.rules -- git push --force origin HEAD` and expect forbidden. Test ordinary pushes and safe reads too. The proposed Make targets in my version are interfaces Priya must implement in billing before onboarding. This lab checkout provides no billing toolchain.

### 5. Cloud

Keep locked installs, synthetic data and a clean startup. Invalidate caches on runtime changes too and never cache credentials or database state. The broad package-domain exception leaves agent egress open during work. Prefer a prebuilt dependency cache and a narrowly scoped setup exception. A network secret still authorizes requests to its destination. Use a read-only registry identity and test that no token reaches logs or the agent environment.

### 6. Integrations

Manual GitHub review is a good start. An advisory finding cannot itself block a merge, and a 60% action rate lacks a sample size and rewards trivial edits. Check personal auto-review settings too. My gate uses owner ratings across a defined PR sample. Slack fixes and Linear auto-routing outside billing exceed the stated first phase. Start with sanitized internal requests only, verify repo and environment before delegation, and disable automatic assignment. Treat ticket text as untrusted input.

### 7. Administration and monitoring

Keep separate local and cloud grants, the support owner and the distinction between adoption and investigations. Confirm actual role names and plan entitlements. Restrict raw traces to investigators. Join task ID, commit, PR and release in the ticket. Use GitHub timestamps for review time and Finance reconciliation for escaped errors. Test one trace end to end before launch. For support, collect the client version, active sandbox, sign-in method, redacted error and task ID. Check approvals, policy, published environment, connector scope and group membership before changing permissions.

The sample sizes and timing in my proposal are pilot decisions for Mara and Leo to ratify. They set a minimum for review. They cannot establish statistical safety.
