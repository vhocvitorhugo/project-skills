# Conteúdo modularizado

1. Copy each `<script>` block above
2. Paste inside the `<head>` tag of your HTML —
   after the `<title>` tag, before `</head>`
3. One script block per schema type —
   multiple types may also be combined in an @graph with stable @id links
4. Test immediately using Google's Rich Results
   Test: https://search.google.com/test/rich-results
5. Test using Schema.org Validator:
   https://validator.schema.org
6. After deploying, request re-indexing in
   Google Search Console

---

## Testing Checklist

- [ ] All required fields populated for each schema type
- [ ] No placeholder text left in any field
- [ ] All URLs are absolute (https://...) not relative (/page)
- [ ] Date fields use ISO 8601 format (YYYY-MM-DD)
- [ ] Price uses decimal format (e.g. 49.00 not $49)
- [ ] Currency uses ISO 4217 code (USD not $)
- [ ] FAQPage reflects real visible questions and answers
- [ ] Serialize JSON safely and escape < as \u003c when embedding to prevent a closing script tag from ending the block
- [ ] Every script block or @graph parses correctly
- [ ] Tested in Google Rich Results Test ✅
- [ ] Tested in Schema.org Validator ✅
````

---

## References Folder

The `references/` folder contains illustrative, unvalidated
JSON-LD templates for all supported schema types.
The script uses these as base structures and
populates them with page data.
````
references/
├── faq-schema.json
├── article-schema.json
├── product-schema.json
├── review-schema.json
├── aggregate-rating-schema.json
├── howto-schema.json
├── breadcrumb-schema.json
├── organization-schema.json
├── webpage-schema.json
└── website-schema.json
````

Each template contains all required and recommended
fields with placeholder values in this format:
`"{{field_name}}"`. No schema_builder.py is bundled. Build typed objects and serialize them; do not use textual substitution. Array/object fields must remain arrays/objects, not quoted JSON strings.

---

## Execution Steps

1. Read `page_type` and `schema_types` —
   if `schema_types` is empty, recommend the
   appropriate types based on `page_type` using
   the Schema Type Menu before proceeding
2. For each requested schema type, load the
   corresponding template from `references/`
3. Map all fields from `page_data` to the
   template placeholders
4. Check every required field against the
   Rich Result Eligibility Rules —
   flag any missing required field as an issue
   before outputting
5. Check every recommended field — flag as
   a warning if missing but do not block output
6. Validate all URLs are absolute,
   all dates are ISO 8601,
   all prices are decimal format
7. Generate one clean `<script>` block
   per schema type
8. Build the Validation Summary table
9. List all issues with severity and exact fix instructions
10. Write Implementation Instructions
    and Testing Checklist
11. Populate the selected reference template from supplied page data, validate required fields, and show unresolved placeholders as blocking issues. Use a project-provided schema helper only as a supplementary check; never emit fabricated review, rating, or product claims.

---

## Connected Skills
- Receives output from: `seo-aeo-landing-page-writer`,
  `seo-aeo-blog-writer`, `seo-aeo-content-quality-auditor`,
  `seo-aeo-internal-linking`
- Feeds output to: orchestrator workflow —
  final step before publish checklist

## When to Use

Use when adding or validating JSON-LD structured data for a page and the supplied visible content supports the selected schema type.

## Limitations

- Structured data must match visible, truthful page content; valid JSON-LD does not guarantee rich results, indexing, or display.
