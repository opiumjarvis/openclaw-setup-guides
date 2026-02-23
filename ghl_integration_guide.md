# GoHighLevel Integration Guide

This guide walks you through connecting OpenClaw to GoHighLevel (GHL) for CRM automation, contact management, and workflow triggers.

## Overview

Integrating OpenClaw with GoHighLevel allows you to:
- Create and update contacts automatically
- Trigger workflows based on user interactions
- Manage pipelines and deals
- Send SMS and email campaigns
- Track customer interactions

## Prerequisites

Before starting, you'll need:

1. **GoHighLevel Account** - A paid GoHighLevel subscription (Agency or higher recommended)
2. **GoHighLevel API Key** - Found in your GHL dashboard
3. **Location ID** - Your agency/location ID from GHL
4. **OpenClaw Gateway** - Running and accessible

## Step-by-Step Setup

### Step 1: Get Your GoHighLevel API Credentials

1. Log in to your GoHighLevel dashboard
2. Navigate to **Settings** → **Integrations** → **API Keys**
3. Click **"Create API Key"**
4. Name your key (e.g., "OpenClaw Integration")
5. Copy and save the API key securely (it won't be shown again)
6. Note your **Location ID** from **Settings** → **General** → **Location ID**

### Step 2: Configure OpenClaw

Create a configuration file for the GoHighLevel integration:

```json
{
  "integrations": {
    "gohighlevel": {
      "enabled": true,
      "apiKey": "your_ghl_api_key_here",
      "locationId": "your_location_id_here",
      "webhookUrl": "https://your-openclaw-url.com/webhooks/ghl",
      "webhookEvents": [
        "contact.create",
        "contact.update",
        "opportunity.create",
        "task.complete"
      ]
    }
  }
}
```

Save this as `~/.openclaw/config/ghl.json` or merge into your main config.

### Step 3: Test the Connection

Use OpenClaw's CLI to verify the connection:

```bash
openclaw gateway exec -- curl -X GET "https://api.gohighlevel.com/v1/contacts/empty" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

You should receive a valid JSON response.

### Step 4: Set Up Webhooks (Optional)

For real-time event handling:

1. In GoHighLevel: **Settings** → **Webhooks**
2. Click **"Add Webhook"**
3. Enter your OpenClaw webhook URL
4. Select events to subscribe to
5. Save the webhook

## Example Configurations

### Contact Creation Trigger

```json
{
  "trigger": {
    "type": "ghl_contact_created",
    "locationId": "your_location_id"
  },
  "action": {
    "type": "send_notification",
    "channel": "slack",
    "message": "New contact created: {{contact.name}}"
  }
}
```

### Opportunity Pipeline Update

```json
{
  "trigger": {
    "type": "ghl_opportunity_updated",
    "locationId": "your_location_id",
    "pipelineId": "your_pipeline_id"
  },
  "action": {
    "type": "send_email",
    "to": "sales@yourcompany.com",
    "subject": "Opportunity Updated: {{opportunity.name}}",
    "body": "Status changed to {{opportunity.status}}"
  }
}
```

### Create Contact from Form

```json
{
  "action": {
    "type": "ghl_create_contact",
    "firstName": "{{form.first_name}}",
    "lastName": "{{form.last_name}}",
    "email": "{{form.email}}",
    "phone": "{{form.phone}}",
    "locationId": "your_location_id"
  }
}
```

## Troubleshooting

### "Invalid API Key" Error
- Verify your API key is correct and not expired
- Regenerate a new API key in GoHighLevel
- Check that your GHL account has API access enabled

### "Location Not Found" Error
- Double-check your Location ID
- Ensure you have access to that location
- Agency accounts need to specify sub-location IDs

### Webhooks Not Triggering
- Verify the webhook URL is publicly accessible
- Check that webhook events are properly configured
- Review GoHighLevel's webhook logs for delivery failures

### Rate Limiting
- GoHighLevel has API rate limits (typically 100 requests/minute)
- Implement retry logic for failed requests
- Consider batching bulk operations

### Authentication Issues
- Ensure API key has required permissions
- Some endpoints require Agency-level access
- Verify your subscription includes API access

## API Endpoints Reference

| Endpoint | Description |
|----------|-------------|
| `GET /v1/contacts` | List contacts |
| `POST /v1/contacts` | Create contact |
| `GET /v1/contacts/{id}` | Get contact details |
| `PUT /v1/contacts/{id}` | Update contact |
| `GET /v1/pipelines` | List pipelines |
| `POST /v1/opportunities` | Create opportunity |
| `GET /v1/locations` | List locations |

## Security Notes

- Never commit API keys to version control
- Use environment variables for sensitive credentials
- Rotate API keys periodically
- Restrict API key permissions to minimum required
