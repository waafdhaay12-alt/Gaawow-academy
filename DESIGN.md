---
name: Gaawow Academy Design System
colors:
  surface: '#f8f9ff'
  surface-dim: '#cbdbf5'
  surface-bright: '#f8f9ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#eff4ff'
  surface-container: '#e5eeff'
  surface-container-high: '#dce9ff'
  surface-container-highest: '#d3e4fe'
  on-surface: '#0b1c30'
  on-surface-variant: '#444651'
  inverse-surface: '#213145'
  inverse-on-surface: '#eaf1ff'
  outline: '#757682'
  outline-variant: '#c5c5d3'
  surface-tint: '#4259aa'
  primary: '#001652'
  on-primary: '#ffffff'
  primary-container: '#0a2a7a'
  on-primary-container: '#7e95ea'
  inverse-primary: '#b6c4ff'
  secondary: '#7a5900'
  on-secondary: '#ffffff'
  secondary-container: '#fdbc13'
  on-secondary-container: '#6b4d00'
  tertiary: '#1b1d1d'
  on-tertiary: '#ffffff'
  tertiary-container: '#303232'
  on-tertiary-container: '#999a9a'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#dce1ff'
  primary-fixed-dim: '#b6c4ff'
  on-primary-fixed: '#00164f'
  on-primary-fixed-variant: '#284190'
  secondary-fixed: '#ffdea3'
  secondary-fixed-dim: '#fdbc13'
  on-secondary-fixed: '#261900'
  on-secondary-fixed-variant: '#5d4200'
  tertiary-fixed: '#e2e2e2'
  tertiary-fixed-dim: '#c6c6c7'
  on-tertiary-fixed: '#1a1c1c'
  on-tertiary-fixed-variant: '#454747'
  background: '#f8f9ff'
  on-background: '#0b1c30'
  surface-variant: '#d3e4fe'
typography:
  display-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 60px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
  headline-lg-mobile:
    fontFamily: Plus Jakarta Sans
    fontSize: 24px
    fontWeight: '700'
    lineHeight: 32px
  title-md:
    fontFamily: Plus Jakarta Sans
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
  label-sm:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.05em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 4px
  container-max-width: 1440px
  gutter: 24px
  margin-desktop: 48px
  margin-mobile: 16px
  stack-xs: 4px
  stack-sm: 8px
  stack-md: 16px
  stack-lg: 32px
---

## Brand & Style

The design system is engineered for an enterprise-level educational environment, balancing the authority of a traditional institution with the agility of a modern digital platform. The brand personality is **Prestigious, Empowering, and Systematic**, designed to evoke a sense of trust and academic excellence.

The visual style is **Corporate / Modern**, characterized by high-contrast typography, generous whitespace, and a structured layout that prioritizes information density without sacrificing clarity. The aesthetic utilizes "Gaawow Blue" to establish credibility, while "Gaawow Gold" acts as a beacon for call-to-actions and achievements, embodying the tagline "Ilayska Aqoonta iyo Xirfadda" (The Light of Knowledge and Skill).

## Colors

The palette is anchored by a deep **Primary Blue**, used for navigation, primary buttons, and structural headers to project stability. **Primary Gold** is used sparingly as a high-visibility accent for progress indicators, specialized badges, and "Bright Idea" moments.

A neutral scale of slate grays provides a sophisticated framework for secondary text and borders. Semantic colors are tuned for high legibility against white backgrounds:
- **Success:** Used for grade improvements, course completion, and "Paid" statuses.
- **Warning:** Reserved for low attendance alerts or pending deadlines.
- **Error:** Used for failed assessments or critical system alerts.

## Typography

This design system utilizes a tiered typographic approach to manage complex information hierarchies found in Education Management Systems.

- **Headlines:** `Plus Jakarta Sans` provides a modern, approachable, yet professional feel. It uses high-weight variations for clear section demarcation.
- **Body:** `Inter` is selected for its exceptional legibility in data-heavy tables, student rosters, and curriculum descriptions.
- **Labels:** `JetBrains Mono` is used for technical metadata, student IDs, and system status labels to provide a distinct visual "code" for data points.

Use high-contrast ratios (Primary Blue on White) for all functional text to ensure WCAG 2.1 compliance.

## Layout & Spacing

The design system employs a **Fixed Grid** model for the main dashboard content to ensure consistency across large enterprise displays, transitioning to a fluid model for smaller viewports.

- **Desktop (1440px+):** 12-column grid with 24px gutters and 48px side margins. Sidebar navigation is fixed at 280px.
- **Tablet (768px - 1439px):** 8-column grid with 20px gutters. Sidebar collapses to an icon-only rail.
- **Mobile (<767px):** 4-column fluid grid. Margins reduce to 16px.

Vertical rhythm is maintained through a 4px baseline shift, ensuring all components align to a common mathematical denominator.

## Elevation & Depth

To maintain a premium, clean aesthetic, depth is primarily conveyed through **Tonal Layers** and **Low-Contrast Outlines** rather than heavy shadows.

- **Level 0 (Canvas):** The base background layer in light gray (#F8FAFC).
- **Level 1 (Cards/Surface):** White surfaces with a subtle 1px border (#E2E8F0). No shadow.
- **Level 2 (Hover/Active):** Surfaces receive a soft, diffused shadow (0px 4px 20px rgba(10, 42, 122, 0.08)) to indicate interactivity.
- **Level 3 (Modals/Dropdowns):** Elevated surfaces with a more pronounced shadow and a 1px Primary Blue border at 10% opacity.

The "Gaawow Gold" accent is never used for shadows, only for solid fills or high-contrast strokes.

## Shapes

The shape language is defined by **Rounded** geometry to soften the corporate feel and make the learning environment more inviting.

- **Standard Cards:** Use `rounded-lg` (1rem / 16px) for all main containers and student profile cards.
- **Inputs & Buttons:** Use `rounded-md` (0.5rem / 8px) for a focused, functional appearance.
- **Badges/Chips:** Use `rounded-full` (Pill-shaped) for status indicators like "Enrolled" or "Active."

Interactive elements should maintain consistent corner radii within their nested groups to preserve visual harmony.

## Components

### Buttons
- **Primary:** Solid Primary Blue with White text. High-contrast.
- **Secondary:** White background with Primary Blue border and text.
- **Accent:** Solid Gold with Primary Blue text (reserved for "Apply Now" or "Start Exam").

### Cards
All cards must use the 1rem border-radius. Student cards feature a top-heavy layout with a profile image on the left and primary metrics (GPA, Attendance) on the right.

### Input Fields
Inputs use a white background with a subtle gray border. On focus, the border transitions to Primary Blue with a 2px outer glow in the same color at 20% opacity. Labels use `label-sm` (JetBrains Mono).

### Data Tables
Tables are the heart of the EMS. Rows use a alternating zebra-stripe in the Canvas color (#F8FAFC). Headers are sticky, utilizing Primary Blue backgrounds with White `label-sm` text.

### Progress Bars
Course progress bars use a thick 8px track. The background track is light gray, while the progress fill is Primary Gold to signify the "light of knowledge" moving forward.