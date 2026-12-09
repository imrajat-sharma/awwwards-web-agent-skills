# DESIGN_SYSTEM.md — Visual Tokens & Component Rules

## 1. Color Tokens (60-30-10 Rule)
- **Background Primary (60%):** `#0A0A0B` (or `#FAFAFA` for light mode)
- **Surface / Card Elevated (30%):** `#141417` with `1px solid rgba(255,255,255,0.08)`
- **Text Primary:** `#F4F4F6` | **Text Muted:** `#A1A1AA`
- **Brand Accent (10%):** `[HEX]` (Reserved strictly for primary CTAs and active states)

## 2. Typography Scale
- **Display Font:** `[e.g., Plus Jakarta Sans / Clash Display / Instrument Serif]` — tight tracking (`-0.03em`)
- **Body Font:** `[e.g., Inter / Geist]` — relaxed line-height (`1.6`)
- **Mono Font:** `[e.g., JetBrains Mono]` — for metrics, badges, and code

## 3. Motion & Asset Rules
- **Icon Stroke Width:** Strictly `1.75px` across all Lucide icons.
- **Illustration Treatment:** All Koboyo flat graphics must match the primary accent palette (recolor SVG fills if needed).
- **Animation Budget:** Maximum 1 continuous ambient animation per viewport (e.g., React Bits background); all scroll reveals trigger `once: true`.
