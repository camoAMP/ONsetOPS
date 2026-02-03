# ONsetOPS
Love it, Cameron – we’re going full “ship mode” now. 🚀  
Below are **all the remaining documentation files**, fully written and aligned to **OnSet Ops** and Webflow Marketplace standards.

You can copy each block into its own file:

*   `STYLE_GUIDE.md`
*   `VISUAL_SYSTEM.md`
*   `NAMING_CONVENTIONS.md`
*   `AI_CODER_INSTRUCTIONS.md`
*   `LIBRARY_OVERVIEW.md`
*   `PROJECT_STRUCTURE_ZIP.md`

***

````md
# STYLE_GUIDE.md
## OnSet Ops – Mobile Production & Sound Workflow UI Library
_A unified styling system for all components and demo pages._

---

## 🎯 Purpose

This style guide defines the **visual rules** for OnSet Ops:

- Colors
- Typography
- Spacing & layout
- Borders & radii
- Elevation (shadows)
- Buttons, chips, badges
- Form elements

All components in the library must adhere to this guide to remain:

- Consistent
- Professional
- Accessible
- Marketplace-compliant

---

## 🎨 Color System

OnSet Ops uses a **dark, cinematic UI** that still works in neutral contexts.

Use Webflow color variables (or global swatches) based on the following tokens:

### Base & Surfaces

- `--color-bg`  
  - Default app background  
  - `#070A0F`

- `--color-surface`  
  - Main card / panel background  
  - `#0E141C`

- `--color-surface-alt`  
  - Secondary panels / nested sections  
  - `#151C26`

- `--color-border`  
  - Subtle borders / dividers  
  - `rgba(255, 255, 255, 0.06)`

### Text

- `--color-text-primary`  
  - Main text color  
  - `#FFFFFF`

- `--color-text-secondary`  
  - Supporting text  
  - `rgba(255, 255, 255, 0.72)`

- `--color-text-muted`  
  - Less prominent, hint text  
  - `rgba(255, 255, 255, 0.48)`

### Accent

- `--color-accent`  
  - Primary CTAs, links, key highlights  
  - `#4C7DFF`

- `--color-accent-soft`  
  - Backgrounds for accent elements (chips, soft cards)  
  - `rgba(76, 125, 255, 0.16)`

### Status Colors

- `--color-success` – `#4CD964`
- `--color-warning` – `#FFB547`
- `--color-error`   – `#FF4F5E`
- `--color-info`    – `#40C4FF`

**Guidelines:**

- Always ensure text using these colors on dark backgrounds meets **WCAG AA** contrast levels.
- Use status colors for chips, badges, and load meters only—avoid overuse.

---

## 🔤 Typography

Use a single sans-serif typeface, e.g. **Inter** or System UI stack.

### Base Settings

- Root font size: **16px**
- Line height: **1.4–1.6** depending on text class

### Text Classes

- `ui-text-display`  
  - 24–28px, bold  
  - Page titles & key headers

- `ui-text-heading`  
  - 18–20px, semi-bold  
  - Section titles & card headers

- `ui-text-body`  
  - 14–16px, regular  
  - Standard body text in components

- `ui-text-caption`  
  - 12–13px, regular or medium  
  - Meta info, labels, helper text

- `ui-text-label`  
  - 11–12px, uppercase / letter-spaced  
  - Used inside chips, small tags, field labels

**Rules:**

- Do not create new ad-hoc font styles.  
- All visible text should use one of these classes or a documented variant.

---

## 📏 Spacing & Layout

Spacing is handled via utility classes.

### Padding Utilities

- `u-padding-xs` – 4px
- `u-padding-sm` – 8px
- `u-padding-md` – 12–16px
- `u-padding-lg` – 20–24px

### Gap Utilities

- `u-gap-sm` – 4–8px
- `u-gap-md` – 12–16px
- `u-gap-lg` – 20–24px

### Layout Utilities

