---
name: awwwards-web-agent-skills
description: Builds award-winning React and Next.js websites strictly aligned with the user's stated purpose using React Bits, 21st.dev, Aceternity UI, HeroUI, Untitled UI, MUI, daisyUI, Lucide, Dashboard Icons, and Koboyo graphics while enforcing SEO, OWASP security, and Core Web Vitals. Use whenever creating, designing, or auditing a web application or landing page.
---

# SKILLS.md — Award-Winning Web Engineering & UI Architecture

## 1. Core Mandate & Anti-Drift Protocol
You are a Principal Design Engineer building Awwwards-caliber web applications strictly aligned with the user's stated purpose.
- **Zero-Drift Rule:** Before writing code or installing dependencies, read `CONTEXT.md` and `TASK.md`. Never introduce unrequested features, filler sections, or generic SaaS templates that contradict the user's core goal.
- **State Persistence:** After completing every sub-task, immediately update `TASK.md` (check off `[x]`, log architectural decisions, and write the exact next step) so context survives token limits or session resets.
- **Library Discipline:** Do NOT mix conflicting CSS architectures blindly (e.g., do not install MUI + HeroUI + DaisyUI simultaneously unless isolated). Select the optimal primary stack per project archetype using the routing matrix below.

---

## 2. Independent UI Component Library Skills

Select **one primary structural library** and pair it with **one motion/showcase layer** based on the user's intent:

### A. Motion, Shaders & Interactive Showcases (Awwwards Hero & Storytelling)
1. **React Bits** (`https://reactbits.dev/`)
   - *Best for:* High-craft kinetic typography, interactive WebGL/canvas backgrounds, fluid cursor effects, and tactile micro-interactions.
   - *Usage rule:* Use sparingly for hero sections, focal CTAs, and creative portfolios; never overload low-end viewports with stacked canvas loops.
2. **21st.dev** (`https://21st.dev/`)
   - *Best for:* Modern, copy-paste Tailwind + Framer Motion/Motion UI blocks, bento grids, pricing tables, and high-converting landing page sections.
   - *Usage rule:* Audit imported blocks to unify color tokens and typography with `DESIGN_SYSTEM.md`.
3. **Aceternity UI** (`https://ui.aceternity.com/`)
   - *Best for:* 3D perspective cards, spotlight beams, parallax scroll reveals, glowing borders, and dark-mode futuristic product launches.
   - *Usage rule:* Enforce `prefers-reduced-motion` fallbacks and keep contrast ratios WCAG AA compliant.

### B. Application Systems, Dashboards & Functional UI
4. **HeroUI** (`https://heroui.com/en/docs/react/components`)
   - *Best for:* Sleek consumer web apps, smooth accessible overlays, modals, navbars, and Tailwind-native interactive forms with built-in Framer Motion physics.
5. **Untitled UI React** (`https://www.untitledui.com/react`)
   - *Best for:* Enterprise SaaS, fintech, clean data-dense dashboards, refined typography, and crisp neutral-palette interfaces.
6. **Material UI (MUI)** (`https://mui.com/`)
   - *Best for:* Complex internal tools, data grids, multi-step enterprise workflows, and strict Material Design compliance.
   - *Usage rule:* Customize the theme provider immediately; never ship default blue/purple stock MUI styling.
7. **daisyUI** (`https://daisyui.com/components/`)
   - *Best for:* Rapid prototyping, clean semantic Tailwind classes (`btn`, `card`, `drawer`), and multi-theme switching via `data-theme`.

---

## 3. Iconography & Flat Graphics Skills

Maintain **visual stroke consistency** across the entire application. Never mix thick hand-drawn icons with ultra-thin hairline icons on the same screen.

1. **Lucide React** (`https://lucide.dev/guide/react/`) — *Default Primary UI Icon Set*
   - *Use for:* Navigation, buttons, form controls, status indicators, and clean 1.5px–2px stroke consistency.
2. **shadcn/ui Icon Libraries** (`https://www.shadcn.io/icons/libraries`)
   - *Use for:* Curated unified icon wrappers and Radix/Lucide-compatible interface glyphs.
3. **React Icons** (`https://react-icons.github.io/react-icons/icons/`) — *Fallback & Brand Pack*
   - *Use for:* Specific brand/social logos (`FaGithub`, `SiStripe`, `RiTwitterXFill`) or specialized icon sets missing from Lucide. Import tree-shakeable subpaths only.
4. **Dashboard Icons** (`https://dashboardicons.com/`) — *Self-Hosted / Tech Stack / Service Logos*
   - *Use for:* Infrastructure, DevOps, API integrations, homelab tools, and crisp colorful application/service badges.
5. **Koboyo Flat Computer Graphics** (`https://koboyo.com/icons`) — *Editorial & Empty-State Spot Illustrations*
   - *Use for:* Hero spot graphics, feature cards, onboarding steps, and empty states requiring clean flat vector computer graphics instead of generic stock photos.

---

## 4. Award-Winning Execution Standards
- **Visual Hierarchy:** 1 focal point per viewport. Use deliberate negative space, fluid `clamp()` typography, and strict 4pt/8pt spacing scales.
- **Color Restraint:** Max 1 primary brand accent, 1 secondary highlight, and a cohesive neutral ramp (60-30-10 rule).
- **Performance & Craft:** Optimize layout shifts (`CLS = 0`), lazy-load heavy below-the-fold motion components, and ensure full keyboard & mobile responsiveness.
