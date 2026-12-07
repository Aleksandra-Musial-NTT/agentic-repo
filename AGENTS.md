# Repository instructions

This repository is a GitHub Agentic Workflows POC: the planner opens a plan PR,
and the developer adds validated JavaScript implementation to that same PR.
Workflow sources live in `.github/workflows/*.md`; setup and boundaries are in
[the workflow guide](docs/agent-workflows.md).

## Tool selection

- Prefer native Git for branches, commits, diffs, fetching, and pushing.
- Prefer GitHub CLI (`gh`) for GitHub PRs, issues, Actions, and API operations.
- Use `gh aw` to compile, validate, and audit agentic workflows.
- Use GitKraken, MCP, or another integration only when it offers a concrete
  advantage or CLI access is unavailable. Explain the reason for the fallback.
- Deployed gh-aw agents must use configured safe outputs for GitHub writes,
  not direct CLI writes. Never broaden permissions to follow a tooling preference.

## Workflow changes

- Keep this POC concise and preserve least-privilege safeguards.
- Edit workflow Markdown, not generated `.lock.yml` files. Regenerate and validate:

  ```sh
  gh aw compile issue-planner development-agent --validate
  ```

- Keep generated locks consistent with their sources. Do not claim compilation
  proves successful live execution or exact billed credit limits.
- Follow a nearer `AGENTS.md` for additional subtree guidance when one exists.
