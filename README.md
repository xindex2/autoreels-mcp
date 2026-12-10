# AutoReels MCP server

<!-- mcp-name: io.github.xindex2/autoreels -->

**Run a faceless TikTok and YouTube channel from ChatGPT or Claude.**

[AutoReels](https://autoreels.ai) makes faceless short videos with AI (script, voice-over, images and captions) and posts them on a schedule to TikTok, YouTube, Instagram, Facebook, Bluesky, Telegram or X. It can also email them to you.

This server lets your AI assistant set that up for you, in plain words:

![The AutoReels page for AI assistants](screenshots/ai-assistants-page.png)

```
https://autoreels.ai/mcp
```

Remote MCP server, Streamable HTTP. Sign in with OAuth 2.1, or use an AutoReels API key.

## Try asking

- "Post a scary story video to my TikTok every day, with a deep voice and comic book images."
- "Which of my videos failed this week, and why?"
- "Pause my motivation series and tell me how many series I have left on my plan."

![Example prompts](screenshots/example-prompts.png)

## Connect

You need an AutoReels account: [autoreels.ai](https://autoreels.ai/app/register).

### Claude

1. **Settings → Connectors → Add custom connector**.
2. Name it AutoReels, paste `https://autoreels.ai/mcp`, click **Add**, then **Connect**.
3. Sign in to AutoReels and click **Allow**.

![Claude setup](screenshots/setup-claude.png)

### ChatGPT

1. **Settings → Apps & Connectors → Advanced settings**: switch on **Developer mode**.
2. In **Apps & Connectors** choose **Create**. Name it AutoReels, paste `https://autoreels.ai/mcp`, and choose **OAuth**.
3. Sign in to AutoReels and click **Allow**. In a chat, turn on AutoReels from the tools menu.

![ChatGPT setup](screenshots/setup-chatgpt.png)

### Claude Code

Make an API key in AutoReels (**MCP Server** in the menu, [autoreels.ai/app/mcp](https://autoreels.ai/app/mcp)), then:

```
claude mcp add --transport http autoreels https://autoreels.ai/mcp --header "Authorization: Bearer YOUR_KEY"
```

### Other agents and the terminal

```
npx autoreels login YOUR_KEY
npx autoreels --help
```

Agents that load skills can use [SKILL.md](SKILL.md).

## Tools

| Tool | What it does |
|---|---|
| `list_options` | Topics, voices, image styles, languages, lengths, aspect ratios, and how often your plan posts |
| `list_connected_accounts` | Your connected social accounts |
| `get_connect_account_link` | A link to connect a social account in your browser (your password is never asked for) |
| `list_series`, `get_series` | Your series: status, schedule, destination, videos posted and failed |
| `create_series` | Create a series. Plan limits are checked, and you get an upgrade link when needed |
| `pause_series`, `resume_series` | Pause or resume a series |
| `list_videos` | Queued, posted and failed videos, with the reason a video failed |
| `get_plan_and_usage` | Your plan, billing period, and series used out of your limit |
| `get_upgrade_link` | The pricing page for a plan. Nothing is ever charged through the assistant |

## What your assistant can never do

- Pay or change your plan: you pay on the AutoReels checkout page yourself.
- See your passwords: social accounts are connected in your browser.
- Delete series or videos.

Disconnect any time in AutoReels → **MCP Server**.

## Links

- Setup page: https://autoreels.ai/ai-assistants
- CLI: [`autoreels` on npm](https://www.npmjs.com/package/autoreels)
- Support: support@autoreels.ai

This repository holds documentation only. The server runs at autoreels.ai.
