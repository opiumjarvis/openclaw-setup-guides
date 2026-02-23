# Gmail API Setup Guide

This guide walks you through setting up Gmail API for sending emails directly from OpenClaw.

## Overview

Setting up Gmail API enables OpenClaw to:
- Send emails programmatically
- Send HTML-formatted emails
- Send emails with attachments
- Manage email drafts
- Read and process incoming emails

## Prerequisites

Before starting, you'll need:

1. **Google Account** - A Google account to access Google Cloud Console
2. **Google Cloud Project** - A project to host your credentials
3. **OpenClaw Gateway** - Running and accessible
4. **2-Factor Authentication** - Required for Gmail security

## Step-by-Step Setup

### Step 1: Create Google Cloud Project

1. Go to [console.cloud.google.com](https://console.cloud.google.com)
2. Click **"Select a project"** → **"New Project"**
3. Name your project (e.g., "OpenClaw Email")
4. Click **"Create"**
5. Wait for the project to be created

### Step 2: Enable Gmail API

1. In Google Cloud Console, go to **APIs & Services** → **Library**
2. Search for **"Gmail API"**
3. Click on **Gmail API**
4. Click **"Enable"**

### Step 3: Configure OAuth Consent Screen

1. Go to **APIs & Services** → **OAuth consent screen**
2. Choose **"External"** (for sending from your account)
3. Fill in the required fields:
   - **App name**: OpenClaw Email
   - **User support email**: Your email
   - **Developer contact information**: Your email
4. Click **"Save and Continue"**
5. Skip scopes for now (or add `.../auth/gmail.send`)
6. Click **"Save and Continue"**
7. Click **"Publish App"** (or add your email as a test user)

### Step 4: Create Credentials

1. Go to **APIs & Services** → **Credentials**
2. Click **"Create Credentials"** → **"OAuth client ID"**
3. Choose **"Desktop app"** as the application type
4. Name it (e.g., "OpenClaw Desktop Client")
5. Click **"Create"**
6. Download the JSON file (click **"Download JSON"**)
7. Save it as `~/.openclaw/credentials/gmail.json`

### Step 5: First-Time Authentication

The first time you send an email, you'll need to authenticate:

```bash
# This will open a browser window for OAuth consent
openclaw integrations gmail auth
```

Or manually:

```bash
# Install required packages first
pip install google-auth google-auth-oauthlib google-api-python-client

# Run the auth script
python3 ~/openclaw-scripts/gmail-auth.py
```

This will:
1. Open a browser window
2. Ask you to sign in to your Google account
3. Request permission to send emails
4. Save a refresh token for future use

### Step 6: Configure OpenClaw

Create a configuration file:

```json
{
  "integrations": {
    "gmail": {
      "enabled": true,
      "credentialsPath": "~/.openclaw/credentials/gmail.json",
      "tokenPath": "~/.openclaw/credentials/gmail.token.json",
      "fromEmail": "your.email@gmail.com",
      "fromName": "OpenClaw",
      "defaultReplyTo": "your.email@gmail.com"
    }
  }
}
```

Save this as `~/.openclaw/config/gmail.json` or merge into your main config.

## Example Configurations

### Simple Text Email

```json
{
  "action": {
    "type": "gmail_send",
    "to": "recipient@example.com",
    "subject": "Hello from OpenClaw",
    "body": "This is a test email sent via OpenClaw!"
  }
}
```

### HTML Email

```json
{
  "action": {
    "type": "gmail_send",
    "to": "recipient@example.com",
    "subject": "Welcome!",
    "body": "<h1>Welcome aboard!</h1><p>Thanks for signing up.</p>",
    "bodyType": "html"
  }
}
```

### Email with Attachments

```json
{
  "action": {
    "type": "gmail_send",
    "to": "recipient@example.com",
    "subject": "Your Invoice",
    "body": "Please find your invoice attached.",
    "attachments": [
      "/path/to/invoice.pdf",
      "/path/to/receipt.pdf"
    ]
  }
}
```

### Email with CC/BCC

```json
{
  "action": {
    "type": "gmail_send",
    "to": "primary@example.com",
    "cc": "manager@example.com",
    "bcc": "archive@yourcompany.com",
    "subject": "Project Update",
    "body": "Here's the latest update on the project."
  }
}
```

### Template Email

```json
{
  "action": {
    "type": "gmail_send",
    "to": "{{lead.email}}",
    "subject": "Thanks for contacting {{company.name}}!",
    "body": "Hi {{lead.firstName}},\n\nThanks for reaching out! We'll get back to you within 24 hours.\n\nBest,\nThe {{company.name}} Team",
    "bodyType": "text"
  }
}
```

## Troubleshooting

### "invalid_credentials" Error
- Delete the token file and re-authenticate
- Make sure OAuth consent is properly configured
- Check that the Gmail API is enabled

### "insufficient Permission" Error
- Re-authenticate with full Gmail scope
- Verify the token has `gmail.send` permission
- Check OAuth consent screen status

### "daily limit exceeded"
- Google has sending limits (~500/day for personal accounts)
- Use a Google Workspace account for higher limits
- Implement rate limiting in your automation

### "SMTP Authentication Failed"
- Make sure 2-Factor Authentication is enabled on Google account
- Use App Passwords if using 2FA with older method
- Check that "Less secure app access" is NOT enabled (it's deprecated)

### Token Expiration Issues
- Refresh tokens can expire if not used for 6 months
- Implement automatic token refresh
- Store refresh token securely

### Browser Not Opening for Auth
- Use manual auth flow with `--no-launch-browser`
- Copy the URL manually and authenticate in another browser

### "Service not enabled"
- Go back to Google Cloud Console
- Verify Gmail API is enabled for your project
- Check you're using the correct project

## Using App Passwords (Alternative Method)

If you prefer not to use OAuth, you can use App Passwords:

1. Enable 2-Factor Authentication on your Google account
2. Go to **Google Account** → **Security**
3. Under "How you sign in to Google," select **"App passwords"**
4. Create a new app password for "Mail"
5. Use these credentials in your config:

```json
{
  "integrations": {
    "gmail": {
      "enabled": true,
      "method": "smtp",
      "smtp": {
        "host": "smtp.gmail.com",
        "port": 587,
        "username": "your.email@gmail.com",
        "password": "your-app-password"
      }
    }
  }
}
```

**Note:** App Passwords are less secure and being phased out. OAuth is recommended.

## Security Notes

- Never commit credentials files to version control
- Use strong file permissions: `chmod 600 ~/.openclaw/credentials/`
- Store credentials outside the workspace directory
- Rotate credentials periodically
- Use separate Google accounts for automation

## Rate Limits

| Account Type | Daily Limit |
|--------------|-------------|
| Personal Gmail | 500/day |
| Google Workspace | 2,000/day |
| Google Workspace Enterprise | 10,000/day |

## Additional Resources

- [Gmail API Documentation](https://developers.google.com/gmail/api)
- [Google Cloud Console](https://console.cloud.google.com)
- [OAuth 2.0 for Desktop Apps](https://developers.google.com/identity/oauth2/native-app)
