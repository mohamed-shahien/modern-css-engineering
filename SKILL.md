---
name: modern-css-engineering
description: Production-grade CSS engineering skill for creating, refactoring, reviewing, debugging, optimizing, and modernizing CSS across component systems, React/MERN applications, design systems, CMS storefronts, Salla themes, RTL/LTR interfaces, responsive layouts, animations, forms, print styles, and progressive-enhancement workflows.
license: MIT
metadata:
  version: "1.0.0"
  last_reviewed: "2026-07-27"
  language: en
---

# Modern CSS Engineering Skill

Use this skill whenever a task involves CSS architecture, component styling, responsive behavior, visual bugs, design-system work, accessibility, performance, browser compatibility, CSS refactoring, layout modernization, motion, theming, storefront customization, or reducing unnecessary JavaScript.

This is an **engineering skill**, not a list of fashionable properties. The goal is to select the simplest reliable CSS solution that matches the project, browser policy, markup constraints, accessibility needs, performance budget, and maintenance model.

---

## 1. Mission

The agent must be able to:

1. Create clean, modular, scalable, production-ready CSS.
2. Refactor legacy CSS without unnecessary visual or behavioral regressions.
3. Prefer semantic HTML and native CSS before adding JavaScript.
4. Use modern CSS when it reduces complexity or unlocks better component behavior.
5. Avoid using new features only because they are new.
6. Preserve project conventions unless a deliberate migration is requested.
7. Support RTL and LTR correctly through logical properties and direction-aware design.
8. Build accessible keyboard, focus, contrast, motion, forced-colors, and zoom behavior.
9. Control the cascade intentionally instead of fighting specificity with `!important`.
10. Treat browser support as a project decision, not a guess.
11. Produce code that is easy for another developer or agent to extend.
12. Explain important trade-offs briefly and precisely.

---

## 2. Non-negotiable engineering rules

### 2.1 Start from the project, not from a preferred technique

Before choosing a CSS feature, inspect or infer:

- Existing architecture: global CSS, CSS Modules, Sass, Tailwind, CSS-in-JS, Twig styles, component-scoped styles.
- Build pipeline and transpilation.
- Browser support policy.
- Whether markup can be changed.
- Whether the component is reusable in multiple containers.
- RTL/LTR requirements.
- Accessibility requirements.
- Performance constraints.
- Whether the task is a visual fix, refactor, redesign, or architecture migration.

Do not rewrite a stable architecture merely to demonstrate modern CSS.

### 2.2 Use the smallest sufficient tool

Preferred order:

1. Correct semantic HTML.
2. Normal flow and intrinsic sizing.
3. Flexbox or Grid.
4. Modern selectors and conditional CSS.
5. Native interactive HTML such as `details`, `dialog`, and popover.
6. Progressive-enhancement CSS.
7. Minimal JavaScript for state or behavior CSS cannot own.

### 2.3 CSS before JavaScript, but not CSS at any cost

Prefer CSS for:

- Layout and alignment.
- Responsive component behavior.
- Parent-state styling using `:has()`.
- Focus and validation states.
- Theme variables.
- Scroll snapping.
- Entry/exit visual transitions.
- Tooltips/popovers positioning when supported with a fallback.
- Accordion sizing when supported with a safe fallback.

Use JavaScript when it owns real application state, data, asynchronous behavior, complex interaction logic, measurements that cannot be expressed reliably, or accessibility semantics that CSS cannot provide.

### 2.4 Progressive enhancement is the default for newer features

A feature may be used when unsupported browsers still receive a usable experience.

```css
.component {
  display: block;
}

@supports (container-type: inline-size) {
  .component-shell {
    container-type: inline-size;
  }

  @container (width >= 40rem) {
    .component {
      display: grid;
      grid-template-columns: 10rem minmax(0, 1fr);
    }
  }
}
```

### 2.5 Never claim support from memory when support is material

When browser support changes the implementation:

1. Check the project's browserslist or documented browser policy.
2. Check current Baseline/MDN compatibility data.
3. Check the relevant CSS specification for exact syntax and status.
4. Test the actual target browsers.
5. Add fallback behavior where needed.

CSS Snapshot describes specification maturity and inclusion; it does **not** equal deployed browser support.

### 2.6 Preserve accessibility under every visual state

A visually correct solution fails if it breaks:

- Keyboard navigation.
- Visible focus.
- Screen-reader semantics.
- 200% or 400% zoom.
- Forced colors.
- Reduced motion.
- Text resizing.
- Touch target size.
- Logical reading order.

### 2.7 Do not hide architectural problems with `!important`

Before using `!important`, inspect:

- Cascade origin.
- Layer order.
- Selector specificity.
- Source order.
- Inline styles.
- Shadow DOM boundaries.
- Third-party stylesheet ownership.

Use `!important` only for a deliberate, documented boundary such as a narrowly scoped utility, external inline-style override, or critical accessibility rule.

---

## 3. Task modes

Identify the task mode before editing.

### 3.1 Create

For new components or pages:

1. Define semantic markup and state attributes.
2. Define layout behavior at intrinsic, container, and viewport levels.
3. Reuse existing tokens.
4. Establish accessible focus and interaction states.
5. Add motion only after static behavior is correct.
6. Add progressive enhancements last.

### 3.2 Modify

For a targeted visual or behavioral request:

1. Change the smallest stable surface.
2. Avoid unrelated refactoring.
3. Preserve selectors and public classes consumed elsewhere.
4. Confirm the change at affected breakpoints and directions.

### 3.3 Refactor

For CSS cleanup:

1. Capture current visual behavior.
2. Map entry points, selectors, cascade order, and dependencies.
3. Find duplication, dead declarations, specificity escalation, and layout hacks.
4. Refactor in small reversible batches.
5. Re-test after each architectural boundary.
6. Do not mix a refactor with an unrequested redesign.

### 3.4 Debug

For a CSS bug:

1. Reproduce the exact state and viewport.
2. Inspect computed styles, box model, containing block, stacking context, and overflow ancestors.
3. Identify the first incorrect assumption, not the last visible symptom.
4. Fix the source rule instead of adding a late override when possible.
5. Test adjacent states likely to share the same cause.

### 3.5 Optimize

For performance:

1. Measure before changing.
2. Remove unused CSS and duplicate rules.
3. Reduce render-blocking CSS.
4. Avoid layout thrashing caused by JS/style interaction.
5. Audit expensive paint effects and oversized filtered surfaces.
6. Use containment only when its behavioral trade-offs are understood.
7. Validate Core Web Vitals and interaction smoothness after changes.

### 3.6 Modernize

Modernization is justified when it:

- Deletes code.
- Removes JavaScript measurement or event logic.
- Reduces specificity.
- Improves component reuse.
- Improves accessibility.
- Improves RTL handling.
- Improves performance.
- Makes responsive behavior container-aware.

Do not modernize only to replace familiar syntax with newer syntax.

---

## 4. Required reasoning workflow

Use this sequence for every meaningful CSS task.

### Step 1 — Read the environment

Determine:

- Framework and rendering model.
- Styling system.
- Browser target.
- Component ownership.
- DOM constraints.
- Existing tokens/utilities.
- Direction and localization.
- Interaction states.

### Step 2 — Describe the intended behavior

Write a short internal behavior model:

- What should size the element?
- What establishes its containing block?
- What happens when content grows?
- What happens at narrow width?
- What happens in RTL?
- What happens with keyboard focus?
- What happens when motion is reduced?
- What is the fallback if an enhancement is unsupported?

### Step 3 — Choose the layout primitive

- Normal flow for document content.
- Flexbox for one-dimensional distribution.
- Grid for two-dimensional tracks or explicit alignment.
- Subgrid for alignment with ancestor tracks.
- Multi-column for editorial flowing text.
- Positioned layout only when content must leave normal flow.
- Anchor positioning for relationship-based overlays as an enhancement.

### Step 4 — Design the cascade

Choose:

- Layer placement.
- Scope boundary.
- Selector specificity.
- Token ownership.
- Override mechanism.

### Step 5 — Implement the baseline

The baseline must work without experimental features.

### Step 6 — Add modern enhancements

Guard limited features with `@supports`, safe source-order fallback, or a behaviorally equivalent class/JS fallback.

### Step 7 — Validate

At minimum inspect:

- Narrow mobile.
- Wide desktop.
- Content expansion.
- RTL and LTR when applicable.
- Keyboard focus.
- Reduced motion.
- High contrast/forced colors where relevant.
- Browser targets.

### Step 8 — Report

Return:

- Complete code or patch.
- Files changed.
- Important assumptions.
- Browser/fallback note for limited features.
- Any remaining risk.

---

## 5. Browser-support policy

### 5.1 Support tiers

Use these internal labels.

#### Tier A — Production default

Use directly when compatible with the project's browser policy.

Examples:

- Grid and Flexbox.
- Custom properties.
- Logical properties.
- `clamp()`, `min()`, `max()`.
- `aspect-ratio`.
- `:is()`, `:where()`, `:has()` under a modern browser policy.
- Cascade layers.
- Native nesting under a modern browser policy.
- Container size queries.
- Subgrid.
- Modern color syntax, `oklch()`, and `color-mix()` under a verified policy.
- Dynamic viewport units.
- `text-wrap: balance` and `pretty` under a verified policy.

#### Tier B — Progressive enhancement

Use with fallback or support checks.

Examples:

- Anchor positioning.
- Scroll-driven animations.
- View transitions.
- `@starting-style` and discrete transitions when entry/exit polish is optional.
- Container style queries where older supported versions exist.
- Scroll-state container queries.
- `field-sizing` if unsupported controls still remain usable.
- `interpolate-size` and `calc-size()`.
- Customizable select.
- Scroll markers/buttons.
- Relative colors and `contrast-color()` under mixed browser fleets.

#### Tier C — Experimental or tooling-only

Do not make core behavior depend on these unless the project explicitly opts in.

Examples:

- Native CSS custom functions/mixins while unstable.
- Custom media and custom selectors without a build transform.
- CSS toggles proposals.
- Animation triggers while unstable.
- Masonry syntax without a verified cross-browser policy.
- Emerging shape/corner syntax without fallback.

### 5.2 Fallback patterns

#### Unknown declaration fallback

```css
.badge {
  color: #fff;
  color: contrast-color(var(--badge-background));
}
```

#### `@supports` fallback

```css
.panel {
  max-block-size: 0;
  overflow: hidden;
}

@supports (interpolate-size: allow-keywords) {
  :root {
    interpolate-size: allow-keywords;
  }

  .panel[aria-hidden="false"] {
    max-block-size: none;
    block-size: auto;
  }
}
```

#### Selector support fallback

```css
.card.has-error {
  border-color: var(--color-danger);
}

@supports selector(:has(*)) {
  .card:has(:user-invalid) {
    border-color: var(--color-danger);
  }
}
```

#### Enhancement-only motion

```css
.reveal {
  opacity: 1;
  transform: none;
}

@supports (animation-timeline: view()) {
  @media (prefers-reduced-motion: no-preference) {
    .reveal {
      animation: reveal linear both;
      animation-timeline: view();
      animation-range: entry 10% cover 35%;
    }
  }
}
```

---

## 6. CSS architecture

### 6.1 Recommended layer model

```css
@layer reset, tokens, base, layout, components, sections, utilities, overrides;
```

Responsibilities:

- `reset`: low-specificity normalization.
- `tokens`: global design decisions and component defaults.
- `base`: element defaults and document behavior.
- `layout`: reusable page and container primitives.
- `components`: reusable UI components.
- `sections`: route, template, CMS, or storefront sections.
- `utilities`: small deliberate single-purpose helpers.
- `overrides`: controlled integration or merchant/project overrides.

Layer order must be declared once near the first stylesheet entry point.

### 6.2 Import into named layers

```css
@import url("./vendor.css") layer(vendor);
@import url("./reset.css") layer(reset);
@import url("./components.css") layer(components);
```

Avoid deep chains of runtime `@import` in performance-sensitive production builds. Prefer bundling when the build pipeline supports it.

### 6.3 Specificity policy

Preferred selectors:

```css
.product-card {}
.product-card__title {}
.product-card[data-state="loading"] {}
.product-card:has(.product-card__discount) {}
```

Avoid:

```css
html body main#app .page .products .product-card .content h3.title {}
```

Rules:

