# Getting Started with Claude Code Slack Bot

The Claude Code Slack Bot brings AI-powered coding assistance directly to your Slack workspace, enabling seamless collaboration and productivity enhancement for development teams.

## Overview

**Service URL**: https://app.osaas.io/browse/mpociot-claude-code-slack-bot  
**GitHub Repository**: https://github.com/eyevinn-osaas/claude-code-slack-bot

### Key Features
- AI-driven coding assistance in Slack
- Thread-based conversations with context maintenance
- Streaming responses for real-time interaction
- Markdown formatting support
- Working directory management
- Open-source with no vendor lock-in

## Prerequisites

Before setting up the Claude Code Slack Bot, ensure you have:

- Node.js 18+ installed
- A Slack workspace with admin permissions
- An Anthropic API key for Claude access
- (Optional) GitHub token for repository integration

## Step-by-Step Setup Instructions

### Step 1: Create a Slack App

#### Method 1: Using App Manifest (Recommended)

1. Visit [api.slack.com/apps](https://api.slack.com/apps)
2. Click **"Create New App"**
3. Select **"From an app manifest"**
4. Choose your workspace
5. Clone the repository to get the manifest file:
   ```bash
   git clone https://github.com/eyevinn-osaas/claude-code-slack-bot
   cd claude-code-slack-bot
   ```
6. Copy the contents from `slack-app-manifest.json` or `slack-app-manifest.yaml`
7. Paste the manifest content and create the app

#### Method 2: Manual Setup

If you prefer manual setup, create a new Slack app and configure:
- Bot token scopes
- Event subscriptions
- Socket mode
- App-level tokens

### Step 2: Configure Slack App Permissions

1. **Install the app to your workspace**:
   - Go to "Install App" in your app settings
   - Click "Install to Workspace"
   - Authorize the required permissions

2. **Copy the Bot User OAuth Token**:
   - Navigate to "OAuth & Permissions"
   - Copy the "Bot User OAuth Token" (starts with `xoxb-`)

3. **Generate App-Level Token**:
   - Go to "Basic Information" → "App-Level Tokens"
   - Click "Generate Token and Scopes"
   - Add `connections:write` scope
   - Copy the generated token (starts with `xapp-`)

4. **Get Signing Secret**:
   - In "Basic Information" section
   - Copy the "Signing Secret"

### Step 3: Create GitHub Token (Optional)

For GitHub integration capabilities:

1. Go to [GitHub Settings → Developer settings → Personal access tokens](https://github.com/settings/tokens)
2. Click "Generate new token (classic)"
3. Select appropriate scopes based on your needs:
   - `repo` - for private repository access
   - `public_repo` - for public repository access
   - `read:org` - for organization access
4. Generate and copy the token

### Step 4: Deploy via OSaaS

1. **Access the service**:
   - Visit https://app.osaas.io/browse/mpociot-claude-code-slack-bot
   - Click on the service to deploy

2. **Configure environment variables**:
   - **Name**: Give your instance a descriptive name
   - **Slack Bot Token**: Your `xoxb-` token
   - **Slack App Token**: Your `xapp-` token  
   - **Slack Signing Secret**: From your app's Basic Information
   - **Anthropic API Key**: Your Claude API key
   - **GitHub Token**: (Optional) Your GitHub personal access token

3. **Deploy the service**:
   - Review your configuration
   - Click deploy
   - Wait for the service to start

### Step 5: Test Your Bot

1. **Invite the bot to a channel**:
   ```
   /invite @your-bot-name
   ```

2. **Test direct messaging**:
   - Send a direct message to the bot
   - Try asking for coding help or explanations

3. **Test in threads**:
   - Start a conversation in a thread
   - Verify context is maintained across messages

## Usage Examples

### Basic Coding Help
```
@claude-code-bot Can you help me write a Python function to reverse a string?
```

### Code Review
```
@claude-code-bot Please review this JavaScript code:
```javascript
function calculateTotal(items) {
    let total = 0;
    for (let i = 0; i < items.length; i++) {
        total += items[i].price;
    }
    return total;
}
```

### Debugging Assistance
```
@claude-code-bot I'm getting a "Cannot read property 'length' of undefined" error. Here's my code...
```

## Troubleshooting

### Common Issues

**Bot not responding:**
- Verify all tokens are correctly configured
- Check that the bot is invited to the channel
- Ensure the service is running in OSaaS dashboard

**Permission errors:**
- Verify bot has necessary scopes in Slack app settings
- Ensure app is installed to workspace

**Authentication issues:**
- Double-check all API keys and tokens
- Verify GitHub token has appropriate scopes if using GitHub features

### Support

- **GitHub Issues**: Report bugs at https://github.com/eyevinn-osaas/claude-code-slack-bot/issues
- **OSaaS Support**: Contact support through the OSaaS platform
- **Community**: Join discussions in relevant Slack communities

## Pricing

The service offers transparent pricing starting around €200 for subscription access. Check the OSaaS platform for current pricing details and available plans.

## Security Considerations

- Store all tokens and API keys securely
- Regularly rotate access tokens
- Monitor bot usage and access logs
- Restrict bot permissions to necessary channels only
- Review code shared with the bot for sensitive information

## Next Steps

Once your Claude Code Slack Bot is running:

1. Train your team on how to interact with the bot effectively
2. Set up dedicated channels for coding discussions
3. Explore advanced features like GitHub integration
4. Monitor usage and optimize configurations
5. Consider integrating with your existing development workflows

The Claude Code Slack Bot transforms your development process by bringing powerful AI assistance directly into your team's communication hub.