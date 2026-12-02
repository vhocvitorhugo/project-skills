# Conteúdo modularizado

| Usage Approved | Text | Leave as Text |
| Usage Not Approved | Text | Leave as Text. The misuse list |
| Source | Text | Leave as Text. Where the file or the licence came from |
| Rights Owner | Text | Leave as Text. Not the designer - the copyright holder |
| Licence | Text | Leave as Text. Name it: Unsplash licence, OFL, CC BY 4.0, owned outright |
| Trademark Status | Select (add options after import) | Convert to Select, add options: "Not searched", "Searched - no conflict identified in stated scope", "Application filed", "Registered", "Conflicting mark found", "Unknown" |
| Version | Text | Leave as Text |
| Status | Select (add options after import) | Convert to Select, add options: "Draft", "In review", "Approved", "Retired" |
| Notes | Text | Leave as Text |
```

The rows above are documentation examples only. Emit empty templates unless the user explicitly requests examples. Rights fields the user has not confirmed are
`Unknown` or `Not searched` - never assumed clear.

## Field Reference

| # | Field | Type | SQL | JSON Schema | Notion | CSV example |
|---:|---|---|---|---|---|---|
| 1 | Asset ID | `id` | `BIGINT PRIMARY KEY` | `integer` | Text or Notion auto-ID | `(blank)` |
| 2 | Asset Name | `text` | `VARCHAR(255)` | `string` | Text | `Example Retail primary mark` |
| 3 | Asset Type | `select` | `VARCHAR(100)` | `string` | Select | `Logo` |
| 4 | Format | `select` | `VARCHAR(100)` | `string` | Select | `SVG and PNG` |
| 5 | Dimensions | `text` | `VARCHAR(100)` | `string` | Text | *(blank)* |
| 6 | Aspect Ratio | `text` | `VARCHAR(50)` | `string` | Text | *(blank)* |
| 7 | Colour Mode | `select` | `VARCHAR(100)` | `string` | Select | `CMYK and RGB` |
| 8 | Background Variant | `select` | `VARCHAR(100)` | `string` | Select | `Light and dark` |
| 9 | Minimum Size | `text` | `VARCHAR(50)` | `string` | Text | *(blank)* |
| 10 | Clear Space | `text` | `VARCHAR(255)` | `string` | Text | *(blank)* |
| 11 | Placement | `long_text` | `TEXT` | `string` | Text | *(blank)* |
| 12 | Usage Approved | `long_text` | `TEXT` | `string` | Text | *(blank)* |
| 13 | Usage Not Approved | `long_text` | `TEXT` | `string` | Text | *(blank)* |
| 14 | Source | `text` | `VARCHAR(255)` | `string` | Text | *(blank)* |
| 15 | Rights Owner | `text` | `VARCHAR(255)` | `string` | Text | *(blank)* |
| 16 | Licence | `text` | `VARCHAR(255)` | `string` | Text | *(blank)* |
| 17 | Trademark Status | `select` | `VARCHAR(100)` | `string` | Select | `Not searched` |
| 18 | Version | `text` | `VARCHAR(50)` | `string` | Text | `1.0` |
| 19 | Status | `select` | `VARCHAR(50)` | `string` | Select | `Draft` |
| 20 | Notes | `long_text` | `TEXT` | `string` | Text | *(blank)* |

## Select Options

**Asset Type** - a starting set. `Photograph` and `Product Image` are separated because a
product image is repeatable and needs a consistent framing, while a photograph of a
premises is one-off.

```
Logo | Logo Variant | Icon | Illustration | Photograph | Product Image | Pattern | Graphic | Video Still | Document Cover
```

**Format**

```
SVG | EPS | PNG | JPG | WebP | PDF | AI | MP4
```

**Colour Mode**

```
RGB | CMYK | Greyscale | One colour | Duotone
```

**Background Variant** - tells the designer which version of the mark to reach for.

```
Light | Dark | Transparent | Coloured | Photographic
```

**Trademark Status** - `Unknown` and `Not searched` are different: the first means nobody
knows, the second means nobody looked. Both are honest answers.

```
Not searched | Searched - no conflict identified in stated scope | Application filed | Registered | Conflicting mark found | Unknown
```

**Status**

```
Draft | In review | Approved | Retired
```

## Relations

None. This table is standalone. Photo consent records, if the business keeps them
separately, are referenced from `Notes` by their document number - confirm with the
business before making that a live relation.

## Examples

**Prompt**

```
We have a logo someone made in Canva about three years ago. We cannot find the file, it
is on the shopfront, and we are now printing visiting cards.
```

**Context first** - one question per message, nothing already answered:

> **Q:** What is the business called, and what does one line of it actually do?
> **A:** Example Retail, home and kitchen goods.
>
> **Q:** Where is the current logo used - sign, vehicle, invoices, anything else?
> **A:** Shopfront and the invoices.
>
> **Q:** Has anyone checked whether the name is already registered as a trademark?
> **A:** No.
>
> **Q:** Do the cards need to match the shopfront, or can the mark change?
> **A:** It can change, but the sign cannot - that is expensive.

**Recommended next step** - offered, not built:

> One mark, derived to work on the sign and on a 55x90mm card, with a trademark search run
> before any drawing starts. Then three variants - full colour, one colour, and a small
> size version for a favicon - with clear space and a minimum size written down once, and
> the whole set in an asset register so nobody stretches it again.
>
> Workflow: Name and mark searched → Direction chosen → Master mark drawn → Required
> variants derived → Clear space and minimum size set → Digital and print masters exported →
> Register approved and versioned
>
> Want the CSV, SQL DDL, JSON Schema and Notion mapping for this?

## Best Practices

- Run the trademark search before designing. USPTO, EUIPO, IP India or the national IP
  office; WIPO's Global Brand Database covers several at once. It is free.
- A mark needs three variants, not one: full colour, single colour, and a simplified
  version for small sizes. Anything more is a decision to defer.
- Set clear space in a unit of the mark itself, so it scales. "One cap-height on all sides"
  survives a resize; "5mm" does not.
- Set a minimum size and record it. Below that, the small-size variant is used instead of
  the master.
- Keep an editable master. The Canva-file problem is the normal outcome, not the exception.
- Rights in writing. If a designer made it, record a legally effective assignment or license covering the intended use; formalities, signatures and electronic communications vary by jurisdiction, so do not assume payment or an email establishes ownership.
- Photograph the real premises and the real people. Stock beats nothing, but it never beats
  the actual shopfront, and a phone photo with good light can be suitable when rights, privacy and quality requirements are met.
- Assess the applicable lawful basis and likeness/model-release requirements for identifiable people; record the actual permission where required, and keep the consent record next to the
  image reference. A face on a website is a data-protection question as well as a
  permissions one.
- Export SVG as the master for anything that scales, PNG at 1x/2x/3x for the web, and CMYK
  for print. Never upscale a raster logo.
- Keep a one-page "logo misuse" sheet next to the files. Most of what looks like a bad
  logo is a stretched, rotated or recoloured one.
- Derive all four artifacts from the field list in this file, never by hand.
- If the user requests an example row, keep it obviously fake so nobody imports it as a real asset.

## Limitations

- This skill produces a register and a specification. It does not draw, and it cannot
  attach a vector file.
- A trademark search is a screening step, not a legal opinion, and it is not a
  registration. `Trademark Status` records what stage the business is at.
- It cannot confirm a stock licence. `Licence` records what the business says the licence
  is; verifying the photographer's actual terms is the business's action.
- Vector artwork for embroidery, laser engraving and small-format print has constraints
  (minimum stroke width, no gradients, few colours) that this table does not model.
- "Does this logo look good" is not a question this skill answers. It answers whether the
  mark is being used within its own rules.
- The register tracks files. It is not a DAM, and it does not store the binaries.
- Rebranding cost, rollout sequencing and internal re-training are out of scope.
- Legal review of the final mark before launch is still required.

## Security & Safety Notes

- Never invent a designer credit, a licence name, a trademark number or a registration
  status. `Unknown` and `Not searched` are correct answers.
- Never assert that a name is available to trademark. Say that a search has not been run.
- Local reads, generation commands, and validation are part of a requested artifact build.
  External writes, messages, provisioning, and publication require authorization for that
  action and target; existing explicit authorization does not need to be repeated.
- If the user pastes an existing brand guideline or an unreleased product, note that it
  stays in the conversation and should be deleted if it is confidential.
- Personal data on a photograph - faces, name badges, plates, screens - is a data
  protection question. Flag it; do not decide it.
- A person's likeness used commercially can need a release. Treat consent as a required
  field, not a nice-to-have.

## Common Pitfalls

- **Problem:** a static mapping is described as a completed workspace build.
  **Solution:** deliver manual mappings without a connection; claim a live change only
  after the authorized tool operation succeeds.
- **Problem:** asked all five questions in one message.
  **Solution:** ask one, wait, and drop any the first answer already covered.
- **Problem:** a logo was designed before the name was checked, and the name is taken.
  **Solution:** the mark is redone. A search may reduce risk but its duration, cost and scope vary; obtain qualified review before relying on clearance.
- **Problem:** the mark is stretched on a banner and blurred on a business card.
  **Solution:** that is a missing clear-space and minimum-size rule. Both are columns here.
- **Problem:** the same logo exists in six files with six different blues.
  **Solution:** version the asset, and make `Status` = `Approved` the only one that ships.
- **Problem:** a stock photo was used and the licence was for personal use only.
  **Solution:** `Licence` is a required column, and "personal use only" is not a licence
  for a business website.
- **Problem:** the register has assets but no owner and no review date, so it is never
  updated.
  **Solution:** `Last Reviewed` is not in the displayed schema; add explicit review-date/owner fields consistently to all requested formats if required, or maintain an external review log.
- **Problem:** all four artifacts drift apart.
  **Solution:** derive all four from the field list in this file, never by hand.
- **Problem:** Notion import shows every column as Text.
  **Solution:** that is expected. Apply the property mapping table once, after import.

## Related Skills

- @brand-growth-system-builder - routes to this skill and the other 12 brand and growth modules.
- @design-theme-guide - the colour and type tokens this module's assets must use.
- @brand-kit-print-collateral - where the mark gets onto letterhead, cards and folders.
- @free-design-resources - icon sets, illustration libraries, stock photography, and the
  trademark search databases.
- @gbp-local-seo-intent - the profile photos and the store-front shots, which are the
  highest-value images the business owns.
- @presentation-deck - the mark on slides, and the misuse rules that apply there too.
- @social-media-setup - per-platform avatar and cover crops of the same master.

## Reusable Prompt

```
I need a logo and an image library for my business - the mark, its variants, and the
photography and icons we are allowed to use.
Ask me one short question at a time, and only about what I have not already told you.
Never invent a designer credit, a licence or a trademark status. Then recommend the
smallest asset set that fits, including a trademark search before any drawing, and wait
for me to ask before you build it.
When I ask, output CSV, SQL DDL, JSON Schema and a Notion property mapping. Data only.
```

## Rights and asset-model boundaries

A search result is limited evidence, not worldwide clearance or ownership: record jurisdiction, goods/services classes, sources, date, search terms, unregistered/common-law scope and reviewer. Registration and similar marks can coexist depending on context; never infer infringement or automatic renaming from a name match. An asset license does not automatically clear trademarks, people’s likenesses or depicted property. Keep the actual license/assignment evidence and restrictions, attribution, allowed media/territory/duration and expiry; designer authorship and current copyright ownership are distinct. The example combines multiple formats/modes/backgrounds that the Select fields cannot represent as single values: use one row per concrete rendition or explicitly change the model to multi-select in every format. `Approved` alone must not bypass unknown rights. Integer IDs need supplied values/generation, SQL defaults do not maintain updated_at, and manual mappings are not a bundled generator. File dimensions/format names do not prove valid SVG, transparent background, CMYK profile or print suitability: inspect actual output and preserve original authorship/license notices.