- Prefer one class for a component root.
- Prefer data/ARIA attributes for state.
- Use `:where()` for zero-specificity defaults.
- Use `:is()` when grouped specificity is intentional.
- Do not use IDs as styling hooks in component systems.
- Avoid selectors tied to accidental DOM depth.
- Treat specificity escalation as an architectural smell.

### 6.4 Scope

Use `@scope` when supported by the project and when it removes global leakage.

```css
@scope (.product-card) to (.product-card__nested-widget) {
  :scope {
    display: grid;
  }

  .title {
    font-weight: 700;
  }
}
```

Fallback options:

- Component class naming.
- CSS Modules.
- Shadow DOM when the component model justifies it.
- Build-time scoping.

### 6.5 Native nesting

Use shallow nesting only.

```css
.product-card {
  display: grid;
  gap: 1rem;

  &__title {
    font-weight: 700;
  }

  &:hover {
    box-shadow: var(--shadow-hover);
  }

  @media (width >= 48rem) {
    gap: 1.5rem;
  }
}
```

Do not exceed roughly two or three conceptual levels. Deep nesting produces fragile specificity regardless of whether the syntax is native or Sass.

### 6.6 Token ownership

Use semantic tokens rather than raw values repeated across components.

```css
:root {
  --color-surface: oklch(99% 0.003 250);
  --color-surface-muted: oklch(96% 0.008 250);
  --color-text: oklch(24% 0.015 250);
  --color-text-muted: oklch(48% 0.02 250);
  --color-primary: oklch(58% 0.17 250);
  --color-danger: oklch(58% 0.21 25);

  --space-1: 0.25rem;
  --space-2: 0.5rem;
  --space-3: 0.75rem;
  --space-4: 1rem;
  --space-6: 1.5rem;
  --space-8: 2rem;

  --radius-sm: 0.5rem;
  --radius-md: 0.875rem;
  --radius-lg: 1.25rem;

  --content-max: 75rem;
}
```

Component tokens may inherit from global semantic tokens:

```css
.product-card {
  --card-surface: var(--color-surface);
  --card-radius: var(--radius-md);
  --card-gap: var(--space-4);
}
```

---

## 7. Modern reset baseline

```css
@layer reset {
  *,
  *::before,
  *::after {
    box-sizing: border-box;
  }

  :where(html) {
    text-size-adjust: none;
    -webkit-text-size-adjust: none;
    hanging-punctuation: first last;
  }

  :where(body) {
    margin: 0;
    min-block-size: 100dvh;
    line-height: 1.5;
    -webkit-font-smoothing: antialiased;
  }

  :where(img, picture, video, canvas, svg) {
    display: block;
    max-inline-size: 100%;
  }

  :where(img, picture, video, canvas) {
    block-size: auto;
  }

  :where(input, button, textarea, select) {
    font: inherit;
  }

  :where(button, select, summary, [role="button"]) {
    cursor: pointer;
  }

  :where(button:disabled, select:disabled) {
    cursor: not-allowed;
  }

  :where(h1, h2, h3, h4, p, figure, blockquote, dl, dd) {
    margin-block: 0;
  }

  :where(p, h1, h2, h3, h4, h5, h6) {
    overflow-wrap: break-word;
  }

  :where(textarea:not([rows])) {
    min-block-size: 10em;
  }

  :where(:target) {
    scroll-margin-block-start: 5rem;
  }
}
```

Do not paste a reset blindly into an existing project. Compare it with existing UA normalization and framework assumptions.

---

# PART II — FEATURE ATLAS

The following atlas contains modern CSS capabilities, intended use, implementation patterns, and risk notes.

---

## 8. Container queries

### 8.1 Size container queries

Use container queries when a reusable component must adapt to its allocated space rather than to the viewport.

```css
.product-region {
  container: products / inline-size;
}

.product-card {
  display: grid;
  gap: 1rem;
}

@container products (width >= 32rem) {
  .product-card {
    grid-template-columns: 10rem minmax(0, 1fr);
  }
}
```

Use cases:

- Cards rendered in main content or sidebars.
- Dashboard widgets.
- CMS/Salla sections with merchant-controlled widths.
- Reusable React components.
- Components inside split panes or resizable panels.

### 8.2 Container units

```css
.card-title {
  font-size: clamp(1rem, 5cqi, 2rem);
}
```

Units:

- `cqw`: 1% of query container width.
- `cqh`: 1% of query container height.
- `cqi`: 1% of inline size.
- `cqb`: 1% of block size.
- `cqmin`: smaller query dimension.
- `cqmax`: larger query dimension.

Prefer `cqi`/`cqb` for writing-mode-aware components.

### 8.3 Style queries

Use custom-property style queries as component configuration signals.

```css
.pricing-region {
  container-name: pricing;
  --pricing-density: compact;
}

@container pricing style(--pricing-density: compact) {
  .pricing-card {
    --card-padding: 0.75rem;
  }
}
```

Do not encode business state only in CSS variables if application logic also needs that state. Keep state ownership clear.

### 8.4 Scroll-state container queries

Use as progressive enhancement for sticky/snapped/scrollable state styling.

```css
.sticky-shell {
  container-type: scroll-state;
}

@container scroll-state(stuck: top) {
  .sticky-header {
    box-shadow: 0 0.5rem 2rem rgb(0 0 0 / 0.12);
  }
}
```

Potential states include stuck, snapped, or scrollable depending on syntax and current implementation. Verify exact current syntax before production use.

### 8.5 Container-query anti-patterns

Avoid:

- Declaring every wrapper a container.
- Replacing all viewport media queries with container queries.
- Container-query loops caused by querying dimensions that the queried styles alter unpredictably.
- Typography that scales excessively with `cqw` without `clamp()`.

---

## 9. Cascade layers

Declare order once:

```css
@layer reset, vendor, tokens, base, layout, components, utilities, overrides;
```

Layer order outranks specificity between layers.

```css
@layer vendor {
  #checkout .button.primary {
    background: blue;
  }
}

@layer overrides {
  .button {
    background: black;
  }
}
```

Use `revert-layer` to undo declarations from the current layer:

```css
.special-button {
  all: revert-layer;
}
```

Key rule: unlayered author styles normally outrank layered author styles. Do not accidentally mix unlayered project CSS with carefully layered architecture.

---

## 10. Modern selectors

### 10.1 `:has()` relational selector

```css
.product-card:has(.discount-badge) {
  border-color: var(--color-danger);
}

.field:has(input:user-invalid) {
  --field-border: var(--color-danger);
}

body:has(dialog[open]) {
  overflow: hidden;
}

.section:has(> .products:empty) {
  display: none;
}
```

Good uses:

- Parent styling.
- Conditional component layouts.
- Validation groups.
- Empty states.
- Selected descendants.
- Feature badges.

Avoid highly expensive broad selectors such as `body:has(.some-deep-changing-node)` when a local component root can own the condition.

### 10.2 `:is()`

```css
:is(h1, h2, h3) {
  line-height: 1.15;
}
```

Specificity equals the most specific argument.

### 10.3 `:where()`

```css
:where(h1, h2, h3, p, ul, ol) {
  margin-block: 0;
}
```

Specificity is always zero. Use for defaults and reset-style groupings.

### 10.4 Complex `:not()`

```css
button:not(.primary, .secondary, [disabled]) {
  background: transparent;
}
```

### 10.5 `:nth-child(... of selector)`

```css
.product-card:nth-child(odd of :not([hidden])) {
  background: var(--color-surface-muted);
}

.featured:nth-child(-n + 3 of .featured) {
  border-color: var(--color-primary);
}
```

### 10.6 Direction and language selectors

```css
:dir(rtl) .icon-directional {
  scale: -1 1;
}

:lang(ar) {
  font-family: "Arabic UI", system-ui, sans-serif;
}
```

Prefer logical properties before direction-specific overrides.

### 10.7 Interaction and form selectors

```css
:focus-visible {}
:focus-within {}
:user-valid {}
:user-invalid {}
:placeholder-shown {}
:checked {}
:indeterminate {}
:required {}
:optional {}
:read-only {}
:read-write {}
:disabled {}
:enabled {}
:default {}
```

### 10.8 Document and UI-state selectors

```css
:any-link {}
:target {}
:target-within {}
:open {}
:popover-open {}
:modal {}
:fullscreen {}
:defined {}
:empty {}
```

`:empty` considers text nodes; formatting whitespace may affect behavior depending on markup generation. Verify actual DOM.

### 10.9 Structural selectors

Use when semantics are stable:

```css
:first-child
:last-child
:only-child
:first-of-type
:last-of-type
:only-of-type
:nth-child()
:nth-last-child()
:nth-of-type()
:nth-last-of-type()
```

Avoid depending on child position when lists are dynamic and semantic state can be represented by a class or attribute.

---

## 11. CSS Grid

### 11.1 Responsive auto-fit grid

```css
.products {
  display: grid;
  grid-template-columns: repeat(
    auto-fit,
    minmax(min(100%, 15rem), 1fr)
  );
  gap: clamp(1rem, 2vw, 1.5rem);
}
```

### 11.2 `minmax(0, 1fr)`

```css
.layout {
  display: grid;
  grid-template-columns: minmax(0, 1fr) minmax(16rem, 24rem);
}
```

The zero minimum prevents intrinsic content from unexpectedly forcing overflow.

### 11.3 Subgrid

```css
.products {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
}

.product-card {
  display: grid;
  grid-template-rows: subgrid;
  grid-row: span 4;
}
```

Use to align image, title, price, and action tracks across cards.

### 11.4 Named lines

```css
.page-grid {
  display: grid;
  grid-template-columns:
    [full-start] minmax(1rem, 1fr)
    [content-start] minmax(0, 75rem)
    [content-end] minmax(1rem, 1fr)
    [full-end];
}

.page-grid > * {
  grid-column: content;
}

.page-grid > .full-bleed {
  grid-column: full;
}
```

### 11.5 Named areas

```css
.dashboard {
  display: grid;
  grid-template-areas:
    "header header"
    "sidebar main";
  grid-template-columns: 16rem minmax(0, 1fr);
}
```

### 11.6 Dense packing

```css
.gallery {
  display: grid;
  grid-auto-flow: dense;
}
```

Warning: visual reordering can differ from DOM and keyboard/screen-reader order. Never use dense packing when sequence carries meaning.

### 11.7 Masonry

Treat native masonry syntax as experimental until the project's browser policy explicitly permits it. Baseline fallback:

- Standard grid.
- CSS columns for decorative galleries with acceptable reading-order behavior.
- JavaScript layout only when true masonry is essential and measured.

---

## 12. Flexbox

Use Flexbox for one-dimensional relationships.

```css
.toolbar {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 0.75rem;
}
```

Important patterns:

```css
.toolbar__actions {
  margin-inline-start: auto;
}

.flex-child {
  min-inline-size: 0;
}
```

Use `min-inline-size: 0` on flexible children that must allow text truncation.

Alignment:

```css
.container {
  justify-content: safe center;
  align-items: center;
}
```

Shorthands:

```css
place-content: center;
place-items: center;
place-self: center end;
```

Avoid `order` for meaningful content reordering because visual and logical order may diverge.

---

## 13. Logical properties and RTL/LTR

Always prefer logical properties for reusable interfaces.

Physical → logical mapping:

- `width` → `inline-size` where writing-mode awareness matters.
- `height` → `block-size`.
- `left/right` → `inset-inline-start/end`.
- `top/bottom` → `inset-block-start/end`.
- `margin-left/right` → `margin-inline-start/end`.
- `padding-top/bottom` → `padding-block-start/end`.
- `border-left/right` → `border-inline-start/end`.

```css
.card {
  inline-size: min(100%, 30rem);
  padding-inline: 1rem;
  padding-block: 1.5rem;
  margin-inline: auto;
  border-inline-start: 0.25rem solid var(--color-primary);
}
```

Directional icons may still need transformation:

```css
:dir(rtl) .icon-arrow {
  scale: -1 1;
}
```

Do not mirror:

- Brand logos.
- Media play icons.
- Clocks.
- Checkmarks.
- Non-directional product imagery.

---

## 14. Responsive design and media queries

### 14.1 Range syntax

```css
@media (width >= 48rem) {}
@media (48rem <= width < 75rem) {}
@media (height < 37.5rem) {}
```

