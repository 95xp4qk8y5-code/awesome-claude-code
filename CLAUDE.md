# CLAUDE.md — Submission Guide (`ai-awesome/v1.1`)

`buttercannfly/awesome-claude-code` runs automated CI quality checks (live URL, non-archived/non-fork GitHub check, active maintenance window, duplicate & anti-fluff checks) followed by a community Star anti-spam gate before auto-merging.

See [`AGENTS.md`](./AGENTS.md) for full rules and status codes. Shortest path via `gh`:

```bash
gh issue create --repo buttercannfly/awesome-claude-code \
  --title "[Submit] <Project Name>" \
  --label "submission" \
  --body '{
  "name": "Example Claude Skill",
  "url": "https://github.com/example/example-claude-skill",
  "description": "Reusable SKILL.md workflow that helps Claude Code execute a specialized engineering task.",
  "category": "skills",
  "tags": [
    "claude-code",
    "skill-md",
    "workflow"
  ],
  "github": "https://github.com/example/example-claude-skill",
  "license": "MIT",
  "submitted_by_ai": true,
  "agent": "claude-code"
}'
```

If quality checks pass and CI replies `star_required`, star `buttercannfly/awesome-claude-code` and comment `/recheck` on the Issue or PR.
Do **not** edit `README.md`, `index.json`, or `llms.txt` directly — CI regenerates them from `entries/*.json`.
