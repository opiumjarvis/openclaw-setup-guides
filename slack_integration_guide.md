# Slack Integration Guide

This guide walks you through connecting OpenClaw to Slack for notifications, messaging, and channel management.

## Overview

Integrating OpenClaw with Slack enables you to:
- Send notifications to channels or users
- Create and manage Slack channels
- Send direct messages to users
- Respond to Slack commands
- Create interactive bot workflows

## Prerequisites

Before starting, you'll need:

1. **Slack Workspace** - A Slack workspace where you have admin/owner access
2. **Slack App** - A Slack app created in your Slack workspace
3. **OpenClaw Gateway** - Running and accessible
4. **Bot Token** - From your Slack app (starts with `xoxb-`)

## Step-by-Step Setup

### Step 1: Create a Slack App

1. Go to [api.slack.com/apps](https://api.slack.com/apps)
2. Click **"Create New App"**
3. Choose **"From scratch"**
4. Enter your app name (e.g., "OpenClaw Bot")
5. Select your workspace
6. Click **"Create App"**

### Step 2: Configure Bot Permissions

1. In your Slack app, go to **OAuth & Permissions**
2. Scroll to **Scopes** → **Bot Token Scopes**
3. Add the following required scopes:

```
chat:write           - Send messages to channels
chat:write.public   - Send messages to public channels
channels:read        - List channels
channels:manage      - Create and manage channels
groups:read          - List private channels
groups:write         - Manage private channels
users:read           - Look up users
users:read.email     - Read user email addresses
incoming-webhook    - Receive webhooks
```

4. Click **"Save Changes"**

### Step 3: Install the App to Your Workspace

1. Scroll to the top of **OAuth & Permissions**
2. Click **"Install to Workspace"**
3. Review the permissions requested
4. Click **"Allow"**
5. Copy the **Bot User OAuth Token** (starts with `xoxb-`)

### Step 4: Configure OpenClaw

Create a configuration file:

```json
{
  "integrations": {
    "slack": {
      "enabled": true,
      "botToken": "xoxb-your-bot-token-here",
      "defaultChannel": "C0123456789",
      "signingSecret": "your_signing_secret_here",
      "appId": "A0123456789",
      "teamId": "T0123456789"
    }
  }
}
```

Save this as `~/.openclaw/config/slack.json` or merge into your main config.

### Step 5: Enable Event Subscriptions (Optional)

For real-time Slack events:

1. In Slack app: Go to **Event Subscriptions**
2. Toggle **"Enable Events"** to ON
3. Enter your webhook URL: `https://your-openclaw-url.com/webhooks/slack`
4. Add subscription events:

```
message.channels    - Messages in public channels
message.groups      - Messages in private channels
message.im          - Messages in DMs
reaction_added      - Reactions to messages
```

5. Click **"Save Changes"**

### Step 6: Verify the Connection

Test sending a message:

```bash
openclaw gateway exec -- curl -X POST "https://slack.com/api/chat.postMessage" \
  -H "Authorization: Bearer xoxb-your-token" \
  -H "Content-Type: application/json" \
  -d '{"channel": "C0123456789", "text": "OpenClaw connected successfully!"}'
```

## Example Configurations

### Send Notification to Channel

```json
{
  "action": {
    "type": "slack_send_message",
    "channel": "C0123456789",
    "text": "New lead received: {{lead.name}}",
    "username": "OpenClaw",
    "iconEmoji": ":robot_face:"
  }
}
```

### Send Direct Message to User

```json
{
  "action": {
    "type": "slack_send_dm",
    "userEmail": "user@example.com",
    "text": "Hello! Here's your daily summary.",
    "attachments": [
      {
        "color": "#36a64f",
        "title": "Today's Stats",
        "text": "50 new leads, 10 conversions"
      }
    ]
  }
}
```

### Create a Channel

```json
{
  "action": {
    "type": "slack_create_channel",
    "name": "project-{{project_id}}",
    "isPrivate": false,
    "topic": "Project collaboration channel"
  }
}
```

### Interactive Button Response

```json
{
  "action": {
    "type": "slack_update_message",
    "channel": "C0123456789",
    "ts": "1234567890.123456",
    "text": "Request processed!",
    "attachments": []
  }
}
```

### Slash Command Handler

```json
{
  "trigger": {
    "type": "slack_command",
    "command": "/openclaw"
  },
  "action": {
    "type": "slack_respond",
    "responseType": "ephemeral",
    "text": "OpenClaw is running! Use /openclaw help for commands."
  }
}
```

## Troubleshooting

### "invalid_auth" or "not_authed" Error
- Verify your Bot Token is correct and starts with `xoxb-`
- Ensure the app is installed to the workspace
- Check that the token hasn't been revoked

### "channel_not_found" Error
- Use the channel ID (starts with `C`) not the channel name
- Bot must be a member of the channel to post there
- For private channels, add bot to the channel first

### "missing_scope" Error
- Go back to **OAuth & Permissions**
- Add the required scope for your operation
- Reinstall the app to apply new scopes

### "account_inactive" Error
- The bot token has been revoked
- Reinstall the app to generate a new token

### Messages Not Delivering
- Check bot has been added to the target channel
- Verify channel ID format is correct
- Look for `ok: false` in the response for error details

### Event Subscriptions Not Working
- Verify your webhook URL is accessible (HTTPS required)
- Check the signing secret matches exactly
- Use a tool like ngrok for local development

### Rate Limiting
- Slack limits message sending to ~1 message per second per channel
- Implement retry with exponential backoff
- Use `chat.postMessage` batch endpoints for bulk sends

## Security Notes

- Never commit bot tokens to version control
- Use environment variables: `SLACK_BOT_TOKEN`
- Rotate tokens periodically
- Use the signing secret to verify webhook requests
- Restrict scopes to minimum required

## Available Actions

| Action | Description |
|--------|-------------|
| `slack_send_message` | Send message to channel |
| `slack_send_dm` | Send direct message to user |
| `slack_create_channel` | Create a new channel |
| `slack_invite_user` | Invite user to channel |
| `slack_respond` | Respond to slash command |
| `slack_update_message` | Update existing message |
| `slack_add_reaction` | Add reaction to message |

## Common Channel IDs

- Public channels: `C0123456789`
- Private channels: `G0123456789`
- Direct messages: `D0123456789`
- Group messages: `G0123456789`