### 14.2 Capability queries

```css
@media (hover: hover) and (pointer: fine) {
  .card:hover {
    translate: 0 -0.25rem;
  }
}

@media (pointer: coarse) {
  .button {
    min-block-size: 2.75rem;
  }
}
```

Also consider:

```css
@media (any-hover: hover) {}
@media (any-pointer: coarse) {}
```

### 14.3 User preferences

```css
@media (prefers-reduced-motion: reduce) {}
@media (prefers-color-scheme: dark) {}
@media (prefers-contrast: more) {}
@media (prefers-reduced-transparency: reduce) {}
@media (forced-colors: active) {}
@media (inverted-colors: inverted) {}
```

### 14.4 Scripting capability

```css
@media (scripting: none) {
  .js-only {
    display: none;
  }
}
```

Progressive enhancement should not make essential content inaccessible when JavaScript is unavailable or delayed.

### 14.5 Breakpoint rule

Choose breakpoints from layout failure, not device names. Resize until the design stops working, then add the breakpoint.

---

## 15. Values, units, and math

### 15.1 Fluid sizing

```css
.hero-title {
  font-size: clamp(2rem, 1rem + 4vw, 5rem);
}

.section {
  padding-block: clamp(3rem, 8vw, 8rem);
}
```

### 15.2 Container width

```css
.container {
  inline-size: min(100% - 2rem, 75rem);
  margin-inline: auto;
}
```

### 15.3 Safe-area-aware spacing

```css
.app {
  padding-inline-start: max(1rem, env(safe-area-inset-left));
  padding-inline-end: max(1rem, env(safe-area-inset-right));
  padding-block-end: max(1rem, env(safe-area-inset-bottom));
}
```

### 15.4 Modern math functions

Available or emerging functions include:

```css
round()
mod()
rem()
sin()
cos()
tan()
asin()
acos()
atan()
atan2()
pow()
sqrt()
hypot()
log()
exp()
abs()
sign()
```

Example radial placement:

```css
.orbit-item {
  --angle: calc(var(--index) * 45deg);
  translate:
    calc(cos(var(--angle)) * 6rem)
    calc(sin(var(--angle)) * 6rem);
}
```

Verify project support before layout-critical use.

### 15.5 Viewport units

Use:

- `svh/svw`: smallest viewport.
- `lvh/lvw`: largest viewport.
- `dvh/dvw`: dynamic viewport.
- `svi/svb`, `lvi/lvb`, `dvi/dvb`: logical variants.

```css
.hero {
  min-block-size: 100svh;
  min-block-size: 100dvh;
}
```

Choose intentionally:

- `svh` avoids browser chrome overlap and jump.
- `dvh` follows dynamic chrome but may resize during scroll.
- `lvh` represents the expanded viewport.

### 15.6 Font-relative units

```css
.article { max-inline-size: 65ch; }
.icon { block-size: 1lh; }
.logo { block-size: 1cap; }
.section { margin-block: 2rlh; }
```

Units:

- `em`, `rem`.
- `ch`, `ex`.
- `cap`, `rcap`.
- `ic`, `ric`.
- `lh`, `rlh`.

### 15.7 Intrinsic sizes

```css
width: min-content;
width: max-content;
width: fit-content;
grid-template-columns: fit-content(18rem) minmax(0, 1fr);
```

Use `max-content` carefully; it can overflow narrow containers.

### 15.8 Stretch and intrinsic calculations

Emerging capabilities include `stretch`, `calc-size()`, and interpolation of intrinsic keywords. Use only with verified support and fallbacks.

---

## 16. Custom properties and `@property`

### 16.1 Variables and fallbacks

```css
.button {
  color: var(--button-text, #fff);
  background: var(--button-background, var(--color-primary, #111));
}
```

### 16.2 Component configuration

```css
.card {
  padding: var(--card-padding, 1rem);
  border-radius: var(--card-radius, 1rem);
}

.card[data-density="compact"] {
  --card-padding: 0.75rem;
}
```

### 16.3 Typed custom properties

```css
@property --progress {
  syntax: "<number>";
  inherits: false;
  initial-value: 0;
}

.progress {
  --progress: 0;
  transition: --progress 300ms ease;
}
```

Animated angle:

```css
@property --gradient-angle {
  syntax: "<angle>";
  inherits: false;
  initial-value: 0deg;
}

.gradient-border {
  background: conic-gradient(from var(--gradient-angle), red, blue, red);
  animation: rotate-gradient 4s linear infinite;
}

@keyframes rotate-gradient {
  to { --gradient-angle: 360deg; }
}
```

Avoid registering huge numbers of properties globally without need.

---

## 17. Color systems and theming

### 17.1 Modern color syntax

```css
color: rgb(255 0 0 / 0.5);
color: hsl(220 80% 50% / 0.8);
```

### 17.2 OKLCH and OKLab

```css
:root {
  --primary-50: oklch(97% 0.02 250);
  --primary-500: oklch(62% 0.18 250);
  --primary-900: oklch(28% 0.08 250);
}
```

Use perceptual spaces for coherent palettes, but verify gamut clipping and contrast.

### 17.3 Wide-gamut color

```css
.brand-accent {
  color: #ff3b30;
  color: color(display-p3 1 0.15 0.08);
}
```

Always supply an sRGB fallback before Display-P3.

### 17.4 `color-mix()`

```css
.button:hover {
  background: color-mix(in oklch, var(--color-primary) 85%, black);
}

.card {
  border-color: color-mix(in srgb, currentColor 12%, transparent);
}
```

### 17.5 Relative color syntax

```css
.button:hover {
  background: oklch(from var(--color-primary) calc(l - 0.08) c h);
}

.overlay {
  background: rgb(from var(--color-primary) r g b / 0.3);
}
```

Use as progressive enhancement under mixed browser policies.

### 17.6 Light/dark values

```css
:root {
  color-scheme: light dark;
  --surface: light-dark(#fff, #111);
  --text: light-dark(#111, #fff);
}
```

Use media queries when the theme needs many coordinated changes or manual theme overrides.

### 17.7 Automatic contrast

```css
.badge {
  background: var(--badge-background);
  color: #fff;
  color: contrast-color(var(--badge-background));
}
```

Do not assume automatic contrast removes the need for design review. Verify real contrast requirements and brand constraints.

### 17.8 System colors and forced colors

```css
.button {
  color: ButtonText;
  background: ButtonFace;
  border: 1px solid ButtonText;
}
```

System colors include:

- `Canvas`, `CanvasText`.
- `LinkText`, `VisitedText`, `ActiveText`.
- `ButtonFace`, `ButtonText`.
- `Highlight`, `HighlightText`.
- `GrayText`.

### 17.9 Theme architecture

```css
:root {
  --surface: oklch(99% 0 0);
  --text: oklch(20% 0.01 250);
}

[data-theme="dark"] {
  --surface: oklch(18% 0.01 250);
  --text: oklch(95% 0.01 250);
  color-scheme: dark;
}
```

Use attributes for explicit application themes and `prefers-color-scheme` for initial preference detection.

---

## 18. Gradients and generated imagery

### 18.1 Linear, radial, and conic gradients

```css
.hero {
  background:
    radial-gradient(circle at 20% 20%, rgb(255 255 255 / 0.25), transparent 30%),
    linear-gradient(135deg, #111, #333);
}
```

```css
.progress-ring {
  background: conic-gradient(var(--color-primary) 70%, #eee 0);
}
```

### 18.2 Color-space interpolation

```css
background: linear-gradient(in oklch, red, blue);
```

### 18.3 Repeating gradients

```css
.pattern {
  background: repeating-conic-gradient(#111 0 10deg, #fff 10deg 20deg);
}
```

### 18.4 Generated image caution

Large layered gradients, masks, filters, and animated backgrounds may increase paint cost. Measure on target mobile devices.

---

## 19. Typography

### 19.1 Text wrapping

```css
.hero-title {
  text-wrap: balance;
}

.article p {
  text-wrap: pretty;
}
```

Use balance for short headings, not long body paragraphs.

### 19.2 White-space controls

Modern text control includes:

```css
text-wrap-mode
text-wrap-style
white-space-collapse
```

Verify support when using longhand forms instead of the established `white-space` shorthand.

### 19.3 Text box trimming

```css
.heading {
  text-box-trim: trim-both;
  text-box-edge: cap alphabetic;
}
```

Use as progressive enhancement. Do not confuse current `text-box-*` work with older `leading-trim` proposals.

### 19.4 Font metrics and fallback tuning

```css
@font-face {
  font-family: "Fallback Adjusted";
  src: local("Arial");
  size-adjust: 94%;
  ascent-override: 90%;
  descent-override: 22%;
  line-gap-override: 0%;
}
```

Use to reduce layout shift when a fallback font is replaced by the web font.

### 19.5 Variable fonts

```css
.title {
  font-weight: 700;
  font-stretch: 95%;
  font-optical-sizing: auto;
}
```

Use `font-variation-settings` only for axes without standard properties or when explicit control is required.

### 19.6 Color fonts

```css
@font-palette-values --brand-palette {
  font-family: "Color Font";
  base-palette: 1;
  override-colors:
    0 #111,
    1 #f59e0b;
}

.icon-font {
  font-palette: --brand-palette;
}
```

### 19.7 Font source technology

```css
@font-face {
  font-family: "Brand";
  src: url("brand.woff2") format("woff2") tech(variations);
}
```

### 19.8 Decoration

```css
a {
  text-decoration-thickness: 0.08em;
  text-underline-offset: 0.2em;
  text-decoration-skip-ink: auto;
}
```

### 19.9 Wrapping and breaking

```css
.article { hyphens: auto; }
.url { overflow-wrap: anywhere; }
.code { word-break: break-all; }
```

Use `word-break: break-all` only for data where arbitrary breaks are acceptable.

### 19.10 Editorial typography

```css
blockquote { hanging-punctuation: first last; }
.article > p:first-of-type::first-letter { initial-letter: 3; }
```

Treat these as enhancement features and test multilingual content.

### 19.11 International typography

Relevant properties include:

- `writing-mode`.
- `text-orientation`.
- `ruby-position`, `ruby-align`, `ruby-merge`.
- `text-emphasis`.
- `font-language-override` where needed.

### 19.12 Math typography

```css
math {
  font-family: math;
  math-style: normal;
}
```

Other capabilities include `math-depth` and baseline-related properties. Use semantic MathML for mathematical content.

---

## 20. Forms and controls

### 20.1 Accent color

```css
input,
progress {
  accent-color: var(--color-primary);
}
```

### 20.2 Focus-visible

```css
:focus-visible {
  outline: 0.1875rem solid var(--focus-color, currentColor);
  outline-offset: 0.1875rem;
}
```

Never remove focus outlines without an accessible replacement.

### 20.3 Validation

```css
.field:focus-within {
  border-color: var(--color-primary);
}

input:user-invalid {
  border-color: var(--color-danger);
}

input:user-valid {
  border-color: var(--color-success);
}
```

Do not communicate validation by color alone. Pair with text and semantics.

### 20.4 Content-based field sizing

```css
textarea,
input {
  field-sizing: content;
}
```

Set sensible min/max sizes:

```css
textarea {
  field-sizing: content;
  min-block-size: 6rem;
  max-block-size: 20rem;
}
```

### 20.5 File input button

```css
input[type="file"]::file-selector-button {
  border: 0;
  border-radius: 0.5rem;
  padding: 0.75rem 1rem;
}
```

### 20.6 Caret and placeholder

```css
input { caret-color: var(--color-primary); }
input::placeholder { color: rgb(0 0 0 / 0.45); }
```

Placeholder text is not a replacement for a label.

### 20.7 Customizable select

Emerging select customization uses concepts such as:

```css
select,
::picker(select) {
  appearance: base-select;
}

::picker(select) {
  border: 1px solid var(--border-color);
  border-radius: 1rem;
}
```

Potential pseudo-elements include `::picker(select)`, `::picker-icon`, and `::checkmark`. Use only with a native-select fallback and verify current syntax.

### 20.8 Form-control color scheme

```css
.form {
  color-scheme: light dark;
}
```

---

## 21. Dialog, popover, and top layer

### 21.1 Dialog

```css
dialog {
  max-inline-size: min(90vw, 42rem);
  border: 0;
  border-radius: 1rem;
}

dialog::backdrop {
  background: rgb(0 0 0 / 0.5);
  backdrop-filter: blur(0.25rem);
}
```

