# Jimbo

Your Jimbo to-do list, in your agent: see what's on your plate, take on to-dos, capture follow-ups and report back, asking before your plans change.

[Jimbo](https://jimbotasks.com) is the calm to-do list for people with a lot on. This plugin connects your AI agent to it, so the agent knows what's on your plate and what's already done, takes on the to-dos you hand it, and reports back in the list you already use.

## What you get

- **Your list, for your agent.** Jimbo's own server (`https://jimbotasks.com/mcp`) gives your agent your to-dos, projects and lists, to read and keep up to date. It follows Jimbo's rules: it asks before it changes your plans, and putting something off, cancelling it or handing it on always waits for your yes.
- **Shortcuts:**
  - `/jimbo-capture`: Capture to-dos
  - `/jimbo-today`: What's on my plate
  - `/jimbo-work-on`: Work on a Jimbo to-do

Try asking: "What's on my plate today?", "Pick up the next Jimbo to-do for this repo", "Add the follow-ups from this work to Jimbo".

## Install

### Claude

**Claude Code**, in a terminal:

```bash
claude plugin marketplace add jimbotasks/jimbo-plugin
```

```bash
claude plugin install jimbo@jimbo
```

Or in Claude Code: `/plugin marketplace add jimbotasks/jimbo-plugin`, then `/plugin install jimbo@jimbo`. The shortcuts are `/jimbo:<name>` there.

**Claude on the web, desktop and mobile:** in Settings › Connectors, add a custom connector with the address `https://jimbotasks.com/mcp`.

### ChatGPT and Codex

Once Jimbo is in OpenAI's plugin directory, add it from the Plugins tab in ChatGPT, or with `/plugins` in Codex. Until then, add Jimbo's address, `https://jimbotasks.com/mcp`, as a connector or MCP server in their settings.

### Cursor

Once Jimbo is in Cursor's Marketplace, add it from there. Until then, add it to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "jimbo": {
      "url": "https://jimbotasks.com/mcp"
    }
  }
}
```

### Antigravity

In a terminal:

```bash
agy plugin install https://github.com/jimbotasks/jimbo-plugin
```

Or in Antigravity's chat: `/plugin install https://github.com/jimbotasks/jimbo-plugin`. When it first connects to Jimbo (as `jimbo_tasks`), choose **Authenticate**, sign in on the Jimbo page that opens and allow it, then paste the code you're given back into Antigravity and choose **Submit**.

The first time your agent uses Jimbo, it opens a Jimbo page in your browser. Sign in, or make an account, and allow it. Your agent never sees your password. Every agent you've allowed is listed in Jimbo, in Settings › Agents, where you can disconnect any of them.

## What it runs and sends

Nothing runs on your computer: the plugin is the address of Jimbo's server, a few written shortcuts and an icon. When you ask your agent about your list, it calls Jimbo's server with your sign-in and gets back what it asked for, such as your to-dos for today, or it sends what it's changing, such as a to-do to add. The shortcuts may have your agent read this repository's git remote, to find the Jimbo project that matches it. Jimbo's [privacy policy](https://jimbotasks.com/privacy) says what Jimbo keeps.

## Help

[jimbotasks.com/support](https://jimbotasks.com/support)

This repository is published from Jimbo's own source, so changes made here directly would be overwritten. To report a problem or suggest something, open an issue.
