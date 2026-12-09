# PERFORMANCE_OPTIMIZATION.md — Core Web Vitals & 60fps Execution Standards

> **AGENT INSTRUCTION:** An Awwwards design fails if it lags. Enforce strict Core Web Vitals targets (`LCP <= 2.5s`, `INP <= 200ms`, `CLS = 0.00`) across all devices.

## 1. Core Web Vitals & Rendering Targets
- **LCP (Largest Contentful Paint <= 2.5s):**
  - Preload critical above-the-fold hero fonts and hero images (`priority` / `fetchPriority="high"`).
  - Never lazy-load (`loading="lazy"`) any image or component visible inside the initial viewport.
- **CLS (Cumulative Layout Shift = 0.00):**
  - Always declare explicit `width` and `height` (or CSS `aspect-ratio`) on all images, Koboyo SVGs, videos, and dynamic embeds.
  - Reserve fixed skeleton dimensions for async data widgets before hydration.
- **INP (Interaction to Next Paint <= 200ms):**
  - Keep main-thread hydration light; use React Server Components where possible and isolate `'use client'` boundaries to interactive leaf components.

## 2. Animation & Component Library Optimization (React Bits / Aceternity / 21st.dev)
- **GPU-Only Properties:** Animate exclusively `transform` and `opacity`. Never animate `width`, `height`, `top`, `left`, `margin`, or expensive `box-shadow` repaints.
- **Dynamic Code-Splitting:** Lazy-load heavy WebGL/Canvas backgrounds (React Bits) and below-the-fold 3D/parallax sections (Aceternity UI) using `dynamic(..., { ssr: false })` with lightweight static fallbacks.
- **Viewport Throttling:** Pause offscreen canvas/shader loops automatically using `IntersectionObserver` so inactive animations consume 0% CPU/GPU.

## 3. Asset, Font & Bundle Discipline
- **Images & Vectors:** Serve raster images in `AVIF` / `WebP` with responsive `srcset`; optimize Koboyo flat SVG graphics via SVGO and inline critical small SVGs.
- **Icon Tree-Shaking:** Import icons individually (`import { ArrowRight } from 'lucide-react'`)—never import entire icon packs (`import * as Icons`).
- **Fonts:** Self-host via `next/font` (or `font-display: swap` with metric-matched fallbacks) and limit to a maximum of 2 font families and 3 weights.