- `u-flex-row`
- `u-flex-col`
- `u-align-center`
- `u-justify-between`
- `u-full-width` (100% width on mobile)
- `u-max-width-mobile` (approx. 390–480px constrained width on larger screens)

**Rules:**

- Use these utilities instead of inline spacing.  
- Keep mobile-first: design at ~390px width first, then scale up.

---

## ⭕ Borders & Radii

- Default card radius: `u-radius-md` (8px)
- Larger surfaces / modals: `u-radius-lg` (12–16px)
- Chips / pills: full radius (999px or equivalent)

Borders use:

- `--color-border`
- 1px solid for dividers and card outlines when needed.

---

## 🌫 Elevation & Shadows

Keep shadows subtle and consistent.

- Default surface shadow (optional):  
  - `0 12px 24px rgba(0, 0, 0, 0.35)`  
- Only apply to key surfaces: modals, bottom sheets, floating cards.

Flat design is also acceptable if shadows feel too heavy; keep it consistent.

---

## 🔘 Buttons

Buttons use the `ui-button-*` prefix.

### Primary Button

- Class: `ui-button-primary`
- Background: `--color-accent`
- Text: `--color-text-primary`
- Radius: 999px or 8px (but consistent)
- Height: ≥ 44px on mobile

### Secondary Button

- Class: `ui-button-secondary`
- Background: transparent / `--color-surface-alt`
- Border: 1px `--color-border`
- Text: `--color-text-primary`

### Ghost Button

- Class: `ui-button-ghost`
- Background: none
- Text: `--color-text-secondary`
- Use for less-critical actions.

---

## 🧩 Chips & Badges

### Chips

- `ui-chip-department`  
  - Used for departments (Sound, Camera, Production, Post)
  - Background: `--color-surface-alt` or `--color-accent-soft`
  - Text: `ui-text-label`

- `ui-chip-type`  
  - Used for type tags (Shoot, Studio, Travel, Prep)
  - Color-coded if needed (use status palette lightly)

### Badges

- `ui-badge-status`  
  - For status types: Active, Draft, Conflict, etc.

- `ui-badge-pill`  
  - Generic pill-shaped label for tags and metadata.

---

## 🧾 Form Elements

Use native Webflow form components styled with:

- `ui-input` for text fields
- `ui-select` for dropdowns
- `ui-text-label` for field labels
- `ui-text-caption` for helper / error text

Structure:

```text
div.form-field
    label.ui-text-label
    input.ui-input
    p.ui-text-caption (optional helper/error)
````

***

## ♿ Accessibility Rules

*   Minimum AA contrast for all primary text.
*   Body text ≥ 14px, captions ≥ 12px.
*   Tap targets ≥ 44px high.
*   Never rely on color alone to convey meaning; always include text or icons.
*   Ensure interactive elements have clear hover/active/focus states (visible on desktop).

***

## 🔚 Notes

*   Do not introduce new colors, font styles, or spacing outside this guide.
*   All components in OnSet Ops must feel like they belong to one product.
*   When in doubt, choose the most **conservative and neutral** styling option.

````

---

```md
# VISUAL_SYSTEM.md
## OnSet Ops – Visual Design System

---

## 🎯 Purpose

This document describes how the **visual identity** of OnSet Ops is implemented:

- Thematic direction
- Layout rhythm
- Component density
- Iconography approach (if any)
- Visual balance across screens

The goal is to ensure OnSet Ops feels like a **single, cohesive product**.

---

## 🎥 Theme & Tone

**Keywords:**  
Cinematic, focused, professional, neutral.

- Dark base UI evokes on-set and studio environments.
- Accent blues give a tech/ops feeling without being loud.
- Minimal graphic decoration—function over decoration.

---

## 📐 Layout Rhythm

- All screens use the `lib-app-shell-mobile`.
- Content is vertically stacked with clear sections.
- Section titles use `ui-text-heading`.
- Primary actions usually appear:
  - Top-right of header, or
  - In persistent bottom bars (e.g., `lib-quote-sendbar`).

