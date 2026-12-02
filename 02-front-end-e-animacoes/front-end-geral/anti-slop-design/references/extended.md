# Conteúdo modularizado

1. **Redundant Badges:** Remove redundant badges only if a text or accessible status name remains; a colored dot alone cannot convey status.
2. **Useless Text Descriptions:** Delete explanatory sentences beneath buttons when the button label is already clear (e.g., remove "Click this button to save your changes" beneath a "Save Changes" button).
3. **Ghost Containers:** Remove wrapping cards with borders and drop shadows that wrap a single input or a single sentence. Let whitespace define grouping.

### Cure 8: Systematic Scaffolding (Battle-Tested UI Layouts)
Never generate free-form chaotic layouts. Anchor every view to a proven structural skeleton:
- **SaaS Application Shell:** Global fixed sidebar (collapsible on mobile, width `240px` or `64px` icon-rail) + Page Header (Breadcrumbs, Search, Global Actions, Profile) + Scrollable Main Content (`max-w-7xl mx-auto px-6 py-8`).
- **High-Density Dashboard:** Sticky Page-Level Control Bar (Date picker, search, view mode) + Top KPI Grid (4 columns, strictly single-row) + Split Analysis Section (70% Primary Trend / 30% Secondary Breakdown) + Detailed Paginated Data Table.
- **Conversion Landing Page:** Ultra-Crisp Nav (Brand, 3-4 links, 1 CTA) + 50ms Emotional Hero (Offer H1, Sub-offer, 1 primary button, 1 secondary link, dominant visual) + Social Proof Strip + 3-Tier Benefit Bento Grid + Interactive Product Preview + Transparent Pricing Matrix + Low-Friction Footer.

---

## 5. Micro-Interactions & The 8-State Interactive Feedback System

Static buttons and dead inputs immediately betray amateur AI generation. Every interactive primitive MUST support all 8 states:

```
[1. Default] ──► [2. Hover] ──► [3. Focus-Visible] ──► [4. Active/Press]
     │                                                        │
     ▼                                                        ▼
[5. Disabled] ◄── [6. Loading/Spinner] ◄── [7. Error] ◄── [8. Success]
```

### The Emil Kowalski Animation Decision Matrix
1. **Frequency Check:**
   - Actions triggered **100+ times/day** (keyboard shortcuts, command menu open/close, table row selection): **0ms duration (INSTANT). NEVER animate.**
   - Standard interactions (tooltips, dropdowns, popovers): **120ms – 180ms**.
   - Modals and full-screen drawers: **200ms – 250ms**.
2. **Easing Rules:**
   - **Never use `ease-in` for UI.** It starts slow and feels laggy.
   - Use punchy, high-tension **`ease-out`**: `cubic-bezier(0.23, 1, 0.32, 1)`.
   - Popovers and dropdowns MUST scale from their trigger point (`transform-origin: top left/right`), not the center of the screen.
3. **Tactile Feedback:**
   - On `:active`, scale down by 2–3%: `transform: scale(0.97); transition: transform 60ms ease-out;`.

```css
/* Production Button CSS Standard */
.btn-primary {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  padding: 0.5rem 1rem;
  font-size: 0.875rem;
  font-weight: 500;
  line-height: 1.25rem;
  border-radius: var(--radius-sm, 6px);
  background: var(--accent-primary, #1d4ed8);
  color: var(--accent-foreground, #ffffff);
  border: 1px solid transparent;
  cursor: pointer;
  user-select: none;
  transition: background-color 140ms ease-out, transform 80ms ease-out, border-color 140ms ease-out;
}

.btn-primary:hover {
  filter: brightness(1.08);
}

.btn-primary:focus-visible {
  outline: 2px solid var(--accent-primary, #1d4ed8);
  outline-offset: 2px;
}

.btn-primary:active {
  transform: scale(0.97);
}

.btn-primary:disabled {
  opacity: 0.5;
  cursor: not-allowed;
  pointer-events: none;
}

@media (prefers-reduced-motion: reduce) {
  .btn-primary { transition: none; }
  .btn-primary:active { transform: none; }
}
```

