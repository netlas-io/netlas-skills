# Netlas Agent Skill

This skill helps your AI assistant use [Netlas](https://netlas.io/) to:

- Write search queries
- Map your organization’s attack surface
- Run private scans
- Analyze and compare scan reports

The skill follows the [Agent Skills specification](https://agentskills.io/specification).

## Use Skills over MCP

If your client supports **Skills over MCP**, just add the [Netlas Docs MCP server](https://docs.netlas.io/knowledge-base/mcp-server/) (`https://docs.netlas.io/mcp`) to your client. No separate skill installation is required.

Several clients support Skills over MCP, including:

- [Claude Code](https://code.claude.com/docs/en/skills#skills-from-mcp-servers) v2.1.331 or later (v2.1.347 or later for claude.ai connectors).
- [OpenCode](https://opencode.ai/docs/skills#mcp-skills).
- [VS Code with GitHub Copilot](https://code.visualstudio.com/docs/copilot/customization/agent-skills#_use-skills-from-an-mcp-server) (experimental). Use the Copilot harness and enable `chat.agentHost.mcpSkills.enabled`.

## Install with npx skills

You’ll need [Node.js](https://nodejs.org/) 22.20.0 or later with `npx` and a [supported agent](https://github.com/vercel-labs/skills/blob/main/docs/agents.md). Choose either a local or a global installation.

### Local installation (one project)

Run this command from the root of the project where you want to use Netlas:

```sh
npx skills add netlas-io/netlas-skills
```

Select your agent and choose **Project** if prompted. The CLI records the installation in `skills-lock.json` in the project root. To share the setup, commit that file. Teammates can then run `npx skills install` after cloning the project.

### Global installation (all your projects)

To install the skill for your user account, run this command from any directory:

```sh
npx skills add netlas-io/netlas-skills -g
```

The CLI stores the global lock file at `~/.agents/.skill-lock.json`. This leaves your project directories untouched.

### Verify and update

Look for `netlas` in the list of installed skills.

| Scope | List installed skills | Update the Netlas skill |
|---|---|---|
| Project | `npx skills list` | `npx skills update netlas -p` |
| Global | `npx skills list -g` | `npx skills update netlas -g` |

## Using the skill

Try one of these prompts:

> “What’s the difference between Search Coins and Scan Coins?”
>
> “Create an inventory of all internet-facing assets associated with my company.”
>
> “Scan my company’s infrastructure with Netlas and report the risks.”

Depending on the task, you may need to set up these tools separately:

- **[Netlas CLI](https://docs.netlas.io/api-reference/#section/Environment)** for live data, exports, and account operations. Configure your API key locally. Never paste it into chat.
- **[Netlas Docs MCP](https://docs.netlas.io/knowledge-base/mcp-server/)** for product documentation, field definitions, and API details. If the server is unavailable, the agent can use the [official web documentation](https://docs.netlas.io/).

See the [Netlas Agent Skill guide](https://docs.netlas.io/knowledge-base/agent-skills/) for an overview of supported workflows.

## AI safety guardrails

Some AI models **may decline requests** to map an attack surface or scan a real target, even for assets you own. This is due to dual-use prevention restrictions embedded in the models. Restrictions vary by model. The Netlas skill cannot override them.

> [!WARNING]
> Before sharing infrastructure details with a hosted model marketed as “uncensored,” verify that the provider permits your intended use and that its data retention policy meets your organization’s requirements.
