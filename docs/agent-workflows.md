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
   gh aw compile issue-planner --validate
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
4. Create the repository labels `agent:plan` and `agent:implement`.
5. Publish the workflow Markdown, its generated `.lock.yml`, `.gitattributes`,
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

### Automatic implementation contract

The implementation workflow is **not yet included**. Its future trigger must
consume `agent:implement` plan PRs automatically, without human plan approval.
It must handle PR creation events with the label already present, not just
subsequent label events.

The implementation agent must read the plan from the PR head commit (it is not
yet on the default branch), verify the source issue and base commit are still
applicable, refuse blocked/stale plans, execute only the planned scope, and report
the specified validation evidence. It must allow the publishing token's identity
through its trigger authorization policy.

The handoff label indicates readiness; it does not bypass branch protection or
authorize automatic merging. Creating the planner alone does not start coding.