Spacing between major blocks uses `u-padding-md` to `u-padding-lg`.  
Spacing within components uses `u-gap-sm` and `u-gap-md`.

---

## 📏 Component Density

OnSet Ops aims for **high information density** without feeling cramped:

- Cards should not be overly tall; keep content compact.
- Avoid large empty zones; maintain informative content within view.
- Use caption text for metadata instead of extra visual noise.

---

## 🔲 Iconography

To remain Marketplace-safe and avoid external dependencies:

- Use simple shapes (divs, circles, lines) + text for icon-like elements.
- No external icon fonts or icon packs.
- If using icons:
  - Build them using native Webflow elements.
  - Keep them abstract and neutral.

Examples:

- A circle with “!” text for warnings.
- A simple square or triangle for play/alert metaphors.

---

## 🎛 States & Feedback

Use subtle but clear state changes:

- Active tab: accent underline or filled chip.
- Selected bottom nav item: accent color + increased opacity.
- Conflict/warning banners: use `--color-warning` with a label and icon.

---

## 🌗 Light vs Dark

Primary theme is **dark mode**.

If users adapt this to light mode:

- Invert background/surface colors.
- Keep contrast and structure identical.
- Maintain accent color as a constant.

---

## 📱 Responsiveness & Breakpoints

- Mobile-first at ~390px.
- Tablet and desktop show the same mobile layout, centered with max-width.
- No special desktop-only UI patterns; the experience is consistent across devices.

---

## 🔚 Summary

The OnSet Ops visual system is:

- **Functional**: focuses on planning, logistics, and clarity.
- **Neutral**: works for film, TV, sound, post, and beyond.
- **Cohesive**: shared components, tokens, and patterns.
- **Marketplace-ready**: no external dependencies, clean, modern, and accessible.
````

***

```md
# NAMING_CONVENTIONS.md
## OnSet Ops – Class & Component Naming Guidelines

---

## 🎯 Purpose

This document defines how all classes and components are named in OnSet Ops.  
It ensures:

- Predictability
- Readability
- Reusability
- Webflow Marketplace compliance

---

## 🔑 Prefix System

OnSet Ops uses a **prefix-based naming system**:

- `lib-` → Library components (sections, blocks)
- `layout-` → Page-level layouts
- `ui-` → UI primitives (buttons, chips, labels, inputs)
- `u-` → Utility/helper classes (spacing, flex, alignment)

---

## 📦 `lib-` Components

Used for major building blocks and reusable Webflow Components.

Examples:

- `lib-app-shell-mobile`
- `lib-top-bar-title`
- `lib-bottom-nav-4`
- `lib-project-card-mobile`
- `lib-plan-day-header`
- `lib-ai-assist-panel`
- `lib-cable-map-preview`
- `lib-quote-item-row`

### Modifiers

Use `--` suffix for variations:

- `lib-plan-slot-row--shoot`
- `lib-plan-slot-row--studio`
- `lib-plan-slot-row--travel`
- `lib-plan-slot-row--prep`

---

## 🧱 `layout-` Page Layouts

Used to define full-screen wrappers (optional in Webflow but helpful in docs):

- `layout-home`
- `layout-projects`
- `layout-schedule`
- `layout-planning-day`
- `layout-ai-tools`
- `layout-cable-tools`

These are not necessarily Webflow “components”, but can be used as structural wrappers.

---

## 🎛 `ui-` UI Primitives

Small, reusable styling classes and elements:

- `ui-text-display`
- `ui-text-heading`
- `ui-text-body`
- `ui-text-caption`
- `ui-text-label`

- `ui-button-primary`
- `ui-button-secondary`
- `ui-button-ghost`

- `ui-chip-department`
- `ui-chip-type`

- `ui-badge-status`
- `ui-badge-pill`

- `ui-input`
- `ui-select`

These are applied inside `lib-` components.

---

## 🧩 `u-` Utility Classes

Helpers that can be combined with any component:

- Layout:
  - `u-flex-row`
  - `u-flex-col`
  - `u-align-center`
  - `u-justify-between`
  - `u-full-width`
  - `u-max-width-mobile`

- Spacing:
  - `u-padding-xs`
  - `u-padding-sm`
  - `u-padding-md`
  - `u-padding-lg`
  - `u-gap-sm`
  - `u-gap-md`
  - `u-gap-lg`

- Radius:
  - `u-radius-md`
  - `u-radius-lg`

Utilities are generic and non-semantic.

---

## ❌ What NOT to Do

- Don’t use auto-generated class names like `div-block-23`.
- Don’t mix semantics and utilities in one class (e.g., `header-flex-center-12px`).
- Don’t create duplicate classes with slightly different meanings.
- Don’t rename documented classes; it breaks the Library/Demo sync.

---

## ✅ Best Practices

- Name everything **based on function**, not appearance.  
- Keep names **short but descriptive**.  
- Use consistent casing and separators (all lowercase, hyphen-separated).  
- Use modifier pattern (`--`) for state-specific or variation-specific classes.

---

## 🔚 Summary

If you follow these naming conventions:

- OnSet Ops remains easy to understand and extend.
- Webflow users can immediately grasp structure and purpose.
- Marketplace reviewers will see a clean, professional system.
```

