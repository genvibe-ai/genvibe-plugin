# GenVibe plugin

GenVibe builds web apps and mobile apps from a description. This plugin connects an assistant such as Claude to GenVibe, so an app idea worked out in a conversation can be opened in GenVibe with one link.

It holds no server code. It points at GenVibe's hosted connector and adds one skill.

| File | What it is |
| --- | --- |
| `.claude-plugin/plugin.json` | The plugin's manifest |
| `.claude-plugin/marketplace.json` | Lets Claude Code install the plugin straight from this repository |
| `.mcp.json` | The connector's address: `https://genvibe.pro/mcp` (Streamable HTTP, no sign-in) |
| `skills/genvibe-app-idea/SKILL.md` | A skill that writes the idea as a short brief and asks the connector for a link |
| `server.json` | The connector's record in the official MCP Registry (`pro.genvibe/genvibe`) |
| `assets/icon.png` | The GenVibe mark on a solid plate |

## What it does

The connector has two tools.

- `start_app_build` takes the idea as a brief and returns a short link, `https://genvibe.pro/go/…`. Opening it shows GenVibe with the brief in the prompt box. Nothing is sent or built until the person presses Send, and they sign in or create an account there.
- `list_starter_templates` lists GenVibe's starter templates for web apps and mobile apps, each with a link that opens it as the person's own project.

## Use it

In Claude Code, install the plugin (the connector and the skill) in one step:

```
/plugin install genvibe --marketplace genvibe-ai/genvibe-plugin
```

To use the connector alone, add it by its address:

```bash
claude mcp add --transport http genvibe https://genvibe.pro/mcp
```

In Claude on the web or desktop, add GenVibe from the connectors directory, or as a custom connector with the address `https://genvibe.pro/mcp`. Then ask, for example: "Use GenVibe to start a mobile app for a bakery's pre-orders."

More about it: [GenVibe in assistants](https://docs.genvibe.pro/connecting-other-services/assistants).

## What is sent and kept

- The plugin sends the brief the assistant wrote, whether it is for a web app or a mobile app, and the assistant's name to `https://genvibe.pro/mcp`. Nothing else from the conversation is sent.
- GenVibe keeps the brief for 30 days so that the link can be short, then deletes it. It is linked to no account.
- Anyone who has the link can open the idea, so a brief should hold no passwords, keys or private details.
- The connector needs no sign-in and cannot read or change anything in a GenVibe account.

Privacy Policy: https://genvibe.pro/privacy · Terms: https://genvibe.pro/terms

## Licence

MIT, for the files in this repository. GenVibe itself is a hosted service and is not part of it.
