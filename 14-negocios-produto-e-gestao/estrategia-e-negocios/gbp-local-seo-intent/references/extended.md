# Conteúdo modularizado

      "Media Attached",
      "Post Type",
      "Review Reply Status",
      "Category Role",
      "Visibility",
      "Action Type",
      "Data Quality Status",
      "Status"
  ]
}
```

```markdown
| CSV column | Notion property | Set after import |
|---|---|---|
| Row ID | Text (preserve source ID) | Keep imported IDs as Text; optionally add a separate Unique ID property |
| Row Type | Select (add options after import) | Convert to Select, add options: "Profile", "Service", "Category", "Attribute", "Post", "Review", "Question", "Photo", "Product" |
| GBP Element | Title | Use as the database title. The field being set, e.g. "Business description", "Opening hours" |
| Value | Text | Leave as Text. The actual text or value. The longest cell on this table |
| Primary Keyword | Text | Leave as Text. The term this row is meant to answer |
| Supporting Keywords | Text | Leave as Text |
| Search Intent | Select (add options after import) | Convert to Select, add options: "Informational", "Commercial investigation", "Transactional", "Navigational", "Local intent" |
| Landing Page URL | URL | Convert to URL. Every post and service points at a real page on the site |
| Media Attached | Select (add options after import) | Convert to Select, add options: "None", "Photo", "Photo set", "Video" |
| Post Type | Select (add options after import) | Convert to Select, add options: "None", "Update", "Offer", "Event", "Product" |
| Call To Action | Select (add options after import) | Convert to Select, add options: "None", "Learn more", "Call now", "Book", "Get offer", "Sign up", "Shop", "Order" |
| Publish Date | Date | Convert to Date. Blank for a profile field that is not scheduled |
| Expiry Date | Date | Convert to Date. An offer post must have one or it stays up for ever |
| Review Rating | Number | Convert to Number, one decimal place, digits only. Never entered by hand for someone else's review - copied from the profile |
| Review Date | Date | Convert to Date |
| Review Reply Status | Select (add options after import) | Convert to Select, add options: "Not applicable", "Replied", "Reply pending", "Reply overdue" |
| Reviewer Response | Text | Leave as Text. What was actually said, in full |
| Category Role | Select (add options after import) | Convert to Select, add options: "Primary", "Secondary", "Not applicable" |
| Visibility | Select (add options after import) | Convert to Select, add options: "Public", "Public and managed", "Hidden - see Notes" |
| Action Type | Select (add options after import) | Convert to Select, add options: "None", "Set up", "Edit", "Reply", "Request", "Verify", "Mirror", "Suspend", "Escalate" |
| Data Quality Status | Select (add options after import) | Convert to Select, add options: "Complete", "Incomplete", "Needs Review", "Blocked" |
| Verified | Checkbox | Convert to Checkbox. False until verification has actually completed |
| Owner | Text | Leave as Text |
| Review Date Check | Date | Convert to Date. Named "Check" so it cannot be confused with a review's own date |
| Status | Select (add options after import) | Convert to Select, add options: "Planned", "In progress", "Live", "Needs update", "Retired" |
| Notes | Text | Leave as Text |
```

The rows above are documentation examples only. Emit empty templates unless the user explicitly requests examples. `Verified` is false until verification completes
and `Review Rating` stays blank when no review applies - a real rating is
always a measurement the business supplied.

## Field Reference

| # | Field | Type | SQL | JSON Schema | Notion | CSV example |
|---:|---|---|---|---|---|---|
| 1 | Row ID | `id` | `BIGINT PRIMARY KEY` | `integer` | Text or Notion auto-ID | `(blank)` |
| 2 | Row Type | `select` | `VARCHAR(100)` | `string` | Select | `Profile` |
| 3 | GBP Element | `text` | `VARCHAR(255)` | `string` | Text | *(blank)* |
| 4 | Value | `long_text` | `TEXT` | `string` | Text | *(blank)* |
| 5 | Primary Keyword | `text` | `VARCHAR(255)` | `string` | Text | *(blank)* |
| 6 | Supporting Keywords | `long_text` | `TEXT` | `string` | Text | *(blank)* |
| 7 | Search Intent | `select` | `VARCHAR(100)` | `string` | Select | `Local intent` |
| 8 | Landing Page URL | `url` | `TEXT` | `string, format: uri` | URL | *(blank)* |
| 9 | Media Attached | `select` | `VARCHAR(100)` | `string` | Select | `None` |
| 10 | Post Type | `select` | `VARCHAR(100)` | `string` | Select | `None` |
| 11 | Call To Action | `select` | `VARCHAR(100)` | `string` | Select | `Visit the shop` |
| 12 | Publish Date | `date` | `DATE` | `string, format: date` | Date | *(blank)* |
| 13 | Expiry Date | `date` | `DATE` | `string, format: date` | Date | *(blank)* |
| 14 | Review Rating | `number` | `NUMERIC(2,1)` | `number` | Number | `(blank)` |
| 15 | Review Date | `date` | `DATE` | `string, format: date` | Date | *(blank)* |
| 16 | Review Reply Status | `select` | `VARCHAR(100)` | `string` | Select | `Not applicable` |
| 17 | Reviewer Response | `long_text` | `TEXT` | `string` | Text | *(blank)* |
| 18 | Category Role | `select` | `VARCHAR(50)` | `string` | Select | `Primary` |
| 19 | Visibility | `select` | `VARCHAR(50)` | `string` | Select | `Public` |
| 20 | Action Type | `select` | `VARCHAR(100)` | `string` | Select | `Set up` |
| 21 | Data Quality Status | `select` | `VARCHAR(100)` | `string` | Select | `Incomplete` |
| 22 | Verified | `boolean` | `BOOLEAN` | `boolean` | Checkbox | `false` |
| 23 | Owner | `text` | `VARCHAR(255)` | `string` | Text | `Unknown` |
| 24 | Review Date Check | `date` | `DATE` | `string, format: date` | Date | *(blank)* |
| 25 | Status | `select` | `VARCHAR(50)` | `string` | Select | `Planned` |
| 26 | Notes | `long_text` | `TEXT` | `string` | Text | *(blank)* |

SQL defaults set insert timestamps only; maintain `updated_at` explicitly. Verification may be unknown (SQL NULL / omitted JSON), not always confirmed false. Store platform, location ID, source and observation date when combining Google/Bing/Apple records; they do not share identical fields or policies. The example is synthetic and not an approval record.

## Select Options

**Row Type** - the discriminator. Nine kinds of thing live in this table and they are
filtered on this column constantly. A review is not a post, and a service is not a profile
field.

```
Profile | Service | Category | Attribute | Post | Review | Question | Photo | Product
```

**Search Intent** - the same four intents as the website, plus local. A local pack
appearance is a `Local intent` result; everything else on the profile supports it.

```
Informational | Commercial investigation | Transactional | Navigational | Local intent
```

**Media Attached** - posts with an image outperform text-only posts consistently.

```
None | Photo | Photo set | Video
```

**Post Type** - Verify current post formats, date requirements and display/archival behavior; offers and events may have date ranges. Do not promise permanent visibility.

```
None | Update | Offer | Event | Product
```

**Call To Action** - Google supplies a fixed list. Use one of these, not a custom phrase, so
the button renders.

```
None | Learn more | Call now | Book | Get offer | Sign up | Shop | Order
```

**Review Reply Status** - the field that turns a review into a task. `Reply overdue` is
what makes the cadence visible.

```
Not applicable | Replied | Reply pending | Reply overdue
```

**Category Role** - primary is the single most important setting on the whole profile.

```
Primary | Secondary | Not applicable
```

**Action Type** - what the row exists to make happen.

```
None | Set up | Edit | Reply | Request | Verify | Mirror | Suspend | Escalate
```

**Data Quality Status**

```
Complete | Incomplete | Needs Review | Blocked
```

**Status**

```
Planned | In progress | Live | Needs update | Retired
```

## Relations

None standalone. Worth confirming with the business:

- `Landing Page URL` points at a page in `business-website-setup`. Confirm whether the
  business wants the two joined before it is made live; the URL text is the reliable key
  until they are.
- `Owner` points at the people register in the operational pack, which is not in this
  artifact set. It stays Text with a note naming the intended target.

## Examples

**Prompt**

```
We are not showing up on Google Maps at all. Our competitors in the same street show up
for everything. I made a profile a year ago and gave up when verification asked for a
video of the shopfront.
```

**Context first** - one question per message, nothing already answered:

> **Q:** What is the business called, and what does one line of it actually do?
> **A:** Example Retail, home and kitchen goods.
>
> **Q:** Do customers visit the shop, and what is the exact address as it should print?
> **A:** Yes, one shop. It is in the shopfront.
>
> **Q:** What is the full service list, in the words customers use?
> **A:** Cookware, storage, small appliances, and same-day delivery.
>
> **Q:** Did the verification video ever go in, or is the profile still unverified?
> **A:** Still unverified. That is why we gave up.
>
> **Q:** Is anyone asking customers for reviews at the moment?
> **A:** We put a card on the counter. Nothing has come of it.

**Recommended next step** - offered, not built:

> Verify authorized management first; unverified listings may already appear on Maps/Search. Then the most specific true primary category, the
> services in the words customers use, a plain description that names the delivery area,
> and the same data mirrored to Bing Places and Apple Business Connect. Then the two things
> that actually move it: a weekly post, and one new review a week, replied to. The counter
> card needs a URL with a prefilled review shortlink, not a QR code to your homepage.
>
> Workflow: Address type confirmed → Verification completed → Primary category chosen →
> Services listed in customer words → Description written → Photos of the real premises
> added → Bing and Apple mirrored → Weekly post scheduled → Review request process running
> → Replies written within the week → Intent map shared with the website
>
> Want the CSV, SQL DDL, JSON Schema and Notion mapping for this?


See the [Best Practices](references/best-practices.md) reference for the full guidance.

## Limitations

- This is a plan and a register. It does not create, claim, verify or edit a profile, and it
  calls no Google APIs.
- It cannot see the current profile, its categories, its ranking, its review count or its
  competitors. Every current-state value must come from the business.
- `Review Rating` and `Review Count` are measurements the business supplies. This skill
  never estimates them and never fills a plausible number.
- Google states the three local ranking factors - relevance, distance and prominence -
  and states that no one can pay for a better local rank. Any weight given to a factor by
  a third party is that third party's estimate, not Google's, and this skill does not
  present one as fact.
- Category lists, attributes and service options change without notice. A category that
  exists today may not next quarter.
- Search volumes, keyword difficulty and competitor positions are not measured here. Those
  need a keyword tool the business has access to.
- Post reach, click-through and conversion data live in the profile's own analytics, and
  the thresholds are Google's own.
- Suspension and reinstatement are decisions Google makes. This skill can identify the
  policy risk in a plan; it cannot decide an outcome.
- Multi-location businesses need a location group, unique profiles, unique descriptions and
  a naming convention. That is a larger build than this table and needs confirming first.
- "Competitors show up for everything" usually means a more complete profile, more reviews
  and closer proximity - not that they did something the business cannot do.


See the [Security & Safety Notes](references/security-safety-notes.md) reference for the full guidance.

