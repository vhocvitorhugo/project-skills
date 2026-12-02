# Conteúdo modularizado

| Dark Mode Value | Text | Leave as Text |
| Contrast Ratio | Number | Convert to Number, 2 decimal places, no unit |
| Contrast Against | Text | Leave as Text. Name the token, not a colour name |
| WCAG Level | Select (add options after import) | Convert to Select, add options: "AA", "AAA", "Fail - do not ship", "Not applicable" |
| Font Family | Text | Leave as Text |
| Font Size | Text | Leave as Text. Keep the unit inside the value, e.g. "16px" |
| Font Weight | Text | Leave as Text. Name the weight, e.g. "Semibold" |
| Line Height | Text | Leave as Text. Unitless multiplier |
| Letter Spacing | Text | Leave as Text |
| Usage Rule | Text | Leave as Text. One sentence. When to use it |
| Do Not Use For | Text | Leave as Text. The misuse list is the most-read column on this table |
| Source Reference | Text | Leave as Text. Link the spec, the checker or the standard clause |
| Version | Text | Leave as Text |
| Status | Select (add options after import) | Convert to Select, add options: "Draft", "In review", "Approved", "Deprecated" |
| Approved By | Text | Leave as Text |
| Last Reviewed | Date | Convert to Date |
| Notes | Text | Leave as Text |
```

The rows above are documentation examples only. Emit empty templates unless the user explicitly requests examples. Anything measured gets a ratio; anything applicable but unmeasured is `Unknown` with an unset ratio; reserve `Not applicable` for genuinely inapplicable tokens.

## Field Reference

| # | Field | Type | SQL | JSON Schema | Notion | CSV example |
|---:|---|---|---|---|---|---|
| 1 | Token ID | `id` | `BIGINT PRIMARY KEY` | `integer` | Text or Notion auto-ID | `(blank)` |
| 2 | Token Name | `text` | `VARCHAR(255)` | `string` | Text | `color.brand.primary` |
| 3 | Token Group | `select` | `VARCHAR(100)` | `string` | Select | `Brand` |
| 4 | Token Type | `select` | `VARCHAR(100)` | `string` | Select | `Color` |
| 5 | Value | `text` | `VARCHAR(255)` | `string` | Text | `#1F4FD8` |
| 6 | Unit | `select` | `VARCHAR(50)` | `string` | Text | `hex` |
| 7 | Light Mode Value | `text` | `VARCHAR(255)` | `string` | Text | `#1F4FD8` |
| 8 | Dark Mode Value | `text` | `VARCHAR(255)` | `string` | Text | `#8FB4FF` |
| 9 | Contrast Ratio | `number` | `NUMERIC(5,2)` | `number` | Number | `Unknown` |
| 10 | Contrast Against | `text` | `VARCHAR(255)` | `string` | Text | `color.surface.page` |
| 11 | WCAG Level | `select` | `VARCHAR(50)` | `string` | Select | `Unknown` |
| 12 | Font Family | `text` | `VARCHAR(255)` | `string` | Text | *(blank)* |
| 13 | Font Size | `text` | `VARCHAR(50)` | `string` | Text | *(blank)* |
| 14 | Font Weight | `text` | `VARCHAR(50)` | `string` | Text | *(blank)* |
| 15 | Line Height | `text` | `VARCHAR(50)` | `string` | Text | *(blank)* |
| 16 | Letter Spacing | `text` | `VARCHAR(50)` | `string` | Text | *(blank)* |
| 17 | Usage Rule | `long_text` | `TEXT` | `string` | Text | *(blank)* |
| 18 | Do Not Use For | `long_text` | `TEXT` | `string` | Text | *(blank)* |
| 19 | Source Reference | `text` | `VARCHAR(255)` | `string` | Text | *(blank)* |
| 20 | Version | `text` | `VARCHAR(50)` | `string` | Text | `1.0` |
| 21 | Status | `select` | `VARCHAR(50)` | `string` | Select | `Draft` |
| 22 | Approved By | `text` | `VARCHAR(255)` | `string` | Text | *(blank)* |
| 23 | Last Reviewed | `date` | `DATE` | `string, format: date` | Date | *(blank)* |
| 24 | Notes | `long_text` | `TEXT` | `string` | Text | *(blank)* |

## Select Options

**Token Group**