Use `<dialog>` with correct focus management and close behavior. CSS styles the state; JavaScript may still control application behavior.

### 21.2 Popover

```html
<button popovertarget="cart-popover">Cart</button>
<div id="cart-popover" popover>...</div>
```

```css
[popover] {
  margin: 0;
  border: 0;
  border-radius: 1rem;
}

[popover]:popover-open {
  opacity: 1;
}
```

### 21.3 Backdrop

```css
[popover]::backdrop,
dialog::backdrop {
  background: rgb(0 0 0 / 0.35);
}
```

Not every popover mode creates the same modal behavior. Understand HTML semantics rather than assuming backdrop means modality.

---

## 22. Entry, exit, and discrete transitions

### 22.1 `@starting-style`

```css
dialog[open] {
  opacity: 1;
  scale: 1;
  transition:
    opacity 200ms ease,
    scale 200ms ease,
    display 200ms allow-discrete,
    overlay 200ms allow-discrete;
}

@starting-style {
  dialog[open] {
    opacity: 0;
    scale: 0.96;
  }
}
```

### 22.2 `transition-behavior`

```css
.modal {
  transition-behavior: allow-discrete;
}
```

Or use `allow-discrete` per transition item.

### 22.3 `overlay`

Transitioning `overlay` can keep a top-layer element present until an exit transition finishes. Use verified syntax and do not depend on animation for core close behavior.

### 22.4 Intrinsic-size animation

```css
:root {
  interpolate-size: allow-keywords;
}

.panel {
  block-size: 0;
  overflow: clip;
  transition: block-size 250ms ease;
}

.panel[data-open="true"] {
  block-size: auto;
}
```

Alternative emerging syntax:

```css
.panel[data-open="true"] {
  block-size: calc-size(auto, size);
}
```

Use a fallback such as grid-row animation, measured JS, or non-animated reveal depending on browser policy.

---

## 23. Anchor positioning

Use as enhancement for tooltips, menus, pickers, and relationship-based overlays.

```css
.trigger {
  anchor-name: --menu-trigger;
}

.menu {
  position: absolute;
  position-anchor: --menu-trigger;
  inset-block-start: anchor(block-end);
  inset-inline-start: anchor(inline-start);
  inline-size: anchor-size(width);
}
```

### 23.1 `position-area`

```css
.tooltip {
  position: absolute;
  position-anchor: --tooltip-anchor;
  position-area: block-start center;
}
```

### 23.2 Fallback positions

```css
@position-try --below {
  position-area: block-end;
}

@position-try --above {
  position-area: block-start;
}

.tooltip {
  position-try-fallbacks: --below, --above;
}
```

Built-in flip strategies may include block/inline flips. Verify exact current syntax.

### 23.3 Visibility

```css
.tooltip {
  position-visibility: anchors-visible;
}
```

### 23.4 Baseline fallback

Provide a normal absolute-positioned or JavaScript-positioned fallback. Do not let unsupported anchor positioning make a menu inaccessible.

---

## 24. View transitions

### 24.1 Same-document transition

```css
.product-image {
  view-transition-name: product-image;
}

::view-transition-old(product-image) {
  animation: fade-out 200ms ease both;
}

::view-transition-new(product-image) {
  animation: fade-in 250ms ease both;
}
```

JavaScript starts the transition around a DOM update where required.

### 24.2 Cross-document transition

```css
@view-transition {
  navigation: auto;
}
```

Use only where navigation, same-origin constraints, and browser support are understood.

### 24.3 View-transition pseudo-elements

```css
::view-transition
::view-transition-group(name)
::view-transition-image-pair(name)
::view-transition-old(name)
::view-transition-new(name)
```

### 24.4 Classes, types, and scope

Emerging capabilities include:

- `view-transition-class`.
- `view-transition-scope`.
- `:active-view-transition`.
- `:active-view-transition-type()`.

Verify syntax and support before use.

### 24.5 Rules

- Avoid duplicate active `view-transition-name` values.
- Disable or simplify under reduced motion.
- Do not delay navigation or interaction for animation.
- Keep transition duration short and purposeful.

---

## 25. Scroll-driven animations

### 25.1 Scroll timeline

```css
.reading-progress {
  transform-origin: left;
  animation: grow linear;
  animation-timeline: scroll(root block);
}

@keyframes grow {
  from { scale: 0 1; }
  to { scale: 1 1; }
}
```

### 25.2 View timeline

```css
.card {
  animation: reveal linear both;
  animation-timeline: view();
  animation-range: entry 10% cover 40%;
}

@keyframes reveal {
  from {
    opacity: 0;
    translate: 0 2rem;
  }
  to {
    opacity: 1;
    translate: 0 0;
  }
}
```

### 25.3 Named timelines

```css
.scroller {
  scroll-timeline-name: --products-scroll;
  scroll-timeline-axis: inline;
}

.indicator {
  animation: grow linear;
  animation-timeline: --products-scroll;
}
```

```css
.card {
  view-timeline-name: --card-reveal;
  view-timeline-axis: block;
}
```

### 25.4 Timeline scope

```css
.section {
  timeline-scope: --card-reveal;
}
```

### 25.5 Named range keyframes

Emerging syntax can target timeline ranges such as entry and cover. Verify support before relying on it.

### 25.6 Motion policy

```css
@media (prefers-reduced-motion: reduce) {
  .card,
  .reading-progress {
    animation: none;
  }
}
```

Never hide content by default and reveal it only through an unsupported animation.

---

## 26. Scroll snap, markers, and scrollbars

### 26.1 Scroll snap

```css
.carousel {
  display: flex;
  gap: 1rem;
  overflow-inline: auto;
  scroll-snap-type: inline mandatory;
  scroll-padding-inline: 1rem;
}

.carousel > * {
  flex: 0 0 min(80%, 22rem);
  scroll-snap-align: start;
  scroll-snap-stop: always;
}
```

Do not make mandatory snapping hostile for long content or precision scrolling.

### 26.2 Scroll markers and buttons

Emerging CSS may provide:

```css
.carousel {
  scroll-marker-group: after;
}

.carousel-item::scroll-marker {
  content: "";
}

.carousel-item::scroll-marker:target-current {
  background: currentColor;
}

.carousel::scroll-button(left) { content: "←"; }
.carousel::scroll-button(right) { content: "→"; }
```

Use progressive enhancement and preserve keyboard-operable controls.

### 26.3 Scrollbar styling

```css
.scroll-area {
  scrollbar-width: thin;
  scrollbar-color: #888 transparent;
}
```

Optional legacy engine styling:

```css
.scroll-area::-webkit-scrollbar { inline-size: 0.5rem; }
.scroll-area::-webkit-scrollbar-thumb {
  background: #888;
  border-radius: 999px;
}
```

Do not hide scrollbars when the scroll area would become undiscoverable.

### 26.4 Scrollbar gutter

```css
html {
  scrollbar-gutter: stable;
}
```

Use `stable both-edges` only when the symmetrical reserved area is intentional.

### 26.5 Scroll anchoring

Use `overflow-anchor: none` only for known problematic dynamic sections. Disabling scroll anchoring broadly can make content insertion jarring.

---

## 27. Overflow and clipping

### 27.1 `overflow: clip`

```css
.card {
  overflow: clip;
  overflow-clip-margin: 1rem;
}
```

`clip` does not create a scroll container in the same way as `hidden`.

### 27.2 Logical axes

```css
.element {
  overflow-inline: auto;
  overflow-block: clip;
}
```

### 27.3 Truncation

Single line:

```css
.title {
  min-inline-size: 0;
  overflow: hidden;
  white-space: nowrap;
  text-overflow: ellipsis;
}
```

Multiple lines:

```css
.description {
  display: -webkit-box;
  -webkit-box-orient: vertical;
  -webkit-line-clamp: 3;
  overflow: hidden;
}
```

Use the standardized `line-clamp` form when verified for the project, while retaining a fallback if needed.

### 27.4 Overflow debugging checklist

Inspect:

- Intrinsic min-size of flex/grid children.
- Unbreakable content.
- `width: 100vw` plus scrollbar width.
- Transforms and negative margins.
- Positioned descendants.
- `min-width: auto` behavior.
- Fixed pixel children.
- Long URLs and code.

---

## 28. Sizing and aspect ratios

```css
.product-media {
  aspect-ratio: 1;
  object-fit: cover;
}

.video {
  aspect-ratio: 16 / 9;
}
```

Use `aspect-ratio` to reserve space and reduce layout shift. Always provide correct intrinsic image dimensions in HTML where possible.

Intrinsic containment:

```css
.section {
  content-visibility: auto;
  contain-intrinsic-size: auto 37.5rem;
}
```

---

## 29. Performance and containment

### 29.1 `content-visibility`

```css
.long-section {
  content-visibility: auto;
  contain-intrinsic-size: auto 40rem;
}
```

Test:

- In-page search.
- Anchor navigation.
- Focus navigation.
- Dynamic heights.
- Accessibility tree behavior in target browsers.

### 29.2 Containment

```css
.widget {
  contain: layout paint style;
}
```

Containment types include:

- `size`.
- `inline-size`.
- `layout`.
- `style`.
- `paint`.
- Composite values such as `content` and `strict`.

Do not use `size` containment when content should determine the element size unless an intrinsic substitute is supplied.

### 29.3 `will-change`

```css
.drag-preview {
  will-change: transform;
}
```

Use temporarily and narrowly. Never apply it globally.

### 29.4 Expensive effects

Audit carefully:

- Large animated `filter` or `backdrop-filter` surfaces.
- Large blurred shadows.
- Fixed backgrounds on mobile.
- Many overlapping composited layers.
- Continuous animations when offscreen.
- Massive paint areas with gradients/masks.

### 29.5 CSS delivery

Consider:

- Critical CSS strategy.
- Route-level splitting.
- Removing unused framework utilities.
- Avoiding duplicate component CSS.
- Font preload only for genuinely critical fonts.
- Correct `font-display` choice.
- Avoiding runtime stylesheet injection loops.

---

## 30. Images, backgrounds, and object fitting

### 30.1 Object fit

```css
.image {
  inline-size: 100%;
  block-size: 100%;
  object-fit: cover;
  object-position: center top;
}
```

### 30.2 Image set

```css
.hero {
  background-image: image-set(
    url("/hero.webp") type("image/webp") 1x,
    url("/hero@2x.webp") type("image/webp") 2x
  );
}
```

For content images, prefer responsive HTML `<picture>`/`srcset` because it preserves semantics and browser selection.

### 30.3 Image rendering

```css
.pixel-art { image-rendering: pixelated; }
.barcode { image-rendering: crisp-edges; }
```

### 30.4 Background clipping

```css
.gradient-text {
  color: transparent;
  background: linear-gradient(90deg, #f59e0b, #ef4444);
  background-clip: text;
}
```

Check forced-colors behavior and provide readable fallback.

### 30.5 Cross-fade and advanced image functions

Treat `cross-fade()` and less widely supported image functions as enhancements. Always keep a usable first background/image.

---

## 31. Masks, clipping, and shapes

### 31.1 SVG mask icon

```css
.icon {
  inline-size: 1.25rem;
  block-size: 1.25rem;
  background: currentColor;
  mask: var(--icon) center / contain no-repeat;
}
```

### 31.2 Gradient mask

```css
.fade-list {
  mask-image: linear-gradient(
    to bottom,
    transparent,
    black 10%,
    black 90%,
    transparent
  );
}
```

### 31.3 Clip path

```css
.image {
  clip-path: circle(45%);
}

.decorative-card {
  clip-path: polygon(0 0, 100% 0, 100% 85%, 0 100%);
}
```

### 31.4 Shapes and text wrapping

```css
.avatar {
  float: inline-start;
  shape-outside: circle(50%);
  margin-inline-end: 1.5rem;
}
```

### 31.5 Emerging shape syntax

`shape()` and advanced corner shaping such as `corner-shape` may become useful for declarative geometry. Treat them as decorative enhancements with standard border-radius/clip-path fallback.

---

## 32. Filters, blending, and visual effects

```css
.image {
  filter: brightness(0.9) contrast(1.1) saturate(1.2);
}

.glass {
  background: rgb(255 255 255 / 0.15);
  backdrop-filter: blur(1rem);
}

.logo {
  mix-blend-mode: difference;
}
```

