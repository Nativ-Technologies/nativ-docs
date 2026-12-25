# Nativ in the OpenAI API

OpenAI ended the Assistants API on 26 August 2026. Use the Responses API instead. It can call Nativ's MCP server by itself, so you no longer need function definitions or a loop that runs them.

## Set up

1. `pip install openai`
2. Create a Nativ API key in the [dashboard](https://dashboard.usenativ.com/settings?tab=api-keys), under Settings, API Keys.
3. Set `OPENAI_API_KEY` and `NATIV_API_KEY` in your server's environment.

## Translate

```python
import os
from openai import OpenAI

response = OpenAI().responses.create(
    model="your-model",  # any current model that can use tools
    input="Translate 'Welcome back' into French and Japanese with Nativ.",
    tools=[{
        "type": "mcp",
        "server_label": "nativ",
        "server_description": "Translation and localization in our brand voice",
        "server_url": "https://mcp.usenativ.com/mcp?toolsets=text",
        "authorization": os.environ["NATIV_API_KEY"],
        "allowed_tools": ["get_languages", "translate", "translate_batch", "search_translation_memory"],
        "require_approval": "never",
    }],
)
print(response.output_text)
```

- `toolsets=text` loads only the text tools. The others are `images`, `dubbing`, `subtitles` and `workspace`.
- `allowed_tools` lists tools that only read and translate. To let the model save approved wording, add `add_translation_memory_entry` and set `require_approval` to `"always"` for it.
- Translating uses credits from your Nativ workspace.

[All the tools](https://www.usenativ.com/integrations/mcp/) · [Claude API example](https://www.usenativ.com/integrations/build/#ai-apis)

## If you still have code for the Assistants API

`tools.json` has the four function definitions that the old guide used. They still describe the right Nativ endpoints. OpenAI's [migration guide](https://developers.openai.com/api/docs/assistants/migration) explains how to move them to the Responses API.