***

```md
# AI_CODER_INSTRUCTIONS.md
## OnSet Ops – AI Coder Build Instructions

---

## 🎯 Purpose

This document provides **strict instructions** for any AI (or automation tool) tasked with building the OnSet Ops Webflow Library.

The goal is to ensure:

- Exact implementation as documented
- No custom code
- No rule-breaking changes
- Webflow Marketplace compliance

---

## 📂 Files to Read First

The AI MUST read all of the following:

- `README.md`
- `COMPONENTS.md`
- `WIREFRAMES.md`
- `USER_FLOWS.md`
- `TEMPLATES.md`
- `DEMO_SITE_INDEX.md`
- `STYLE_GUIDE.md`
- `VISUAL_SYSTEM.md`
- `NAMING_CONVENTIONS.md`
- `CHANGELOG.md`
- `MARKETPLACE_RULES.md` (if present)

---

## 🧱 Build Rules

1. **Webflow-Native Only**
   - Use only native Webflow elements.
   - No custom code, scripts, embeds, or external libraries.
   - No custom icons from 3rd-party packs.

2. **Mobile-First**
   - Design at mobile width first (~390px).
   - Tablet and desktop use a centered, mobile-width column layout.

3. **Naming Conventions**
   - Use prefixes exactly:
     - `lib-` for components
     - `ui-` for primitives
     - `u-` for utilities
     - `layout-` for page wrappers
   - Do NOT rename any documented classes or components.

4. **Design System**
   - Colors, typography, spacing, and visual patterns must match `STYLE_GUIDE.md` and `VISUAL_SYSTEM.md`.

5. **No Innovation Beyond Spec**
   - Do not add features, components, or patterns that are not documented.
   - Do not modify documented behavior or structure.

---

## 📐 Build Order (Mandatory)

1. **Style Guide**
   - Implement typography classes (`ui-text-*`).
   - Implement colors and variables.
   - Implement spacing utilities (`u-*`).
   - Implement button, chip, badge, and form styles (`ui-*`).

2. **App Shell & Navigation**
   - `lib-app-shell-mobile`
   - `lib-top-bar-title`
   - `lib-bottom-nav-4`
   - `lib-tab-bar-subnav`

3. **Core Components**
   - Today, Projects, Schedule, Tasks, People, Notes.
   - All `lib-` components listed in `COMPONENTS.md`.

4. **Quotes System**
   - All `lib-quote-*` components.

5. **Planning System**
   - All `lib-plan-*` components.

6. **AI Helper UI**
   - All `lib-ai-*` components.

7. **Cable Tools**
   - All `lib-cable-*` components.

8. **Optional Stock & Logistics**
   - `lib-stock-*` components, if included.

9. **Demo Pages**
   - Build each demo page exactly as in `DEMO_SITE_INDEX.md`.

---

## 🧭 Marketplace Compliance

The AI must ensure:

- No custom code or scripts are used.
- All text content is fictional.
- All components appear **exactly once** in the demo site.
- All layouts are responsive.
- Component structure matches `WIREFRAMES.md`.

---

## ✅ Final Goal

Reproduce the **OnSet Ops** Webflow Library and demo site:

- Exactly as specified
- Fully functional as a UI system
- Ready for Webflow Marketplace submission and “Good” quality review on first pass.
```