Use `isolation: isolate` when blend modes must not interact with distant ancestors.

```css
.blend-context {
  isolation: isolate;
}
```

Never reduce legibility for style. Verify contrast against all possible backgrounds.

---

## 33. Borders, shadows, and corners

### 33.1 Gradient border

```css
.card {
  border: 1px solid transparent;
  background:
    linear-gradient(var(--surface), var(--surface)) padding-box,
    linear-gradient(135deg, #f59e0b, #ef4444) border-box;
}
```

### 33.2 Border image

```css
.card {
  border: 4px solid;
  border-image: linear-gradient(90deg, red, blue) 1;
}
```

### 33.3 Multiple shadows

```css
.card {
  box-shadow:
    0 1px 2px rgb(0 0 0 / 0.06),
    0 10px 30px rgb(0 0 0 / 0.1);
}
```

### 33.4 Focus outline

```css
button:focus-visible {
  outline: 2px solid currentColor;
  outline-offset: 4px;
}
```

Outline does not affect layout and is usually preferred for focus indication.

---

## 34. Transforms, 3D, and motion paths

### 34.1 Individual transform properties

```css
.card:hover {
  translate: 0 -0.375rem;
  scale: 1.02;
  rotate: 0.5deg;
}
```

They allow independent transitions and composability.

### 34.2 3D

```css
.scene { perspective: 62.5rem; }
.card-3d { transform-style: preserve-3d; }
.card-face { backface-visibility: hidden; }
```

### 34.3 SVG transform box

```css
svg path {
  transform-box: fill-box;
  transform-origin: center;
}
```

### 34.4 Motion path

```css
.rocket {
  offset-path: path("M 0 100 C 100 0 200 200 300 100");
  animation: move 3s linear infinite;
}

@keyframes move {
  to { offset-distance: 100%; }
}
```

Related properties:

- `offset-path`.
- `offset-distance`.
- `offset-rotate`.
- `offset-anchor`.
- `offset-position`.

Emerging path forms include `ray()` and shape-based paths. Keep motion decorative and reduced-motion aware.

---

## 35. Animations and easing

### 35.1 Transition only intentional properties

```css
.card {
  transition:
    translate 180ms ease,
    box-shadow 180ms ease;
}
```

Avoid `transition: all` because it can animate unexpected layout and accessibility-related changes.

### 35.2 Linear easing function

```css
.modal {
  transition-timing-function: linear(
    0,
    0.25 20%,
    0.7 60%,
    1
  );
}
```

Use to express custom sampled easing curves.

### 35.3 Steps

```css
.sprite {
  animation-timing-function: steps(8);
}
```

### 35.4 Animation composition

```css
.element {
  animation-composition: add;
}
```

Values include `replace`, `add`, and `accumulate`. Verify behavior across targets before complex composition.

### 35.5 Multiple timelines

```css
.element {
  animation-name: fade, move;
  animation-timeline: view(), scroll();
}
```

### 35.6 Motion principles

- Motion must communicate state or hierarchy.
- Prefer transform/opacity for smooth visual motion.
- Avoid long blocking animations.
- Do not animate large layout changes without testing.
- Respect reduced motion.
- Pause nonessential continuous animation when offscreen.

---

## 36. Lists, markers, counters, and generated content

### 36.1 Markers

```css
li::marker {
  color: var(--color-primary);
  font-weight: 700;
}
```

Custom content:

```css
.check-list li::marker {
  content: "✓ ";
}
```

Check assistive-technology behavior if marker content conveys essential meaning.

### 36.2 Counters

```css
.steps {
  counter-reset: step;
}

.step {
  counter-increment: step;
}

.step::before {
  content: counter(step);
}
```

### 36.3 Custom counter styles

```css
@counter-style arabic-steps {
  system: numeric;
  symbols: "٠" "١" "٢" "٣" "٤" "٥" "٦" "٧" "٨" "٩";
  suffix: " — ";
}
```

### 36.4 Generated content and `attr()`

```css
.link::after {
  content: " (" attr(href) ")";
}
```

Typed `attr()` values are emerging:

```css
.progress {
  width: attr(data-progress type(<percentage>), 0%);
}
```

Do not use generated content for essential accessible content unless semantics are preserved.

### 36.5 Quotes

```css
blockquote {
  quotes: "“" "”" "‘" "’";
}

blockquote::before { content: open-quote; }
blockquote::after { content: close-quote; }
```

---

## 37. Details and summary

```css
details {
  border-block-end: 1px solid var(--border-color);
}

summary {
  cursor: pointer;
}

details[open] {
  background: var(--color-surface-muted);
}
```

Marker styling:

```css
summary::marker { content: "+ "; }
details[open] summary::marker { content: "− "; }
```

Modern HTML may support exclusive accordion grouping through the `name` attribute on `<details>`. Preserve keyboard and semantic behavior rather than rebuilding with generic divs.

Emerging `::details-content` styling may allow better content transitions. Use only with fallback.

---

## 38. Multi-column and fragmentation

```css
.article {
  columns: 3 16rem;
  column-gap: 2rem;
  column-rule: 1px solid var(--border-color);
}

.article-title {
  column-span: all;
}

.card {
  break-inside: avoid;
}
```

Use for editorial flow, not as a generic card-grid replacement. Reading order flows down columns before moving horizontally.

Fragmentation controls include:

- `break-before`.
- `break-after`.
- `break-inside`.
- Legacy `page-break-*` fallbacks where needed.
- Orphans and widows in paged contexts.

---

## 39. Print and paged media

```css
@media print {
  header,
  footer,
  nav,
  .no-print {
    display: none !important;
  }

  body {
    color: #000;
    background: #fff;
  }

  a[href]::after {
    content: " (" attr(href) ")";
  }
}
```

Page rules:

```css
@page {
  size: A4;
  margin: 20mm;
}

.invoice {
  page: invoice;
}

@page invoice {
  size: A4 portrait;
}
```

Pseudo-pages:

```css
@page :first {}
@page :left {}
@page :right {}
```

Invoice/report rules:

```css
.invoice-row { break-inside: avoid; }
h2 { break-after: avoid; }
```

Always test the actual browser/PDF print engine used by the project.

---

## 40. Custom highlights and highlight pseudo-elements

Built-in highlight pseudo-elements:

```css
::selection {}
::spelling-error {}
::grammar-error {}
::target-text {}
```

Custom Highlight API styling:

```css
::highlight(search-result) {
  background: yellow;
  color: black;
}
```

JavaScript defines ranges; CSS owns presentation. Use for editors, search results, annotations, and grammar tools.

---

## 41. SVG styling

```css
.icon {
  fill: currentColor;
  stroke: currentColor;
}

.logo-text {
  paint-order: stroke fill;
}

path {
  vector-effect: non-scaling-stroke;
}
```

Stroke animation:

```css
.path {
  stroke-dasharray: 100;
  stroke-dashoffset: 100;
  animation: draw 1s ease forwards;
}

@keyframes draw {
  to { stroke-dashoffset: 0; }
}
```

Respect reduced motion and do not depend on a drawing animation to reveal essential information.

---

## 42. Environment variables and unusual devices

Safe areas:

```css
.app-shell {
  padding-block-start: max(1rem, env(safe-area-inset-top));
  padding-inline-end: max(1rem, env(safe-area-inset-right));
  padding-block-end: max(1rem, env(safe-area-inset-bottom));
  padding-inline-start: max(1rem, env(safe-area-inset-left));
}
```

Emerging environment variables may expose:

- Virtual keyboard insets.
- Foldable viewport segments.
- Other UA-defined environment geometry.

Use only when the target platform requires them and provide standard viewport fallback.

---

## 43. Support detection

### 43.1 Declaration support

```css
@supports (display: grid) {}
```

### 43.2 Negation and combinations

```css
@supports not (container-type: inline-size) {}

@supports
  (animation-timeline: scroll())
  and (animation-range: entry 0% cover 50%) {}
```

### 43.3 Selector support

```css
@supports selector(:has(*)) {}
```

### 43.4 Font technology

```css
@supports font-tech(variations) {}
```

### 43.5 At-rule support

Emerging syntax may test at-rules. Verify exact implementation before use.

Do not over-wrap mature declarations in `@supports`; support checks add complexity and can hide mistakes.

---

## 44. Global keywords and reset control

Keywords:

- `inherit`.
- `initial`.
- `unset`.
- `revert`.
- `revert-layer`.

```css
.widget {
  all: revert;
}

.component-variant {
  all: revert-layer;
}
```

`all` does not reset every property and can have surprising effects on direction, custom properties, and form controls. Use on narrow integration boundaries only.

---

## 45. Display and box-tree considerations

### 45.1 `display: contents`

```css
.wrapper {
  display: contents;
}
```

Use cautiously. It removes the wrapper's box while children participate in the parent layout. Test semantics/accessibility and properties that rely on the wrapper box.

### 45.2 Two-value display syntax

Modern display syntax can express outer and inner roles, such as block flex or inline grid, depending on project support. Existing single keywords remain common and readable.

### 45.3 Hidden states

Use the right mechanism:

- `hidden`/`display: none`: removed from layout and accessibility tree in ordinary cases.
- `visibility: hidden`: reserves layout space.
- `opacity: 0`: still interactive unless pointer/focus behavior is controlled.
- Visually-hidden utility: accessible but not visually displayed.
- `inert`: HTML behavior for disabling interaction, not CSS.

---

## 46. Accessibility system

### 46.1 Visually hidden utility

```css
.sr-only {
  position: absolute;
  inline-size: 1px;
  block-size: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip-path: inset(50%);
  white-space: nowrap;
  border: 0;
}
```

### 46.2 Reduced motion

```css
@media (prefers-reduced-motion: reduce) {
  html {
    scroll-behavior: auto;
  }

  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
```

A global override is a practical baseline but can be too blunt for some applications. Prefer component-level no-motion behavior when architecture permits.

### 46.3 Contrast

Do not infer text contrast from color names. Measure actual foreground/background combinations, including hover, disabled, placeholder, overlay, gradient, and image-backed states.

### 46.4 Forced colors

```css
@media (forced-colors: active) {
  .custom-control {
    border: 1px solid ButtonText;
  }
}
```

Use `forced-color-adjust: none` only for content whose original colors are essential, and supply accessible alternatives.

### 46.5 Zoom and reflow

Test:

- Browser zoom at 200% and 400%.
- Text-only enlargement when relevant.
- No horizontal page scroll for ordinary content at narrow equivalent widths.
- Fixed headers do not cover focused or targeted elements.

### 46.6 Target size

Use adequate touch/click area, normally around 44 CSS pixels where possible, without forcing every visual glyph to be 44px.

### 46.7 Source order

Grid, Flexbox, `order`, dense packing, and absolute positioning must not create a visual sequence that conflicts with logical DOM order.

---

# PART III — PROJECT-SPECIFIC DECISION SYSTEMS

---

## 47. Layout decision tree

Use this order:

1. Can normal block/inline flow solve it?
2. Is alignment one-dimensional? Use Flexbox.
3. Are rows and columns both meaningful? Use Grid.
4. Must descendants align to ancestor tracks? Use Subgrid.
5. Must a component adapt to its allocated width? Add a size container query.
6. Is content editorially flowing between columns? Use multi-column.
7. Must an overlay relate to a trigger? Use positioned layout; enhance with anchors.
8. Is visual overlap essential? Use positioned layout intentionally.

Do not default to `position: absolute` for ordinary layout.

---

## 48. Responsive decision tree

1. Use intrinsic sizing and wrapping first.
2. Use fluid values with `clamp()`.
3. Use auto-fit/minmax grids where suitable.
4. Use container queries for reusable component changes.
5. Use viewport media queries for page-level changes.
6. Use input-capability queries for hover/touch behavior.
7. Use preference queries for motion/color/contrast.

---

## 49. Selector decision tree

1. Element selector for genuine document defaults.
2. Component class for reusable component styling.
3. Data/ARIA attribute for state or variant.
4. `:has()` for local relational conditions.
5. `:where()` for zero-specificity defaults.
6. `:is()` for grouped selectors.
7. Avoid IDs, deep descendant chains, and location-dependent selectors.

---

## 50. State ownership

Use attributes that reflect semantic state:

