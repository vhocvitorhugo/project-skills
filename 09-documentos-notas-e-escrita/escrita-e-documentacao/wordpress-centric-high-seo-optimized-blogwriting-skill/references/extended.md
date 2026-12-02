# Conteúdo modularizado

3. Schema Markup (if requested)

When a batch mode is selected, return only the requested component(s).

---

## Batch Output Options

Use batch mode when the user requests individual components separately.

### Batch 1 — Blog Post Only
Full blog post from title to conclusion. No SEO metadata, schema, or image SEO.

### Batch 2 — SEO Metadata
Yoast SEO elements only:
- Focus keyphrase
- SEO title
- Slug
- Meta description
- Social title
- Social description
- Suggested internal links
- Suggested external link types

### Batch 3 — Image SEO
Image SEO assets only:
- Featured image concept
- Supporting image concepts
- Alt text, title, caption, description, and placement for each

### Batch 4 — Schema Markup
JSON-LD schema only:
- `BlogPosting` schema
- `FAQPage` schema

---

## SEO Section (Yoast)

*Generate only if the user requested Yoast SEO elements.*

Provide:
- Focus Keyphrase
- SEO Title
- Slug
- Meta Description
- Social Title
- Social Description

If reliable, cited market sources were reviewed, append:
> Data accurate as of [Month Year] based on cited market research.

If no reliable sources were reviewed, omit this line entirely.

---

## Schema Markup

*Generate only if the user requested schema markup.*

Provide clean JSON-LD for:
- `BlogPosting`
- `FAQPage`

Use placeholder URLs where actual URLs are unavailable.

---

## Best Practices

- Write short, direct sentences.
- Use `|` markdown syntax for clean, readable tables.
- Place the Truth Box immediately after the introduction for maximum engagement.
- Use `#`, `##`, and `###` for headings — never number them.
- Avoid hyphen bullets in the contents section.

---

## Limitations

- This skill does not replace expert review, fact-checking, or environment-specific validation.
- Stop and ask for clarification if required inputs, permissions, or scope boundaries are unclear.
- Use this skill only for tasks that match the scope described above.

---

## Security and Safety Notes

- This skill is limited to content generation. It does not execute shell commands or mutate system state.
- Ensure any generated JSON-LD is properly escaped before use in a programmatic context.

---

## Common Pitfalls

**Primary keyword missing from alt text**
Describe the actual image. Use empty alt text for purely decorative images; do not force a keyword into unrelated images.

**AI-sounding or repetitive tone**
Revisit the Writing Rules. Shorten sentences, vary structure, and remove filler phrases.

---

## Related Skills

- `@seo-plan` — High-level SEO strategy before writing
- `@seo-content` — Broader SEO content optimization across platforms
- `@copywriting` — General professional writing and marketing copy

A source quota does not establish accuracy: cite sources supporting each material claim and disclose unresolved conflicts. Placeholder URLs must be replaced before publication. FAQPage markup can describe visible FAQs but Google FAQ rich results are restricted to eligible authoritative government/health sites; schema validity does not promise search display. Content generation does not authorize WordPress publication.
