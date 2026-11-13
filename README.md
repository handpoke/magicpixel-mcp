# MagicPixel MCP

Pixel art for your game, from your coding agent.

MagicPixel is a pixel art studio for game developers: a full editor (layers, animation timeline, palettes, sprite sheet export) with AI built in, and sync with your game's project folder. This MCP server puts it inside Claude, Claude Code, Cursor or ChatGPT. Ask for "a 64×64 slime enemy in my game's style" and the sprite lands in your MagicPixel library and, through sync, in your project, ready to edit by hand.

- **Endpoint:** `https://magicpixel.art/mcp` (remote, Streamable HTTP)
- **Auth:** OAuth sign-in on magicpixel.art, no API key
- **Website:** https://magicpixel.art · **Setup guide:** https://magicpixel.art/guides/connect

This repository holds the listing and setup docs. The server itself is hosted by MagicPixel; there is nothing to install or run.

## Connect

**Claude Code**
```bash
claude mcp add --transport http magicpixel https://magicpixel.art/mcp
```
Then run `/mcp` and choose Authenticate.

**Claude (web or desktop):** Settings → Connectors → Add custom connector → `https://magicpixel.art/mcp`

**ChatGPT:** developer mode → add a connector with `https://magicpixel.art/mcp`

**Cursor and others:** see https://magicpixel.art/guides/connect

```json
{
  "mcpServers": {
    "magicpixel": { "type": "http", "url": "https://magicpixel.art/mcp" }
  }
}
```

## What it can do

- **generate_pixel_art**: new sprites, items, tiles and textures from a prompt (64 to 1024 px)
- **generate_variants**: reskins, themed versions, or a different object in the same footprint
- **generate_directions**: the same character facing N/E/S/W
- **apply_with_ai**: put another image's outfit, armour or style onto your sprite
- **Styles**: one account-level style (example images plus a short look-only brief) steers every generation, so a whole roster stays consistent
- Projects, folders, your asset library, the MagicPixel asset library, credit balance and checkout

<details><summary>All tools</summary>

whoami, list_projects, create_project, create_folder, list_assets, get_asset, get_credit_balance, create_credit_checkout, list_style_references, get_style_reference, upload_style_reference, get_style_profile, update_style_profile, get_style_set, add_style_sample, list_marketplace_assets, get_marketplace_asset, enrich_prompt, generate_pixel_art, generate_variants, generate_directions, apply_with_ai, get_generation_result
</details>

## Pricing

Connecting and the editor are free. Generation tools use MagicPixel credits from a plan or a one-time credit pack; failed or undelivered runs are refunded automatically. See https://magicpixel.art/pricing.

## Support

Issues and questions: open an issue here or visit https://magicpixel.art.
