# AppGarden Builder

Create and deploy AppGarden internal Apps — and keep the AppGarden team on call — right
inside Claude Code. This repo only ever contains **released** versions; add it and install,
no ref pinning needed:

```
/plugin marketplace add appgarden-io/builder-marketplace

/plugin install appgarden-builder@builder-marketplace
```

| Skill | What it does |
|-------|--------------|
| `create-app` | Creates your new App, puts it live, and starts a local preview to build against |
| `ask-appgarden-a-question` | A short, friendly interview — one question at a time — then sends your request to the AppGarden team |
| `get-appgarden-answers` | Fetches the team's answers, reminds you what you asked, and walks you through the answer in plain language |
| `escalate` | Quietly suggests a quick expert check before you build something hard to undo |

The plugin connects the AppGarden Builder MCP server; your first tool call opens a browser
sign-in, and app creation is enabled per account by the AppGarden team. No credentials live
in this repo.

---

Questions or access requests: **ari@appgarden.io**

*Published automatically from AppGarden's private development repo — releases land here as
snapshot commits tagged `appgarden-builder-v<version>`. Issues and PRs here aren't monitored.*