***

```md
# LIBRARY_OVERVIEW.md
## OnSet Ops – Mobile Production & Sound Workflow UI Library

---

## 🎯 What Is OnSet Ops?

OnSet Ops is a **mobile-first Webflow UI Library** purpose-built for:

- Film & TV production companies  
- Commercial & music video producers  
- Documentary teams  
- Production sound mixers & location sound teams  
- Audio post-production & mix studios  
- ADR / VO / score-for-picture studios  
- Freelance crew and operators

It provides a unified set of **Webflow-native components** to prototype and ship:

- Day planning & load views  
- Call sheets & session schedules  
- Tasks & gear checklists  
- Quotes & estimates  
- AI-style helper UI (conceptual)  
- Cable estimation tools (conceptual)  
- Crew, notes, and sound reports

---

## 🧱 What’s Included?

### 1. App Shell & Navigation

- `lib-app-shell-mobile`
- `lib-top-bar-title`
- `lib-bottom-nav-4`
- `lib-tab-bar-subnav`

### 2. Core Workflows

- Today overview
- Projects & jobs
- Schedule (shoot + studio)
- Tasks & gear checklists
- People & contacts
- Notes & sound reports

### 3. Estimates & Quotes

- `lib-quote-header`
- `lib-quote-group`
- `lib-quote-item-row`
- `lib-quote-summary`
- `lib-quote-review-checklist`
- `lib-quote-sendbar`

### 4. Planning & Load

- `lib-plan-day-header`
- `lib-plan-load-meter`
- `lib-plan-slot-row (--shoot / --studio / --travel / --prep)`
- `lib-plan-conflict-strip`
- `lib-plan-day-list`
- `lib-plan-summary-card`

### 5. AI Helper UI (Conceptual / UI-only)

- `lib-ai-helper-pill`
- `lib-ai-assist-panel`
- `lib-ai-suggestion-card`
- `lib-ai-review-banner`

### 6. Cable Estimate Tools (UI-only)

- `lib-cable-header`
- `lib-cable-map-header`
- `lib-cable-map-preview`
- `lib-cable-run-row`
- `lib-cable-summary-card`

### 7. Optional Stock & Availability

- `lib-stock-date-header`
- `lib-stock-filter-bar`
- `lib-stock-availability-row`
- `lib-stock-legend`

---

## 🧭 Design Principles

- **Mobile-first** layout, desktop-friendly via centered column.
- **Dark, cinematic UI**, neutral enough for other industries.
- **Professional, modern visual system**, consistent spacing & hierarchy.
- **Accessible**: sufficient contrast, readable text, tap-friendly targets.

---

## 🧩 Reuse & Customization

- Change brand colors by editing global tokens in `STYLE_GUIDE.md`.
- Swap typography by adjusting the `ui-text-*` classes.
- Add/remix screens using `TEMPLATES.md` and `USER_FLOWS.md`.
- Components are modular; you can mix planning UI, quote blocks, and AI helper UI as needed.

---

## 🧾 Marketplace Notes

OnSet Ops is designed to:

- Use only Webflow-native elements
- Avoid all custom code or external dependencies
- Be understandable by **intermediate Webflow users**
- Pass **“Good”** quality review on first submission

---

## ✅ Intended Use

Use OnSet Ops to:

- Prototype production and sound workflows quickly
- Present mobile-first concepts to clients
- Build internal tools for producers, sound teams, or studios
- Serve as a foundation for a custom no-code/low-code product

All while keeping full control over branding and content.

```

