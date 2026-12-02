# Conteúdo modularizado


## Field Reference

| # | Field | Type | SQL | JSON Schema | Notion | CSV example |
|---:|---|---|---|---|---|---|
| 1 | Link ID | `id` | `BIGINT PRIMARY KEY` | `integer` | Text or Notion auto-ID | `(blank)` |
| 2 | Link Label | `text` | `VARCHAR(255)` | `string` | Text | *(blank)* |
| 3 | Destination URL | `url` | `TEXT` | `string, format: uri` | URL | *(blank)* |
| 4 | Link Type | `select` | `VARCHAR(100)` | `string` | Select | `Conversion action` |
| 5 | Priority Order | `number` | `INTEGER` | `integer` | Number | `1` |
| 6 | Audience | `select` | `VARCHAR(100)` | `string` | Select | `Prospective customer` |
| 7 | Track Clicks | `boolean` | `BOOLEAN` | `boolean` | Checkbox | `true` |
| 8 | UTM Source | `text` | `VARCHAR(255)` | `string` | Text | *(blank)* |
| 9 | Enabled On | `long_text` | `TEXT` | `string` | Text | *(blank)* |
| 10 | Thumbnail | `text` | `VARCHAR(255)` | `string` | Text | *(blank)* |
| 11 | Opens In | `select` | `VARCHAR(20)` | `string` | Select | `Same tab` |
| 12 | Schedule | `select` | `VARCHAR(50)` | `string` | Select | `Always on` |
| 13 | Review Date | `date` | `DATE` | `string, format: date` | Date | *(blank)* |
| 14 | Click Count | `number` | `INTEGER` | `integer` | Number | `0` |
| 15 | Status | `select` | `VARCHAR(50)` | `string` | Select | `Draft` |
| 16 | Notes | `long_text` | `TEXT` | `string` | Text | *(blank)* |

## Select Options

**Link Type** - a starting set. `Conversion action` is the one that must be `Priority Order`
1. Everything else is supporting.

```
Conversion action | Contact | WhatsApp | Phone | Menu or price list | Document | Social profile | Review request | Booking | Map | Newsletter signup | Seasonal offer
```

**Audience** - a starting set. A link that serves two audiences should be two links.

```
Prospective customer | Existing customer | Partner | Job candidate | Press | Public
```

**Opens In** - `Direct action` means the link fires an app or a dialler rather than
navigating, and it behaves differently on every platform. Test it.

```
Same tab | New tab | App | Direct action
```

**Schedule** - three values, because a seasonal link with no end date stays up forever.

```
Always on | Start and end date | Manual toggle
```

**Status**

```
Draft | Live | Paused | Retired
```

## Relations

None. This table is standalone. Where the destination is a page on the business website,
`Destination URL` holds the path and the join to the page map in `business-website-setup`
is on that path text, not a database relation across packs.

## Examples

**Prompt**

```
We have a Linktree with eleven links on it and nobody clicks any of them. Our Instagram
bio points to it and our visiting cards point to the website homepage.
```

**Context first** - one question per message, nothing already answered:

> **Q:** What is the business called, and what is the one thing someone should do after
> they land on the page?
> **A:** Example Retail. Book a table, or order on WhatsApp.
>
> **Q:** Which platforms does the page have to serve?
> **A:** Instagram, WhatsApp status, and the visiting cards.
>
> **Q:** Do you want to know which channel a click came from?
> **A:** That would be useful, yes.
>
> **Q:** Is there a seasonal link - a festival offer, a hiring push - that needs to go up
> and come down?
> **A:** A Diwali offer in October.
>
> **Q:** Who can add or remove a link?
> **A:** The founder.

**Recommended next step** - offered, not built:

> One page on your own domain with six links, not eleven. Book a table at the top, WhatsApp
> second, then the menu, the location, and two social profiles. The October offer gets a
> start and end date so it can be removed by an implemented scheduler or the owner. Each link carries a UTM source so the cards
> and the Instagram bio are visible separately in analytics, and the same URL goes on the
> cards as a QR code.
>
> Workflow: Primary action chosen → Destination list agreed → Hosted on own domain →
> Links ordered, primary first → UTM source set per channel → QR code generated for print →
> Page published → Clicks reviewed and links reordered
>
> Want the CSV, SQL DDL, JSON Schema and Notion mapping for this?

## Best Practices

- Build when requested; recommend and offer a build for advice-only requests.
- One question per message. A batched intake reads as a form and gets guessed at.
- Start with a short prioritized list; six is illustrative. The failure mode of a link hub is that everything is equally
  important, so nothing is.
- Put the primary action first and make it visually the primary action. A customer booking
  should not have to choose between three equal buttons.
- Host it on the business's own domain. A third-party hub can be renamed, shut down,
  de-indexed, or start charging, and the QR code on 500 printed cards then points at
  nothing.
- One URL everywhere - bio, card, leaflet, QR code, email signature. Then the click counts
  add up instead of fragmenting across four destinations.
- Use UTM parameters per channel so the source is readable in analytics. Keep them in the
  UTM columns, not baked into `Destination URL`.
- Give every seasonal link an end date. The most common link-hub failure is a Diwali offer
  still live in December.
- Test every direct-action link - `tel:`, WhatsApp, maps - on a real phone, not in a
  browser preview. A QR code that does not scan from a leaflet is worse than no QR code.
- Print at a size that scans. A QR code below about 2cm on a business card will not scan
  on a phone held at an angle.
- Put the page in the website's analytics, and make sure it does not slow the site - the
  hub should be a fast page on the same domain, not a script from a platform.
