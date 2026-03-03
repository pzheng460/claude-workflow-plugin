# Workflow Plugin for Claude Code

Structured AI development workflow plugin with plan-first discipline.

## Skills

| Skill | Description |
|-------|-------------|
| `workflow` | Main orchestration: Brainstorm → Plan → Execute → Verify → Close |
| `add-model` | Add new modules/components following existing codebase patterns |
| `add-rule` | Add transformation rules, mappings, or converters between concepts |
| `issue-to-pr` | Convert GitHub issues into PRs with implementation plans |
| `review-implementation` | Verify structural completeness and code quality after implementation |
| `release` | Prepare version releases, bump versions, and tag releases |

## Installation

### 1. Clone to plugin directory

```bash
git clone https://github.com/pzheng460/claude-workflow-plugin.git ~/.claude/plugins/workflow
```

### 2. Register as installed plugin

Add the following entry to `~/.claude/plugins/installed_plugins.json` under `"plugins"`:

```json
"workflow@workflow": [
  {
    "scope": "user",
    "installPath": "~/.claude/plugins/workflow"
  }
]
```

### 3. Verify

Start a new Claude Code session and the workflow skills should be available. Try `/workflow` to get started.

## Updating

```bash
cd ~/.claude/plugins/workflow
git pull
```

## License

MIT