```
Brand | Semantic | Neutral | Typography | Layout | Component
```

**Token Type**

```
Color | Typography | Spacing | Radius | Shadow | Border | Motion | Breakpoint | Z-Index
```

**Unit**

```
hex | px | rem | em | ms | s | unitless | count
```

**WCAG Level** - the four legal values. `Fail - do not ship` exists so a failing pair is
recorded and visible, not quietly deleted.

```
AA | AAA | Fail - do not ship | Not applicable | Unknown
```

**Status**

```
Draft | In review | Approved | Deprecated
```

## Relations

None. This table is standalone. Where a colour is measured, `Contrast Against` names
another token in **the same table by `Token Name`** - that is a lookup on a text field, not
a database relation, and it resolves in SQL as a self-join:

```sql
SELECT a.token_name, a.value, b.value, a.contrast_ratio
FROM design_token a
JOIN design_token b ON a.contrast_against = b.token_name
WHERE a.token_type = 'Color' AND a.status = 'Approved';
```

## Examples

**Prompt**

```
We picked a blue from a logo two years ago and nobody knows which one it is. It looks
fine on the laptop but the founder says people struggle on the website.
```

**Context first** - one question per message, nothing already answered:

> **Q:** What is the business called, and what does one line of it actually do?
> **A:** Example Retail, home and kitchen goods in Example City.
>
> **Q:** Is the blue fixed by anything - a shop sign, a customer, a printed material?
> **A:** It is on the shopfront and on the invoices.
>
> **Q:** Any existing logo, documents or website colours to match?
> **A:** A logo from 2022, and a PDF price list.
>
> **Q:** Website only, or print and social as well?
> **A:** All three.
>
> **Q:** Who decides a colour change?
> **A:** The founder.

**Recommended next step** - offered, not built:

> One token register with that blue as `color.brand.primary`, a neutral ramp derived from
> it, a light and a dark variant, the type scale, a spacing unit, and a measured contrast
> ratio on every pair that carries text - the blue on white is the pair most likely to
> fail.
>
> Workflow: Seed colour confirmed from the sign → Neutral ramp derived → Semantic roles
> assigned → Every text pair contrast-measured → Type scale fixed → Spacing unit set →
> Register approved and versioned
>
> Want the CSV, SQL DDL, JSON Schema and Notion mapping for this?

## Best Practices

- Build when requested; recommend and offer a build for advice-only requests.
- One question per message. A batched intake reads as a form and gets guessed at.
- Measure every text pair. 4.5:1 for body, 3:1 for large text and UI components, per WCAG
  2.2 AA. Record the number next to the colour, with the checker named in `Source Reference`.
- Derive the neutral ramp from the brand colour by adjusting lightness and chroma, not by
  eye. Eleven steps, from surface to ink, is enough for most businesses.
- Assign colour *roles*, not colours to pages. `color.semantic.success` is a role; a green
  hex used in a footer is a one-off that will fight the next person.
- Two typefaces. A display face and a body face. Three is a costume.
- One spacing unit, 4px or 8px. Every margin and padding is a multiple of it.
- Keep `Do Not Use For` filled in. It is the column that prevents the theme from drifting
  back into randomness.
- Export the approved rows to a real token file - JSON in the applicable Design Tokens Community Group format; this is not itself a W3C Recommendation, via
  Style Dictionary - so the website, the Figma file and the deck read the same source.
- Derive all four artifacts from the field list in this file, never by hand.
- Use `relation` for anything that points at another table, `text` only for free text.
- If the user requests an example row, keep it obviously fake so nobody imports it as a real token.

## Limitations

- This is a register of values. It does not draw the screens, and it does not implement
  components.
- It cannot pick a brand colour for the business. That is a decision, and the skill asks
  what is already fixed rather than proposing one.
- Contrast ratios here are calculated from hex values, which is correct for flat colour and
  wrong for a photo, a gradient, a translucent overlay or text on an image. Text over an
  image needs a scrim, and a scrim is a token.
- It does not check a licensed typeface's terms, and it does not embed or host a font.
  Web-font licences differ from print licences and both must be checked before use.
- A token register does not become a design system until components reference tokens
  rather than literals. That enforcement step is manual.
- Dark mode is a second set of values, not an inversion. Every token needs a real
  dark-mode value, tested for its own contrast.
