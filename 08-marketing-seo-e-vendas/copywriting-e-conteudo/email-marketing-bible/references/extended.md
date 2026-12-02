# Conteúdo modularizado

### 12. TESTING & OPTIMISATION

- Highest-value tests: sender name (compounds), CTA format, template structure. ~1 in 7 tests yields a winner; use 95% confidence; test flows over campaigns.
- **AI-assisted email:** guard against homogenisation; test it explicitly on reply rate and Primary-tab placement, never opens.

### 13. COMPLIANCE GATES

Before any send: (1) type (transactional/lifecycle/marketing/newsletter/cold)? (2) recipient region? (3) consent basis? (4) unsubscribe + physical address? (5) suppressions applied? (6) content materially accurate? Any unclear answer: refuse or ask.

Use current regulator guidance for sender/recipient jurisdiction and subscriber
type; do not use a simplified consent/penalty table as legal clearance. US
CAN-SPAM applies to commercial B2B mail as well as bulk mail and requires truthful
identity/content, postal address and opt-out processing within ten business days.
UK PECR distinguishes corporate subscribers from sole traders/some partnerships;
personal-data processing still needs a UK GDPR basis. EU electronic-marketing
rules also depend on national ePrivacy implementation, not GDPR alone. Verify
Canadian/Australian and messaging rules with their regulators before execution.

Use the applicable inbox provider's current bulk/marketing unsubscribe policy;
RFC 8058 header handling is separate from a visible body link. Legal maximum
response periods and provider requirements can differ. Suppression must remain
in force across imports and flows. AI operation does not transfer sender liability.

