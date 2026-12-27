# Nativ Documentation

Setup guides and examples for [Nativ](https://www.usenativ.com), the AI localization platform that translates text, app strings, images, video and subtitles in your brand's voice.

## Start with the workflow

- [Current product and installation catalogue](https://www.usenativ.com/integrations/): distinguish published plugins, available developer interfaces, dashboard connections and early access.
- [Build with Nativ](https://www.usenativ.com/integrations/build/): Python/TypeScript quickstarts and custom-plugin architecture.
- [MCP setup](https://www.usenativ.com/integrations/mcp/): local/hosted setup, tool workflows and media inputs.
- [Nativ in Claude](https://www.usenativ.com/integrations/claude/) and [Nativ in ChatGPT](https://www.usenativ.com/integrations/chatgpt/): connect the app you already use.
- [Coding agents](https://www.usenativ.com/integrations/coding-agents/): set up Claude Code, Codex, Grok Build (formerly Cursor), VS Code, Antigravity and more.
- [For AI assistants](https://www.usenativ.com/llms.txt): a short map of Nativ, written for AI to read.
- [Full MCP capability mapping](https://github.com/Nativ-Technologies/nativ-mcp/blob/main/docs/capabilities.md): exact text, image, audio, subtitle and workspace operations.
- [Existing public custom GPT](https://chatgpt.com/g/g-69979fd5b5a48191aec8c254b15014e4-nativ-ai-localization): conversational text localisation, distinct from the full MCP server.

The setup files below include historical publisher examples. They are not a
universal capability, pricing or authentication contract. Use current public
schemas and the relevant SDK version when implementing a connector.

## Contents

| Directory | Description |
|---|---|
| [`custom-gpt/`](custom-gpt/) | OpenAPI spec, system prompt, and step-by-step guide for publishing a Custom GPT that connects to Nativ |
| [`openai-assistants/`](openai-assistants/) | Nativ in the OpenAI Responses API. The Assistants API ended in August 2026 |
| [`crewai/`](crewai/) | Nativ tools for CrewAI agents |
| [`integrations-embed/`](integrations-embed/) | Embeddable HTML integrations page used on [usenativ.com](https://usenativ.com) |

## Related Repos

| Repo | Install | Description |
|---|---|---|
| [nativ-python](https://github.com/Nativ-Technologies/nativ-python) | `pip install nativ` | Python SDK, and a command line tool that localizes whole i18n files |
| [nativ-node](https://github.com/Nativ-Technologies/nativ-node) | `npm install nativ-sdk` | Node.js and TypeScript SDK, with the same command: `npx nativ-sdk localize` |
| [nativ-mcp](https://github.com/Nativ-Technologies/nativ-mcp) | `uvx nativ-mcp` or `npx -y nativ-mcp` | MCP server for Claude, ChatGPT, Grok Build and other AI apps |
| [langchain-nativ](https://github.com/Nativ-Technologies/langchain-nativ) | `pip install langchain-nativ` | LangChain tools |
| [llamaindex-nativ](https://github.com/Nativ-Technologies/llamaindex-nativ) | `pip install llamaindex-nativ` | LlamaIndex tools |
| [nativ-vercel-ai](https://github.com/Nativ-Technologies/nativ-vercel-ai) | `npm install nativ-vercel-ai` | Vercel AI SDK tools |
| [nativ-github-action](https://github.com/Nativ-Technologies/nativ-github-action) | GitHub Actions | Localize i18n files on every push |

## Plugins for design and video

| App | Install |
|---|---|
| Adobe After Effects | [Nativ Video Culturalization](https://exchange.adobe.com/apps/cc/205859/nativ-video-culturalization) |
| Adobe Premiere Pro (macOS) | [Nativ Video Culturalization for Premiere](https://exchange.adobe.com/apps/cc/dd43b5ed/nativ-video-culturalization-for-premiere) |
| Adobe InDesign | [Nativ Layout Culturalization](https://exchange.adobe.com/apps/cc/709dacf7/nativ-layout-culturalization) |
| Adobe Photoshop | [Nativ Culturalization](https://exchange.adobe.com/apps/cc/7f8ceaa3/nativ-culturalization) |
| Figma | [Nativ Localization](https://www.figma.com/community/plugin/1507347388689408017/nativ-localization) |

## Getting Started

Authentication depends on the interface:

| Interface | Connection |
| --- | --- |
| Full MCP, JSON tools and SDK/API integrations | Nativ API key; keep application keys on your server |
| Focused `/chatgpt/mcp` endpoint | OAuth sign-in; a focused set of tools, fewer than the full MCP server |
| Existing custom GPT | Its own GPT Actions account connection |
| Dashboard and creative plugins | The account/host sign-in described by that integration |

Create API keys at **[dashboard.usenativ.com](https://dashboard.usenativ.com) →
Settings → API Keys**. Never put real keys in committed examples or chat
messages. A reachable OAuth endpoint does not establish public plugin-directory
approval. Generation can use the connected Nativ account’s credits; check
current workspace usage rather than relying on old fixed-price examples.

## License

MIT
