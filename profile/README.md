# Picsha AI

**Your composable digital asset manager.** Ingest, analyze, store and deliver your images, video and documents. One service for teams, apps and AI agents.

[Website](https://www.picsha.ai/?utm_source=github&utm_medium=readme&utm_campaign=org-profile) · [Documentation](https://www.picsha.ai/docs?utm_source=github&utm_medium=readme&utm_campaign=org-profile)

## Build with Picsha

| | Repository | Install |
|---|---|---|
| **Python** | [python-sdk](https://github.com/picsha-ai/python-sdk): upload, semantic search and image transformation, with sync and async clients | `pip install picsha` |
| **React** | [react-sdk](https://github.com/picsha-ai/react-sdk): `<PicshaImage>` for on-the-fly delivery and `<PicshaUploadWidget>` for direct uploads | `npm install @picsha-ai/react` |
| **AI agents** | [mcp-server](https://github.com/picsha-ai/mcp-server): a Model Context Protocol server for Claude and other MCP clients | `npx -y @picsha-ai/mcp-server` |
| **Examples** | [cookbook](https://github.com/picsha-ai/cookbook): runnable examples for uploads, search, delivery, DAM workflows and MCP | |

## A first search

```python
import picsha

client = picsha.Client(api_key="sk_your_key_here")

results = client.search("sunset over the ocean", mode="ai")
for asset in results.assets:
    print(asset.generate_url(width=512, format="webp"))
```

The same API is available over plain REST from any language. See the [documentation](https://www.picsha.ai/docs?utm_source=github&utm_medium=readme&utm_campaign=org-profile) for the full reference.

## License

The SDKs and examples here are released under the MIT license.