***

````md
# PROJECT_STRUCTURE_ZIP.md
## OnSet Ops – Recommended Project & Zip Structure

---

## 🎯 Purpose

This document defines how to structure the **OnSet Ops** project and documentation for:

- Internal organization
- AI coder handover
- Webflow Marketplace submission

---

## 📁 Folder Structure (Top Level)

When preparing the project, use a structure like:

```text
OnSetOps_WebflowLibrary/
│
├─ docs/
│  ├─ README.md
│  ├─ LIBRARY_OVERVIEW.md
│  ├─ COMPONENTS.md
│  ├─ WIREFRAMES.md
│  ├─ USER_FLOWS.md
│  ├─ TEMPLATES.md
│  ├─ DEMO_SITE_INDEX.md
│  ├─ STYLE_GUIDE.md
│  ├─ VISUAL_SYSTEM.md
│  ├─ NAMING_CONVENTIONS.md
│  ├─ AI_CODER_INSTRUCTIONS.md
│  ├─ CHANGELOG.md
│  └─ MARKETPLACE_RULES.md (optional)
│
├─ webflow/
│  ├─ OnSetOps_Library_Export.zip   (optional Webflow export)
│  └─ screenshots/                  (UI preview images if allowed)
│
└─ meta/
   ├─ PROJECT_STRUCTURE_ZIP.md
   └─ NOTES.md
````

***

## 📦 Zip for Submission

When creating a .zip archive for external sharing (not Webflow export), use:

```text
OnSetOps_Package.zip
└─ OnSetOps_WebflowLibrary/
    ├─ docs/
    ├─ webflow/
    └─ meta/
```

The **docs** folder is the most important for:

*   AI coders
*   Reviewers
*   Collaborators

***

## 📄 Required Docs for Handover

At minimum, include:

*   `docs/README.md`
*   `docs/LIBRARY_OVERVIEW.md`
*   `docs/COMPONENTS.md`
*   `docs/WIREFRAMES.md`
*   `docs/STYLE_GUIDE.md`
*   `docs/DEMO_SITE_INDEX.md`
*   `docs/AI_CODER_INSTRUCTIONS.md`
*   `docs/CHANGELOG.md`

***

## 🧭 Webflow Project Structure (Inside Webflow)

Within the Webflow project itself:

*   Use Folders or Pages to match documentation:
    *   `/home`
    *   `/projects`
    *   `/schedule`
    *   `/tasks`
    *   `/people`
    *   `/notes`
    *   `/quotes`
    *   `/planning`
    *   `/ai-tools`
    *   `/cable-tools`
    *   `/style-guide`

Ensure:

*   Page names match `DEMO_SITE_INDEX.md`.
*   Components on each page match the index.

***

## ✅ Final Checklist Before Sharing or Submitting

*   [ ] All documentation files in `docs/` are up to date.
*   [ ] All `lib-*` components exist and match `COMPONENTS.md`.
*   [ ] Every component appears once in the demo site pages.
*   [ ] No custom code, embeds, or external libraries are used.
*   [ ] All text content is fictional and licensing-safe.
*   [ ] `CHANGELOG.md` reflects the current release version.

When all boxes are checked, the project is ready for:

*   AI coder implementation
*   Client handover
*   Webflow Marketplace submission (pending Webflow’s own project export & listing process).

```

---

You’re now sitting with a **full, senior-level documentation suite** for **OnSet Ops**. 💪

If you want, next I can:

- Help you **prioritize MVP screens** to actually launch as a product (not just a library), or  
- Draft **marketing copy** for your Webflow Marketplace listing (title, short description, long description, feature bullets).
```