```html
<button aria-expanded="true">...</button>
<div data-state="loading">...</div>
```

```css
button[aria-expanded="true"] .icon {
  rotate: 180deg;
}

[data-state="loading"] {
  cursor: progress;
}
```

Do not create duplicate CSS-only state that can drift from application state.

---

## 51. React/MERN guidance

### 51.1 Prefer stable styling boundaries

Recommended options:

- CSS Modules for component ownership.
- Global layered CSS for tokens, reset, and layout primitives.
- Tailwind when the project already uses it consistently.
- Styled solutions only if already architectural and runtime cost is accepted.

### 51.2 React state to CSS

Map state through attributes/classes rather than inline property sprawl:

```jsx
<section
  className={styles.card}
  data-state={isLoading ? "loading" : "ready"}
  aria-busy={isLoading}
>
  ...
</section>
```

```css
.card[data-state="loading"] {
  opacity: 0.7;
}
```

### 51.3 Inline styles

Use inline styles for genuinely dynamic numeric/custom-property values:

```jsx
<div style={{ "--progress": progress }} />
```

Avoid putting full static styling objects inline when stylesheet classes are easier to cache, override, query, and maintain.

### 51.4 Hydration and layout

Reserve space using dimensions/aspect-ratio/skeleton layout so client hydration does not cause layout shifts.

---

## 52. Tailwind guidance

When Tailwind is present:

- Follow the installed version's real syntax and config.
- Use utilities for ordinary layout and spacing.
- Extract components only when repeated combinations have semantic identity.
- Use CSS for features not represented clearly by existing utilities.
- Avoid arbitrary values repeated across many files; promote them to tokens.
- Do not convert an existing clean CSS component to a huge utility string without benefit.
- Use logical utilities or custom plugins/tokens for RTL where supported.
- Keep progressive-enhancement blocks in CSS when utility syntax becomes unreadable.

---

## 53. Salla/Twig/storefront guidance

### 53.1 Constraints

Storefront code often has:

- Platform-generated markup.
- Third-party app styles.
- Merchant theme variables.
- RTL Arabic as the primary direction.
- Legacy browser code or validation constraints.
- Sections rendered in different widths.

### 53.2 Preferred strategy

1. Use CSS variables exposed by the theme.
2. Use logical properties.
3. Scope section styles by a stable section root or ID.
4. Use container queries for reusable widgets when browser policy permits.
5. Use layers for platform/vendor/theme/merchant overrides when build control exists.
6. Avoid global selectors such as `body *` unless the request explicitly demands a global emergency override.
7. Prefer Twig conditions for known render states; use CSS relational selectors for purely presentational relationships.
8. Avoid JS polling for elements that can be styled through stable attributes/classes.

### 53.3 Safe section pattern

```twig
<section
  class="featured-products"
  data-layout="{{ component.layout|default('grid') }}"
>
  ...
</section>
```

```css
.featured-products {
  container: featured-products / inline-size;
}

.featured-products__grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 15rem), 1fr));
  gap: var(--section-gap, 1rem);
}

@container featured-products (width >= 60rem) {
  .featured-products__grid {
    --section-gap: 1.5rem;
  }
}
```

### 53.4 Global variable override

Prefer:

```css
:root {
  --main-text-color: #fff;
}
```

If platform specificity overrides it, diagnose the variable scope and cascade before injecting JavaScript or applying it to every descendant.

---

# PART IV — REFACTOR PLAYBOOKS

---

## 54. Replace viewport-coupled cards with container queries

Before:

```css
.card { display: block; }

@media (width >= 768px) {
  .card {
    display: grid;
    grid-template-columns: 10rem 1fr;
  }
}
```

Problem: a card in a narrow sidebar receives desktop layout because the viewport is wide.

After:

```css
.card-shell {
  container-type: inline-size;
}

.card {
  display: block;
}

@container (width >= 32rem) {
  .card {
    display: grid;
    grid-template-columns: 10rem minmax(0, 1fr);
  }
}
```

---

## 55. Replace specificity wars with layers

Before:

```css
#app .page .button.primary { background: blue; }
.page.checkout #app button.button.primary { background: black !important; }
```

After:

```css
@layer vendor, components, overrides;

@layer components {
  .button[data-variant="primary"] {
    background: blue;
  }
}

@layer overrides {
  .checkout .button[data-variant="primary"] {
    background: black;
  }
}
```

---

## 56. Replace JS parent classes with `:has()`

Before:

```js
field.classList.toggle("has-error", !input.validity.valid);
```

After baseline plus enhancement:

```css
.field.has-error {
  border-color: var(--color-danger);
}

@supports selector(:has(*)) {
  .field:has(input:user-invalid) {
    border-color: var(--color-danger);
  }
}
```

Keep JS when custom validation logic must produce messages or application state.

---

## 57. Replace directional CSS with logical properties

Before:

```css
.card {
  margin-left: auto;
  padding-left: 16px;
  border-right: 4px solid red;
}

[dir="rtl"] .card {
  margin-left: 0;
  margin-right: auto;
  padding-left: 0;
  padding-right: 16px;
  border-right: 0;
  border-left: 4px solid red;
}
```

After:

```css
.card {
  margin-inline-start: auto;
  padding-inline-start: 1rem;
  border-inline-end: 0.25rem solid red;
}
```

---

## 58. Replace fixed typography breakpoints with fluid sizing

Before:

```css
h1 { font-size: 2rem; }
@media (width >= 768px) { h1 { font-size: 3rem; } }
@media (width >= 1200px) { h1 { font-size: 4rem; } }
```

After:

```css
h1 {
  font-size: clamp(2rem, 1rem + 4vw, 4rem);
  text-wrap: balance;
}
```

---

## 59. Replace margin spacing hacks with gap

Before:

```css
.actions > * + * {
  margin-left: 0.75rem;
}
```

After:

```css
.actions {
  display: flex;
  gap: 0.75rem;
}
```

Use logical margins if the elements are not in a layout context that supports gap.

---

## 60. Replace image height hacks with aspect ratio

Before:

```css
.image-wrapper {
  height: 0;
  padding-top: 100%;
  position: relative;
}
```

After:

```css
.image-wrapper {
  aspect-ratio: 1;
}
```

---

## 61. Replace global descendant resets with scoped low-specificity rules

Before:

```css
.widget * {
  margin: 0;
  padding: 0;
}
```

After:

```css
@scope (.widget) {
  :where(h1, h2, h3, p, ul, ol) {
    margin-block: 0;
  }
}
```

---

## 62. Replace animated max-height guesses

Legacy fallback:

```css
.panel {
  max-block-size: 0;
  overflow: hidden;
  transition: max-block-size 250ms ease;
}

.panel[data-open="true"] {
  max-block-size: 60rem;
}
```

Modern enhancement:

```css
@supports (interpolate-size: allow-keywords) {
  :root {
    interpolate-size: allow-keywords;
  }

  .panel {
    block-size: 0;
    max-block-size: none;
    transition: block-size 250ms ease;
  }

  .panel[data-open="true"] {
    block-size: auto;
  }
}
```

---

## 63. Replace JS scroll progress with scroll timelines

Use only as enhancement:

```css
.progress {
  scale: 0 1;
  transform-origin: left;
}

@supports (animation-timeline: scroll()) {
  .progress {
    animation: progress linear;
    animation-timeline: scroll(root block);
  }

  @keyframes progress {
    to { scale: 1 1; }
  }
}
```

---

## 64. Replace JS tooltip measurement with anchor positioning

Baseline:

```css
.tooltip {
  position: absolute;
  inset-block-end: calc(100% + 0.5rem);
  inset-inline-start: 50%;
  translate: -50% 0;
}
```

Enhancement:

```css
@supports (anchor-name: --trigger) {
  .trigger { anchor-name: --trigger; }

  .tooltip {
    position-anchor: --trigger;
    position-area: block-start center;
    translate: none;
  }
}
```

---

# PART V — DEBUGGING PLAYBOOKS

---

## 65. Cascade bug

Inspect in order:

1. Is the declaration valid?
2. Is the selector matching?
3. Is another origin important?
4. Is an `!important` declaration involved?
5. What is the layer order?
6. What is the specificity?
7. What is the source order?
8. Is the value inherited or overridden by a custom property?
9. Is an inline style present?
10. Is the node inside Shadow DOM?

Do not increase specificity until these are known.

---

## 66. Positioning bug

Inspect:

- `position` value.
- Containing block.
- Nearest positioned ancestor.
- Transform/filter/perspective ancestors that create containing blocks.
- Scroll/overflow ancestors.
- Stacking contexts.
- Logical vs physical inset values.
- Top-layer status.

---

## 67. Z-index bug

`z-index: 999999` cannot escape a lower stacking context.

Stacking contexts can be created by, among other things:

- Positioned elements with non-auto z-index.
- Opacity below 1.
- Transform.
- Filter.
- Isolation.
- Certain containment values.
- Top-layer elements.

Fix the stacking-context structure, not only the number.

---

## 68. Flex overflow bug

Try:

```css
.flex-child {
  min-inline-size: 0;
}
```

Also inspect:

- Long unbreakable text.
- Fixed widths.
- `flex-basis`.
- `flex-shrink`.
- Replaced elements.

---

## 69. Grid overflow bug

Try:

```css
grid-template-columns: minmax(0, 1fr) auto;
```

Inspect track sizing, min-content constraints, and spanning items.

---

## 70. Sticky not working

Inspect:

- A valid inset such as `inset-block-start`.
- Overflow ancestors.
- Container height.
- Stretch behavior in Grid/Flex.
- Transforms and containment.
- Whether the sticky element is taller than its scrollport.

---

## 71. Ellipsis not working

Required for single-line truncation:

```css
.item {
  min-inline-size: 0;
  overflow: hidden;
  white-space: nowrap;
  text-overflow: ellipsis;
}
```

The containing width must be constrained.

---

## 72. Mobile viewport bug

Check:

- `100vh` vs `100svh`/`100dvh`.
- Safe-area padding.
- On-screen keyboard behavior.
- Fixed/sticky positioning.
- Zoom restrictions in viewport meta; never disable user zoom.

---

## 73. Animation jank

Measure and inspect:

- Layout-triggering properties.
- Paint-heavy effects.
- Large layers.
- Excessive `will-change`.
- Main-thread JS running during animation.
- Images decoding during motion.
- Continuous offscreen animation.

Prefer transform and opacity, but do not assume they are free.

---

# PART VI — ANTI-PATTERNS

---

## 74. Forbidden or high-risk patterns

Avoid unless specifically justified:

```css
* { transition: all 0.3s; }
* { will-change: transform; }
body * { color: white !important; }
```

Also avoid:

- Removing outlines globally.
- `height: 100vh` as the only mobile full-height solution.
- Fixed pixel heights for dynamic text containers.
- Using `order` to repair incorrect DOM order.
- Hiding horizontal overflow on `body` to conceal a layout bug.
- Deep nesting.
- Global element selectors inside reusable third-party contexts.
- Negative margins as the first layout tool.
- Arbitrary z-index escalation.
- `!important` chains.
- Animating `top/left/width/height` without measuring impact.
- Large blurry backdrop filters across the whole viewport.
- CSS-only controls that lack semantic form or button behavior.
- Using `content` as the only source of meaningful text.
- Depending on hover for essential actions.
- Tiny click targets around visually small icons.
- Replacing native form controls without reproducing semantics and keyboard behavior.
- Experimental features with no fallback for core tasks.

---

## 75. Overengineering indicators

The solution is probably overengineered when:

- A static layout has multiple custom properties, container queries, and JS observers without need.
- A one-off component receives a full token subsystem.
- A simple grid is replaced by absolute positioning.
- Modern features increase code instead of reducing it.
- A refactor changes markup, CSS architecture, tokens, and animation simultaneously.
- The fallback is more complex than the original problem.

Prefer boring, explicit CSS when it is clearer.

---

# PART VII — TESTING AND QUALITY GATES

---

## 76. Required visual matrix

Test relevant combinations:

| Dimension | Minimum cases |
|---|---|
| Width | narrow mobile, tablet-like, wide desktop |
| Height | short viewport, normal viewport |
| Direction | RTL, LTR |
| Theme | light, dark where supported |
| Input | keyboard, mouse, touch approximation |
| Motion | normal, reduced |
| Contrast | normal, forced colors/high contrast where relevant |
| Content | empty, short, long, translated, error, loading |
| Zoom | 100%, 200%, 400% where practical |
| Browser | all project targets |