---

## 6. The 5-Phase Agentic Execution Loop

When executing a UI design, redesign, or frontend refactoring task, follow this exact 5-phase loop:

```mermaid
flowchart TD
    P1["Phase 1: Diagnostic Audit & Clutter Strip"] --> P2["Phase 2: Design Archetype & Token Setup"]
    P2 --> P3["Phase 3: Macro-Layout & 1-to-3 UX Hierarchy"]
    P3 --> P4["Phase 4: Component Craft & 8-State Feedback"]
    P4 --> P5{"Phase 5: 7-Axis Pre-Emit Quality Gate"}
    P5 -- "Score < 4 on any axis" --> P3
    P5 -- "All axes >= 4" --> Output["Deliver Reviewable Code"]
```

### Phase 1: Diagnostic Audit & Clutter Strip
- Scan the existing DOM/CSS for the 12 AI Slop anti-patterns.
- Identify duplicate controls, repeated metric cards, and misplaced filters.
- Strip all non-functional chips, redundant badges, and fake background gradients.

### Phase 2: Design Archetype & Token Setup
- Select the matching archetype (Quiet Luxury SaaS, Technical Dense, Editorial, or Warm Tactile).
- Declare clean CSS custom properties for surfaces, borders, text, and primary accents.
- Define font pairings (Display + Tabular Monospace).

### Phase 3: Macro-Layout & 1-to-3 UX Hierarchy
- Implement Page-Level Control Bar.
- Enforce the 1-to-3 scaling rule: ensure 1 dominant focal element per viewport section.
- Apply mobile linearity to complex desktop sections.

### Phase 4: Component Craft & 8-State Polish
- Replace all raw emojis with crisp SVG vector icons.
- Ensure all inputs have `<label>`, autocomplete, and visible `:focus-visible` rings.
- Apply tactile `:active` micro-scaling and snappy transitions (< 200ms).

### Phase 5: 7-Axis Pre-Emit Quality Gate (Mandatory Self-Critique)
Before providing the final code or marking a task complete, evaluate the implementation against the 7-Axis Quality Gate.

---

## 7. The 7-Axis Pre-Emit Quality Gate Checklist

Score the resulting code from 1 to 5 across all 7 axes. **Every axis must achieve $\ge 4$ before completion:**

| Axis | Evaluation Metric | Threshold Checklist ($\ge 4$ Required) |
| :--- | :--- | :--- |
| **1. Anti-Slop Purity** | Freedom from AI clichés | [ ] Zero purple/indigo radial background blobs<br>[ ] Zero raw emojis used as functional icons<br>[ ] Zero single-word italicized headings<br>[ ] Zero fake vanity stats or marketing fluff cards |
| **2. UX Speed & 1-to-3 Rule** | Logical clarity & efficiency | [ ] 1 clear primary action per viewport section<br>[ ] Max 3 secondary actions<br>[ ] Date pickers and global filters unified at page level<br>[ ] Zero duplicated metric cards or redundant buttons |
| **3. Typographic Discipline** | Personality & hierarchy | [ ] Maximum 2 font families<br>[ ] Tabular numbers enabled on all metrics (`tabular-nums`)<br>[ ] Body text line length $\le 75\text{ch}$<br>[ ] Sentence case used on labels; no tracked-out all-caps screaming |
| **4. Spacing & Geometric Math** | Spatial cadence & alignment | [ ] Strict 4px/8pt grid adherence<br>[ ] Nested corner radius formula respected: $R_{\text{inner}} = R_{\text{outer}} - P$<br>[ ] No cramped cards; minimum 16px internal card padding<br>[ ] Optical centering on icon-text pairs |
| **5. Micro-Interactions & Motion** | Physical feel & responsiveness | [ ] UI transitions snappy and under 200ms<br>[ ] High-frequency actions (100+/day) have 0ms animation<br>[ ] Tactile `:active { transform: scale(0.97) }` feedback present<br>[ ] No sluggish `ease-in` curves |
| **6. Accessibility & Keyboard Flow** | Accessibility checks (partial, not conformance) | [ ] Visible focus rings on all interactive elements (`:focus-visible`)<br>[ ] No `outline: none` without focus replacement ring<br>[ ] Icon-only buttons have `aria-label`<br>[ ] Semantic HTML tags (`<button>`, `<a>`, `<nav>`, `<main>`, `<header>`) |
| **7. Mobile & Responsive Linearity** | Cross-device stability | [ ] Clean vertical stacking on mobile viewports<br>[ ] No accidental overflow; fix layout rather than hiding clipped content, and preserve accessible wide-table scrolling<br>[ ] Minimum 44x44px touch targets on mobile<br>[ ] Table data switches to cards or clean scroll containers |