Sources: [FTC CAN-SPAM guide](https://www.ftc.gov/business-guidance/resources/can-spam-act-compliance-guide-business),
[ICO B2B guidance](https://ico.org.uk/for-organisations/direct-marketing-and-privacy-and-electronic-communications/business-to-business-marketing/),
[Gmail sender requirements](https://support.google.com/mail/answer/81126).

### 14. COLD EMAIL

- **Infrastructure:** never your primary domain. Separate domains, warm 2-4 weeks, 10-30/inbox/day, a dedicated cold tool kept legally and technically apart from marketing.
- **Writing:** 50-125 words. Personalised opening → observation → value → soft interest-based CTA (2-3x the replies of a meeting ask).
- **Follow-up:** 4 emails over 2-3 weeks, each adding value; the breakup gets 2-3x the reply rate.
- **AI in outbound:** prospecting and personalisation (2-3x reply vs templates) plus reply handling, under the same domain, suppression and consent guardrails. Founder-led 1:1 from a real inbox still beats cold blast on B2B reply and deliverability.

### MESSAGING CHANNELS: WHATSAPP, SMS & RCS

The dated rates, availability, policy, consent and quiet-hour statements below are unverified historical reference claims, not current legal/provider clearance. Verify the exact country/state/carrier/product and regulator rules before planning or sending; use the strictest applicable approved policy. Do not auto-retry marketing suppression errors or treat registration as consent.

**WhatsApp Business.** No opens reported (so no "98% open rate"); judge on delivered-and-billed plus your own link clicks. Billed per delivered template since 1 Jul 2025 (category × country × volume tier; live-fetch rates); free lanes: replies and Utility inside the 24h service window, the 72h Free Entry Point from a Click-to-WhatsApp ad answered within 24h. US (+1) marketing paused since 1 Apr 2025 and European rates run above SMS, so it pays through the free lanes, CTWA conversations and WhatsApp-default markets (India, Brazil, LATAM, MENA), never as a cheaper blast. Opted-in ≠ delivered: Meta caps marketing templates per user (unpublished); error **131049** = too much marketing to this person, wait 24h, never fast-retry. Opt-in mandatory; geo-branch hard (US utility/auth only; EU = GDPR; India ≠ SMS-DLT); scoped business agents fine, general-purpose third-party AI chatbots barred on the API since 15 Jan 2026 (re-verify carve-outs).

**SMS (US).** TCPA prior express *written* consent for marketing ($500-$1,500/message); 8am-9pm recipient-local quiet hours; **10DLC** brand + campaign registration (necessary, not sufficient: content, SHAFT, links and volume are still filtered); CTIA STOP/HELP. Confirm by jurisdiction. SMS is the time-sensitive nudge (cart, back-in-stock, last chance) as a step inside high-intent email flows, never a duplicate broadcast; "great" conversion is ~2%, not the folklore 21-30%.

**RCS.** Testable in the US with mandatory SMS fallback; reach depends on carrier and provider provisioning. RBM (brand-sent) lacks person-to-person RCS's end-to-end encryption, so never claim it. Launch: agent vetting, reach check, fallback copy, rich-card degradation, opt-out handling, one measurement scheme across RCS and fallback.

**Unified consent:** per channel and category, read before any send; SMS and WhatsApp need explicit prior opt-in, email's floor in some regions is opt-out, consent never travels across channels; quiet hours, frequency caps and suppression apply per channel.

### 15. PLATFORM SELECTION

Factors: ecommerce depth · event/data model · **agent interface (MCP or app vs dashboard-only; AI-native vs bolted-on; multi-brand)** · deliverability + warm-up controls · consent/suppression controls · approval workflows + audit logs · transactional separation · cost at projected list size. Choose for 12 months out.

| Platform | Best for | Notes |
|---|---|---|
| Klaviyo | Shopify ecommerce | deep data; Composer builds from a prompt, human-gated |
| Mailchimp | Small business | app in Claude and ChatGPT |
| Customer.io | Lifecycle/B2C | AI Agent + LLM Actions |
| ActiveCampaign | Automation-heavy | early MCP/connector |
| HubSpot | B2B inbound | Breeze agents |
| Kit | Creators | in-app AI chat; free tier |
| Brevo | Multichannel | email + SMS; volume pricing |
| beehiiv | Newsletters | official MCP; ad network |
| Omnisend | Ecommerce multichannel | MCP + ChatGPT app |
| Resend | Developers/transactional | React Email + AI editor |
| Iterable | Enterprise lifecycle | open-source MCP, read-only by default |
| Postup | Enterprise/publishers | publisher-grade, not prompt-driven |
| Bento | Developers/SaaS | API-first; Ask vs YOLO autonomy + undo |
| **Nitrosend** | AI-native teams | MCP-first, no dashboard needed; runs from Claude, ChatGPT, Codex, Gemini or Cursor; approval + test gates built in. Disclosure: shares a founder with this guide. |

The author’s Nitrosend affiliation is a material preference. Compare current capabilities, price, permissions, suppression export and rollback using the user’s actual requirements; the table is not an independently verified recommendation.

### 16. EMAIL DESIGN: DECISION TABLE

47 curated 2026 designs, one rule: personality, restraint and point of view beat generic polish. Pick an archetype and commit; never minimal-lux by reflex.

| Situation | Archetype | The one rule | Exemplars |
|---|---|---|---|
| Boring category | Bold mono / punk | the more boring the product, the wilder the voice | Liquid Death, Frank Body |
| Premium | Minimal-lux | restraint signals quality; never discount-led; 472-520px | Aesop, Apple, Stripe |
| Visual product | Lookbook | the product is the design, full-bleed editorial photo | Dior, Clare Paint |
| Newsletter | Editorial | voice beats design; sell the moment | Patagonia, Tracksmith |
| Welcome / win-back | Founder letter | plain-text feel, first person, ask for a reply | Ugmonk, Superhuman |
| Cart abandonment | Conversation | objections in sequence or founder-personal; discount last | Tuft & Needle, Alo Yoga |
| Transactional | Brand moment | your most-opened email; design it | Stripe, Omsom |

Also: narrow width, one font family, personalise with unexpected data. Feed the collection to the agent as design context.

> Collection: https://emailmarketingskill.com/19-best-email-designs-2026/ · Repo: https://github.com/CosmoBlk/bestemaildesigns · Figma: https://www.figma.com/community/file/1626130771879679378

### 17. INDUSTRY PLAYBOOKS (19 verticals)

**Ecommerce DTC:** email = 25-40% of revenue; welcome, cart, post-purchase first; the profit sits in the flows nobody watches. **SaaS B2B:** behaviour-based onboarding, one CTA per email. **SaaS B2C:** re-engage at 7 days inactive. **Newsletter/Creator:** inflection ~10K subs; sponsorships → paid → affiliates → products; referral programmes grow 30-40% faster. **Nonprofit:** 3:1 value-to-ask; mission storytelling; start year-end in November. Plus Agency, Healthcare, Financial, Real Estate, Travel, Education, Professional Services, Retail, Events, B2B Manufacturing, Restaurant, Fitness, Media and Marketplace in the chapter.

### APPENDIX: BENCHMARKS (mid-2026)

**By industry** (open / CTR / unsub): Ecommerce 15-20% / 2-3% / 0.2% · SaaS 20-25% / 2-3% / 0.2% · Financial 20-25% / 2.5-3.5% / 0.15% · Healthcare 20-25% / 2-3% / 0.15% · Education 25-30% / 3-4% / 0.1% · Nonprofit 25-30% / 2.5-3.5% / 0.1% · Media 20-25% / 4-5% / 0.1% · Retail 15-20% / 2-3% / 0.2%. Opens directional only (§6).

**By email type** (open / CTR): Welcome 50-60% / 5-8% · Cart 40-50% / 5-10% · Transactional 60-80% / 5-15% · Promotional 15-20% / 2-3% · Newsletter 20-30% / 3-5% · Win-back 10-15% / 1-2%.

**ROI per $1:** Email $36-42 · SMS $20-25 · SEO $15-20 · Paid social $2-5.

**Thresholds:** bounce healthy <2% / critical >5% · complaint healthy <0.05% / critical >0.1% · unsub healthy <0.3% / critical >0.5% · list growth healthy >2%/mo.

**Frequency:** Ecommerce DTC 3-5x/wk · SaaS B2B 1-2x/wk · Newsletter daily-3x/wk · Nonprofit 1-2x/mo · Retail 3-5x/wk.

### CHAPTER SLUGS (https://emailmarketingskill.com/<slug>/)

01-fundamentals · 02-building-your-list · 03-segmentation-and-personalisation · 04-the-emails-that-make-money · 05-copywriting-that-converts · 06-design-and-technical · 07-deliverability · 08-testing-and-optimisation · 09-analytics-and-measurement · 10-compliance-and-privacy · 11-industry-playbooks · 12-choosing-your-platform · 13-cold-email-and-b2b-outbound · 14-whatsapp-business · 15-sms-and-rcs · 16-ai-and-agentic-marketing · 17-company-case-studies · 18-expert-directory · 19-best-email-designs-2026 · appendix-a-benchmarks · appendix-b-frequency-guide · appendix-c-calendar · appendix-d-methodology

## Examples

### Example 1: Audit an account

```text
Audit my Klaviyo account for a DTC skincare brand doing $2M a year. What am I missing?
```

Expected: a read-only pass over lists, flows and recent campaigns, then a prioritised gap list against the flow build order in section 7 and the metric thresholds in section 6. No writes.

### Example 2: Diagnose a deliverability drop

```text
My emails are landing in Gmail promotions and opens dropped from 22% to 14%. What is going on?
```

Expected: the section 11 diagnosis path (authentication, blocklists, reputation, bounce logs, sending patterns, content), a note that opens are noisy (section 6), and fixes with a 2-4 week monitoring plan.

### Example 3: De-slop a draft

```text
Here is a draft welcome email. Make it sound like a person, not an AI.
```

Expected: the section 4 protocol (one real opinion, burstiness, blacklist lint, syntax fingerprints, one real number) and a tightened draft with the changes listed.

### Example 4: Stage a campaign without sending

```text
Build next Tuesday's newsletter for engaged subscribers in our ESP, but do not send it.
```

Expected: a draft only, a verified segment count, the section 3 checklist and the pre-send packet. The send waits for an explicit "send it".

## Best Practices

- Do read the account before writing, and verify every AI-built segment against actual counts.
- Do build flows before campaigns, in the section 7 order.
- Do judge results on clicks, replies, conversions and revenue per recipient; treat opens as directional.
- Do keep transactional, marketing, lifecycle and cold outbound on separate rules and domains.
- Don't send or schedule to more than one recipient without explicit approval in the conversation.
- Don't probe unknown `/send`, `/dispatch`, `/trigger`, `/fire` or `/publish` endpoints on a live audience.
- Don't ship raw LLM copy, or raw HTML generated straight from a prompt.

## Limitations

- This is guidance, not a sending tool. Actions run through the ESP's own MCP server, connector or API, under that tool's permissions.
- Benchmarks, penalties, platform features, WhatsApp pricing and model names are mid-2026 figures and change; verify volatile facts before acting.
- Not legal advice. The compliance tables summarise CAN-SPAM, GDPR, CASL, the Australian Spam Act, TCPA and WhatsApp policy; confirm edge cases by jurisdiction.
- The field notes in section 2b come from running Nitrosend; map Nitrosend-specific mechanics (`if_version`, brand selection) to your ESP's equivalents.
- It does not replace a test send in a real inbox, or human ownership of brand voice, strategy and the final send.
- Stop and ask when the consent basis, audience, sender or approval is unclear.

## Security & Safety Notes

- `risk: critical` because the skill guides agents that create segments, flows and campaigns and can stage sends on live ESP accounts.
- Hard gate: no send or schedule to more than one recipient without explicit human approval in the current conversation; single-recipient test sends still need a yes.
- Block the send if authentication is missing, the unsubscribe link or physical address is absent, complaint rate is at or above 0.1%, consent is unclear, or the audience includes suppressed, bounced or complained contacts.
- Never probe unknown mutating endpoints on a live audience; test on sandboxes or cloned campaigns with seed lists.
- Keep ESP API keys out of prompts, templates and logs; use the ESP's MCP authentication or environment configuration.
- Log every autonomous action (segment changed, flow edited, campaign created, send staged) so a human can audit it.
- The only shell command in the skill is `openssl rand -base64 48`, a local random seed string for design divergence; it makes no network calls.

## Common Pitfalls

- **Problem:** A natural-language segment comes back 10x larger than expected.
  **Solution:** Treat it as a bug; check the rules and counts before any send (section 9).
- **Problem:** The agent's MCP context silently resets to a default brand or account after idle.
  **Solution:** Re-assert brand and account before every write batch (section 2b).
- **Problem:** An API with silent parameters defaults to send-to-all.
  **Solution:** Pre-flight assert the audience id and count, and never probe a mutating endpoint on a live audience.
- **Problem:** Opens jump while clicks fall.
  **Solution:** Apple MPP and inbox summaries auto-open mail; judge on clicks and revenue (section 6).
- **Problem:** Migrated contacts get mailed after unsubscribing.
  **Solution:** Verify the authoritative API/export includes every suppression class; reconcile counts before activation.

## Related Skills

- `@email-sequence` - Drafting a single nurture sequence in depth.
- `@cold-email` - Focused B2B cold outreach copy; this skill covers the infrastructure and compliance around it.
- `@copywriting` - Landing page and general marketing copy beyond email.
- `@klaviyo-automation` - Klaviyo operations through Rube MCP; pair it with the gates here.
- `@mailtrap-sending-emails` - Mailtrap sending setup for transactional and bulk streams.

## Additional Resources

- [Email Marketing Bible, the full 19-chapter guide](https://nitrosend.com/email-marketing-bible)
- [Source skill repository (MIT)](https://github.com/CosmoBlk/email-marketing-bible)
