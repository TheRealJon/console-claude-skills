# OpenShift Console Claude Skills

A collection of Claude Code skills designed for the OpenShift Console development team.

## Skills

### 🔄 Scrum (`/scrum`)

Post enriched daily scrum updates to Slack with automatic GitHub and Jira integration.

**Features:**
- Natural language status input
- Automatic PR and ticket enrichment
- Blocker detection (stale PRs, failed CI, changes requested)
- Preview before posting
- Slack Block Kit formatting

**Requirements:**
```bash
# Required environment variables
export SLACK_WEBHOOK_URL="https://hooks.slack.com/services/..."
export SLACK_USERNAME="Your Name"
export GITHUB_TOKEN="ghp_..."
export JIRA_URL="https://your-org.atlassian.net"
export JIRA_API_TOKEN="..."

# Optional
export JIRA_EMAIL="your-email@example.com"  # For Jira REST API fallback
export SLACK_CHANNEL="#team-standups"       # Override webhook default
export GITHUB_ORG="openshift"                # Filter to org repos
export JIRA_PROJECT="CONSOLE"                # Default project prefix
```

See [skills/scrum/README.md](skills/scrum/README.md) for detailed setup instructions.

## Installation

### Option 1: Install as Claude Code Plugin (Recommended)

Install the plugin directly from GitHub:

```bash
claude plugin install github:jonjacks/<repo-name>
```

Or install from a local clone:

```bash
git clone https://github.com/jonjacks/<repo-name>.git
claude plugin install /path/to/console-claude-skills
```

### Option 2: Manual Installation (Individual Skills)

Clone the repo and symlink individual skills:

```bash
git clone https://github.com/jonjacks/<repo-name>.git ~/console-claude-skills

# Symlink the scrum skill
ln -s ~/console-claude-skills/skills/scrum ~/.claude/skills/scrum
```

## Usage

After installation, skills are available via slash commands:

```bash
/scrum  # Post daily scrum update to Slack
```

## Contributing

Team members can contribute new skills or improvements:

1. Fork this repo
2. Add/modify skills in `skills/` directory
3. Update `plugin.json` if adding new skills
4. Submit a pull request

## License

MIT
