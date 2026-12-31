# HANDOFF

> **Purpose:** the one place a new session reads first — present state, not history. Full detail in [`WORKLOG.md`](WORKLOG.md).
> **Max 50 lines.** Edit in place, replace don't append, prune as you add (see AGENTS.md → Session continuity). **Update at the end of every session.**

**Last updated:** 2026-12-31 (`@toonstrip/astro` 0.1.18, strip unchanged; `ws`/`js-yaml` overrides for Dependabot #66/#68/#69); 2026-12-29 (new post `odyssey-image-trials`, EN/KO, see WORKLOG); 2026-12-24 (new posts `open-image-models-one-gpu` (test images added), `qwen4-vs-qwen38-l40s-agentic-test`, `muse-glimmer-vs-qwen4-l40s` and `claude-cloud-project-local-computer`, EN/KO, see WORKLOG); 2026-12-23 (AGENTS.md audit, docs only, no version bump): `AGENTS.md` shortened, rules kept. 2026-12-09 (전화 너비 헤더 수정: CobaltHeader 액션 행 min-content ~454px가 375px 폰에서 레이아웃 뷰포트를 넓혀 동의 배너를 접지 아래로 밀어냄; ≤30rem에서 GitHub·Subscribe 숨김 + ⌘K kbd 숨김 + 브랜드 nowrap, 로컬 빌드 375px 에뮬레이션으로 innerWidth 375 확인. 이전: 2026-12-05 Dependabot #60 fast-xml-parser 패치: @astrojs/rss ^4.0.18→^4.0.20 bump으로 fast-xml-parser 5.12.0→5.12.1, 커밋 `984acc9` 푸시 완료, 빌드 green 111 pages; 알림 종료는 Dependabot 재스캔 대기. 이전: 2026-11-11 Dependabot 56건 일괄 해결, 2026-11-10 `public/_headers` `/*.md`에 `X-Robots-Tag: noindex` 푸시)
**Status:** **LIVE** at https://danielkimdev.com. Node 24 (`.nvmrc` 24.22.1), tag `0.9`. 2026-10-26: published posts `kit-newsletter-for-my-blog` and `mermaid-to-pele-docs-diagrams` (EN/KO); new side-project portfolio item `pele-animate` (EN/KO, `startDate` 2026-10-21, `order: 5`); it now takes toonstrip's slot in Home's newest-three, see WORKLOG. 2026-10-25: GA now loads only after Accept in a cookie banner (`Consent.astro`, `dk-consent`, prod host only) and `/privacy/` + `/ko/privacy/` are live, see WORKLOG. 2026-10-21: published building-llm-pkm-in-public ep11 + ep12 (EN/KO); added `remark-post-summary` card for the "what you'll get" opener + consistent prose heading spacing, see WORKLOG. 2026-10-17: new post `agent-ready-docs-real-world-test` (names DoveRunner, approved by Daniel), see WORKLOG. Session 22 split the Portfolio into **Career work / Side projects** (group derived from `category`; new `devrel` category; `ai-knowledge-work` → career item `agent-ready-docs` with 301s in `public/_redirects`; new career items `tutorial-videos`, `doverunner-lab`) — deployed 2026-10-15 with the new post `doverunner-lab-ai-workflow` (names DoveRunner, one-off exception approved by Daniel), see WORKLOG 2026-10-15. Session 21 migrated npm → pnpm (`pnpm@11.1.1`). `pnpm run test:e2e` is broken (Astro 7 dev server self-daemonizes; Playwright `webServer` expects foreground). All P0/P1/P2 shipped. Session 14's homepage pipeline still not visually verified. afdocs 99/100 (A); Lighthouse not re-run since 2026-07-01.

## Project in one line

Daniel Kim's bilingual (EN/KO) personal site & blog — Astro static site on Cloudflare Pages. Build brief: [`dev-references/astro-site-prd.md`](dev-references/astro-site-prd.md) (read before substantive work).

## Current state

- **Shipped (live):** P0 + P1 (22–27) + P2 (30–32), all deployed as of 2026-07-07. 2026-11-12: code-scanning fixes (`.md` frontmatter escaping, `workers/kit-rss-draft` regexes), build output unchanged. Per-stage notes in [`WORKLOG.md`](WORKLOG.md); stage status in [`plans/00-index.md`](dev-references/plans/00-index.md).
- **Agent readiness:** afdocs 99/100 (A), all 7 signals live (`llms.txt`, robots content-signal, `.md` siblings, body directive, `_headers`, CF Pages middleware). Gap: `/about.md` parity (timeline data, editorial call). Details: [`dev-references/archive/learning-agent-readiness-updates.md`](learning-agent-readiness-updates.md).
- **Writing-process field:** blog schema `writingProcess: "ai-assisted" | "human-written"` (default `ai-assisted`, no backfill needed). Badge in `BlogPost.astro`. See WORKLOG 2026-08-06.
- **Architecture:** every page → `BaseLayout.astro`, thin per-locale wrappers around shared `XPage.astro`. 3 collections (`blog`, `portfolio`, `timeline`) under `src/content/`, EN/KO paired by `translationKey`. Tokens in `src/styles/tokens.css` — same semantic variable names as always, values now Cobalt (light)/Aurora (dark).
- **Sitewide theme (Cobalt/Aurora, Hallmark skill):** the former homepage-only pilot is now the whole site. Light = Cobalt (cool-white, cobalt-blue accent, Space Grotesk/Inter/JetBrains Mono). Dark = Aurora (dark cyan-bloom, Fraunces serif — Sentient stand-in, cyan accent). `CobaltHeader.astro` is `BaseLayout`'s default header on every route now; `Header.astro` unused, kept pending explicit deletion. Font components moved to `BaseHead.astro` so every page loads them, not just `/`. Old MiniMax brand blue/pink/DM Sans-Outfit-Poppins retired from the token layer.

### Invariants — easy to regress silently
- Font preload is locale-specific: DM Sans EN, Pretendard KO. Never preload Pretendard on EN.
- AA contrast: reuse semantic tokens (`--color-text-muted`, `--color-btn-primary-bg`), not raw grays.
- Blog links: always `getPostPath(entry)` (`utils/blog.ts`). CSP (`public/_headers`, only breaks in production): Umami needs **both** `cloud.umami.is`/`gateway.umami.is`; Giscus needs `giscus.app` in all three of script/frame/connect-src. Kit signup needs `https://app.kit.com` in `form-action`. Newsletter: Kit form `10097710` (`KIT_FORM_ID`, `Subscribe.astro`), EN copy on KO pages for now. Sender `hello@danielkimdev.com` (CF Email Routing → Gmail); domain authenticated in Kit (DKIM/DMARC CNAMEs in CF DNS), Daum delivery verified.
- i18n keys: add to both `en.json` and `ko.json` (parity compile-enforced). Don't fabricate `TODO(daniel)` facts: leave the marker.
- Analytics: GA (`G-JL3PJ65QL3`) is injected by `Consent.astro` after Accept, never in `BaseLayout`. A new tool that sets cookies goes behind the same gate and into `src/data/privacy.ts` (both languages).

## Locked decisions (do not re-litigate without Daniel)

- **Domain/deploy:** `danielkimdev.com` on Cloudflare Pages, static `dist/`. Default deploy = `git push origin main`. Fallback: `pnpm run deploy` (wrangler, `DEPLOY_ALLOW_DIRTY=1`) — never both in one session.
- **i18n routing:** `defaultLocale: "en"`, `prefixDefaultLocale: false` — EN at root, KO under `/ko/`.
- **Design:** [`DESIGN-minimax.md`](dev-references/DESIGN-minimax.md) is superseded (2026-08-26) — kept as historical record only. Live system is Hallmark's Cobalt (light) / Aurora (dark), same token names in `tokens.css`. Dark mode required, WCAG AA both themes.
- **Positioning:** Bridge angle, AI for knowledge work foregrounded. Media-tech/OTT/DRM = career credibility only (About + Portfolio). Portfolio = Career work (any non-`side-ai` category) vs Side projects (`side-ai`), **newest first** via `order`; Home shows the 3 newest by `startDate` (`featured` unused), 2026-10-15.
- **Contact/social:** LinkedIn + email + GitHub + RSS. No X. GitHub repo is public (added 2026-08-21, required for Giscus/GitHub Discussions comments).
- **Naming in content:** blog posts may name the employer when it matters to the story (pele posts, Daniel's call 2026-10-26), never internal identifiers; portfolio keeps employer name. Author via `daniel-writing-style` skill.

## Next steps (priority order)

1. **Newsletter:** post on Kit setup + delivery fix is live (`kit-newsletter-for-my-blog`, WORKLOG 2026-10-26). Auto-drafting runs from `workers/kit-rss-draft` (cron Worker, `cf deploy`, template `My Escape`; each new post becomes a Kit **draft** to review and send). Check the next real post gets a draft, then update the post's "Keep in mind" line (EN/KO). Then create custom field `language`, test signup (Workspace + Daum). Header Subscribe button at phone width: fixed 2026-12-09 (hidden ≤480px, see WORKLOG).
2. **Homepage pipeline section (`/`, `/ko/`) light+dark** — still unconfirmed since session 14.
3. **Cobalt/Aurora polish:** no locked Hallmark token spec for Aurora in this install — palette/fonts reconstructed from scattered refs + a Fraunces sub for Sentient. Worth a design pass; consider a `design.md` to lock it and retire `Header.astro`/`DESIGN-minimax.md`.
4. **Human-written provenance post:** Daniel plans first `writingProcess: human-written` post — remind him to set the field; draft manually, not via `daniel-writing-style`.
5. **Post-deploy Lighthouse / P1 28–29 / P2 33–36:** Lighthouse re-run; OG images, authoring docs + content-lint CI; P2 stages one-line scope.

## Conventions / gotchas

- Dev server: `astro dev --background`. UI testing: Playwright specs in `tests/e2e/*.spec.ts` `pnpm run test:e2e` works again (2026-11-20: Playwright starts `astro dev --ignore-lock`, since Astro 7 daemonizes the dev server under an agent; needs `pnpm exec playwright install chromium` once; 32 specs pass). `astro preview` rejects other Host headers.
- `CLAUDE.md` only imports `AGENTS.md` (`@AGENTS.md`; was a symlink until 2026-12-23, broken on Windows) — edit `AGENTS.md`.
- Publishing (as of 2026-08-21) runs from the wiki project's own session, straight into `src/content/blog/` — mechanical schema conversion per [`dev-references/wiki-to-site-publishing.md`](dev-references/wiki-to-site-publishing.md). Picking up a new `@toonstrip/astro` release: [`dev-references/toonstrip-sync.md`](dev-references/toonstrip-sync.md).
