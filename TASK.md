# TASK.md — Build Progress & Anti-Drift Checkpoint

**Current Phase:** Phase 1 — Discovery & Stack Lock
**Active Blocker:** None
**Last Verified Working State:** Initialized project documentation

---

## Phase 1: Purpose Lock & Architecture (DO NOT SKIP)
- [ ] Capture user's exact purpose statement in `CONTEXT.md`
- [ ] Select non-conflicting component + icon stack from `SKILLS.md`
- [ ] Define color, typography, and motion tokens in `DESIGN_SYSTEM.md`
- [ ] Confirm file structure and route map match user intent (zero bloat)

## Phase 2: Foundation & Core Layout
- [ ] Scaffold project, Tailwind config, and global CSS variables
- [ ] Install selected libraries (`lucide-react`, primary UI kit, motion utilities)
- [ ] Build responsive Navigation Shell & Footer aligned with primary user action
- [ ] **Checkpoint Audit:** Does the navigation only contain links relevant to `CONTEXT.md`?

## Phase 3: Hero & Signature Experience (Awwwards Craft)
- [ ] Implement Hero typography, clear value proposition copy, and primary CTA
- [ ] Integrate focal visual/motion element (React Bits / 21st.dev / Aceternity UI / Koboyo flat graphic)
- [ ] Verify mobile responsiveness and 60fps scroll performance

## Phase 4: Core Functional Sections
- [ ] Section 1: [Define based on `CONTEXT.md`]
- [ ] Section 2: [Define based on `CONTEXT.md`]
- [ ] Section 3: [Define based on `CONTEXT.md`]
- [ ] Integrate Dashboard Icons / React Icons for any integrations or tech badges

## Phase 5: SEO, Security, Performance & Final Verification
- [ ] **SEO Audit (`SEO.md`):** Verify single `<h1>`, unique meta title/description, OG image, JSON-LD schema, `robots.txt`, and `sitemap.xml`
- [ ] **Security Audit (`WEB_SECURITY.md`):** Verify Zod input validation, CSP/HSTS headers, zero exposed secrets, and `rel="noopener noreferrer"` on external links
- [ ] **Performance Audit (`PERFORMANCE_OPTIMIZATION.md`):** Verify `CLS = 0`, `priority` on LCP hero assets, dynamic imports on heavy motion components, and clean tree-shaken icon imports
- [ ] **Accessibility & Motion:** Audit WCAG AA contrast ratios, keyboard focus rings, and `prefers-reduced-motion` support
- [ ] **Production Build:** Run `npm run build` and resolve all TypeScript, ESLint, and bundle warnings

---

## Agent Session Handoff Log (Update After Every Milestone)
| Timestamp / Step | Completed Action | Key Files Modified | Exact Next Action |
| :--- | :--- | :--- | :--- |
| Init | Created all 8 governance docs (`AGENT_RULES.md`, `SKILLS.md`, `CONTEXT.md`, `DESIGN_SYSTEM.md`, `SEO.md`, `WEB_SECURITY.md`, `PERFORMANCE_OPTIMIZATION.md`, `TASK.md`) | Root docs | Populate `CONTEXT.md` from user's prompt and begin Phase 1 |
