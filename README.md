<h1 align="center" style="position: relative;">
  <br>
    <img src="./assets/shoppy-x-ray.svg" alt="logo" width="200">
  <br>
  Shopify Skeleton Theme
</h1>

A minimal, carefully structured Shopify theme designed to help you quickly get started. Designed with modularity, maintainability, and Shopify's best practices in mind.

<p align="center">
  <a href="./LICENSE.md"><img src="https://img.shields.io/badge/License-MIT-green.svg" alt="License"></a>
  <a href="./actions/workflows/ci.yml"><img alt="CI" src="https://github.com/Shopify/skeleton-theme/actions/workflows/ci.yml/badge.svg"></a>
</p>

## Getting started

### Prerequisites

Before starting, ensure you have the latest Shopify CLI installed:

- [Shopify CLI](https://shopify.dev/docs/api/shopify-cli) – helps you download, upload, preview themes, and streamline your workflows

If you use VS Code:

- [Shopify Liquid VS Code Extension](https://shopify.dev/docs/storefronts/themes/tools/shopify-liquid-vscode) – provides syntax highlighting, linting, inline documentation, and auto-completion specifically designed for Liquid templates

### Clone

Clone this repository using Git or Shopify CLI:

```bash
git clone git@github.com:Shopify/skeleton-theme.git
# or
shopify theme init
```

### Preview

Preview this theme using Shopify CLI:

```bash
shopify theme dev
```

## Theme architecture

```bash
.
├── assets          # Stores static assets (CSS, JS, images, fonts, etc.)
├── blocks          # Reusable, nestable, customizable UI components
├── config          # Global theme settings and customization options
├── layout          # Top-level wrappers for pages (layout templates)
├── locales         # Translation files for theme internationalization
├── sections        # Modular full-width page components
├── snippets        # Reusable Liquid code or HTML fragments
└── templates       # Templates combining sections to define page structures
```

To learn more, refer to the [theme architecture documentation](https://shopify.dev/docs/storefronts/themes/architecture).

### Templates

[Templates](https://shopify.dev/docs/storefronts/themes/architecture/templates#template-types) control what's rendered on each type of page in a theme.

The Skeleton Theme scaffolds [JSON templates](https://shopify.dev/docs/storefronts/themes/architecture/templates/json-templates) to make it easy for merchants to customize their store.

None of the template types are required, and not all of them are included in the Skeleton Theme. Refer to the [template types reference](https://shopify.dev/docs/storefronts/themes/architecture/templates#template-types) for a full list.

### Sections

[Sections](https://shopify.dev/docs/storefronts/themes/architecture/sections) are Liquid files that allow you to create reusable modules of content that can be customized by merchants. They can also include blocks which allow merchants to add, remove, and reorder content within a section.

Sections are made customizable by including a `{% schema %}` in the body. For more information, refer to the [section schema documentation](https://shopify.dev/docs/storefronts/themes/architecture/sections/section-schema).

### Blocks

[Blocks](https://shopify.dev/docs/storefronts/themes/architecture/blocks) let developers create flexible layouts by breaking down sections into smaller, reusable pieces of Liquid. Each block has its own set of settings, and can be added, removed, and reordered within a section.

Blocks are made customizable by including a `{% schema %}` in the body. For more information, refer to the [block schema documentation](https://shopify.dev/docs/storefronts/themes/architecture/blocks/theme-blocks/schema).

## Coffee homepage sections

This theme includes a conversion-focused homepage experience for a specialty coffee roaster brand. The `templates/index.json` template maps to eight modular sections, rendered in the following order:

| # | Section | Purpose |
|---|---------|---------|
| 1 | `announcement-bar` | Rotating/static value-prop bar (free shipping, subscribe & save, etc.) |
| 2 | `coffee-hero` | Editorial split hero with headline, subheadline, primary & secondary CTAs, social-proof badge |
| 3 | `roast-pillars` | 3–4 column trust/metric bar (roasted within 48h, direct-trade 86+ SCA, custom grind, pause-anytime subscriptions) |
| 4 | `featured-roasts` | Product grid with roast-level meter, tasting-note pills, price, and quick-add forms |
| 5 | `brew-guide-tabs` | ARIA keyboard-navigable tabbed brew guides (Pour Over, Espresso, French Press, Cold Brew) with ratio tips |
| 6 | `coffee-subscription` | Subscription value breakdown (15% off, free shipping, early access) with 3-step flow |
| 7 | `social-proof-reviews` | Press logo strip + verified buyer review cards with star ratings |
| 8 | `roaster-story` | Split editorial image-and-text brand story (sourcing, small-batch roasting, sustainability) |

Every section includes a full `{% schema %}` block so headings, images, product pickers, colors, and toggles are editable in the Shopify Theme Customizer. Sections render clean SVG placeholders before merchant images or products are assigned.

### Sections with blocks

- **`roast-pillars`** — block type `pillar`: icon (bean/leaf/truck/clock), metric, title, text
- **`featured-roasts`** — block type `product`: product picker, roast level (light/medium/dark), tasting notes, badge label, quick-add toggle
- **`brew-guide-tabs`** — block type `brew_method`: title, method handle, ratio, time, description, featured product, CTA label
- **`social-proof-reviews`** — block types `press` (logo image, alt text) and `review` (author, location, rating, text, bean, brew, avatar)

### Theme settings

New settings were added to `config/settings_schema.json`:

- `type_display_font` — serif display font for headings (pairs with `type_primary_font` for body copy)
- `brand_color_dark` — deep espresso/charcoal accent (`#14110F`)
- `brand_color_light` — warm oat background (`#F7F4EF`)
- `brand_color_cta` — roasted terracotta CTA accent (`#B85D19`)

Brand color tokens are exposed as CSS custom properties in `snippets/css-variables.liquid` (`--color-brand-dark`, `--color-brand-light`, `--color-brand-cta`, etc.) and shared utility classes (`.btn`, `.font-serif`, `.font-sans`, `.pill`, `.roast-meter`, `.stars`) live in `assets/critical.css`.

### Localization

All schema labels use `t:` keys defined in `locales/en.default.schema.json` under the `sections.*` namespace, following the existing theme convention.

## Schemas

When developing components defined by schema settings, we recommend these guidelines to simplify your code:

- **Single property settings**: For settings that correspond to a single CSS property, use CSS variables:

  ```liquid
  <div class="collection" style="--gap: {{ block.settings.gap }}px">
    ...
  </div>

  {% stylesheet %}
    .collection {
      gap: var(--gap);
    }
  {% endstylesheet %}

  {% schema %}
  {
    "settings": [{
      "type": "range",
      "label": "gap",
      "id": "gap",
      "min": 0,
      "max": 100,
      "unit": "px",
      "default": 0,
    }]
  }
  {% endschema %}
  ```

- **Multiple property settings**: For settings that control multiple CSS properties, use CSS classes:

  ```liquid
  <div class="collection {{ block.settings.layout }}">
    ...
  </div>

  {% stylesheet %}
    .collection--full-width {
      /* multiple styles */
    }
    .collection--narrow {
      /* multiple styles */
    }
  {% endstylesheet %}

  {% schema %}
  {
    "settings": [{
      "type": "select",
      "id": "layout",
      "label": "layout",
      "values": [
        { "value": "collection--full-width", "label": "t:options.full" },
        { "value": "collection--narrow", "label": "t:options.narrow" }
      ]
    }]
  }
  {% endschema %}
  ```

## CSS & JavaScript

For CSS and JavaScript, we recommend using the [`{% stylesheet %}`](https://shopify.dev/docs/api/liquid/tags#stylesheet) and [`{% javascript %}`](https://shopify.dev/docs/api/liquid/tags/javascript) tags. They can be included multiple times, but the code will only appear once.

### `critical.css`

The Skeleton Theme explicitly separates essential CSS necessary for every page into a dedicated `critical.css` file.

## Contributing

We're excited for your contributions to the Skeleton Theme! This repository aims to remain as lean, lightweight, and fundamental as possible, and we kindly ask your contributions to align with this intention.

Visit our [CONTRIBUTING.md](./CONTRIBUTING.md) for a detailed overview of our process, guidelines, and recommendations.

## License

Skeleton Theme is open-sourced under the [MIT](./LICENSE.md) License.