- A theme cannot be audited for accessibility as a whole by a table. Automated tools catch
  a limited and context-dependent subset of issues; keyboard and screen-reader testing is still manual.
- No token pipeline, Figma variable sync or build step is generated. The register is the
  source of truth; wiring it up is a developer task.
- Accessibility conformance is a legal question in some markets. This table records
  measurements; it does not certify compliance.

## Security & Safety Notes

- Never invent a hex code, a font name, a licence or a measured ratio. `Unknown` until
  supplied or measured.
- Never record a ratio the skill did not calculate, and never round a failing ratio up to
  a passing one.
- Local reads, generation commands, and validation are part of a requested artifact build.
  External writes, messages, provisioning, and publication require authorization for that
  action and target; existing explicit authorization does not need to be repeated.
- If the user pastes an internal design system or an unreleased product's palette, note
  that the pasted content stays in the conversation and should be removed if it is
  confidential.
- Typeface and stock-image licences are the user's responsibility to verify. Flag it, do
  not assume it.

## Common Pitfalls

- **Problem:** a static mapping is described as a completed workspace build.
  **Solution:** deliver manual mappings without a connection; claim a live change only
  after the authorized tool operation succeeds.
- **Problem:** asked all five questions in one message.
  **Solution:** ask one, wait, and drop any the first answer already covered.
- **Problem:** the theme exists as a Figma file with no values written down.
  **Solution:** that is a mockup, not a theme. Every value becomes a row first.
- **Problem:** a colour pair fails contrast and was quietly replaced with a near-miss.
  **Solution:** record the failing pair as `Fail - do not ship`. The failure is the finding.
- **Problem:** text over a photograph looks fine in the design and is unreadable in
  production.
  **Solution:** a scrim token with its own measured ratio, or a solid plate behind the text.
- **Problem:** six months later there are five blues.
  **Solution:** `Status` = `Deprecated` and a new row. Never edit an approved value in
  place - bump the version.
- **Problem:** dark mode was made by inverting the light palette.
  **Solution:** author each dark value and measure each pair again.
- **Problem:** all four artifacts drift apart.
  **Solution:** derive all four from the field list in this file, never by hand.
- **Problem:** Notion import shows every column as Text.
  **Solution:** that is expected. Apply the property mapping table once, after import.

## Related Skills

- @brand-growth-system-builder - routes to this skill and the other 12 brand and growth modules.
- @logo-image-design - the mark and the image library that sit on top of these tokens.
- @brand-kit-print-collateral - letterhead, cards and folders rendered from the same tokens.
- @presentation-deck - slide layouts constrained to the type scale and colour roles.
- @business-email-template - email needs its own type scale; web tokens do not survive
  every mail client.
- @free-design-resources - the open systems, token formats and contrast checkers used here.
- @social-media-setup - per-platform safe areas and the platform's own colour constraints.
- `website-setup` (if present) / `business-website-setup` - where these tokens get built.

## Reusable Prompt

```
I want a design theme for my business - brand colours, a type scale, spacing and
light/dark variants, with contrast measured properly.
Ask me one short question at a time, and only about what I have not already told you.
Never invent a hex code, a font or a ratio. Then recommend the smallest token set that
fits, and wait for me to ask before you build it.
When I ask, output CSV, SQL DDL, JSON Schema and a Notion property mapping. Data only.
```

## Pair measurements and schema limits

A single contrast value cannot represent both light/dark variants, multiple surfaces, states and text sizes. Record a separate measured pair/context table with exact foreground/background values, mode, size/weight, opacity/compositing and criterion; leave this row’s ratio unknown until that context is defined. Normal text AA needs 4.5:1; large text AA needs 3:1 under WCAG’s defined large-text criteria, and non-text UI contrast has separate applicability/exceptions. These checks alone do not certify WCAG. Do not replace unmeasured with Not applicable or round a failing ratio up. The former 7.02 example lacked a concrete background value and has been removed as unsupported evidence. SQL BIGINT IDs need a supplied generator/value, and token-name/version uniqueness and joins need enforced keys; timestamp defaults do not update themselves. Human IDs like TOK-EXAMPLE-001 are display references, not integer keys. JSON date format needs a validator configured for assertion; document null/blank/absent conversions consistently. No code generator or Figma/token pipeline is bundled, and invented drift timelines/neutral-step/typeface counts are design heuristics rather than guarantees.
