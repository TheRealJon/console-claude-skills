---
name: scrum
description: Post your daily standup to Slack with auto-enriched Jira tickets and GitHub PRs
---

# Async Scrum/Standup Helper

## Overview

Help users post structured async standup updates to Slack by asking the three traditional scrum questions, enriching with GitHub/Jira data for explicitly confirmed items, and posting to the team's Slack channel.

**Core principle:** Never post to Slack without showing a preview and getting explicit user confirmation.

**Implementation approach:** This skill describes WHAT to achieve, not HOW to implement it. Use available tools (GitHub MCP, Bash for git commands, curl for APIs, etc.) and your judgment to implement the workflow. The important parts are the three-question format, link confirmation, and message structure.

## When to Use

Use this skill when:
- User wants to post daily standup/async scrum status
- User invokes `/scrum` or similar command
- User asks to share status with team via Slack

Do NOT use for:
- General Slack messaging (use regular Slack tools)
- Team-wide scrum aggregation (this is individual status only)
- Historical status lookups

## Required Configuration

Verify these environment variables exist before starting:
- `SLACK_WEBHOOK_URL` - Webhook endpoint for Harold Slack app
- `SLACK_USERNAME` - Display name for Slack messages
- `GITHUB_TOKEN` - For fetching PR data via GitHub API/MCP
- `JIRA_URL` - Base URL (e.g., https://redhat.atlassian.net)
- `JIRA_EMAIL` - For Jira API authentication
- `JIRA_API_TOKEN` - For Jira API authentication

Optional:
- `SLACK_CHANNEL` - Override webhook default channel
- `GITHUB_ORG` - Filter to specific org repos
- `JIRA_PROJECT` - Default project prefix (e.g., CONSOLE)

If any required variable is missing, inform the user and show them the setup instructions below.

## Workflow

```dot
digraph scrum_workflow {
    "Check config" [shape=box];
    "Config missing?" [shape=diamond];
    "Show setup instructions" [shape=box];
    "Ask Question 1: Yesterday?" [shape=box];
    "Ask Question 2: Today?" [shape=box];
    "Ask Question 3: Blockers?" [shape=box];
    "Parse all answers" [shape=box];
    "Any refs found?" [shape=diamond];
    "Infer related work" [shape=box];
    "Show detected/inferred items" [shape=box];
    "User confirms items" [shape=box];
    "Fetch data for confirmed items" [shape=box];
    "Format message" [shape=box];
    "Show preview" [shape=box];
    "User approves?" [shape=diamond];
    "POST to Slack" [shape=box];
    "Cancel" [shape=box];
    "Confirm success" [shape=box];

    "Check config" -> "Config missing?";
    "Config missing?" -> "Show setup instructions" [label="yes"];
    "Config missing?" -> "Ask Question 1: Yesterday?" [label="no"];
    "Show setup instructions" -> "Cancel";
    
    "Ask Question 1: Yesterday?" -> "Ask Question 2: Today?";
    "Ask Question 2: Today?" -> "Ask Question 3: Blockers?";
    "Ask Question 3: Blockers?" -> "Parse all answers";
    "Parse all answers" -> "Any refs found?";
    "Any refs found?" -> "Show detected/inferred items" [label="yes"];
    "Any refs found?" -> "Infer related work" [label="no"];
    "Infer related work" -> "Show detected/inferred items";
    "Show detected/inferred items" -> "User confirms items";
    "User confirms items" -> "Fetch data for confirmed items";
    "Fetch data for confirmed items" -> "Format message";
    "Format message" -> "Show preview";
    "Show preview" -> "User approves?";
    "User approves?" -> "POST to Slack" [label="yes"];
    "User approves?" -> "Cancel" [label="no"];
    "POST to Slack" -> "Confirm success";
}
```

### Step 1: Check Configuration

Check that all required environment variables exist. If any are missing, tell the user which ones are missing and point them to the "Setup Instructions" section below.

### Step 2: Ask the Three Scrum Questions

Ask the three traditional scrum questions **one at a time**, waiting for the user's answer after each:

**Question 1:**
> What did you work on yesterday?

**Question 2:**
> What are you working on today?

**Question 3:**
> Do you have any blockers?

**Important:**
- Ask these in order
- Wait for the user's answer after each question
- Accept free-form natural language answers
- If user says "none", "no", "nothing", etc. for blockers, treat as no blockers

### Step 3: Parse All Answers for References

Extract references from all three answers combined:
- **Jira ticket IDs**: Pattern like CONSOLE-1234, OCPBUGS-5678
- **PR numbers**: Pattern like #456, #789
- **PR URLs**: Pattern like github.com/.../pull/123

Deduplicate references if mentioned multiple times across answers.

### Step 4: Infer Related Work (if needed)

**If no explicit references were found**, attempt to infer related work:

**From git history:**
- Recent commit messages on current branch (last 5-7 days)
- Look for Jira ticket patterns in commit messages
- Branch name may contain ticket ID (e.g., CONSOLE-1234-feature)

**From GitHub (using MCP tools):**
- Recent PRs authored by user (last 7 days)
- Open PRs authored by user

**From Jira (if JIRA_PROJECT is set):**
- Prefer `jira list --assignee=@me --status="In Progress"` (if CLI available)
- Fallback to REST API: `/rest/api/2/search` with JQL query
- Issues assigned to user with status "In Progress"
- Issues recently updated by user

**Important:**
- Only infer if user didn't explicitly mention anything
- Limit to ~5 most recent/relevant items
- Clearly mark as "inferred" vs. "detected"

### Step 5: Show Detected/Inferred Items and Get Confirmation

Show the user what was found:

```
I found these items in your answers:
- CONSOLE-1234 (mentioned in "yesterday")
- PR #456 (mentioned in "today")

I also found these from your recent activity (not explicitly mentioned):
- CONSOLE-5678 (assigned to you, In Progress)
- PR #789 (your open PR from 2 days ago)

Which items would you like to include in the standup? (Select all that apply, or say "none" to skip links)
```

Wait for user to confirm which items to include. They might:
- Select specific items: "Include CONSOLE-1234 and PR #456"
- Include all: "Include all" or "all of them"
- Include only detected: "Only the ones I mentioned"
- Include none: "None" or "skip links"

### Step 6: Fetch Data for Confirmed Items

For each confirmed item, fetch details in parallel:

**For GitHub PRs** (use GitHub MCP tools):
- PR title and URL
- Use `mcp__github__pull_request_read` with method "get"

**For Jira tickets** (prefer Jira CLI, fallback to curl):
- Try `jira view {ticketId}` first (if jira CLI is available)
- Fallback to curl if CLI not available:
  - Endpoint: `GET /rest/api/2/issue/{ticketId}?fields=summary`
  - Authentication: Basic auth with JIRA_EMAIL and JIRA_API_TOKEN
- Extract ticket summary and build URL: `${JIRA_URL}/browse/{ticketId}`

**Error Handling:** If an API call fails, record the error but include the item with just the ID/number (no title).

### Step 7: Format Slack Message

Build a Slack message using **Block Kit format** with this structure:

**1. Header block**
- Plain text: "📊 Daily Standup – [USERNAME]"

**2. Context block**
- Date in format: "Monday, April 27, 2026"

**3. Yesterday section**
- Rich text section with bold "Yesterday:" heading
- User's answer verbatim (preserve their exact words)

**4. Today section**
- Rich text section with bold "Today:" heading
- User's answer verbatim

**5. Blockers section**
- Rich text section with bold "Blockers:" heading
- User's answer verbatim, or "None" if they said no/none/nothing

**6. Divider** (if links exist)

**7. Links section** (only if user confirmed at least one item)
- Rich text section with bold "Links:" heading
- For Jira tickets: `<ticket_url|CONSOLE-1234>` - ticket summary
- For GitHub PRs: `<pr_url|#456>` - PR title
- If fetching title failed: `<url|ID>` - ⚠️ Could not fetch details

**Example Block Kit JSON structure:**
```json
{
  "blocks": [
    {
      "type": "header",
      "text": {
        "type": "plain_text",
        "text": "📊 Daily Standup – Jon Jackson"
      }
    },
    {
      "type": "context",
      "elements": [{
        "type": "mrkdwn",
        "text": "Monday, April 27, 2026"
      }]
    },
    {
      "type": "section",
      "text": {
        "type": "mrkdwn",
        "text": "*Yesterday:*\n[user's answer]"
      }
    },
    {
      "type": "section",
      "text": {
        "type": "mrkdwn",
        "text": "*Today:*\n[user's answer]"
      }
    },
    {
      "type": "section",
      "text": {
        "type": "mrkdwn",
        "text": "*Blockers:*\n[user's answer or 'None']"
      }
    },
    {
      "type": "divider"
    },
    {
      "type": "section",
      "text": {
        "type": "mrkdwn",
        "text": "*Links:*\n• <https://redhat.atlassian.net/browse/CONSOLE-1234|CONSOLE-1234> - ticket summary\n• <https://github.com/org/repo/pull/456|#456> - PR title"
      }
    }
  ]
}
```

**Formatting rules:**
- Username from SLACK_USERNAME env var
- Date in long format (e.g., "Monday, April 27, 2026")
- User's answers verbatim (preserve their exact words)
- If blockers answer was "none"/"no", show "None" instead
- Links section and divider only if user confirmed at least one item
- Use markdown link format: `<url|text>`

### Step 8: Show Preview

**CRITICAL: Never post without showing preview and getting confirmation.**

Display the formatted message exactly as it will appear in Slack. Show it in a readable text format that represents the Block Kit structure:

```
Here's what I'll post to Slack:

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📊 Daily Standup – Jon Jackson
Monday, April 27, 2026

Yesterday:
Worked on CONSOLE-1234 to add the dashboard widget

Today:
Opening PR for the widget, starting CONSOLE-5678

Blockers:
None

───────────────────────────────────────────

Links:
• CONSOLE-1234 - Create async scrum helper
• #456 - Fix navbar alignment issue
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Post this to Slack? (yes/no/edit)
```

**User responses:**
- **yes**: Proceed to Step 9 (POST to Slack)
- **no/cancel**: Exit, confirm "Cancelled. Your status was NOT posted to Slack." and show the message text so they can copy it manually
- **edit**: Let them modify any part (yesterday/today/blockers text, which links to include), re-show preview, ask again

### Step 9: POST to Slack

POST the Block Kit message to `SLACK_WEBHOOK_URL`:

```bash
curl -X POST "$SLACK_WEBHOOK_URL" \
  -H "Content-Type: application/json" \
  -d '{
    "blocks": [
      {
        "type": "header",
        "text": {
          "type": "plain_text",
          "text": "📊 Daily Standup – [USERNAME]"
        }
      },
      {
        "type": "context",
        "elements": [{
          "type": "mrkdwn",
          "text": "[DATE]"
        }]
      },
      ... (rest of blocks)
    ]
  }'
```

**After posting:**
- Check response status
- Success (200): "✅ Posted to Slack successfully!"
- Failure: "❌ Failed to post to Slack: [error]. Here's your message in plain text to copy and post manually:\n\n[formatted text version]"

**Never claim success if the POST failed.** Always check the actual HTTP response.

**On failure fallback:** If posting fails, show the user a plain text version of the message they can copy and paste manually to Slack.

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Asking one combined question | Ask THREE separate questions in order |
| Using plain text instead of Block Kit | Use Block Kit format as shown in Step 7 |
| Auto-including inferred items | ALWAYS ask user to confirm which items to include |
| Posting without preview | ALWAYS show formatted message before posting |
| No user confirmation | ALWAYS wait for explicit "yes" before posting |
| Auto-detecting blockers from PR/ticket state | Only use what user says in blocker answer |
| Including all found items | Only include items user explicitly confirms |
| Hiding the message on failure | Show plain text fallback so user can post manually |

## Error Handling Principles

1. **Continue on partial failure** - If one Jira ticket fails to fetch, include it with just the ID
2. **Warn in preview** - Show user what data is missing (e.g., "⚠️ Could not fetch details")
3. **Let user decide** - User approves posting degraded data, not you
4. **Fail fast on config** - If SLACK_WEBHOOK_URL missing, don't start the flow
5. **Clear error messages** - "Jira API returned 401" not "enrichment failed"
6. **Always provide fallback** - On Slack POST failure, give user the message text to copy

## Setup Instructions

### Prerequisites

You need:
1. A Slack workspace with the Harold app configured (or incoming webhook access)
2. Your display name for Slack messages
3. GitHub personal access token
4. Jira instance with API access

### Step 1: Get Slack Webhook URL

**For Red Hat Console team using Harold:**
- Contact your team lead for the Harold webhook URL
- It should look like: `https://hooks.slack.com/services/T00000000/B00000000/XXXXXXXXXXXXXXXXXXXX`

**For other teams:**
1. Go to https://api.slack.com/messaging/webhooks
2. Click "Create New App" → "From scratch"
3. Name it "Standup Bot" and select your workspace
4. Click "Incoming Webhooks" in the sidebar
5. Toggle "Activate Incoming Webhooks" to ON
6. Click "Add New Webhook to Workspace"
7. Select the channel (e.g., `#team-standups`)
8. Copy the webhook URL

**Set environment variable:**
```bash
export SLACK_WEBHOOK_URL="https://hooks.slack.com/services/YOUR/WEBHOOK/URL"
```

### Step 2: Set Your Display Name

```bash
export SLACK_USERNAME="Jon Jackson"  # Use your preferred display name
```

### Step 3: Generate GitHub Personal Access Token

1. Go to https://github.com/settings/tokens
2. Click "Generate new token" → "Generate new token (classic)"
3. Name: "Claude Scrum Skill"
4. Scopes: Check `repo` (full control of private repositories)
5. Generate and copy the token (starts with `ghp_`)

**Important for Red Hat users:** Token lifetime must be <366 days per enterprise policy.

**Set environment variable:**
```bash
export GITHUB_TOKEN="ghp_your_token_here"
```

### Step 4: Get Jira API Credentials

1. Go to https://id.atlassian.com/manage-profile/security/api-tokens
2. Click "Create API token"
3. Label: "Claude Scrum Skill"
4. Copy the token

**Set environment variables:**
```bash
export JIRA_URL="https://your-org.atlassian.net"  # Your Jira instance URL
export JIRA_EMAIL="your-email@example.com"        # Your Jira login email
export JIRA_API_TOKEN="your_api_token_here"       # Token from step 2
```

### Step 5: Make Configuration Permanent

Add these exports to your shell configuration file (`~/.zshrc` or `~/.bashrc`):

```bash
# Scrum Skill Configuration
export SLACK_WEBHOOK_URL="https://hooks.slack.com/services/YOUR/WEBHOOK/URL"
export SLACK_USERNAME="Jon Jackson"  # Your display name
export GITHUB_TOKEN="ghp_your_token_here"
export JIRA_URL="https://your-org.atlassian.net"
export JIRA_EMAIL="your-email@example.com"
export JIRA_API_TOKEN="your_api_token_here"

# Optional overrides
export SLACK_CHANNEL="#team-standups"    # Override webhook default channel
export GITHUB_ORG="openshift"            # Filter to specific GitHub org
export JIRA_PROJECT="CONSOLE"            # Default Jira project prefix
```

Then reload your shell:
```bash
source ~/.zshrc  # or source ~/.bashrc
```

### Step 6: Verify Configuration

Run this command to check all required variables are set:

```bash
echo "SLACK_WEBHOOK_URL: ${SLACK_WEBHOOK_URL:+SET}"
echo "SLACK_USERNAME: ${SLACK_USERNAME:+SET}"
echo "GITHUB_TOKEN: ${GITHUB_TOKEN:+SET}"
echo "JIRA_URL: ${JIRA_URL:+SET}"
echo "JIRA_EMAIL: ${JIRA_EMAIL:+SET}"
echo "JIRA_API_TOKEN: ${JIRA_API_TOKEN:+SET}"
```

All should show "SET". If any show blank, the variable is missing.

## Troubleshooting

### "Missing required configuration" error

**Cause:** One or more environment variables not set.

**Fix:** Run the verification command in Step 6 above to see which variables are missing, then set them.

### "GitHub API returned 403" error

**Cause:** Token expired or lacks `repo` scope.

**Fix:** Generate a new token with correct scopes (Step 3 above).

### "Jira API returned 401" error

**Cause:** Wrong email, API token, or Jira URL.

**Fix:** Verify credentials. Ensure `JIRA_URL` matches your instance exactly.

### "Slack webhook error: 404"

**Cause:** Webhook URL is incorrect or webhook was deleted.

**Fix:** Regenerate webhook (Step 1 above) and update `SLACK_WEBHOOK_URL`.

### No items detected and inference fails

**Cause:** No Jira/GitHub references in answers, and no recent activity found.

**Fix:** This is normal if you're just starting work or working on something not tracked. You can still post the standup with just your text answers (no links section).

### Slack post fails

**Cause:** Network issue, webhook expired, or API error.

**Fix:** Claude will show you the error and provide the formatted message text. Copy it and post manually to Slack, then investigate the webhook/network issue.

## Security Notes

- **Tokens are secrets**: Never commit env vars to git or share webhook URLs
- **Token scope**: GitHub token only needs `repo` scope, nothing more
- **Jira token**: Can be revoked anytime at https://id.atlassian.com/manage-profile/security/api-tokens
- **Slack webhook**: Can be regenerated if leaked (invalidates old URL)

## Real-World Impact

**Before this skill:** Manual copy-paste standups, inconsistent format, missing links, interrupts for clarification.

**After this skill:** Structured 3-question workflow, auto-enriched links only for confirmed items, consistent format, async-friendly for team visibility.
