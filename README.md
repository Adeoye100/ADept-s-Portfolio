# Adeoye Opeyemi — Software Engineering Portfolio

Live site: **[adept.is-a.dev](https://adept.is-a.dev/)**

A fast, zero-framework portfolio showcasing full-stack and backend engineering work, system architecture diagrams, industry experience, and verifiable credentials.

## Featured Production Systems

1. **Forge Global IP Research Platform** ([fgiprp.com](https://fgiprp.com)) — Multi-registry USPTO trademark clearance and brand protection platform featuring visual/phonetic/semantic risk scoring, Nice Class overlap analysis, Supabase Auth + Forge API + Resend workflow routing, and audit-ready PDF reporting.
2. **Nexos Developer Workspace** ([Docs](https://nexosdoc.vercel.app/)) — Local-first engineering productivity workspace built with Yjs CRDTs and IndexedDB for offline resilience, WebRTC & PartyKit cross-device sync, GitHub-linked Kanban PR blocking, and Gemini AI standup generation.
3. **Sanfaani Service Operations Platform** ([Docs](https://sanfaaniservicesdoc.vercel.app/)) — Operations command center replacing paper tracking across charging bays, coworking desks, and inventory POS with a deterministic `Service → Transaction → Thermal/QR Receipt → AuditLog` pipeline.

## Engineering & Performance Highlights

- **Zero-Bundle Static Architecture:** Single self-contained HTML entry point with semantic landmarks (`<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`), skip-to-content navigation, and full keyboard modal/gallery accessibility.
- **Instant First Paint:** Eliminates blocking preloaders, preloads the critical hero asset with `fetchpriority="high"`, serves compressed WebP media with graceful fallbacks, and configures immutable static asset caching plus security headers in [vercel.json](vercel.json).
- **Theme-Synchronized UI:** Warm Obsidian dark mode and Warm Parchment light mode with anti-FOUC initialization, `prefers-reduced-motion` compliance, responsive mobile fluid-island navigation drawer, and custom [404.html](404.html).
- **SEO & Structured Data:** Includes canonical URL, Open Graph / Twitter Card metadata, and JSON-LD `Person` + `FAQPage` schema.

## Local Preview

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000` in your browser.

## Contact

- **Email:** [adeptswe@gmail.com](mailto:adeptswe@gmail.com)
- **GitHub:** [github.com/Adeoye100](https://github.com/Adeoye100)
- **LinkedIn:** [linkedin.com/in/adeoye-opeyemi-b9a423367](https://www.linkedin.com/in/adeoye-opeyemi-b9a423367)