---

## 8. Before & After Reference Transformations

Use this transformation blueprint when refactoring vibe-coded components:

| Interface Element | Vibe-Coded AI Slop (Before) | Production-Grade Anti-Slop (After) | Engineering Rationale |
| :--- | :--- | :--- | :--- |
| **Page Analytics Header** | Date filter embedded inside 4 individual cards; 3 duplicate click counters. | Single global date range selector in page header; 1 aggregated KPI banner. | Eliminates clutter, synchronizes all cards, and prevents disjointed time slices. |
| **SaaS Sidebar** | Generic icons + emojis, glowing purple gradient on active link, redundant links. | Clean 240px sidebar, unified 1.5px stroke Lucide icons, subtle 1px hairline active border. | Reduces visual fatigue, establishes corporate credibility, and saves vertical space. |
| **Data Comparison** | Huge decorative 3D globe / map widget showing zero regional percentages. | Compact horizontal bar comparison list with percentage deltas and tabular numbers. | Delivers actionable business utility instead of decorative CPU-hogging fluff. |
| **Action Button** | `bg-indigo-600 hover:bg-indigo-700 transition-all duration-300`, no focus ring, no active state. | `bg-zinc-900 text-white hover:bg-zinc-800 active:scale-[0.97] focus-visible:ring-2`, snappy 140ms ease-out. | Provides instant physical response, improves focus feedback; requires full accessibility validation, feels human-crafted. |
| **Settings & Billing** | 5 overlapping cards, billing buried inside random user profile settings. | Dedicated billing tab with transparent plan comparison, active discount math, and direct payment method. | High-frequency commercial tasks must be direct and unburied. |
| **Landing Page Hero** | 140px headline split across 4 lines with 1 word bold-italic, 3 buttons, video preloader. | Crisp 44px headline focused on single core offer, 1 primary CTA, 1 demo link, fast initial render. | Maximizes 50ms first-impression impact; eliminates bounce rate from sluggish pre-loaders. |

---

## 9. Final Verification Assertion

Before delivering code, assert:
> *"Does this interface feel like it was crafted by an elite, disciplined design technologist with extreme respect for the user's attention and time, or does it look like an AI generated it from a prompt? If any element feels like prompt-slop, eliminate it immediately."*

## Limitations

- Opinionated aesthetic rules may conflict with an existing brand system; align tokens with the product's design system when one is already mandated.
- The seven-axis gate is a heuristic checklist, not a substitute for user research, usability testing, or brand/legal review.
- Does not replace accessibility audits, performance profiling, or backend/API design work.
- Archetype tokens and Tailwind examples assume a web stack; native mobile or desktop toolkits need separate patterns.

## Refactor scope and verification limits

Code edits are high impact even when described as visual polish. Preserve behavior, accessible names, required notices, filter scope, state and existing user work; obtain approval before removing functional controls or publishing. Aesthetic scores and preferred action counts are subjective heuristics, not statistical laws or production acceptance evidence. Validate actual contrast across token pairs/states, keyboard and screen-reader operation, zoom and reduced motion. Sample palettes and a focus ring do not prove WCAG conformance. The button CSS covers only several of the eight listed states; implement application-specific loading, error and success semantics and announce relevant status without fabricated telemetry.
