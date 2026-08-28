# Run Claude Code for Free with $150 in AgentRouter Credits

Learn how to set up Anthropic's official CLI coding assistant, **Claude Code**, using **AgentRouter** and get **$150 in free API credits** to start building without paying for an Anthropic API key.

![Claude Code with AgentRouter](https://dev-to-uploads.s3.us-east-2.amazonaws.com/uploads/articles/v4fie66li8tccoq368e0.png)

## What is Claude Code?

Claude Code is Anthropic's official command-line AI coding assistant. It can:

* Understand your entire codebase
* Refactor and generate code
* Run terminal commands
* Execute tests
* Help debug and explain complex projects

Normally, you'll need a paid Anthropic API key to use Claude Code. However, by connecting it through **AgentRouter**, you can use Claude with free developer credits instead.

---

## About AgentRouter

AgentRouter is a non-profit AI gateway that allows developers to connect AI applications to multiple model providers through a single endpoint. After signing up, eligible users receive **$150 in free API credits**, which can be used with Claude Code.

---

## Referral Disclosure

This guide contains a referral link.

When you register through it:

* **You receive:** **$150** in free API credits.
* **I receive:** **$25** in referral credits.

To qualify for the promotion, you must sign up with a **GitHub account that is at least three years old and has activity**.

👉 **Register here to claim your $150 in free credits:** [https://agentrouter.org/register?aff=HKmN](https://agentrouter.org/register?aff=HKmN)

**No credit card required.**

---

# Step 1: Install Claude Code

Make sure you have **Node.js 18 or later** installed.

Then install Claude Code globally:

```bash
npm install -g @anthropic-ai/claude-code@latest
```

Verify the installation:

```bash
claude --version
```

If a version number is displayed, you're ready to continue.

---

# Step 2: Configure Claude Code

Rather than setting environment variables every time you open a terminal, configure Claude Code using its global settings file. Claude automatically reloads changes, so you can switch API keys or endpoints without restarting your session.

## Windows

Open the settings file with Notepad:

```cmd
notepad %USERPROFILE%\.claude\settings.json
```

## macOS/Linux

Open it using Nano:

```bash
nano ~/.claude/settings.json
```

Replace the file contents with:

```json
{
  "autoUpdatesChannel": "latest",
  "theme": "light",
  "model": "opus",
  "env": {
    "ANTHROPIC_BASE_URL": "https://agentrouter.org",
    "ANTHROPIC_AUTH_TOKEN": "your_agent_router_api_key",
    "ANTHROPIC_API_KEY": "",
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "claude-opus-4-8",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "claude-opus-4-8",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "claude-opus-4-8",
    "CLAUDE_CODE_SUBAGENT_MODEL": "claude-opus-4-8"
  }
}
```

Replace:

```
your_agent_router_api_key
```

with the API key generated from your AgentRouter dashboard.

> **Note:** These settings route all Claude Code requests—including reasoning, sub-agents, and lightweight tasks—through AgentRouter using the `claude-opus-4-8` model.

Save the file before proceeding.

---

# Step 3: Verify Your Setup

Open your terminal and navigate to your project folder.

Launch Claude Code:

```bash
claude
```

Once Claude starts, run:

```text
/status
```

Confirm that:

* **Anthropic Base URL** is `https://agentrouter.org`
* **Model** is `claude-opus-4-8` (Opus)

Press **Esc** to exit the status screen.

You're now ready to use Claude Code with your available AgentRouter credits.

---

# Troubleshooting

### Authentication or "Model Not Found" errors

If you've previously signed into Claude Code using an official Anthropic account, an old session may still be cached.

Run:

```text
/logout
```

Then close your terminal, reopen it, and start Claude Code again.

### Check your remaining credits

You can monitor your API usage and remaining balance from your AgentRouter dashboard.

---

## That's It

After completing these steps, Claude Code will use AgentRouter as its backend, allowing you to develop with Claude using your available promotional credits instead of a direct Anthropic API subscription.
