# ForkCraft - Lab 3: SCSS 7-1 Architecture & Responsive UI (Variant 10)

Лабораторна робота № 3 з дисципліни «Веб-технології та веб-дизайн» (КПІ, ННІПСА).
Стильова система кулінарного сервісу `ForkCraft` за архітектурою **SCSS 7-1** (`@use` / `@forward`), методологією **BEM** та підходом **Mobile-First** (`360px` -> `768px` -> `1280px`).

## Структура `src/scss/`
- `abstracts/` - `_tokens.scss`, `_helpers.scss` (`px-to-rem`, `gap-step`, `tint-color`, `shade-color`), `_mixins.scss` (`from-bp`, `page-shell`, `flex-stack`, `css-grid`, `type-scale`, кастомна 12-колонкова сітка `flex-row` / `flex-col` через `gap` + `calc()`), `_placeholders.scss` (`%surface-panel`, `%pill-interactive`)
- `vendors/` - `_base-browser.scss`
- `themes/` - `_warm-light.scss` (`--fc-*` змінні у `:root`)
- `base/` - `_reset.scss`, `_typography.scss` (`Outfit` + `DM Sans`), `_motion.scss`, `_utilities.scss`, `_print.scss`
- `layout/` - `_containers.scss`, `_topbar.scss`, `_bottombar.scss` (мобільний нижній таб-бар `56px`)
- `components/` - `_buttons.scss`, `_fields.scss`, `_tags.scss`, `_dish-card.scss`, `_stepper.scss`, `_tables.scss`
- `pages/` - `_home.scss`, `_catalog.scss`, `_recipe.scss`, `_composer.scss`
- `main.scss` - головна точка входу

## Команди
```bash
npm install
npm run dev
npm run lint
npm run build
```
