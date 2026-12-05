# Monipix: Sticker Maker (`monipix-sticker-maker`)

Design custom die-cut vinyl, kawaii, holographic, 3D clay, and retro stickers from text or uploaded photos using Monipix.

Powered by **Monipix** Remote MCP (`https://sticker-maker.plugins.monipix.com/mcp`) with OAuth 2.1 + PKCE dynamic discovery — works across **Gemini CLI**, **Google Antigravity**, **Claude Code**, **Cursor**, and **Codex**.

## Install

### Gemini CLI
```bash
gemini extensions install https://github.com/monipix/ai-sticker-maker-skill
```

### Google Antigravity
```bash
agy plugin install https://github.com/monipix/ai-sticker-maker-skill
```

### Direct Remote MCP
```json
{
  "mcpServers": {
    "monipix-sticker-maker": {
      "url": "https://sticker-maker.plugins.monipix.com/mcp"
    }
  }
}
```

## Example Prompts
- `Create a kawaii chibi corgi drinking boba die-cut vinyl sticker with a white border`
- `Quote how many credits it costs to create 2 retro patch coffee stickers`
- `Turn my uploaded pet photo into a 3D clay sticker with caption 'GOOD BOY'`

## Links
- Product page: https://monipix.com/
- Organization: https://github.com/monipix
- Privacy Policy: https://monipix.com/privacy
- Terms of Service: https://monipix.com/terms
