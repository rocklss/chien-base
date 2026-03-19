# GEMINI.md - Project Context

## Project Overview
**Skeleton Theme** is a minimalist, carefully structured Shopify theme designed as a foundational starting point for developers. It adheres to Shopify's best practices, emphasizing modularity, maintainability, and performance. The theme is built using **Liquid** and is intended to be managed with the **Shopify CLI**.

## Key Technologies
- **Liquid**: Shopify's templating language.
- **Shopify CLI**: For theme development, previewing, and deployment.
- **Theme Check**: For linting Liquid and theme structure.
- **JSON Templates**: For merchant-driven customization.

## Architecture
The project follows the standard Shopify Theme structure:
- `assets/`: Static assets (CSS, JS, images). Includes `critical.css` for essential styles.
- `blocks/`: Reusable UI components that can be nested within sections.
- `config/`: Global theme settings (`settings_data.json`, `settings_schema.json`).
- `layout/`: Top-level wrappers (`theme.liquid`, `password.liquid`).
- `locales/`: Translation files for internationalization.
- `sections/`: Modular page components with customizable schemas.
- `snippets/`: Reusable Liquid fragments (e.g., `css-variables.liquid`, `meta-tags.liquid`).
- `templates/`: JSON templates defining page structures (e.g., `product.json`, `index.json`).

## Building and Running
Development and deployment are handled via the Shopify CLI.

### Preview Development
```bash
shopify theme dev
```
Starts a local development server and provides a preview URL.

### Linting
```bash
shopify theme check
```
Runs `theme-check` to validate Liquid syntax and theme structure according to recommended rules.

### Deployment
```bash
shopify theme push
```
Uploads the theme to the connected Shopify store.

## Development Conventions
- **Minimalism**: Maintain a lean codebase; avoid bloat or non-recommended features.
- **Modularity**: Leverage Sections and Blocks to create flexible, merchant-customizable layouts.
- **CSS Strategy**:
    - Use `assets/critical.css` for styles required on every page.
    - Prefer the `{% stylesheet %}` tag within sections/blocks for component-specific styles.
    - Use CSS variables (e.g., in `snippets/css-variables.liquid`) for settings-driven styles.
    - Use classes for settings that control multiple CSS properties.
- **JavaScript Strategy**: Prefer the `{% javascript %}` tag within sections/blocks for component-specific logic.
- **Performance**: Preload critical fonts and CSS as demonstrated in `layout/theme.liquid`.
- **Translations**: Always use the `t:` prefix in schemas and `| t` filter in Liquid to support internationalization.

## CI/CD
The project uses GitHub Actions (`.github/workflows/ci.yml`) to automatically run `theme-check` on every push to ensure code quality.
