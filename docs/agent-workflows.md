# Agent workflows

## Issue Planner

The [planner workflow](../.github/workflows/issue-planner.md) uses GitHub Copilot
to turn a single issue into a repository-aware implementation plan. It changes
only one plan document, never application code.

### Setup

1. Install the [GitHub CLI](https://cli.github.com/) and the
   [GitHub Agentic Workflows extension](https://github.github.com/gh-aw/setup/cli/):

   ```sh
   gh extension install github/gh-aw
   gh aw compile issue-planner development-agent --validate
   ```

2. Add these repository Actions secrets through **Settings > Secrets and variables
   > Actions**. Never put token values in files, issues, or chat:
   - `COPILOT_GITHUB_TOKEN`: a token with **Copilot Requests: Read** and access to
     GitHub Copilot, for engine authentication.
   - `AGENT_WORKFLOW_TOKEN`: a fine-grained PAT scoped to this repository with
     **Contents: Read and write**, **Pull requests: Read and write**, and
     **Issues: Read and write**. This credential is used only by the trusted
     PR-publishing job, not the planning agent. Unlike the default `GITHUB_TOKEN`,
     its PR events can trigger downstream workflows automatically.
3. Allow GitHub Actions to create pull requests under **Settings > Actions >
   General**, subject to organization policy.
4. Create the repository labels `agent:plan` and `agent:implement`. Add the Actions
   repository variable `AGENT_WORKFLOW_ACTOR` with the GitHub login owning
   `AGENT_WORKFLOW_TOKEN`. That user must have write, maintain, or admin access.
   An unset/mismatched variable skips development runs rather than trusting an
   arbitrary PR author. This configuration currently supports a user PAT, not
   a GitHub App token.
5. Publish both workflow Markdown files, their generated `.lock.yml` files, `.gitattributes`,
   and the compiler-generated `.github/aw/actions-lock.json` to the default branch.
   GitHub executes the lock file; recompile whenever the Markdown changes.

The planning agent has read-only GitHub permissions. Publication is restricted
by the safe-output handler to one file matching `plans/issue-*.md`; the prompt
further requires the exact originating issue's path. The publisher credential
is confined to the trusted safe-output job, with no workflow-write permission.
Generated action references are SHA-pinned by the compiler. Review changes to
these pins and secrets before approving a future compiler safe-update warning.

### Usage and outcomes

Add `agent:plan` to an open issue that describes the requested change and acceptance
criteria. The labeling actor must have write, maintain, or admin repository access.
An issue already carrying the label needs it removed and reapplied to start a run.

- **Ready:** one non-draft PR contains `plans/issue-<number>.md`, references the issue
  without closing it, and carries `agent:implement`.
- **Blocked:** a comment on the issue explains missing requirements or inaccessible
  context; no ready PR is requested.
- **Duplicate:** an existing open plan PR is linked instead of creating another.
- **Failed:** inspect the workflow run and safe-output job logs. PR creation failure
  is not converted into a successful-looking issue. After fixing setup, check for
  partially published PRs before retrying.

Runs are serialized per issue. The planning step is limited to 15 minutes;
setup, threat detection, and publication have separate job timeouts. Publication
is restricted to one plan file in a patch of at most 64 KB. Duplicate checking
is performed by the agent, not an exactly-once transactional guarantee. No
application tests run because the planner does not change application behavior.

## Development Agent

The [development workflow](../.github/workflows/development-agent.md) automatically
implements a ready plan and pushes changes to the **same PR opened by the planner**.
The plan document stays unchanged; no additional implementation PR is created.

### Trigger and revision safety

The workflow handles PR `opened`, `labeled`, and `ready_for_review` events when
the PR is non-draft, same-repository, authored by `AGENT_WORKFLOW_ACTOR`, titled
with `[plan] `, and labeled `agent:implement`. Only that label's addition starts
a labeled-event run. It does not subscribe to `synchronize`, so its own commits
do not cause an implementation loop.

The compiler checks out the event's exact PR head commit and restores trusted
agent configuration from the PR base. **Both workflows must be on the plan PR's
base branch before using this flow.** The development workflow is not eligible
to run just because its files exist on an unrelated feature branch.

The agent requires exactly one plan document in an otherwise plan-only PR,
`status: ready`, an unchanged source issue, and `base_commit` equal to the live
PR base SHA. Changed assignments, unsupported requirements, and incomplete plans
are blocked instead of replanned. Runs are serialized per PR; GitHub event
delivery and agent checks do not provide an exactly-once transactional guarantee.

### Execution and outcomes

The **coding and validation step has a five-minute timeout**. Checkout, setup,
threat detection, and publication have separate timeouts, so total elapsed time
may exceed five minutes. Required checks must actually run and pass within the
coding budget before any push is requested.

- **Implemented:** one append-only push updates the planner PR. A success comment
  records task and acceptance-criterion-specific validation evidence, and
  `agent:implement` is removed. Both operations depend on successful publication.
- **Blocked/failed:** a PR comment describes affected tasks, evidence, and needed
  remediation; no partial implementation is pushed and the label stays present.
- **Hard timeout:** the engine can be stopped before it writes a PR comment.
  Inspect the failed Actions run/conclusion logs; absence of a comment is not
  success. No validated push should be requested for unfinished work.
- **Publication failure:** the push job fails explicitly, and dependent success
  outputs do not run. A new fallback PR is disabled. Inspect the live PR and logs
  before retrying, including any partially completed output operations.

Fix missing context/tooling or obtain a fresh plan before retrying. For an existing
unchanged plan-only PR, remove and reapply `agent:implement` to request a fresh run.
Already implemented PRs are not treated as fresh plan-only assignments.

### Permissions and boundaries

The agent's GitHub token remains read-only. The trusted publisher uses the existing
`AGENT_WORKFLOW_TOKEN` to append commits to the triggering PR only. The trigger
checks the configured PR author; the publisher independently checks the title
prefix and readiness label. The PAT's pushes can trigger
ordinary CI. Configure branch rules to allow pushes to planner-created feature
branches; keep required-PR/merge protections on the destination branch.

Frontend and backend code must be **JavaScript**, not TypeScript. The developer's
shell allowlist contains local read/diff commands, `npm ci`, `npm run`, `npm test`,
`node --test`, and `node --check`, plus the compiler's required git commit commands.
There is no `npm install`, `npx`, `npm exec`, Python, .NET, Go, or unrestricted
shell grant. `npm run` may execute existing project scripts; scripts must not be
used to evade dependency, tool, or network restrictions.

Network access is restricted to GitHub, `registry.npmjs.org`, localhost, and the
compiler's baseline infrastructure domains. External application APIs must be
mocked. npm packages requiring downloads from other domains fail unless a
separate reviewed workflow change authorizes those domains.

The publisher's exclusive file allowlist permits `frontend/`, `backend/`,
`shared/`, `tests/`, `docs/`, and these root configuration files:
`jsconfig.json`, `eslint.config.js`, `eslint.config.mjs`, `prettier.config.js`,
`prettier.config.mjs`, `vite.config.js`, and `vitest.config.js`.
Protected files remain blocked even inside an allowed folder. There are **no
protected-file exceptions**: package manifests and lockfiles cannot change,
nor can workflows, agent instructions, or governance files. Existing dependencies
may be restored with `npm ci` only. New dependencies, including initial application
scaffolding manifests, require a separate approved change before a ready plan.

Both workflows use only the issue/PR GitHub toolsets. Repository code is read
locally rather than through an additional GitHub repository API toolset. The
planner checks development boundaries before marking a plan ready.

The file allowlist and protected-file checks are enforced by the publisher.
JavaScript-only code, task scope, no indirect dependency installation through npm
scripts, and plan freshness are agent instructions, not static semantic checks.
The allowlist prevents publishing any change under `plans/`, preserving the plan.

Neither workflow merges or deploys. The handoff label does not bypass repository
rules or authorize a merge.
