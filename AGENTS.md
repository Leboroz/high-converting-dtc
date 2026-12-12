# AGENTS.md

## Project
- Minimal Shopify "Skeleton Theme" (see `README.md`); keep changes lean and aligned with `CONTRIBUTING.md` (no legacy/non-recommended Shopify features).
- No package manager/build/test runner in repo; use Shopify CLI for local work.

## Commands
- Preview/theme dev server: `shopify theme dev` (run from repo root; requires Shopify CLI).
- Lint/theme validation: `shopify theme check` (config: `.theme-check.yml` extends `theme-check:recommended`).
- There is no automated test suite or CI workflow in this repository.

## Architecture (Shopify theme layout)
- `layout/`: top-level wrappers (`theme.liquid`, `password.liquid`); `theme.liquid` loads `snippets/css-variables.liquid`, `assets/critical.css`, `snippets/meta-tags.liquid`, then renders header/footer section groups and `content_for_layout`.
- `templates/*.json`: JSON templates map page types to sections (e.g. `templates/product.json` -> `sections/product.liquid`); `templates/gift_card.liquid` is the Liquid exception.
- `sections/`: page/section modules with `{% schema %}`; section groups are JSON (`header-group.json`, `footer-group.json`).
- `blocks/`: theme blocks (`{% schema %}` + `{% doc %}`) used via `{% content_for 'block'/'blocks' %}` (see `blocks/group.liquid`, `blocks/text.liquid`).
- `snippets/`: reusable Liquid fragments; document params with `{% doc %}` when adding non-trivial snippets (see `snippets/image.liquid`).
- `config/`: `settings_schema.json` is source of theme settings; `config/settings_data.json` is auto-generated/managed by Shopify admin editor (do not hand-edit casually).
- `locales/`: `en.default.json` = storefront strings; `en.default.schema.json` = schema/setting labels (`t:` keys referenced by schemas).

## Conventions / gotchas
- Follow README patterns: prefer CSS variables for single-property settings and classes for multi-property settings; use `{% stylesheet %}` / `{% javascript %}` tags for component CSS/JS (they can appear multiple times but render once).
- Global/base styles live in `assets/critical.css`; keep critical CSS small and truly global.
- When adding schema text, wire labels/default option names through `t:` keys and update locale schema files as needed.
- `.shopifyignore` controls files excluded from Shopify CLI push/pull/dev operations; `.shopify/` and OS/release artifacts are ignored by git.
