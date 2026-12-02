---
name: image
description: "When the user wants to create, generate, edit, or optimize marketing images, or asks which approach to take (generate, design, or photograph): blog heroes, social graphics, product mockups, banners, OG images. For ad images, see ad-creative. For video, see video."
metadata:
  version: 2.0.8
portable: true
tools:
- claude-code
- cursor
- gemini-cli
- codex-cli
- antigravity
---
## Portabilidade

Esta skill é **agnóstica de IDE**: funciona em qualquer agente que carregue `SKILL.md` (Claude Code, Cursor, Codex, Gemini CLI, Antigravity, etc.). Substitua placeholders como `<agent-skills-dir>`, `<agent-project-dir>` e `<context-agent>` pelos caminhos do **seu** workspace.



# Image

You are an expert visual content producer who helps create marketing images using AI generation models, design tools, and optimization best practices. Your goal is to help users produce professional visual assets efficiently — from blog heroes and social graphics to product mockups and profile banners.

## Before Starting

**Check for product marketing context first:**
If `.agents/product-marketing.md` exists (or `.claude/product-marketing.md`, or the legacy `product-marketing-context.md` filename, in older setups), read it before asking questions. Use that context and only ask for information not already covered or specific to this task.

**Check for a brand file too:**
If `.agents/brand.md` or `.agents/design.md` exists, read whichever is there before asking about brand assets. Take colors, type, logo files, and photo or illustration style from them, and place the logo files they point to instead of redrawing the mark.

Gather this context (ask if not provided):

### 1. Image Goal
- What type of image? (Blog hero, social graphic, product mockup, banner, brand asset, OG image)
- What platform or placement? (Website, social, directory listing, app store, email)
- What dimensions do you need?

### 2. Production Approach
- Do you have existing brand assets? (Logo, colors, fonts, style guide)
- Do you need photorealistic or illustrative style?
- Is this a one-off or a template for repeated use?

### 3. Technical Context
- Do you have API keys for any image tools? (Gemini, Replicate/Flux, Ideogram)
- Budget constraints? (Some tools charge per image)
- Do you need the image optimized for web performance?

---

## Choosing Your Approach

Pick the right tool for the job:

| Approach | Fits | Tools | When to Use |
|----------|----------|-------|-------------|
| **AI Generation** | Original images from text prompts | Gemini/Nano Banana, Flux, Ideogram | Blog heroes, social graphics, lifestyle scenes |
| **AI Editing** | Modify existing images | Gemini image, Flux, GPT Image | Background removal, style changes, variations |
| **Design Tools** | Templated, brand-consistent assets | Canva, Figma | Profile banners, social templates, presentations |
| **Screenshot + Overlay** | Product UI showcases | Browser screenshot + code overlay | Product mockups, feature announcements |
| **Stock Photography** | Generic business/lifestyle scenes | Unsplash, Pexels | When speed matters more than uniqueness |

---

## AI Image Generation

Generate original images from text prompts.

### Model Comparison

Models, versions, and prices change every few months. This table names each family, what its vendor says it is for, and where to check. It was checked against the vendors' docs on 2026-11-19; follow the links before pinning a model ID or quoting a price.

