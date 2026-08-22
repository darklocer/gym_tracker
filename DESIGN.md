---
name: FlexTrack
colors:
  surface: '#131313'
  surface-dim: '#131313'
  surface-bright: '#393939'
  surface-container-lowest: '#0e0e0e'
  surface-container-low: '#1c1b1b'
  surface-container: '#201f1f'
  surface-container-high: '#2a2a2a'
  surface-container-highest: '#353534'
  on-surface: '#e5e2e1'
  on-surface-variant: '#baccb0'
  inverse-surface: '#e5e2e1'
  inverse-on-surface: '#313030'
  outline: '#85967c'
  outline-variant: '#3c4b35'
  surface-tint: '#2ae500'
  primary: '#efffe3'
  on-primary: '#053900'
  primary-container: '#39ff14'
  on-primary-container: '#107100'
  inverse-primary: '#106e00'
  secondary: '#adc6ff'
  on-secondary: '#002e69'
  secondary-container: '#4b8eff'
  on-secondary-container: '#00285c'
  tertiary: '#fcf9f9'
  on-tertiary: '#303030'
  tertiary-container: '#e0dddc'
  on-tertiary-container: '#626161'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#79ff5b'
  primary-fixed-dim: '#2ae500'
  on-primary-fixed: '#022100'
  on-primary-fixed-variant: '#095300'
  secondary-fixed: '#d8e2ff'
  secondary-fixed-dim: '#adc6ff'
  on-secondary-fixed: '#001a41'
  on-secondary-fixed-variant: '#004493'
  tertiary-fixed: '#e5e2e1'
  tertiary-fixed-dim: '#c8c6c5'
  on-tertiary-fixed: '#1b1b1c'
  on-tertiary-fixed-variant: '#474746'
  background: '#131313'
  on-background: '#e5e2e1'
  surface-variant: '#353534'
typography:
  display-lg:
    fontFamily: Montserrat
    fontSize: 48px
    fontWeight: '800'
    lineHeight: 56px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Montserrat
    fontSize: 36px
    fontWeight: '800'
    lineHeight: 42px
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Montserrat
    fontSize: 24px
    fontWeight: '700'
    lineHeight: 32px
  headline-sm:
    fontFamily: Montserrat
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.05em
  stat-number:
    fontFamily: Montserrat
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 32px
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 4px
  container-padding: 24px
  stack-gap: 16px
  grid-gutter: 20px
  section-margin: 40px
---

## Brand & Style

The design system is engineered for high-performance fitness tracking, evoking a sense of kinetic energy, precision, and raw motivation. It targets an audience that values efficiency and data-driven progress. 

The aesthetic is a fusion of **Corporate Modern** and **High-Contrast Bold**. It utilizes a deep, immersive dark mode to reduce ocular strain during early morning or late-night workouts, while employing "Electric" accent hits to draw immediate attention to key performance metrics and primary calls to action. The interface feels athletic—leaning into lean layouts, crisp edges, and a sense of "digital carbon fiber" through subtle layering.

## Colors

The palette is anchored by a "True Dark" foundation. 

- **Primary (Neon Green):** Reserved exclusively for successful states, "Start Workout" actions, and progress completion. It represents growth and go-signals.
- **Secondary (Electric Blue):** Used for interactive elements, links, and secondary data visualizations (like heart rate or weight trends).
- **Surface Tiers:** The background uses `#121212`. Cards and elevated containers use `#1E1E1E` to create a clear visual hierarchy without needing heavy shadows.
- **Contrast:** Ensure all text on primary/secondary accents uses high-contrast black or deep charcoal to maintain legibility.

## Typography

This design system uses a dual-font strategy. **Montserrat** provides an aggressive, geometric weight for headlines and numerical data (weights, reps, timers), instilling a sense of strength. **Inter** is used for all functional UI text and body copy to ensure maximum readability at small sizes.

Numerical data in dashboards should use the `stat-number` style to stand out. All labels for data points (e.g., "KCAL", "BPM") should use the `label-md` style with uppercase transformation to create a professional, technical look.

## Layout & Spacing

The layout follows a **Fluid Grid** model with strict adherence to a 4px baseline shift. 

- **Desktop:** 12-column grid with a max-width of 1280px. Top navigation is fixed, with content centered.
- **Mobile:** 4-column grid with 24px side margins. 
- **Workout Logs:** Use a "tight stack" approach for exercise entries (8px gap) to keep data dense and scannable. 
- **Auth Screens:** Content is vertically and horizontally centered, restricted to a 400px wide "Safe Zone" to maintain focus.

## Elevation & Depth

In this dark-themed system, depth is communicated through **Tonal Layers** and **Low-Contrast Outlines** rather than heavy shadows.

- **Level 0 (Base):** `#121212` - The app background.
- **Level 1 (Cards):** `#1E1E1E` - Primary containers for workout stats and logs. These feature a 1px solid border of `#2C2C2C` to define edges.
- **Level 2 (Modals/Popovers):** `#252525` - Higher elevation with a subtle 10% white inner-glow on the top edge to simulate light catching the rim.

Transitions between states should be "Snappy" (200ms) using a `cubic-bezier(0.4, 0, 0.2, 1)` curve to feel athletic and responsive.

## Shapes

The shape language is **Soft (0.25rem)**. This creates a precision-engineered look that is modern but avoids the "toy-like" feel of highly rounded or pill-shaped designs. 

- **Interactive Elements:** Buttons and Input fields use the standard `rounded` (4px).
- **Large Containers:** Dashboard cards and workout summary modules use `rounded-lg` (8px).
- **Progress Bars:** These are the only exception, utilizing a full-round (pill) cap to represent fluid movement and completion.

## Components

### Buttons
- **Primary:** Neon Green background, black text, bold Montserrat. No shadow.
- **Secondary:** Transparent background, Electric Blue 2px border, Blue text.
- **Ghost:** No background/border, white text. Used for "Cancel" or "Clear" actions.

### Cards & Exercise Logs
- **Exercise Row:** A horizontal stack with a lead icon (muscle group), title, and trailing chevron. Uses a subtle background hover state of `#252525`.
- **Workout Split Selector:** Segmented controls with high-contrast active states. The active segment should "pop" with a secondary color highlight.

### Input Fields
- Dark grey background (`#1E1E1E`), 1px border.
- Active/Focus state: Border changes to Electric Blue with a subtle 2px blue outer glow.

### Workout Controls
- **Timer/Counter:** Large display-style typography. Use "Monospaced" digit settings for Montserrat to prevent layout jitter as numbers change.
- **Progress Rings:** Use Electric Blue for "In Progress" and Neon Green for "Completed."