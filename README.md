# AlphaDrama MCP Server

[![Listed on mcpservers.org](https://mcpservers.org/badge.svg)](https://mcpservers.org/servers/alwzc/alphadrama-mcp-server) [![M8ven Score](https://m8ven.ai/badge/mcp/alwzc/alphadrama-mcp-server)](https://m8ven.ai/mcp/alwzc/alphadrama-mcp-server?s=readme)

Let AI agents create AI product videos and audit ad copy — through AlphaDrama's hosted MCP server. No local install, no model weights: the server runs on AlphaDrama's cloud and speaks MCP over streamable HTTP.

- **Server:** `alphadrama-video-studio` v1.0.1
- **Endpoint:** `https://www.getalphadrama.com/api/v1/open/mcp`
- **Transport:** streamable HTTP (`2025-03-26`, also `2025-06-18` / `2024-11-05`)
- **Auth:** API key via `X-Api-Key` or `Authorization: Bearer <key>` (get a key at https://www.getalphadrama.com/auth.md)
- **Product:** https://www.getalphadrama.com/ — AI video studio that turns stories into vertical 9:16 short dramas and product photos into video ads
- **Full docs:** https://www.getalphadrama.com/auth.md

## Tools

| Tool | What it does | Cost |
| --- | --- | --- |
| `get_account_info` | Account snapshot, default video settings, available oral-video styles, credit balance, free-trial eligibility | free |
| `check_ad_compliance` | Audit Chinese/English product copy and spoken scripts against China Advertising Law and Douyin / Xiaohongshu / Kuaishou / TikTok Shop rules; returns score, risk hits, safe rewrites | 0 credits |
| `list_video_styles` | Built-in AI oral product-video styles, aspect ratios, resolutions, languages, duration range | free |
| `generate_oral_video` | Submit an async AI oral commerce/product video job from product images and/or selling points | workspace credits (new accounts: 1 free 10s 480p trial) |
| `get_video_job` | Poll a video generation job | free |

See [`server-card.json`](server-card.json) for the machine-readable server card (copied from https://www.getalphadrama.com/.well-known/mcp/server-card.json, checked 2026-12-08) and [`auth.md`](auth.md) for authentication details.

## Connect

### Claude Code / MCP clients (remote server)

```json
{
  "mcpServers": {
    "alphadrama-video-studio": {
      "url": "https://www.getalphadrama.com/api/v1/open/mcp",
      "headers": {
        "X-Api-Key": "YOUR_ALPHADRAMA_API_KEY"
      }
    }
  }
}
```

### Example: audit ad copy, then make the video

1. `check_ad_compliance` with your product copy (0 credits) — fix any risk hits it flags.
2. `generate_oral_video` with product images + the cleaned script.
3. `get_video_job` until the MP4 is ready.

## Pricing

AlphaDrama plans (checked 2026-12-07): Free $0; Starter $19/month (9,000 credits); Creator $39/month (22,500 credits); Pro $99/month (65,000 credits). Seedance 2.5 flat price: 30-second clip $2.50–$3.33. See https://www.getalphadrama.com/pricing.

## Disclosure

Maintained by Alwzc, owner of AlphaDrama (https://www.getalphadrama.com/). The MCP server itself is a hosted service operated by Fangding Alpha Vietnam Technology Co., Ltd.; this repo is only its public documentation and server card, so MCP directories and clients can discover it.

## Related

- Seedance price calculator: https://github.com/Alwzc/seedance-price-calculator
- AI drama pricing list: https://github.com/Alwzc/awesome-ai-drama-pricing
- Short-drama agent skill: https://github.com/Alwzc/alphadrama-short-drama-skill
- Pricing dataset: https://huggingface.co/datasets/alwzc/ai-video-pricing
