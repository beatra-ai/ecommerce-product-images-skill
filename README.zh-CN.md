# Ecommerce Product Images Skill

[English](./README.md) | 简体中文 | [日本語](./README.ja.md)

> 👉 也看看 [AI Product Photography Skill](https://github.com/beatra-ai/ai-product-photography-skill)

基于真实商品照片和已确认的 SKU 信息，一次规划并做出主图、卖点图、场景图、尺寸图和包装清单图，在 Claude Code、Cursor、Codex、Windsurf、Cline 或 OpenClaw 里直接完成。

> [!IMPORTANT]
> 生成需要 [Beatra](https://beatra.ai?utm_source=github&utm_medium=flagship&utm_campaign=ecommerce-product-images-skill) 账号并消耗积分，安装本身不收费。

| 问题 | 回答 |
| --- | --- |
| **能做什么** | 基于真实商品照片和已确认 SKU 信息，一次规划并制作主图、卖点图、场景图、尺寸展示和包装清单图。 |
| **底层模型** | Qwen Image 3.0、Qwen Image 2.0 Fast、MiniMax H3 Image、Qwen Image 3.0 Pro、Wan Image 2.7 Fast、Qwen Image 2.0 Pro、Wan Image 2.7 Pro、GPT Image 2.5 Flare、GPT Image 2.5 Sunburst、GPT Image 2、Gemini Nano Banana 3 |
| **运行要求** | Python 3.10+，以及能加载 `SKILL.md` 的 Agent |
| **费用** | 安装免费。Beatra 新账号赠送 600 初始积分（不过期）。支持单次购买、不自动续费（国际站 Starter $9.90 含 17,000 积分/30 天，加量包 $5 起永不过期；中国站 ¥29 起）。仅在你明确要求该次生成或批准确认卡后才扣费。 |
| **支持的 Agent** | Claude Code、Cursor、Codex、Windsurf、Cline、OpenClaw |

<p align="center"><img src="assets/hero.webp" width="800" alt="虚构品牌 NORTHLOOP 750 ml 哑光鼠尾草绿保温瓶的四张商品图组（白底主图、瓶盖与瓶颈细节、书桌生活场景、开箱图），均以同一张商品原图为参考生成。由 Beatra AI 生成。"></p>

*虚构品牌 NORTHLOOP 750 ml 哑光鼠尾草绿保温瓶的四张商品图组（白底主图、瓶盖与瓶颈细节、书桌生活场景、开箱图），均以同一张商品原图为参考生成。由 Beatra AI 生成。*

| Skill | Entry point | Version |
| --- | --- | --- |
| [`ecommerce-listing-image-set`](skills/ecommerce-listing-image-set) | [SKILL.md](skills/ecommerce-listing-image-set/SKILL.md) | 0.3.4 |

本仓库由 [beatra-ai/beatra-skills](https://github.com/beatra-ai/beatra-skills/tree/main/skills/ecommerce-listing-image-set) 自动发布，问题请到那里反馈。

该 Skill 也常被称为 `ecommerce-product-images`（安装名为 `ecommerce-listing-image-set`）。

## 安装

直接连接 Beatra 远程 MCP 服务（支持标准 MCP OAuth 浏览器登录授权，SSH/容器环境可用[设备码连接](https://docs.beatra.cn/zh/docs/agent-connect?utm_source=github&utm_medium=flagship&utm_campaign=ecommerce-product-images-skill)）：

```bash
claude mcp add --transport http beatra https://mcp.beatra.ai/mcp
```

使用 [`skills`](https://skills.sh) CLI：

```bash
npx skills add beatra-ai/ecommerce-product-images-skill
```

作为 Claude Code 插件：

```bash
claude plugin marketplace add beatra-ai/ecommerce-product-images-skill
claude plugin install ecommerce-listing-image-set@ecommerce-product-images-skill
```

作为 Codex 插件：

```bash
codex plugin marketplace add beatra-ai/ecommerce-product-images-skill
codex plugin add ecommerce-listing-image-set@ecommerce-product-images-skill
```

作为 GitHub Copilot CLI 插件：

```bash
copilot plugin marketplace add beatra-ai/ecommerce-product-images-skill
copilot plugin install ecommerce-listing-image-set@ecommerce-product-images-skill
```

作为 Gemini CLI 扩展：

```bash
gemini extensions install https://github.com/beatra-ai/ecommerce-product-images-skill
```

作为 Antigravity CLI 插件：

```bash
agy plugin install https://github.com/beatra-ai/ecommerce-product-images-skill
```

使用 GitHub CLI：

```bash
gh skill install beatra-ai/ecommerce-product-images-skill ecommerce-listing-image-set
```

也可以克隆本仓库，把 `skills/ecommerce-listing-image-set` 复制到 `~/.claude/skills/`（Claude Code）、`~/.cursor/skills/`（Cursor）、`~/.agents/skills/`（Codex）、`~/.codeium/windsurf/skills/`（Windsurf）、`~/.cline/skills/`（Cline）或 `~/.openclaw/skills/`（OpenClaw）。

或者把下面这段话发给你的 Agent：

```text
从 https://github.com/beatra-ai/ecommerce-product-images-skill 安装 ecommerce-listing-image-set skill（目录 skills/ecommerce-listing-image-set），然后按它的 SKILL.md 连接我的 Beatra 账号。
```

干净环境实测通过：Antigravity CLI (2026-11-09)。

## 效果示例

<p align="center"><img src="assets/demo-2.webp" width="800" alt="厨房桌上一只虚构品牌 NORTHLOOP 保温瓶的商品原图（这张原图本身也是为演示 AI 生成的），与据此生成的白底主图并排，瓶形、颜色和标签文字保持一致。由 Beatra AI 生成。"></p>

*厨房桌上一只虚构品牌 NORTHLOOP 保温瓶的商品原图（这张原图本身也是为演示 AI 生成的），与据此生成的白底主图并排，瓶形、颜色和标签文字保持一致。由 Beatra AI 生成。*

在你的 Agent 里这样说：

```text
这是我用手机拍的 NORTHLOOP 保温瓶放在厨房餐桌上的照片（./bottle-table.jpg）。用它规划并做出这套商品图：先出白底主图，再出瓶盖与瓶颈细节、书桌生活场景和开箱图，瓶形、哑光鼠尾草绿和标签文字都不要变。
```

提示词：

```text
[before] Casual smartphone photo taken by a small online seller of their own product: one insulated stainless steel water bottle standing upright on a light oak kitchen table next to a window. The bottle has a matte sage green powder-coated body, a straight cylindrical shape with softly rounded shoulders, a brushed stainless steel neck ring, and a matte sage green screw cap with a short brushed steel carry loop on top. On the front of the body, printed in small white bold sans-serif capital letters, is the exact word "NORTHLOOP", and directly below it in smaller white capitals the exact text "750 ml". Nothing else is written anywhere on the bottle. The bottle is shown front-on at a slight angle, a little off center, with a kitchen wall softly out of focus behind it. Plain daylight from the window, slightly flat phone-camera colors, mild noise, honest amateur product snapshot. Photorealistic, no people, no other text or logos anywhere. ||| [after] Create slot 1, the clean product hero for a marketplace listing. Image 1 is the exact verified SKU. Preserve its matte sage green body, straight cylindrical shape with softly rounded shoulders, brushed stainless steel neck ring, matte sage green screw cap with brushed steel carry loop, and the small white printed text "NORTHLOOP" with "750 ml" directly below it, exactly as they appear in image 1, with no other text on the bottle. Show the single bottle upright, centered, front-on at eye level with the text facing the camera, on a pure white seamless background with a soft contact shadow, the bottle filling about three quarters of the frame height. Soft diffused daylight from the upper left, gentle natural shadows, a calm muted palette of sage, warm white, and light oak, crisp photorealistic product focus, the bottle as the clear focal point of the frame.
```

## 输入与输出

| | 类型 | 格式 | 规格 |
| --- | --- | --- | --- |
| **输入** | 图片：真实商品照片 | JPG、PNG、WEBP | — |
| **输入** | 文本：SKU 信息 | — | — |
| **输出** | 图片：上架套图（主图、卖点图、细节图、场景图、尺寸图和包装清单图） | PNG | 单次 4–8 张；2K；画幅 1:1；可编辑 |

## 技术规格与输出限制

截至 2026-12-09。实时列表：https://docs.beatra.ai/zh/docs/models

- **上传** — 单个文件最大 100 MB；同时适用下方各模型的输入限制
- **图生图** — 11 个模型（Qwen Image 3.0、Qwen Image 2.0 Fast、MiniMax H3 Image、Qwen Image 3.0 Pro、Wan Image 2.7 Fast、Qwen Image 2.0 Pro、Wan Image 2.7 Pro、GPT Image 2.5 Flare、GPT Image 2.5 Sunburst、GPT Image 2、Gemini Nano Banana 3）；PNG；单次最多 4 张；画布最大 67.1 MP
  - 67.1 MP（8K 档）：Gemini Nano Banana 3（单次 1 张）
  - 输入图片：单次最多 4 张，每张 10–20 MB；BMP、GIF、JPEG、PNG、TIFF、WEBP
- **图片编辑** — 8 个模型（Qwen Image 3.0、Qwen Image 2.0 Fast、MiniMax H3 Image、Qwen Image 3.0 Pro、Wan Image 2.7 Fast、Qwen Image 2.0 Pro、Wan Image 2.7 Pro、Gemini Nano Banana 3）；PNG；单次最多 4 张；画布最大 67.1 MP
  - 67.1 MP（8K 档）：Gemini Nano Banana 3（单次 1 张）
  - 输入图片：单次最多 4 张，每张 10–20 MB；BMP、GIF、JPEG、PNG、TIFF、WEBP

## 为什么用 Beatra，而不是直接调用模型 API

- **一个账号用到本 skill 的全部模型** — 图生图 11；图片编辑 8（Qwen Image 3.0、Qwen Image 2.0 Fast、MiniMax H3 Image、Qwen Image 3.0 Pro、Wan Image 2.7 Fast、Qwen Image 2.0 Pro、Wan Image 2.7 Pro、GPT Image 2.5 Flare、GPT Image 2.5 Sunburst、GPT Image 2、Gemini Nano Banana 3）（截至 2026-12-09），一次 Beatra 登录即可使用，不必分别管理各家模型的 key。
- **花不花钱由你决定** — 只有你明确要求这次生成，或批准显示实时积分估算的确认卡后才会付费。
- **先策划，再生成** — skill 先帮你规划、指导和检查，再在 Beatra 上生成。
- **文件可以核验** — `skills/` 下的每个文件都与 cdn.beatra.ai 上的发布归档逐字节一致，每次推送前用 SHA-256 校验；另外只多一个 `install-source.json`，标明这份来自 GitHub。
- **更新由你掌控** — 不含自更新程序；用安装时的工具更新。
- **在你的 Agent 里运行** — Claude Code、Cursor、Codex、Windsurf、Cline、OpenClaw。

## 你能得到什么

- **从主图到详情图整套规划** — 覆盖主图、卖点、细节、场景、尺寸或比例与包装内容，避免多张图重复同一信息。
- **一个 SKU，一套视觉方向** — 每张图里都是同一件商品，颜色、材质、图案、比例和品牌表现保持一致。

## 适用场景

- **平台新品上架** — 为 Amazon、Etsy 等平台准备从主图到细节图的有序上架序列。
- **Shopify 店铺商品图** — 用统一套图展示商品本身、核心利益、尺寸、使用场景和包装内容。
- **存量商品图更新** — 以当前商品信息和照片为依据，替换风格不一致的旧图。

## 常见问题

### 套图可以包含哪些图片？

可根据上架需要选择主图、卖点图、细节图、场景图、尺寸或比例展示图，以及包装清单图。

### 需要提供哪些商品信息？

具体是哪款商品，以及规格、可见细节、尺寸和包装内容，这样每张图都按实物来画。

### 可以只精修其中一张吗？

可以。可对其中一张图做聚焦修改，同时以整套图的商品和视觉方向为依据。

## 更新与安全

自 2026 年 10 月的版本起，本 skill 不再包含自更新程序：它只运行你安装的文件，从不自行替换。
请用安装时的工具更新——`npx skills update ecommerce-listing-image-set` 或 `gh skill update ecommerce-listing-image-set`。
详见 skill 内的 `references/updates-and-security.md`。

## 许可证

本仓库的 Skill 文件（`SKILL.md`、参考文档和脚本）与本 README 采用 [MIT-0](LICENSE) 许可：可自由使用、修改和再分发，包括商用，无需署名。

内容生成在 Beatra 云端完成，适用 [Beatra 服务条款](https://www.beatra.cn/terms?utm_source=github&utm_medium=flagship&utm_campaign=ecommerce-product-images-skill)。

## 相关链接

- Skill 详情页 — https://www.beatra.cn/skills/ecommerce-listing-image-set?utm_source=github&utm_medium=flagship&utm_campaign=ecommerce-product-images-skill
- 官网 — https://www.beatra.cn?utm_source=github&utm_medium=flagship&utm_campaign=ecommerce-product-images-skill
- 文档 — https://docs.beatra.cn?utm_source=github&utm_medium=flagship&utm_campaign=ecommerce-product-images-skill
- 控制台 — https://console.beatra.cn
- 给 AI Agent 读的说明 — https://www.beatra.cn/llms.txt （索引）· https://www.beatra.cn/llms-full.txt （全部 skill 合成一个文件）

- 微信小程序 — 国内用户微信扫码使用

<img src="assets/beatra-mini-program-qr.jpg" alt="Beatra 微信小程序码" width="160">
