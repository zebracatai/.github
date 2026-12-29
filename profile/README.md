# Zebracat

Zebracat turns prompts, scripts and articles into edited videos with visuals, narration and captions. Use the API
to build video generation into your app, connect an AI assistant through MCP, or import an n8n workflow to
automate production.

<img src="https://raw.githubusercontent.com/zebracatai/skills/main/assets/demo.gif" alt="Four short videos made with Zebracat: a product close-up, an anime-style animation, a street interview and a cinematic scene" width="560">

Everything here plans the video first, shows its exact price, and generates only after you approve.

## Start here

| You want to | Use | Install |
|---|---|---|
| Make videos from Claude, ChatGPT, Cursor or another AI assistant | the MCP server | `https://mcp.zebracat.ai/mcp` ([setup per client](https://github.com/zebracatai/api-examples/tree/main/mcp)) |
| Teach Claude Code, Cursor, Codex or Gemini CLI the whole video flow | [skills](https://github.com/zebracatai/skills) | `npx skills add zebracatai/skills` |
| Call the API from Python | [zebracat-python](https://github.com/zebracatai/zebracat-python) | `pip install zebracat` |
| Call the API from JavaScript or TypeScript | [zebracat-node](https://github.com/zebracatai/zebracat-node) | `npm install @zebracat/sdk` |
| Make videos from the terminal or a script | [zebracat-cli](https://github.com/zebracatai/zebracat-cli) | `brew install zebracatai/tap/zebracat` |
| Copy a working example: Python, JavaScript, cURL, webhooks | [api-examples](https://github.com/zebracatai/api-examples) | |
| Automate with n8n: Google Sheets, RSS, YouTube Shorts | [n8n-workflows](https://github.com/zebracatai/n8n-workflows) | import `workflow.json` |
| Add a Zebracat step to your own n8n flows | [n8n-nodes-zebracat](https://github.com/zebracatai/n8n-nodes-zebracat) | community node `n8n-nodes-zebracat` |
| Add a Zebracat step to Activepieces | [activepieces-piece-zebracat](https://github.com/zebracatai/activepieces-piece-zebracat) | piece `@zebracat/piece-zebracat` |
| Give a LangChain agent video tools | [langchain-zebracat](https://github.com/zebracatai/langchain-zebracat) | `pip install langchain-zebracat` |
| Give a CrewAI agent video tools | [crewai-zebracat](https://github.com/zebracatai/crewai-zebracat) | `pip install crewai-zebracat` |
| Give a Vercel AI SDK app video tools | [zebracat-ai-sdk](https://github.com/zebracatai/zebracat-ai-sdk) | `npm install @zebracat/ai-sdk` |
| Make a video from a GitHub workflow | [video-action](https://github.com/zebracatai/video-action) | `uses: zebracatai/video-action@v1` |
| Run a faceless channel from a template | [faceless-channel-starter](https://github.com/zebracatai/faceless-channel-starter) | use the template |

## Connect an assistant in one line

```sh
claude mcp add --transport http zebracat https://mcp.zebracat.ai/mcp   # Claude Code
codex mcp add zebracat --url https://mcp.zebracat.ai/mcp               # Codex
```

In Claude: **Customize → Connectors → Add custom connector**, URL `https://mcp.zebracat.ai/mcp`. In ChatGPT: the
[Zebracat app](https://chatgpt.com/plugins/plugin_asdk_app_6b0861a8721c8191b8894f489ac1f6a7?open_in_app). Then ask:
*"Make a 30-second vertical video about why octopuses are so smart."*

## A first video in Python

```python
from zebracat import Zebracat

client = Zebracat()  # reads ZEBRACAT_API_KEY
task = client.create_video(brief="Three morning habits that make the day easier", auto_generate=False)
client.wait_for_video(task["task_id"])
quote = client.quote_video(task["task_id"])
print(quote["usd"], quote["why"])  # the exact price; nothing is spent until you call generate_video
```

Get an API key at https://studio.zebracat.ai/developers.

## Links

- API reference and guides: https://api.zebracat.ai/docs
- For AI agents: https://api.zebracat.ai/llms.txt
- Website: https://www.zebracat.ai
- Support: support@zebracat.ai

Zebracat is made in Berlin.
