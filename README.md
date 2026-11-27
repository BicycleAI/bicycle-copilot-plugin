# Bicycle AI for GitHub Copilot

Explore metrics and query data with your Bicycle account. The plugin includes the
`bicycle-explore` and `bicycle-query` skills and connects to `https://app.bicycle.ai/mcp`.

## Install in GitHub Copilot CLI

```sh
copilot plugin marketplace add BicycleAI/bicycle-copilot-plugin
copilot plugin install bicycle-ai@bicycle-ai
```

Start a new Copilot session, open `/mcp`, select `bicycle-ai` and complete
Bicycle sign-in and consent. Choose an account with an onboarded domain.
For example, ask “Which metrics can I query?” or “Show revenue by region last month.”

## Connect from VS Code

To use the connector alone, run **MCP: Add Server** from the Command Palette,
choose **HTTP**, and enter `https://app.bicycle.ai/mcp`. Start the server and
follow the Bicycle sign-in prompt. Your Bicycle account controls data access.

[Documentation](https://docs.bicycle.ai/) · [Privacy](https://bicycle.ai/legal-privacy)