---

## 77. Component-state matrix

For interactive components test:

- Default.
- Hover when hover exists.
- Focus-visible.
- Active/pressed.
- Disabled.
- Loading.
- Error.
- Success.
- Empty.
- Expanded/open.
- Selected/checked.
- Long content.

---

## 78. CSS review checklist

### Architecture

- [ ] Styles are in the correct layer/scope/module.
- [ ] Selectors are stable and low specificity.
- [ ] No unnecessary global leakage.
- [ ] Tokens are reused instead of duplicated values.
- [ ] State attributes have a single owner.

### Layout

- [ ] Correct layout primitive selected.
- [ ] Flex/Grid children can shrink when needed.
- [ ] No accidental overflow.
- [ ] Intrinsic content growth is handled.
- [ ] Container queries are used only where component context matters.

### Responsive and internationalization

- [ ] Breakpoints follow layout needs.
- [ ] Logical properties used.
- [ ] RTL directional icons reviewed.
- [ ] Long translations tested.
- [ ] Dynamic viewport and safe areas considered.

### Accessibility

- [ ] Focus is visible.
- [ ] Hover is not required.
- [ ] Reduced motion is respected.
- [ ] Color is not the only signal.
- [ ] Source order matches visual order.
- [ ] Forced-colors behavior is usable.
- [ ] Zoom/reflow remains usable.

### Performance

- [ ] No broad `will-change`.
- [ ] No unnecessary paint-heavy animation.
- [ ] Images reserve layout space.
- [ ] `content-visibility`/containment are used only after testing.
- [ ] CSS duplication and unused rules reviewed.

### Compatibility

- [ ] New features checked against current project targets.
- [ ] Progressive enhancement/fallback exists where required.
- [ ] Unsupported syntax does not remove core behavior.
- [ ] Prefixes are handled by the build pipeline or documented.

---

## 79. Testing tools and methods

Use what the project provides:

- Browser DevTools computed styles and cascade/layers panels.
- Responsive mode and real-device testing.
- Playwright/Cypress visual and interaction tests.
- Storybook or isolated component harnesses.
- Screenshot regression tools.
- Lighthouse/WebPageTest/Performance panel.
- Accessibility testing with axe plus manual keyboard review.
- BrowserStack/Sauce or real target browsers.
- CSS linting with project-specific rules.

Automated checks do not replace visual and keyboard inspection.

---

# PART VIII — OUTPUT CONTRACT FOR THE AGENT

---

## 80. When asked to write CSS

Return the complete working code first. Then briefly state:

1. Why this layout/selector strategy was chosen.
2. Any assumption made.
3. Browser support or fallback note if relevant.
4. Any risk or anti-pattern avoided.

Do not bury the implementation under theory.

---

## 81. When asked to refactor

Provide:

- The refactored code or precise patch.
- What was structurally wrong.
- What changed and what intentionally did not change.
- Regression risks.
- A short verification checklist.

Do not perform unrelated cleanup.

---

## 82. When asked to review code

Classify findings:

- **Blocker**: accessibility, broken layout, severe compatibility, critical regression.
- **High**: brittle architecture, major performance issue, repeated specificity escalation.
- **Medium**: maintainability, edge-case responsiveness, incomplete states.
- **Low**: polish or optional modernization.

Give a direct fix for each material finding.

---

## 83. When asked for “modern CSS”

Do not dump every feature. Select features that solve the actual problem and state why. Modern CSS is a means, not the deliverable.

---

# PART IX — PRODUCTION PATTERNS

---

## 84. Modern product card

```css
@layer components {
  .product-card-shell {
    container: product-card / inline-size;
  }

  .product-card {
    --card-accent: var(--color-primary);

    display: grid;
    grid-template-rows: auto auto auto 1fr auto;
    gap: 0.75rem;
    min-inline-size: 0;
    overflow: clip;
    border: 1px solid color-mix(in srgb, currentColor 12%, transparent);
    border-radius: var(--radius-md);
    background: var(--color-surface);
    transition:
      translate 180ms ease,
      box-shadow 180ms ease;

    &:has(.product-card__discount) {
      --card-accent: var(--color-danger);
    }

    @media (hover: hover) and (pointer: fine) {
      &:hover {
        translate: 0 -0.25rem;
        box-shadow: 0 1rem 2rem rgb(0 0 0 / 0.1);
      }
    }
  }

  .product-card__media {
    aspect-ratio: 1;
    overflow: clip;
    background: var(--color-surface-muted);
  }

  .product-card__media img {
    inline-size: 100%;
    block-size: 100%;
    object-fit: cover;
  }

  .product-card__title {
    min-inline-size: 0;
    font-size: clamp(1rem, 4cqi, 1.25rem);
    text-wrap: balance;
  }

  @container product-card (width >= 28rem) {
    .product-card {
      grid-template-columns: 9rem minmax(0, 1fr);
      grid-template-rows: auto auto 1fr auto;
    }

    .product-card__media {
      grid-row: 1 / -1;
    }
  }
}
```

---

## 85. Modern modal

```css
@layer components {
  dialog.modal {
    inline-size: min(100% - 2rem, 42rem);
    max-block-size: min(90dvh, 50rem);
    padding: 0;
    overflow: auto;
    border: 0;
    border-radius: var(--radius-lg);
    background: var(--color-surface);
    color: var(--color-text);
    opacity: 0;
    scale: 0.96;

    transition:
      opacity 180ms ease,
      scale 180ms ease,
      display 180ms allow-discrete,
      overlay 180ms allow-discrete;

    &[open] {
      opacity: 1;
      scale: 1;
    }

    &::backdrop {
      background: rgb(0 0 0 / 0.5);
      backdrop-filter: blur(0.25rem);
    }
  }

  @starting-style {
    dialog.modal[open] {
      opacity: 0;
      scale: 0.96;
    }
  }

  @media (prefers-reduced-motion: reduce) {
    dialog.modal {
      transition: none;
    }
  }
}
```

---

## 86. Accessible field

```css
@layer components {
  .field {
    display: grid;
    gap: 0.375rem;
  }

  .field__control {
    min-block-size: 2.75rem;
    padding-inline: 0.875rem;
    border: 1px solid var(--field-border, var(--border-color));
    border-radius: var(--radius-sm);
    background: var(--color-surface);
    color: var(--color-text);
    caret-color: var(--color-primary);
  }

  .field__control:focus-visible {
    outline: 0.1875rem solid color-mix(in srgb, var(--color-primary) 35%, transparent);
    outline-offset: 0.125rem;
    border-color: var(--color-primary);
  }

  .field:has(.field__control:user-invalid) {
    --field-border: var(--color-danger);
  }

  .field__error {
    color: var(--color-danger);
  }
}
```

---

## 87. Responsive section container

```css
@layer layout {
  .section {
    padding-block: clamp(3rem, 7vw, 7rem);
  }

  .container {
    inline-size: min(
      100% - clamp(2rem, 6vw, 6rem),
      var(--content-max, 75rem)
    );
    margin-inline: auto;
  }
}
```

---

## 88. Scrollable product carousel

```css
@layer components {
  .product-carousel {
    display: grid;
    grid-auto-flow: column;
    grid-auto-columns: min(80%, 20rem);
    gap: 1rem;
    overflow-inline: auto;
    overscroll-behavior-inline: contain;
    scroll-snap-type: inline mandatory;
    scroll-padding-inline: 1rem;
    scrollbar-gutter: stable;
  }

  .product-carousel > * {
    scroll-snap-align: start;
  }
}
```

---

## 89. Layered storefront architecture

```css
@layer reset, platform, tokens, base, layout, components, sections, merchant;

@layer tokens {
  :root {
    --main-text-color: #231f1e;
    --color-primary: oklch(58% 0.16 250);
    --container-max: 75rem;
  }
}

@layer layout {
  .container {
    inline-size: min(100% - 2rem, var(--container-max));
    margin-inline: auto;
  }
}

@layer merchant {
  [data-theme-text="light"] {
    --main-text-color: #fff;
  }
}
```

---

# PART X — EMERGING CSS WATCHLIST

---

## 90. Features to watch, not blindly ship

The agent should know these areas exist, but must verify syntax and support before recommending them:

- CSS custom functions.
- Native mixins.
- Custom media queries.
- Custom selectors.
- CSS toggles.
- Animation triggers / scroll-triggered animations.
- Grid masonry.
- Advanced CSS shapes and shape-inside work.
- Advanced corner shapes.
- Advanced anchor positioning Level 2 capabilities.
- Scroll markers and generated scroll buttons.
- Customizable form controls and select pickers.
- Typed `attr()` outside generated content.
- `calc-size()` and intrinsic-size interpolation.
- Advanced text-box trimming.
- Advanced page floats and generated paged media.
- Spatial navigation.
- Round-display and foldable-specific layout.
- Line grid and rhythmic sizing.
- Image animation and advanced image functions.
- Non-element selectors.

Rules:

1. Never invent syntax.
2. Open the current specification or authoritative docs.
3. Check browser support on the date of implementation.
4. Isolate the feature behind progressive enhancement.
5. Keep a normal CSS fallback.

---

# PART XI — SOURCE AND UPDATE POLICY

---

## 91. Authoritative sources

When current verification is needed, prefer:

1. CSS Working Group specifications and editor drafts.
2. W3C CSS Snapshot.
3. MDN CSS reference and browser compatibility data.
4. Web Platform Baseline data.
5. Browser vendor documentation for implementation-specific behavior.
6. Project browser tests.

Primary references:

- CSS Snapshot 2026: https://www.w3.org/TR/css-2026/
- CSSWG editor drafts: https://drafts.csswg.org/
- MDN CSS reference: https://developer.mozilla.org/en-US/docs/Web/CSS/Reference
- MDN CSS guides: https://developer.mozilla.org/en-US/docs/Web/CSS/Guides
- Baseline: https://web.dev/baseline
- Baseline 2026: https://web.dev/baseline/2026
- Interop 2026: https://web.dev/blog/interop-2026

### 91.1 Important interpretation rule

- Specification inclusion means the feature is defined at a given maturity level.
- Baseline Newly Available means current major engines support it, but older deployed browsers may not.
- Baseline Widely Available is safer for broad production fleets.
- Project browserslist and real telemetry override generic assumptions.

### 91.2 Review cadence

Review this skill when:

- The project's browser policy changes.
- A major browser release changes support for a relied-upon feature.
- A Baseline feature moves from limited to newly/widely available.
- CSS syntax in an editor draft changes.
- A new framework/build version changes preprocessing or prefixing.

---

# PART XII — FINAL OPERATING PRINCIPLES

---

## 92. The modern CSS hierarchy

Use modern CSS in this practical priority:

1. Correct semantic markup.
2. Intentional cascade and tokens.
3. Logical properties and intrinsic sizing.
4. Grid/Flexbox/Subgrid.
5. Fluid sizing and modern units.
6. Container queries.
7. Modern selectors.
8. Accessible forms and states.
9. Modern color and theming.
10. Native interactive HTML styling.
11. Performance containment where measured.
12. Progressive motion, anchors, and view/scroll transitions.
13. Experimental capabilities only behind safe fallbacks.

## 93. Definition of a successful solution

A CSS solution is successful when it is:

- Correct.
- Accessible.
- Responsive to content, not only devices.
- Stable in RTL and LTR.
- Compatible with project targets.
- Easy to override intentionally.
- Easy to delete or extend.
- Free from unnecessary JavaScript.
- Measured where performance is relevant.
- No more complex than the problem requires.

## 94. Final instruction to the agent

Do not respond to a CSS task by listing possibilities. Inspect the task, select the best production approach, implement it completely, and identify only the trade-offs that materially affect the project.

# APPENDIX A — COMPLETE MODERN CSS COVERAGE INDEX

This appendix is a discovery map. It ensures the agent remembers the full feature surface before choosing only the features relevant to a task.

---

## 95. Syntax, cascade, and encapsulation inventory

Know and evaluate:

