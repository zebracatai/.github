# Zebracat

Zebracat turns prompts, scripts and articles into edited videos with visuals, narration and captions. Use the API
to build video generation into your app, connect an AI assistant through MCP, or import an n8n workflow to
automate production.

The skills, the MCP server and the examples below plan the video first, show its exact price, and generate only after
you approve. In the API, `auto_generate: false` does the same.

## Start here

| You want to | Use | Install |
|---|---|---|
| Make videos from Claude Code, Cursor, Codex, Gemini CLI or another agent | [skills](https://github.com/zebracatai/skills) | `npx skills add zebracatai/skills` |
| Connect any MCP client | the MCP server | `https://mcp.zebracat.ai/mcp` |
| Call the API from Python | [zebracat-python](https://github.com/zebracatai/zebracat-python) | `pip install zebracat` |
| Call the API from JavaScript or TypeScript | [zebracat-node](https://github.com/zebracatai/zebracat-node) | `npm install @zebracat/sdk` |
| Make videos from the terminal or a script | [zebracat-cli](https://github.com/zebracatai/zebracat-cli) | `brew install zebracatai/tap/zebracat` or `npm install -g @zebracat/cli` |
| Copy a working example, or automate with n8n | [api-examples](https://github.com/zebracatai/api-examples) | |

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
