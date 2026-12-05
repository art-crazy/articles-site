# Agent Notes

Use Feature-Sliced Design for frontend changes.

Why:

- Next.js routes should stay thin: fetch data, compose widgets, define metadata.
- Article/domain UI should live outside `app`, so it can be reused on home, lists, search, categories, and tags.
- Shared UI and helpers should not depend on business entities.
- CSS should be local by default with `*.module.css`; keep `app/(frontend)/styles.css` for tokens, reset, base typography, and page-level layout only.

Preferred structure:

```txt
src/app/(frontend)       route handlers and route pages
src/entities/article     article domain UI and helpers
src/features             user actions such as search
src/widgets              composed page sections
src/shared               shared UI, API clients, formatting, config
```

Rules for future UI work:

- Add new component styles as CSS Modules.
- Do not keep growing global `styles.css` unless the style is truly global.
- Keep source files at 300 lines or shorter. The file-length lint is advisory and should guide refactoring without blocking commits.
- Keep Payload collection/global config in `src/collections`, `src/globals`, and `src/blocks`.
- After UI changes, run `pnpm lint` and `pnpm build`, restart the dev server if config/env changed, and verify the affected pages in the browser.

<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

<!-- BEGIN:nextjs-agent-upgrade -->

## Next.js upgrade reminders

Upgrade reminders emitted by this project's installed Next.js CLI during `next dev` or `next build` are part of the `experimental.agentUpgrade` workflow. Follow these reminders' instructions while respecting user instructions declining upgrades.

<!-- END:nextjs-agent-upgrade -->
