# MagicPixel MCP

Pixel art for your game, from your coding agent.

MagicPixel is a pixel art studio for game developers: a full editor (layers, animation timeline, palettes, sprite sheet export) with AI built in for generating, reskinning, turning and animating sprites, and sync with your game's project folder. This MCP server puts it inside Claude, Claude Code, Grok Build or ChatGPT. Ask for "a 64×64 slime enemy in my game's style" and the sprite lands in your MagicPixel library and, through sync, in your project, ready to edit by hand.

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

**Grok Build (formerly Cursor) and others:** see https://magicpixel.art/guides/connect

```json
{
  "mcpServers": {
    "magicpixel": { "type": "http", "url": "https://magicpixel.art/mcp" }
  }
}
```

## What it can do

**Make new pixel art**
- **generate_pixel_art**: sprites, props, tiles, UI icons and tiling textures from a prompt, at 64, 128, 256, 512 or 1024 px
- **enrich_prompt**: turn a short idea into a fuller prompt in your style
- **get_generation_result**: collect a long run that is still going, without paying twice

**Change art you already have**
- **generate_variants**: reskins, themed versions, edits that keep the sprite's footprint, a different object in the same spot, or a photo converted to clean pixel art
- **generate_directions**: the same character or object facing another way (N/E/S/W or the diagonals), one facing per call
- **animate_sprite**: an idle, a walk, an attack or a motion you describe, saved as one animated artboard in the sprite's own pixels and colours; an enchant glow or a light flicker loop is free
- **apply_with_ai**: put another image's style, outfit, armour or accessory onto your sprite
- **split_into_parts**: split a finished sprite into its parts, each on its own artboard, ready for rigging
- **generate_game_map**: a normal, emissive, roughness or metallic map of a sprite, pixel for pixel, for your engine's lighting and materials (`generate_normal_map` is the older normal-only tool)

**Style**
- One account-level style (example images plus a short look-only brief) steers every generation, so a whole roster stays consistent. Agents can read and set it, upload references and add style images. A game with several styles can name one per call.

**Library, projects and credits**
- Projects, project notes, folders, your asset library (list, open, move to Trash), the MagicPixel asset library, credit balance and a credit checkout link

<details><summary>All tools</summary>

whoami, get_generation_result, get_credit_balance, create_credit_checkout, list_projects, create_project, update_project_notes, create_folder, list_assets, get_asset, trash_asset, list_style_references, get_style_reference, upload_style_reference, get_style_profile, update_style_profile, get_style_set, add_style_sample, list_marketplace_assets, get_marketplace_asset, enrich_prompt, generate_pixel_art, generate_variants, generate_directions, animate_sprite, apply_with_ai, split_into_parts, generate_game_map, generate_normal_map
</details>

Results land in your MagicPixel library, in the project and folder the agent picked, ready to edit in the editor or sync into your game.

**Tools look out of date?** Call `whoami` to see the live version, then refresh the connector's tool list (Claude: Connectors → MagicPixel → Refresh tools list, then start a new chat; Grok Build: toggle the server off and on).

## Pricing

Connecting and the editor are free. Generation tools use MagicPixel credits from a plan or a one-time credit pack. Credits are held while a run works and kept only once the result is saved; failed or undelivered runs are refunded automatically (a request the content-safety filter blocks is still charged). Animated glow and flicker loops are free. See https://magicpixel.art/pricing.

## Support

Issues and questions: open an issue here or visit https://magicpixel.art.
