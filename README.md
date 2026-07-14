# Spiritseeds.ca — Shopify Theme

Source of truth for the spiritseeds.ca Shopify theme.

- **Theme:** Garrick (edit) 6.0.3
- **Baseline:** exported from Shopify on 14 Jul 2026 (`theme_export__spiritseeds-ca-garrick-edit-6-0-3__14JUL2026-0229pm.zip`)

## Structure

| Folder | Contents |
| --- | --- |
| `assets/` | CSS, JS, images, fonts |
| `config/` | `settings_schema.json` (theme editor options), `settings_data.json` (current values) |
| `layout/` | `theme.liquid`, `password.liquid` — page shells |
| `locales/` | Translation strings |
| `sections/` | Editor-configurable sections |
| `snippets/` | Reusable Liquid partials |
| `templates/` | Per-page templates (product, collection, cart, …) |

## Workflow

1. Edit locally on a branch.
2. Commit and push to GitHub.
3. Pull into Shopify via the connected GitHub integration when ready to publish.

Because Shopify is connected to this repo, avoid editing the same theme in the Shopify
theme editor while local changes are pending — the editor writes back to `config/settings_data.json`
and templates, which can conflict.
