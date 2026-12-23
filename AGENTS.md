## Project

Daniel Kim's personal site and blog — an Astro static site, bilingual (EN/KO), serving as a personal-brand hub and public digital garden for media-tech / OTT / DRM / AI topics. The `<ComicStrip>` demo on one blog post depends on `@toonstrip/astro` (npm); before bumping it, read [`dev-references/toonstrip-sync.md`](dev-references/toonstrip-sync.md).

The full build brief lives in [`dev-references/astro-site-prd.md`](dev-references/astro-site-prd.md). **Read it before doing substantive work** — it covers goals, information architecture, i18n model, design system, content schemas (Astro content collections + Zod), tech stack, and priority tags (P0 → P1 → P2). When a decision is ambiguous, prefer the simplest Astro-native approach and leave a `TODO(daniel):` comment rather than inventing facts.

Blog posts are final before they reach this repo: Daniel drafts them in a separate LLM-wiki project, and publishing runs **from that project's own session**, writing directly into `src/content/blog/{en,ko}/` (no staging folder here). **Do not run `daniel-writing-style` in this project for first-draft authoring**; turning a draft into a live post is a mechanical schema/format conversion. Follow [`dev-references/wiki-to-site-publishing.md`](dev-references/wiki-to-site-publishing.md). **Exception:** a retroactive audit of published posts against a *changed* skill version, only when Daniel explicitly asks (precedent: WORKLOG 2026-08-20).

## Session continuity

At the **start** of a session, read [`HANDOFF.md`](HANDOFF.md) — it holds the current state, locked decisions, and next steps. At the **end** of a session, update `HANDOFF.md` to reflect the new present state and append a dated entry to [`WORKLOG.md`](WORKLOG.md) (append-only history, newest on top).

**HANDOFF.md: max 50 lines.** It is a *snapshot of the present*, not a log. When updating it:

- **Edit in place; replace, don't append.** Never stack `Last session` / `Prior session` / `Earlier this session` narratives — that history goes in `WORKLOG.md` only.
- **Prune as you add.** Drop anything now done, historical, or superseded; per-stage implementation write-ups belong in `WORKLOG.md`, with HANDOFF linking to it.
- **Keep the fixed sections** (Status · Project · Current state + Invariants · Locked decisions · Next steps · Open · Conventions) — add facts within them, don't grow new narrative sections.
- Before saving, check the line count. Anything pushing it over 50 lines gets moved into a new `WORKLOG.md` entry instead of staying in the snapshot.

**AGENTS.md: max 80 lines.** Keep only what's needed at session start — project orientation, HANDOFF/WORKLOG rules, core working agreements. Rarely-needed detail belongs in another doc, not inline here.

## Development

When starting the dev server, use background mode:

```
astro dev --background
```

Manage the background server with `astro dev stop`, `astro dev status`, and `astro dev logs`.

## Testing & browser debugging

The Playwright **MCP server is intentionally removed** (a full DOM snapshot every turn burns tokens); see [`dev-references/web-browser-test.md`](dev-references/web-browser-test.md).

**Rule: never test UIs by agentic browser driving. Write standalone Playwright specs and run them locally.**

- Specs live in `tests/e2e/*.spec.ts`; config is `playwright.config.ts` (chromium, `baseURL` `http://localhost:4321`, auto-starts `astro dev --ignore-lock`, reuses a running one).
- Run with `pnpm run test:e2e` (compact `line` reporter) or `pnpm run test:e2e:ui` for the interactive runner.
- Only read the spec code and filtered terminal logs — e.g. `pnpm run test:e2e 2>&1 | grep -A 5 -i error`. Don't pull raw DOM/HTML into context.
- Exception, visual/layout checks only: prefer native Computer Use (screenshots) over sifting CSS/HTML; browsers are granted at "read" tier, so use the claude-in-chrome MCP for any clicking/typing.
- Keep assertions generic (status + title + visible heading) for smoke coverage; tighten per-page when testing a specific feature.
- Run `/clear` or `/compact` when switching between unrelated UI tasks so stale browser snapshots aren't resubmitted.

## Tool usage

- **Web content:** `defuddle parse <url> --md` (install: `npm install -g defuddle`).
- **PDF, Office, images to markdown:** `markitdown <file>` (install: `pip install markitdown`).
- If either CLI is not on `PATH`, install it first. Do not fall back to WebFetch or raw file reads when the CLI is available.
- Astro docs: https://docs.astro.build. Check the relevant guide before work on routing, content collections, framework components, styling or i18n.
