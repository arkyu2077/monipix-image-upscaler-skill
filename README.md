# Monipix AI Image Upscaler (`monipix-image-upscaler`)

Upscale photos and graphics to 2K, 4K, 8K, and 16K with pixel-preserving super-resolution on Monipix.

Powered by **Monipix** Remote MCP (`https://image-upscaler.plugins.monipix.com/mcp`) with OAuth 2.1 + PKCE dynamic discovery — works out of the box across **Gemini CLI**, **Google Antigravity**, **Claude Code**, **Cursor**, and **Codex**.

## Install

### Gemini CLI
```bash
gemini extensions install https://github.com/arkyu2077/monipix-image-upscaler-skill
```

### Google Antigravity
```bash
agy plugin install https://github.com/arkyu2077/monipix-image-upscaler-skill
```

### Direct Remote MCP (Any MCP Client)
```json
{
  "mcpServers": {
    "monipix-image-upscaler": {
      "url": "https://image-upscaler.plugins.monipix.com/mcp"
    }
  }
}
```

## Example Prompts
- `Upscale this blurry product or portrait photo 4x to crisp 4K without altering faces or label text`
- `Quote a 16x print-ready super-resolution upscale for this image without starting yet`
- `Open Monipix Image Upscaler Studio to view my credits and recent upscales`

## Links
- Product page: https://monipix.com/tools/image-upscaler
- Privacy Policy: https://monipix.com/privacy
- Terms of Service: https://monipix.com/terms
