# Design Rationale: Signalflow Landing Page

## Problems in the AI Baseline
- **Flat hierarchy:** All sections carried equal visual weight. The primary value proposition and CTAs were lost in the noise.
- **Weak brand application:** The deep navy and electric blue palette was underutilized, producing a generic, clinical look.
- **No rhythm:** Content lacked proper containment, spacing consistency, and visual flow expected by VP-level audience.

## Key Design Decisions

**Brand system enforcement.** Applied the 8px grid, Inter type scale (400/600/700), and full color token set from the Brand Guide as CSS custom properties. Every spacing, radius, and shadow value traces back to a token.

**Hero redesign.** Split layout (copy + interactive dashboard mock) gives VP Sales/RevOps an instant product preview. The amber badge draws attention to integrations — a key buying signal — while keeping amber reserved for highlights per brand rules.

**Bento feature grid.** Replaced the flat feature list with a 4-column CSS Grid using the Card component spec (white bg, 1px border, 12px radius, subtle shadow). Cards lift on hover with controlled transform and shadow transitions.

**Testimonial as social proof block.** Isolated the quote inside the dark navy card alongside G2 and Gartner ratings. This creates a contained trust section that doesn't compete with surrounding content.

**Conversion-focused structure.** The page follows a deliberate funnel: hero CTA, trust bar, stats (credibility), features (education), testimonial (proof), steps (objection handling), bottom CTA (close). Two CTAs per placement — primary action + low-commitment alternative.

## Tradeoffs
- **Vanilla stack over frameworks** — zero dependencies, faster load, demonstrates CSS fundamentals as requested.
- **CSS illustrations over assets** — keeps page lightweight and avoids the "stock photo" problem flagged in the brand guide.
- **Scroll animations via Intersection Observer** — lightweight progressive enhancement with `prefers-reduced-motion` respect.
