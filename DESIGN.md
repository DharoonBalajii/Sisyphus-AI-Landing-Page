---
name: Clean Infrastructure
colors:
  surface: '#f7faf9'
  surface-dim: '#d8dada'
  surface-bright: '#f7faf9'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f2f4f4'
  surface-container: '#eceeee'
  surface-container-high: '#e6e9e8'
  surface-container-highest: '#e0e3e3'
  on-surface: '#191c1c'
  on-surface-variant: '#3f4849'
  inverse-surface: '#2d3131'
  inverse-on-surface: '#eff1f1'
  outline: '#6f797a'
  outline-variant: '#bec8c9'
  surface-tint: '#19686d'
  primary: '#004347'
  on-primary: '#ffffff'
  primary-container: '#005c61'
  on-primary-container: '#8cd2d7'
  inverse-primary: '#8cd2d7'
  secondary: '#5f5e5e'
  on-secondary: '#ffffff'
  secondary-container: '#e2dfde'
  on-secondary-container: '#636262'
  tertiary: '#5e2f0e'
  on-tertiary: '#ffffff'
  tertiary-container: '#7a4523'
  on-tertiary-container: '#ffb68b'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#a8eff4'
  primary-fixed-dim: '#8cd2d7'
  on-primary-fixed: '#002022'
  on-primary-fixed-variant: '#004f53'
  secondary-fixed: '#e5e2e1'
  secondary-fixed-dim: '#c8c6c5'
  on-secondary-fixed: '#1c1b1b'
  on-secondary-fixed-variant: '#474746'
  tertiary-fixed: '#ffdbc9'
  tertiary-fixed-dim: '#ffb68c'
  on-tertiary-fixed: '#321200'
  on-tertiary-fixed-variant: '#6c3a19'
  background: '#f7faf9'
  on-background: '#191c1c'
  surface-variant: '#e0e3e3'
  background-subtle: '#FAFAFA'
  surface-white: '#FFFFFF'
  status-active: '#00875A'
  status-warning: '#E2B203'
  status-critical: '#D32F2F'
  border-subtle: '#E5E7EB'
  border-medium: '#D1D5DB'
  technical-mono: '#4B5563'
typography:
  headline-lg:
    fontFamily: Geist
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Geist
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
    letterSpacing: -0.01em
  headline-sm:
    fontFamily: Geist
    fontSize: 18px
    fontWeight: '600'
    lineHeight: 24px
  body-lg:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  body-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  label-mono:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.02em
  status-pill:
    fontFamily: JetBrains Mono
    fontSize: 11px
    fontWeight: '700'
    lineHeight: 12px
    letterSpacing: 0.04em
  headline-lg-mobile:
    fontFamily: Geist
    fontSize: 28px
    fontWeight: '600'
    lineHeight: 36px
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 4px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 40px
  container-max: 1440px
  component-gap: 12px
---

## Brand & Style
This design system is a precision-engineered enterprise framework designed for clarity, high-stakes monitoring, and administrative control. It moves away from the "hacker" aesthetic of dark modes toward a **Technical Minimalism** that favors high legibility and professional rigor.

The brand personality is **authoritative, transparent, and efficient**. It evokes the feeling of a modern, well-organized mission control center. The visual style is **Corporate Modern** with a focus on:
- **Whitespace as a tool:** Ample breathing room to reduce cognitive load in data-heavy environments.
- **Infrastructure-grade reliability:** A "no-frills" approach where every line and color serves a functional purpose.
- **Professionalism:** A light, airy palette that feels trustworthy and accessible to enterprise stakeholders while maintaining technical depth through monospaced accents.

## Colors
The palette is grounded in a clean, neutral foundation to ensure maximum contrast and readability.

- **Foundational Neutrals:** The base background uses `#FAFAFA`, while primary content surfaces use absolute `#FFFFFF`. This creates a subtle "tiering" effect that separates the canvas from the content containers.
- **Primary Accent:** A deep, muted teal (`#005C61`) is used for primary actions and brand presence, offering a sophisticated alternative to standard blue.
- **Typography:** High-contrast charcoal (`#1A1A1A`) is used for all core text to ensure accessibility and a crisp, modern feel.
- **Functional States:** Status indicators remain vibrant but are tuned for light-mode legibility:
    - **Active:** Emerald green for operational health.
    - **Warning:** Amber for pending or cautioned states.
    - **Critical:** Deep red for revoked or failed infrastructure.

