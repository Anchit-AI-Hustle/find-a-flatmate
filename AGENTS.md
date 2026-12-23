# Find a Flatmate
Use Node 22 or 24 and npm. Run lint, typecheck, unit tests, build, and relevant SQL/browser tests. Do not seed users, rooms, or admin credentials in production. Keep all writes behind validated server handlers and actor-scoped Postgres RPCs; document changes to the access model and transitions. Never print or commit secrets. Check IMPLEMENTATION-STATUS before release.

- SQL and browser tests need the local Supabase stack (see README). They must never point at a remote project.
- A change to an RPC or policy goes in a new migration with a header comment that states the access-model change, plus a test in `tests/integration`.
- Public copy must not invent statistics, testimonials, verification, pricing or safety guarantees. Only "email verified", "moderator reviewed" and "availability confirmed" exist as trust labels.
- Artwork in `public/art` is decorative illustration; never present it as a real member or home.
- UI uses the tokens and classes in `app/globals.css`; keep WCAG 2.2 AA (the browser tests run axe).

## Website creation (Taste)

When asked to create, design or redesign a website, landing page, storefront or app screen, start with `.claude/skills/website-creation/SKILL.md`. It finds real references through the `taste-engine` MCP server (in `.mcp.json`), then builds with `taste-search`, `taste-director` or `brand-adherence`.

- This repo's own design system, brand and rules win over any reference. Never copy a reference's name, words, logo or images.
- Use Taste searches only (1 credit each). Ask before any extraction (20 credits) or brand check (10 to 30).
- If `taste-engine` is not connected, say so and continue with this repo's design rules.
- Open the finished page at 390, 820 and 1440 px and fix anything cut off or overlapping before calling it done.
