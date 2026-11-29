# Adaption plugin for Grok Build

Connect [Grok Build](https://github.com/xai-org/grok-build) to
[Adaption](https://adaptionlabs.ai) for dataset management and fine-tuning
workflows.

The plugin adds the remote Adaption MCP server
(`https://api.prod.adaptionlabs.ai/api/v1/mcp`) and three skills:

| Skill | Description |
|-------|-------------|
| `adaption-dataset` | Import, adapt, augment, translate, localize, and combine datasets |
| `adaption-training` | Launch and monitor AutoScientist fine-tuning runs |
| `adaption-invent` | Generate synthetic datasets from natural language descriptions |

## Install

1. Create an API key at [adaptionlabs.ai/app/settings](https://adaptionlabs.ai/app/settings?tab=api_keys)
2. Put it in your environment, for example in `~/.zshrc`:

   ```bash
   export ADAPTION_API_KEY=pt_live_...
   ```

3. Install the plugin:

   ```bash
   grok plugin install adaptionlabs/adaption-grok-plugin
   ```

4. Check the connection with `grok mcp doctor`. The `adaption` server should
   show "handshake OK" and its tools

The plugin sends the key as `Authorization: Bearer ${ADAPTION_API_KEY}` to
`https://api.prod.adaptionlabs.ai/api/v1/mcp` (see `.mcp.json`). It calls no
other network endpoint.

## Example prompts

- "List my Adaption datasets"
- "Import this HuggingFace dataset and adapt it for fine-tuning"
- "Start fine-tuning on my adapted dataset and pick a suitable base model"

Tools that launch adaptation, generation, or training spend Adaption credits.

## Requirements

- Grok Build
- An Adaption account and an API key

## Support

- Documentation: [docs.adaptionlabs.ai](https://docs.adaptionlabs.ai)
- Issues: [GitHub Issues](https://github.com/adaptionlabs/adaption-grok-plugin/issues)
- Email: support@adaptionlabs.ai