- Review the click counts monthly and reorder by what actually gets clicked, not by what
  was assumed.
- Derive all four artifacts from the field list in this file, never by hand.
- If the user requests an example row, keep it obviously fake so nobody imports it as a real link.

## Limitations

- This is a link map. It does not build the page, and it cannot publish or host anything.
- It does not create QR codes. It records where the code is used, so the same URL is
  confirmed across print.
- Click counts are entered by the business from its own analytics. This skill does not
  fetch them and must never estimate them.
- UTM conventions vary by platform, and some platforms strip parameters on redirect. The
  tracking plan needs checking per channel, not once.
- Consent: a link hub that collects nothing needs no cookie banner, but adding a form,
  a newsletter signup or analytics that sets cookies changes that answer. Confirm with the
  business.
- Analytics tools differ in what they capture without consent, and some regions require
  consent before non-essential storage.
- Custom subdomains and vanity URLs are a hosting and DNS task, not a design task.
- A/B testing the link order is a legitimate next step and is not modelled here.
- Print, outdoor and broadcast usage need the same discipline, and none of it is covered.

## Security & Safety Notes

- Never invent a URL, a phone number, a handle, an offer, a date or a click count.
  `Unknown` and blank are correct.
- Never paste a live customer list or a real recipient address into this table.
- A shortened or vanity URL on a printed card is a permanent commitment. A mistyped short
  link sends customers somewhere else for years; check the destination before printing.
- Review links and destination URLs for open-redirect behaviour, and never build a hub that
  forwards to a parameter-controlled destination.
- Do not put a tracking pixel or a fingerprinting script on the hub. It is a public page
  and it will be crawled.
- If the hub collects an email address, a lawful basis, a privacy notice and a retention
  rule apply. Flag it; refer it to `data-privacy-controls`.
- Local reads, generation commands, and validation are part of a requested artifact build.
  External writes, messages, provisioning, and publication require authorization for that
  action and target; existing explicit authorization does not need to be repeated.

## Common Pitfalls

- **Problem:** a static mapping is described as a completed workspace build.
  **Solution:** deliver manual mappings without a connection; claim a live change only
  after the authorized tool operation succeeds.
- **Problem:** asked all five questions in one message.
  **Solution:** ask one, wait, and drop any the first answer already covered.
- **Problem:** eleven links on the hub and nobody clicks any of them.
  **Solution:** that is the ceiling, not the content. Cut to six, order them, and make one
  of them obviously primary.
- **Problem:** the QR code on the cards does not scan.
  **Solution:** size, contrast and quiet zone. Below about 2cm on a card it will not
  reliably scan.
- **Problem:** a seasonal offer is still live three months after it ended.
  **Solution:** `Schedule` = `Start and end date`, with the date in the row, not in
  someone's head.
- **Problem:** the same business has four different destination URLs - one in the bio, one
  on the card, one in the email signature, one in the leaflet.
  **Solution:** one stable hub path with distinct authorized channel parameters or redirects when source attribution is needed.
- **Problem:** analytics is installed and the page became slow.
  **Solution:** a script-heavy hub page costs more in lost clicks than the tracking is
  worth. Keep it a fast page on the same domain.
- **Problem:** all four artifacts drift apart.
  **Solution:** derive all four from the field list in this file, never by hand.
- **Problem:** Notion import shows every column as Text.
  **Solution:** that is expected. Apply the property mapping table once, after import.

## Related Skills

- @brand-growth-system-builder - routes to this skill and the other 12 brand and growth modules.
- @business-website-setup - where most of the destinations actually live, and the page map
  they must match.
- @social-media-setup - the bios that point here, and the channel-specific link limits.
- @brand-kit-print-collateral - the card, leaflet and folder that carry the QR code.
- @business-email-template - the email signature that carries the same URL.
- @gbp-local-seo-intent - the booking and call actions, which are the highest-value links.
- @seo-directory-backlinks - link hubs are also low-authority citation sites; that list
  names them.
- `data-privacy-controls` (operational pack) - lawful basis if the hub ever collects data.

## Reusable Prompt

```
I want one link-in-bio page that every social bio, card, QR code and email signature
points to, with the links tracked and a seasonal link that comes down on its own date.
Ask me one short question at a time, and only about what I have not already told you.
Never invent a URL, a phone number or a click count. Then recommend the smallest link
set that fits on our own domain, and wait for me to ask before you build it.
When I ask, output CSV, SQL DDL, JSON Schema and a Notion property mapping. Data only.
```

## Tracking and schedule limits

This is a manually validated register, not a page builder, analytics collector or scheduler. `Schedule` is only a label: the illustrated schema lacks start/end timestamps, timezone and execution status. Use Manual toggle until an explicit scheduling schema/runtime is implemented consistently in every format; do not claim automatic expiry. Identical untagged inbound URLs/QR codes cannot identify whether a visit came from print or a specific bio. Use one stable hub path with source-specific inbound parameters/redirects, and distinguish incoming attribution from outgoing destination UTMs; do not expose personal data in query strings. UTM parameters alone do not count clicks. Define event, date window, bot filtering and duplicate handling before comparing counts, and keep unknown counts blank rather than zero. Validate URL scheme/host and redirect chains against approved destinations; JSON URI format alone permits unsafe schemes and needs validator support. SQL IDs are supplied explicitly here (no automatic identity), timestamp defaults do not update automatically, and status/date/priority uniqueness need confirmed enforcement. QR scanning depends on data density, printing, quiet zone, contrast and device distance, not a universal 2cm cutoff. Own-domain hosting does not remove privacy/consent obligations or availability risk; assess actual data processing rather than assuming the absence of a banner is sufficient.
