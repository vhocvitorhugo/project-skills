# Conteúdo modularizado

Used when the page is shared on X (Twitter):
```html
<meta name="twitter:card" 
  content="summary_large_image" />
<meta name="twitter:title" 
  content="[Twitter title — punchy, 40–60 chars, 
  can differ from title tag]" />
<meta name="twitter:description" 
  content="[Twitter description — conversational tone, 
  100–200 chars]" />
<meta name="twitter:image" 
  content="[image URL placeholder — recommended 
  1200x628px]" />
```

---

## Quality Checklist

Before accepting any variant, verify:

### Title Tag
- [ ] Primary keyword appears in first 3 words
- [ ] Character count is 50–60
- [ ] No keyword duplication within the title
- [ ] Does not start with the brand name 
      (unless homepage)
- [ ] Does not use all caps
- [ ] Reads naturally — not a keyword string

### Meta Description
- [ ] Primary keyword appears in first half 
      of the description
- [ ] Character count is 140–155
- [ ] Any power word or claim is accurate and supported; omit it otherwise
- [ ] Ends with a CTA verb or action phrase
- [ ] Does not duplicate the title tag phrasing
- [ ] Does not use "click here" or passive openers
- [ ] Sentence is complete — does not truncate 
      mid-word near the limit
- [ ] Unique — does not match any other 
      page's meta description

### Social Tags
- [ ] OG title differs from title tag 
      (more creative or conversational)
- [ ] OG description is not a copy-paste 
      of meta description
- [ ] Twitter title is punchy and 
      under 70 characters
- [ ] Image placeholder included for both 
      OG and Twitter

---

## Variant Comparison Table

| Variant             | Chars | Keyword in First Half | Power Words | CTA Verb | Recommended |
|---------------------|-------|-----------------------|-------------|----------|-------------|
| Title V1            | [n]   | ✅ / ❌               | [words]     | —        | ✅ / —      |
| Title V2            | [n]   | ✅ / ❌               | [words]     | —        | — / —       |
| Title V3            | [n]   | ✅ / ❌               | [words]     | —        | — / —       |
| Description V1      | [n]   | ✅ / ❌               | [words]     | [verb]   | ✅ / —      |
| Description V2      | [n]   | ✅ / ❌               | [words]     | [verb]   | — / —       |
| Description V3      | [n]   | ✅ / ❌               | [words]     | [verb]   | — / —       |
````

---

Escape attribute values in generated HTML (including quotes and ampersands), use verified canonical/image URLs, and leave unavailable facts as explicit placeholders. Metadata drafts do not authorize publishing changes.

## Execution Steps

1. Read `page_type` and apply the corresponding 
   copy rules from the Page Type Copy Rules table
2. Extract the single most compelling benefit or 
   outcome from `content_summary` and `usp` — 
   this becomes the lead for Description V1
3. Identify the core question the searcher is asking 
   when they type `primary_keyword` — 
   this becomes the hook for Description V2
4. Find the strongest specific claim, number, or 
   social proof signal from `content_summary` — 
   this becomes the lead for Description V3
5. Write Title V1 — keyword first, benefit second, 
   brand third if `brand_name` provided
6. Write Title V2 — keyword + power word combination, 
   curiosity or urgency angle
7. Write Title V3 — keyword + authority signal or 
   brand, suited to navigational intent
8. Write all three meta description variants using 
   the CTR framework — check character count 
   after every draft
9. Verify no variant ends mid-sentence near 
   the character limit — trim if needed
10. Write OG title and description — 
    these can be more conversational and creative 
    than the SERP versions
11. Write Twitter title and description — 
    punchy, platform-appropriate tone
12. Build the SERP preview block using 
    the recommended title and description
13. Run the full Quality Checklist on all variants
14. Build the Variant Comparison Table
15. State the recommended title and description 
    variant with a one-sentence reason for each

---

## Connected Skills
- Receives output from: `seo-aeo-landing-page-writer`, 
  `seo-aeo-blog-writer`, `seo-aeo-keyword-research`
- Feeds output to: `seo-aeo-content-quality-auditor`

## When to Use

Use when writing or revising title tags, meta descriptions, Open Graph metadata, or Twitter Card metadata for a page.

## Limitations

- Search engines may rewrite snippets, and metadata alone cannot guarantee rankings, click-through rate, or social preview behavior.
