# Ecommerce Product Images Skill

English | [简体中文](./README.zh-CN.md) | [日本語](./README.ja.md)

> 👉 See also [AI Product Photography Skill](https://github.com/beatra-ai/ai-product-photography-skill)

Turn real product photos and confirmed SKU facts into a matching ecommerce image set: a hero image, feature visuals, lifestyle scenes, size views, and in-box images, from inside Claude Code, Cursor, Codex, Windsurf, Cline, or OpenClaw.

> [!IMPORTANT]
> Rendering needs a [Beatra](https://beatra.ai?utm_source=github&utm_medium=flagship&utm_campaign=ecommerce-product-images-skill) account and uses credits. The skill itself is free to install.

| Question | Answer |
| --- | --- |
| **What it does** | Turn verified SKU facts and product photos into a cohesive ecommerce image set with a hero image, feature visuals, lifestyle scenes, size views, and in-box images. |
| **Models** | Qwen Image 3.0, Qwen Image 2.0 Fast, MiniMax H3 Image, Qwen Image 3.0 Pro, Wan Image 2.7 Fast, Qwen Image 2.0 Pro, Wan Image 2.7 Pro, GPT Image 2.5 Flare, GPT Image 2.5 Sunburst, GPT Image 2, Gemini Nano Banana 3 |
| **Requirements** | Python 3.10+ and an agent that loads `SKILL.md` |
| **Cost** | Free to install. New Beatra accounts include 600 starter credits (no card required, non-expiring). One-time purchases with no auto-renewal: Starter $9.90 (17,000 credits, 30 days) or non-expiring top-up packs from $5 (7,500 credits). Paid steps run only when you ask for that render or approve its price card. |
| **Works with** | Claude Code, Cursor, Codex, Windsurf, Cline, OpenClaw |

<p align="center"><img src="assets/hero.webp" width="800" alt="A four-image listing set for a fictional NORTHLOOP 750 ml insulated bottle in matte sage (white-background hero, cap-and-neck detail, desk lifestyle scene, and in-box view), each made from the same source product photo. AI-generated with Beatra."></p>

*A four-image listing set for a fictional NORTHLOOP 750 ml insulated bottle in matte sage (white-background hero, cap-and-neck detail, desk lifestyle scene, and in-box view), each made from the same source product photo. AI-generated with Beatra.*

| Skill | Entry point | Version |
| --- | --- | --- |
| [`ecommerce-listing-image-set`](skills/ecommerce-listing-image-set) | [SKILL.md](skills/ecommerce-listing-image-set/SKILL.md) | 0.3.4 |

This repository is published automatically from [beatra-ai/beatra-skills](https://github.com/beatra-ai/beatra-skills/tree/main/skills/ecommerce-listing-image-set). Report issues there.

Also known as `ecommerce-product-images` (installed under the Beatra slug `ecommerce-listing-image-set`).

## Install

Connect Beatra's remote MCP server directly (browser sign-in with standard MCP OAuth, or [device authorization](https://docs.beatra.ai/en/docs/agent-connect?utm_source=github&utm_medium=flagship&utm_campaign=ecommerce-product-images-skill) on SSH/containers):

```bash
claude mcp add --transport http beatra https://mcp.beatra.ai/mcp
```

With the [`skills`](https://skills.sh) CLI:

```bash
npx skills add beatra-ai/ecommerce-product-images-skill
```

As a Claude Code plugin:

```bash
claude plugin marketplace add beatra-ai/ecommerce-product-images-skill
claude plugin install ecommerce-listing-image-set@ecommerce-product-images-skill
```

As a Codex plugin:

```bash
codex plugin marketplace add beatra-ai/ecommerce-product-images-skill
codex plugin add ecommerce-listing-image-set@ecommerce-product-images-skill
```

As a GitHub Copilot CLI plugin:

```bash
copilot plugin marketplace add beatra-ai/ecommerce-product-images-skill
copilot plugin install ecommerce-listing-image-set@ecommerce-product-images-skill
```

As a Gemini CLI extension:

```bash
gemini extensions install https://github.com/beatra-ai/ecommerce-product-images-skill
```

As an Antigravity CLI plugin:

```bash
agy plugin install https://github.com/beatra-ai/ecommerce-product-images-skill
```

With the GitHub CLI:

```bash
gh skill install beatra-ai/ecommerce-product-images-skill ecommerce-listing-image-set
```

Or clone this repository and copy `skills/ecommerce-listing-image-set` into `~/.claude/skills/` for Claude Code,
`~/.cursor/skills/` for Cursor, `~/.agents/skills/` for Codex, `~/.codeium/windsurf/skills/` for Windsurf,
`~/.cline/skills/` for Cline, or `~/.openclaw/skills/` for OpenClaw.

Or paste this into your agent:

```text
Install the ecommerce-listing-image-set skill from https://github.com/beatra-ai/ecommerce-product-images-skill (folder skills/ecommerce-listing-image-set), then follow its SKILL.md to connect my Beatra account.
```

Tested in clean-room CI: Antigravity CLI (2026-11-09).

## Examples

<p align="center"><img src="assets/demo-2.webp" width="800" alt="The source photo of a fictional NORTHLOOP bottle on a kitchen table (itself AI-generated for this demo) beside the white-background hero made from it, with shape, color, and label text unchanged. AI-generated with Beatra."></p>

*The source photo of a fictional NORTHLOOP bottle on a kitchen table (itself AI-generated for this demo) beside the white-background hero made from it, with shape, color, and label text unchanged. AI-generated with Beatra.*

Ask your agent:

```text
Here is my phone photo of the NORTHLOOP bottle on a kitchen table (./bottle-table.jpg). Plan the listing image set from it, starting with the white-background hero, then the cap-and-neck detail, a desk lifestyle scene and an in-box view, keeping the bottle's shape, matte sage color and label text unchanged.
```

Prompt:

```text
[before] Casual smartphone photo taken by a small online seller of their own product: one insulated stainless steel water bottle standing upright on a light oak kitchen table next to a window. The bottle has a matte sage green powder-coated body, a straight cylindrical shape with softly rounded shoulders, a brushed stainless steel neck ring, and a matte sage green screw cap with a short brushed steel carry loop on top. On the front of the body, printed in small white bold sans-serif capital letters, is the exact word "NORTHLOOP", and directly below it in smaller white capitals the exact text "750 ml". Nothing else is written anywhere on the bottle. The bottle is shown front-on at a slight angle, a little off center, with a kitchen wall softly out of focus behind it. Plain daylight from the window, slightly flat phone-camera colors, mild noise, honest amateur product snapshot. Photorealistic, no people, no other text or logos anywhere. ||| [after] Create slot 1, the clean product hero for a marketplace listing. Image 1 is the exact verified SKU. Preserve its matte sage green body, straight cylindrical shape with softly rounded shoulders, brushed stainless steel neck ring, matte sage green screw cap with brushed steel carry loop, and the small white printed text "NORTHLOOP" with "750 ml" directly below it, exactly as they appear in image 1, with no other text on the bottle. Show the single bottle upright, centered, front-on at eye level with the text facing the camera, on a pure white seamless background with a soft contact shadow, the bottle filling about three quarters of the frame height. Soft diffused daylight from the upper left, gentle natural shadows, a calm muted palette of sage, warm white, and light oak, crisp photorealistic product focus, the bottle as the clear focal point of the frame.
```

## Inputs and outputs

| | Type | Formats | Specifications |
| --- | --- | --- | --- |
| **Input** | Image — Real product photos | JPG, PNG, WEBP | — |
| **Input** | Text — SKU facts | — | — |
| **Output** | Image — Listing images: hero, feature, detail, lifestyle, size and fit, and in-box | PNG | 4–8 images per request; 2K; aspect ratios 1:1; editable |

## Technical Specifications & Output Limits

As of 2026-12-09. Live list: https://docs.beatra.ai/en/docs/models

- **Uploads** — up to 100 MB per file; the per-model input limits below also apply
- **Image to image** — 11 models (Qwen Image 3.0, Qwen Image 2.0 Fast, MiniMax H3 Image, Qwen Image 3.0 Pro, Wan Image 2.7 Fast, Qwen Image 2.0 Pro, Wan Image 2.7 Pro, GPT Image 2.5 Flare, GPT Image 2.5 Sunburst, GPT Image 2, Gemini Nano Banana 3); PNG; up to 4 images per request; canvas up to 67.1 MP
  - 67.1 MP (8K tier): Gemini Nano Banana 3 (1 image per request)
  - Input images: up to 4 per request, 10–20 MB each; BMP, GIF, JPEG, PNG, TIFF, WEBP
- **Image editing** — 8 models (Qwen Image 3.0, Qwen Image 2.0 Fast, MiniMax H3 Image, Qwen Image 3.0 Pro, Wan Image 2.7 Fast, Qwen Image 2.0 Pro, Wan Image 2.7 Pro, Gemini Nano Banana 3); PNG; up to 4 images per request; canvas up to 67.1 MP
  - 67.1 MP (8K tier): Gemini Nano Banana 3 (1 image per request)
  - Input images: up to 4 per request, 10–20 MB each; BMP, GIF, JPEG, PNG, TIFF, WEBP

## Why use Beatra instead of calling model APIs directly

- **One account for every model this skill uses** — Image to image 11; Image editing 8 (Qwen Image 3.0, Qwen Image 2.0 Fast, MiniMax H3 Image, Qwen Image 3.0 Pro, Wan Image 2.7 Fast, Qwen Image 2.0 Pro, Wan Image 2.7 Pro, GPT Image 2.5 Flare, GPT Image 2.5 Sunburst, GPT Image 2, Gemini Nano Banana 3) (as of 2026-12-09), behind one Beatra sign-in; no keys from individual model providers to manage.
- **You decide what gets paid for** — Paid renders run only when you ask for that exact render or approve its card, which shows the live credit estimate.
- **Direction before rendering** — the skill plans, directs, and reviews the work, then renders it on Beatra.
- **Files you can verify** — every file under `skills/` matches the release archive on cdn.beatra.ai byte for byte, checked by SHA-256 before each push; the only addition is `install-source.json`, which says the copy came from GitHub.
- **Updates you control** — no self-updater; update with the tool you installed it with.
- **Runs in your agent** — Claude Code, Cursor, Codex, Windsurf, Cline, OpenClaw.

## What you get

- **A complete gallery plan** — Cover the hero, key features, product details, lifestyle context, size or fit, and included items without repeating the same message.
- **One SKU, one visual direction** — Make every image show the same product, with color, materials, graphics, proportions, and brand treatment kept consistent.

## Use cases

- **Marketplace launches** — Prepare a structured hero-to-detail sequence for Amazon, Etsy, and other marketplace listings.
- **Shopify product galleries** — Show the product, benefits, scale, use context, and package contents in a cohesive storefront set.
- **Catalog refreshes** — Replace inconsistent legacy images with a coordinated gallery anchored to current product facts and photos.

## FAQ

### Which images can be included?

A set can include a hero, feature, detail, lifestyle, size or fit, and packaging or in-box views, matched to the listing.

### What product information do I need?

The exact product, its specifications, visible details, dimensions, and included items, so every image is drawn from the real item.

### Can one image be refined without changing the set?

Yes. One image can get a focused edit while the product and the visual direction of the set stay the reference.

## Updates and security

Since the 2026-10 release, this skill contains no self-updater: it runs only the
files you installed and never replaces them on its own. Update it with the tool
you installed it with — `npx skills update ecommerce-listing-image-set` or `gh skill update ecommerce-listing-image-set`.
Details: `references/updates-and-security.md` inside the skill.

## License

The skill files in this repository (`SKILL.md`, references, and scripts) and this README are licensed under
[MIT-0](LICENSE): free to use, modify, and redistribute, including commercially, with no attribution required.

Media generation runs on Beatra's cloud service under the [Beatra Terms of Service](https://beatra.ai/terms?utm_source=github&utm_medium=flagship&utm_campaign=ecommerce-product-images-skill).

## Links

- Skill page — https://beatra.ai/skills/ecommerce-listing-image-set?utm_source=github&utm_medium=flagship&utm_campaign=ecommerce-product-images-skill
- Website — https://beatra.ai?utm_source=github&utm_medium=flagship&utm_campaign=ecommerce-product-images-skill
- Docs — https://docs.beatra.ai?utm_source=github&utm_medium=flagship&utm_campaign=ecommerce-product-images-skill
- Console — https://console.beatra.ai
- For AI agents — https://beatra.ai/llms.txt (index) · https://beatra.ai/llms-full.txt (every skill in one file)