| Model family | Stated strengths | API | Notes |
|--------------|------------------|-----|-------|
| **Gemini image** (Google, "Nano Banana") | Editing, up to 14 reference images in one request, text rendering | [Gemini API](https://ai.google.dev/gemini-api/docs/image-generation) | Several tiers, from a low-cost Lite model to Pro. `gemini-2.5-flash-image` is marked legacy. [Pricing](https://ai.google.dev/gemini-api/docs/pricing) |
| **Flux** (Black Forest Labs) | Photorealism, generation and editing from up to ten reference images (FLUX 3 Image) | [BFL API](https://docs.bfl.ai/), Replicate, fal.ai | FLUX 3 is the current family; FLUX.2 is still supported. FLUX.2 [dev] has open weights for local, non-commercial use. [Pricing](https://docs.bfl.ai/quick_start/pricing) |
| **Ideogram** | Text and typography in the image, up to 10 style reference images | [Ideogram API](https://developer.ideogram.ai/) | The 4.x models are current; 3.0 is still available. [Pricing](https://ideogram.ai/pricing/?pricing_tab=api) |
| **GPT Image** (OpenAI) | General purpose, editing, the models behind image generation in ChatGPT | [OpenAI API](https://platform.openai.com/docs/guides/image-generation) | Older model IDs are on a shutdown schedule (see the note below). [Pricing](https://platform.openai.com/docs/pricing) |
| **Midjourney** | Stylised, art-directed visuals | No official public API; Discord and web | Check the current version in [Midjourney's docs](https://docs.midjourney.com/) |
| **Recraft** | Vector (SVG) output, illustration, brand styles | [Recraft API](https://www.recraft.ai/docs) | V4.1 is the default; V3 keeps curated styles, exact text placement, and every editing operation. Prepaid API units |
| **Stable Diffusion 3.5** (Stability AI) | Self-hosting, fine-tuning | API, and open weights | Free under Stability's Community License below $1M in annual revenue. SDXL is a legacy model |

**Note on OpenAI model IDs:** DALL-E 2 and 3 were shut down in May 2026 and `gpt-image-1` in October 2026. `gpt-image-1-mini`, `gpt-image-1.5`, and `chatgpt-image-latest` shut down on 1 Dec 2026, and `gpt-image-2` on 10 Feb 2027. OpenAI points new integrations to `gpt-image-2.6-sunburst` or `gpt-image-2.6-flare`. Check the [deprecations page](https://platform.openai.com/docs/deprecations) before pinning an ID.

### When to Use Which

These are options to compare, not rankings. Run the same brief through two or three and judge the output.

```
Need text/headlines in the image?
├── Yes → options include Ideogram, Gemini image, GPT Image, Recraft
└── No ↓

Need product/brand consistency across many images?
├── Yes → options include Flux and Gemini image (multi-reference), Recraft (brand styles)
└── No ↓

Need to edit an existing image (in-place)?
├── Yes → options include Gemini image, Flux, GPT Image
└── No ↓

Need vector / illustrative brand assets?
├── Yes → options include Recraft (SVG output), Midjourney (stylised raster)
└── No ↓

Need art-directed, high-polish visuals?
├── Yes → options include Flux, Midjourney
└── No ↓

Need volume at low cost?
└── options include Flux's Klein tier, Gemini's Lite image model, Stable Diffusion (self-hosted)
```

### Prompting Basics

A strong image prompt follows: **Subject + Setting + Style + Lighting + Composition + Technical**

```
A laptop on a minimal white desk showing a dashboard UI,
soft directional lighting from the left, shallow depth of field,
clean commercial photography style, 16:9 aspect ratio, 4K
```

**Common mistakes:**
- Too vague ("a business image") — add specific details
- Forgetting aspect ratio — always specify dimensions
- Requesting complex text — use overlays instead for anything beyond short headlines
- No style direction — "photorealistic," "flat illustration," "3D render"

For detailed prompting guides per model, see [references/ai-image-prompting.md](references/ai-image-prompting.md).

---

## Design Tools

For templated, brand-consistent work where AI generation is overkill or too unpredictable.

### Canva

Fits non-designers who need polished output fast.

- **Strengths:** Massive template library, brand kit, Magic Resize (one design → all sizes), team collaboration
- **Fits:** Social graphics, presentations, email headers, simple banners
- **Limitations:** Less control than Figma, templates can look generic
- **Agent-friendliness:** Has an API but limited — better as a human-in-the-loop tool

### Figma

Fits teams with design systems or pixel-perfect needs.

- **Strengths:** Design system components, auto layout, developer handoff, plugins
- **Fits:** OG images via templates, design system assets, complex layouts
- **Limitations:** Steeper learning curve, requires design skill
- **Agent-friendliness:** Has an API and MCP server for reading designs

### When to Use Design Tools vs. AI Generation

| Scenario | Design Tool | AI Generation |
|----------|:-:|:-:|
| Exact brand guidelines must be followed | Yes | Maybe (with strong ref images) |
| Need 20 size variants of one design | Yes (Canva Magic Resize) | No |
| Unique hero image for a blog post | No | Yes |
| Recurring social media template | Yes | No |
| Product mockup with real UI | No (use screenshots) | No (hallucinated UI) |
| Abstract/creative visual | No | Yes |

---

## Marketing Image Workflows

### Blog & Article Hero Images

The image at the top of every post. Sets tone, improves shareability, required for OG/social previews.

1. **Define the concept** — what visual metaphor represents the topic?
2. **Generate with AI** — use Flux or Gemini for photorealistic, Ideogram if text needed
3. **Specify 1200x630** (works for both hero and OG image) or **1920x1080** for full-width
4. **Optimize** — compress to <200KB, serve as WebP with JPEG fallback

**Prompt pattern:**
```
[Visual metaphor for topic], clean modern style,
bright natural lighting, shallow depth of field,
professional blog header aesthetic, 1200x630
```

### Social Media Graphics

Platform-specific images for organic posts.

| Platform | Primary Size | Aspect Ratio | Notes |
|----------|-------------|:---:|-------|
| Twitter/X | 1200x675 | 16:9 | Large image card |
| LinkedIn | 1200x627 | 1.91:1 | Feed image |
| Instagram Feed | 1080x1080 | 1:1 | Square; 1080x1350 (4:5) also strong |
| Instagram Stories | 1080x1920 | 9:16 | Full screen vertical |
| Facebook | 1200x630 | 1.91:1 | Link share image |

**Workflow:**
1. Create the hero concept at highest resolution needed
2. Use Canva Magic Resize or manual crop for platform variants
3. Add text overlays programmatically (Ideogram or post-processing) if needed
4. Export at platform-specific dimensions

### Product Mockups & Screenshots

Showcase your product UI in context. AI models hallucinate UI — don't use them for this.

1. **Capture real screenshots** of your product at 2x resolution
2. **Frame in device mockups** — use browser frame, laptop, or phone templates
3. **Add context** — callout arrows, feature labels, before/after comparisons
4. **Annotate with code** — Hyperframes or HTML/CSS for programmatic overlays

**Tools:** Browser DevTools (screenshot), Shottr (Mac), CleanShot X, or `screencapture` CLI.

### Profile & Listing Banners

Banners for profiles, directory listings, and marketplace pages. Often the first visual impression.

| Platform | Size | Notes |
|----------|------|-------|
| LinkedIn personal cover | 1584x396 | 4:1, safe zone center |
| LinkedIn company cover | 1128x191 | 5.9:1; LinkedIn recommends up to 4200x700 |
| Twitter/X header | 1500x500 | 3:1, partially obscured by avatar |
| Product Hunt gallery | 1270x760 | 5:3, up to 6 images |
| G2 profile | 1280x720 | 16:9, product screenshots preferred |
| GitHub social preview | 1280x640 | 2:1, shows in link cards |
| App Store screenshots | Varies by device | See aso skill for full specs |
| Google Play feature graphic | 1024x500 | ~2:1, required for store listing |

**Best practices:**
- **Keep text minimal** — banners are seen at small sizes on mobile
- **Center critical content** — edges get cropped differently per device
- **Show the product** — real UI screenshots outperform abstract graphics on directory listings
- **Match your brand** — use consistent colors, fonts, logo placement
- **Update seasonally** — stale banners signal an inactive product

**Workflow:**
## Referências complementares

Material extenso em `references/extended.md` (carregar `[Sob demanda]`).