## Typography
The typography strategy distinguishes between "Interface Narrative" and "Technical Data."

- **Interface Narrative (Geist & Inter):** Used for titles, descriptions, and general UI copy. Geist provides a sharp, engineered feel for headings, while Inter ensures comfortable reading for long-form body content.
- **Technical Data (JetBrains Mono):** All system-generated values, code snippets, IDs, and status labels must use the monospace face. This creates a clear visual hierarchy where the user can instantly differentiate between what is a "label" and what is "live data."
- **Contrast:** Headings should always use the primary charcoal color (`#1A1A1A`). Body text may drop to a slightly softer gray (`#374151`) for secondary descriptions.

## Layout & Spacing
The system utilizes a **Fixed-Fluid Hybrid** grid. The main content is capped at 1440px to prevent excessive line lengths on ultra-wide monitors, while smaller viewports utilize a fluid 12-column system.

- **The 4px Rhythm:** All spacing must be a multiple of 4px. Use 16px (4 units) for internal card padding and 24px (6 units) for standard component separation.
- **Data Density:** In management views, vertical spacing in tables and lists can be compressed to 8px (2 units) to maximize visible information.
- **Breakpoints:**
    - **Mobile:** 0 - 767px (4 columns, 16px margins).
    - **Tablet:** 768px - 1023px (8 columns, 24px margins).
    - **Desktop:** 1024px+ (12 columns, 40px margins).

## Elevation & Depth
This system rejects heavy drop shadows in favor of **Low-Contrast Outlines** and **Tonal Tiers**. This ensures the interface feels "infrastructure-grade"—sturdy and flat rather than "app-like" and soft.

- **Surface Tiers:** Background is `#FAFAFA`. Cards and primary containers are `#FFFFFF`. 
- **Borders:** 1px solid borders (`#E5E7EB`) are the primary method of defining depth. When an item is hovered, the border should darken to `#D1D5DB`.
- **Subtle Elevation:** In rare cases where an element must float (e.g., Modals or Context Menus), use a very soft, high-diffusion shadow: `0 10px 15px -3px rgba(0, 0, 0, 0.05)`.
- **Active State Elevation:** Selected navigation items or active tabs should use a 2px "indicator line" in the Primary Teal color rather than a shadow.

## Shapes
The shape language is **Soft (0.25rem)**, leaning into a professional, disciplined aesthetic. 

- **Cards and Inputs:** Use the standard 4px radius. This provides just enough softness to feel modern without losing the "engineered" precision of the system.
- **Interactive Elements:** Buttons follow the same 4px rule to maintain consistency across the form-factor.
- **Status Pills:** Can deviate to `rounded-xl` (0.75rem) or full-pill to distinguish them as static informational elements rather than clickable buttons.

## Components
- **Buttons:** Primary buttons use the Muted Teal background with white text. Secondary buttons use a simple border (`#D1D5DB`) and charcoal text. Ghost buttons are reserved for tertiary actions and use only text with a hover background of `#F3F4F6`.
- **Input Fields:** Use a white background with a `#D1D5DB` border. On focus, the border transitions to Primary Teal with a subtle 2px inset shadow of the same color (no outer glow).
- **Status Badges:** A subtle background tint of the status color (e.g., 10% opacity Green) with a 6px solid dot and JetBrains Mono text in the dark version of the same color.
- **Cards:** Flat white surfaces with a 1px border. Card headers should be styled with a slightly darker background (`#F9FAFB`) and a bottom border to separate them from the content.
- **Data Tables:** Use a "zebra-stripe" or "clean-row" approach. No vertical lines. Header rows use JetBrains Mono, semi-bold, in all-caps for a technical, legible feel.
- **Monospace Labels:** Use for IDs (e.g., `UUID-8842`), IP addresses, and timestamps to ensure characters align vertically for quick scanning.