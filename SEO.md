# SEO.md — Technical SEO, Semantic Structure & Discoverability Rules

> **AGENT INSTRUCTION:** Enforce these standards on every public-facing route. Never ship placeholder `<title>` tags, missing Open Graph assets, or non-semantic `<div>` soup.

## 1. Semantic HTML & Document Outline
- **Strict Heading Hierarchy:** Exactly **one** `<h1>` per page containing the primary intent keyword. Never skip heading levels (`<h1>` -> `<h3>` is forbidden; always follow `<h1>` -> `<h2>` -> `<h3>`).
- **Landmark Elements:** Wrap layout regions in native `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, and `<footer>` tags instead of generic `<div>` containers.
- **Accessible Link & Image Text:**
  - Every `<img>` / SVG illustration must include descriptive, context-aware `alt` attributes (`alt=""` only for purely decorative backgrounds).
  - Never use `"Click here"` or `"Read more"` as standalone anchor text; use descriptive destination labels.

## 2. Metadata, Open Graph & Twitter Cards
Every route must export route-specific metadata (e.g., Next.js `Metadata` API or `react-helmet-async`):
- **Title Tag:** `50–60 characters` (`[Primary Value Prop / Page Name] | [Brand Name]`).
- **Meta Description:** `140–155 characters` summarizing user benefit with a clear call to action.
- **Canonical URL:** Explicit `<link rel="canonical" href="..." />` to prevent duplicate query-parameter indexing.
- **Social Sharing Tags:**
  - `og:title`, `og:description`, `og:url`, `og:type` (`website` or `article`), and `og:image` (`1200x630px`).
  - `twitter:card` set to `summary_large_image`.

## 3. Structured Data (JSON-LD Schema)
Inject valid `<script type="application/ld+json">` blocks tailored to the project purpose in `CONTEXT.md`:
- **SaaS / Web App:** `SoftwareApplication` + `Organization` + `FAQPage`
- **Portfolio / Agency / Local Business:** `Person` or `ProfessionalService` + `BreadcrumbList`
- **E-Commerce / Product:** `Product` + `Offer` + `AggregateRating`

## 4. Crawlability & Indexing Files
- **`robots.txt`:** Explicitly allow public marketing/content routes and disallow `/api/`, `/admin/`, `/dashboard/`, and `/auth/`.
- **`sitemap.xml`:** Auto-generate dynamic XML sitemap listing all canonical public routes with `<lastmod>` and `<priority>`.