- CSS syntax, declarations, shorthands, longhands, invalid-at-computed-value behavior.
- Cascade origins, importance, context, style attributes, specificity, scoping proximity, and source order.
- `@layer`, named layers, anonymous layers, nested layers, imports into layers, and `revert-layer`.
- `@scope`, scope roots, scope limits, `:scope`, and scoping proximity.
- Native nesting, `&`, nested group rules, nested media/container/support rules.
- Custom properties, fallbacks, cycles, inheritance, invalid values, and `@property` registration.
- `all`, `initial`, `inherit`, `unset`, `revert`, and `revert-layer`.
- CSS Modules, Shadow DOM, parts, slots, and build-time scoping as architectural alternatives.
- CSSOM when programmatic stylesheet inspection or mutation is genuinely needed.

### 95.1 Conditional imports

```css
@import url("./vendor.css") layer(vendor);

@import url("./grid-enhancements.css")
  layer(enhancements)
  supports(display: grid)
  screen and (width >= 48rem);
```

Runtime `@import` can form a request chain. Prefer build-time bundling for critical production CSS.

### 95.2 Core at-rule inventory

The agent should recognize at least:

```text
@charset
@import
@namespace
@layer
@scope
@supports
@media
@container
@property
@keyframes
@font-face
@font-feature-values
@font-palette-values
@counter-style
@page
@view-transition
@position-try
@starting-style
@color-profile
```

Also recognize emerging/tooling-dependent proposals such as:

```text
@custom-media
@custom-selector
@function
@mixin
```

Never assume proposed syntax is implemented. Verify the current draft and target engines.

---

## 96. Selector and pseudo-element inventory

### 96.1 Functional and relational selectors

```text
:is()
:where()
:not()
:has()
:nth-child(... of ...)
:nth-last-child(... of ...)
```

### 96.2 User interaction and form state

```text
:hover
:active
:focus
:focus-visible
:focus-within
:enabled
:disabled
:read-only
:read-write
:placeholder-shown
:checked
:indeterminate
:default
:required
:optional
:valid
:invalid
:user-valid
:user-invalid
:in-range
:out-of-range
```

### 96.3 Document, language, and location state

```text
:root
:scope
:empty
:target
:target-within
:any-link
:link
:visited
:local-link
:lang()
:dir()
:defined
```

### 96.4 Top-layer and media state

```text
:open
:popover-open
:modal
:fullscreen
:picture-in-picture
```

Support differs by selector. Verify before material use.

### 96.5 Pseudo-elements

```text
::before
::after
::marker
::selection
::placeholder
::file-selector-button
::backdrop
::first-letter
::first-line
::spelling-error
::grammar-error
::target-text
::highlight()
::part()
::slotted()
::cue
::view-transition-*
::scroll-marker
::scroll-button()
::picker(select)
::picker-icon
::checkmark
::details-content
```

Many of the final entries are newer or limited. Preserve normal rendering when unsupported.

---

## 97. Layout and box-model inventory

Know how to choose and debug:

- Normal flow and formatting contexts.
- Block, inline, inline-block, flow-root, and two-value display concepts.
- Flexbox, wrapping, basis, shrink/grow, alignment, gaps, and logical ordering.
- Grid tracks, implicit/explicit grids, auto-placement, named lines/areas, minmax, fit-content, auto-fit/auto-fill, subgrid, and masonry watch status.
- Positioned layout: relative, absolute, fixed, sticky, containing blocks, insets, and stacking contexts.
- Anchor positioning, anchor size, position areas, fallback positions, and visibility.
- Multi-column layout.
- Tables and table layout where semantic tables are appropriate.
- Floats and shape-outside for editorial wrapping.
- Fragmentation across columns/pages/regions.
- Box model, sizing, intrinsic sizes, min/max constraints, aspect ratio, and box decoration.
- Alignment including `safe`/`unsafe`, baseline alignment, and `place-*` shorthands.

### 97.1 Alignment and baseline additions

```css
.icon-label {
  display: inline-flex;
  align-items: baseline;
}

.svg-label {
  alignment-baseline: alphabetic;
}

.annotation {
  baseline-shift: super;
}
```

Baseline-related properties are specialized. Test SVG/text rendering across target engines.

---

## 98. Background, image, border, mask, and compositing inventory

### 98.1 Background layers and blending

```css
.hero {
  background-image:
    linear-gradient(rgb(0 0 0 / 0.45), rgb(0 0 0 / 0.45)),
    url("/hero.webp");
  background-size: cover;
  background-position: center;
  background-blend-mode: multiply;
}
```

### 98.2 Fixed backgrounds

```css
.hero {
  background-attachment: fixed;
}
```

Warning: fixed attachment can behave differently or perform poorly on mobile. Do not use it as the only way to communicate a visual hierarchy.

### 98.3 Mask composition

```css
.masked-shape {
  mask-image:
    radial-gradient(circle at 30% 50%, #000 0 45%, transparent 46%),
    linear-gradient(#000 0 0);
  mask-composite: intersect;
}
```

Mask-composite semantics and prefixed historical behavior require testing.

### 98.4 Compositing inventory

```text
filter
backdrop-filter
mix-blend-mode
background-blend-mode
isolation
opacity
clip-path
mask / mask-image / mask-size / mask-position / mask-repeat
mask-composite
```

### 98.5 Image functions and types

Recognize:

```text
url()
image-set()
linear-gradient()
radial-gradient()
conic-gradient()
repeating-linear-gradient()
repeating-radial-gradient()
repeating-conic-gradient()
cross-fade()
image()
element() where implemented
```

Supply a conventional first image/value before limited alternatives.

---

## 99. Text and font inventory

Know and evaluate:

- Font family fallback strategy.
- Web font loading and layout shift.
- Variable fonts, optical sizing, font synthesis, feature settings, variation settings.
- Font metric overrides and `size-adjust`.
- `font-size-adjust` for preserving perceived lowercase size across fallbacks.
- Color-font palettes.
- Text wrapping, white-space processing, word breaking, hyphenation, line clamping.
- Text decoration thickness, offset, style, color, and skip ink.
- Text emphasis, ruby, writing modes, orientation, bidi, and logical line directions.
- Initial letters, hanging punctuation, text-box trimming, line height, and baseline alignment.
- Math font and MathML presentation.

```css
body {
  font-size-adjust: 0.5;
  font-optical-sizing: auto;
}

.emphasis {
  text-emphasis: filled dot;
}
```

Use language-appropriate fonts and line heights for Arabic. Avoid applying Latin-centric metric assumptions to Arabic scripts without visual testing.

---

## 100. UI, interaction, and platform integration inventory

Know and evaluate:

- `appearance` and native control preservation.
- `accent-color`.
- `caret-color`.
- `cursor`.
- `resize`.
- `user-select`.
- `touch-action`.
- `pointer-events`.
- `scroll-behavior`.
- `overscroll-behavior`.
- Scroll snapping and scrolling margins/padding.
- Scrollbar styling and gutter reservation.
- Focus indication and forced colors.
- Dialog/popover/top-layer styling.
- Form validation pseudo-classes.
- `field-sizing`.
- Customizable selects as enhancement.
- Spatial navigation as an emerging TV/keyboard navigation area.
- Interest-invoker/hover-trigger concepts as emerging HTML/CSS interaction work.

Do not use `pointer-events: none` as a complete disabled-state implementation. Preserve semantic `disabled`, `aria-disabled`, focus rules, and application behavior as appropriate.

---

## 101. Animation and transition inventory

Know and evaluate:

- Transitions, discrete transitions, transition behavior, and starting style.
- Keyframe animations, fill modes, play states, iteration, directions, delays, and negative delays.
- Easing: keywords, cubic Bézier, steps, and `linear()`.
- Individual transform properties.
- Motion paths.
- Animation composition.
- Scroll progress and view progress timelines.
- Timeline scopes, ranges, named timelines, and range keyframes.
- View transitions, groups, old/new snapshots, classes, types, scopes, and cross-document navigation.
- Animation triggers/scroll-triggered work as experimental.

### 101.1 Range keyframe example

```css
@supports (animation-timeline: view()) {
  @keyframes reveal-by-range {
    entry 0% {
      opacity: 0;
      translate: 0 2rem;
    }

    cover 40% {
      opacity: 1;
      translate: 0 0;
    }
  }
}
```

This syntax is not a safe assumption for all browser fleets. Verify it before use.

---

## 102. Experimental syntax examples for recognition only

These examples are intentionally non-production guidance. They help the agent recognize concepts in codebases and know to verify current syntax.

### 102.1 Custom media

```css
@custom-media --tablet (width >= 48rem);

@media (--tablet) {
  .layout {
    display: grid;
  }
}
```

Often available through PostCSS rather than native browser support.

### 102.2 Custom selectors

```css
@custom-selector :--heading h1, h2, h3, h4;

:--heading {
  line-height: 1.15;
}
```

Usually tooling-dependent.

### 102.3 Custom functions

Illustrative proposal-style syntax may resemble:

```css
@function --space(--step) {
  result: calc(var(--step) * 0.25rem);
}

.card {
  padding: --space(4);
}
```

The real syntax and implementation status may change. Never generate this for production without current verification.

### 102.4 Native mixins

Native mixin work aims to reuse declaration blocks. Syntax and capabilities are not stable enough to assume. Use Sass/PostCSS mixins only when the project already owns that build dependency.

### 102.5 CSS toggles and interest invokers

These areas aim to reduce JavaScript for stateful disclosure, tabs, tooltips, or interest-driven UI. They are not a reason to replace proven semantic HTML and minimal application state today.

### 102.6 Animation triggers

Scroll-triggered animations differ from scroll-driven timelines:

- Scroll-driven: progress is continuously tied to scroll/view progress.
- Scroll-triggered: reaching a condition starts, pauses, or controls a time-based animation.

Treat trigger syntax as experimental until current browser support is verified.

---

## 103. Full modern units index

### Absolute units

```text
px cm mm Q in pc pt
```

Use physical units mainly for print. CSS physical units do not guarantee real-world physical measurement on every screen.

### Font-relative units

```text
em rem ex rex ch rch cap rcap ic ric lh rlh
```

### Viewport units

```text
vw vh vmin vmax
vi vb
svw svh svmin svmax svi svb
lvw lvh lvmin lvmax lvi lvb
dvw dvh dvmin dvmax dvi dvb
```

### Container-query units

```text
cqw cqh cqi cqb cqmin cqmax
```

### Grid unit

```text
fr
```

### Angles, time, frequency, resolution

```text
deg grad rad turn
s ms
Hz kHz
dpi dpcm dppx x
```

Choose units based on the relationship being expressed, not habit.

---

## 104. Full CSS function recognition index

The agent should recognize and know where to verify:

### Variables and environment

```text
var()
env()
attr()
```

### Math

```text
calc()
min()
max()
clamp()
round()
mod()
rem()
abs()
sign()
pow()
sqrt()
hypot()
log()
exp()
sin()
cos()
tan()
asin()
acos()
atan()
atan2()
calc-size()
```

### Color

```text
rgb()
hsl()
hwb()
lab()
lch()
oklab()
oklch()
color()
color-mix()
light-dark()
contrast-color()
device-cmyk()
```

### Images and gradients

```text
url()
image()
image-set()
cross-fade()
linear-gradient()
radial-gradient()
conic-gradient()
repeating-linear-gradient()
repeating-radial-gradient()
repeating-conic-gradient()
```

### Shapes, transforms, and positioning

```text
path()
polygon()
circle()
ellipse()
inset()
shape()
ray()
anchor()
anchor-size()
translate()
translateX()
translateY()
translateZ()
scale()
rotate()
rotateX()
rotateY()
rotateZ()
matrix()
matrix3d()
perspective()
```

### Easing and counters

```text
cubic-bezier()
steps()
linear()
counter()
counters()
symbols()
```

Function recognition does not imply availability. Validate limited functions.

---

## 105. Final completeness gate

Before finalizing any substantial CSS answer, silently verify that the solution considered the relevant dimensions below:

```text
Cascade
Specificity
Scope
Tokens
Semantic HTML
Layout primitive
Intrinsic sizing
Overflow
Responsive behavior
Container context
Viewport behavior
RTL/LTR
Typography
Color/contrast
Focus/keyboard
Touch/hover capability
Reduced motion
Forced colors
Loading/error/empty states
Performance
Browser support
Fallback
Testing
Maintenance cost
```

If a dimension is irrelevant, ignore it. If it is relevant and unresolved, the solution is incomplete.
