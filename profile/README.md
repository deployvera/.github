# DeployVera

**Push. Deploy. Done.**

DeployVera is a deploy and hosting platform built in Türkiye: send your code, we run the infrastructure. Apps, databases, domains and TLS in one place, with predictable pricing.

**We run DeployVera on DeployVera.** Our own site and services are deployed the same way our customers deploy theirs.

🌐 [deployvera.com](https://deployvera.com/?utm_source=github&utm_medium=readme&utm_campaign=open-source&utm_content=org-profile)

## Open source

We are opening the platform up in stages, under the [AGPL-3.0](https://www.gnu.org/licenses/agpl-3.0.html) licence. What is public today:

| Repository | What it is |
|---|---|
| [`engine`](https://github.com/deployvera/engine) | The deploy engine: an event-driven agent, edge sync and placement, written in Rust. AGPL-3.0. |
| [`deployvera-mcp`](https://github.com/deployvera/deployvera-mcp) | Deploy and debug DeployVera projects from Claude Code, Cursor, Codex and any MCP client. MIT. |
| [`hello-deployvera`](https://github.com/deployvera/hello-deployvera) | A tiny demo app for trying out deploys, including from AI agents. MIT. |
| [`deployvera-template-n8n`](https://github.com/deployvera/deployvera-template-n8n) | One-click template: n8n. |
| [`deployvera-template-mcp-server`](https://github.com/deployvera/deployvera-template-mcp-server) | One-click template: remote MCP server with bearer auth. |
| [`deployvera-template-whatsapp-bot`](https://github.com/deployvera/deployvera-template-whatsapp-bot) | One-click template: WhatsApp Cloud API bot. |
| [`deployvera-template-voice-webhook`](https://github.com/deployvera/deployvera-template-voice-webhook) | One-click template: Vapi voice agent tool server. |
| [`deployvera-template-openclaw`](https://github.com/deployvera/deployvera-template-openclaw) | One-click template: OpenClaw. |

Platform code is AGPL-3.0; client tooling (`deployvera-mcp`, `hello-deployvera`) is MIT. Issues and pull requests are welcome.

## Deployed on DeployVera

Running your project on DeployVera? Add the badge to your README.

[![Deployed on DeployVera](https://raw.githubusercontent.com/deployvera/.github/main/badges/deployed-on-deployvera.svg)](https://deployvera.com/?utm_source=github&utm_medium=badge&utm_campaign=deployed-on&utm_content=org-profile)

Markdown:

```md
[![Deployed on DeployVera](https://raw.githubusercontent.com/deployvera/.github/main/badges/deployed-on-deployvera.svg)](https://deployvera.com/?utm_source=github&utm_medium=badge&utm_campaign=deployed-on&utm_content=YOUR-PROJECT)
```

HTML:

```html
<a href="https://deployvera.com/?utm_source=github&amp;utm_medium=badge&amp;utm_campaign=deployed-on&amp;utm_content=YOUR-PROJECT">
  <img src="https://raw.githubusercontent.com/deployvera/.github/main/badges/deployed-on-deployvera.svg"
       alt="Deployed on DeployVera" height="20">
</a>
```

Replace `YOUR-PROJECT` with your repository name (letters, digits, `.`, `_`, `-`), so we can see which projects send visitors. The badge reads on both light and dark themes.
