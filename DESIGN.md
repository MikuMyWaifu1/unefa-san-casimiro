---
name: Institutional Excellence
colors:
  surface: '#f8f9fa'
  surface-dim: '#d9dadb'
  surface-bright: '#f8f9fa'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f4f5'
  surface-container: '#edeeef'
  surface-container-high: '#e7e8e9'
  surface-container-highest: '#e1e3e4'
  on-surface: '#191c1d'
  on-surface-variant: '#43474f'
  inverse-surface: '#2e3132'
  inverse-on-surface: '#f0f1f2'
  outline: '#747780'
  outline-variant: '#c4c6d1'
  surface-tint: '#3f5e94'
  primary: '#001738'
  on-primary: '#ffffff'
  primary-container: '#002b5e'
  on-primary-container: '#7694cd'
  inverse-primary: '#abc7ff'
  secondary: '#005fae'
  on-secondary: '#ffffff'
  secondary-container: '#51a0ff'
  on-secondary-container: '#003666'
  tertiary: '#231500'
  on-tertiary: '#ffffff'
  tertiary-container: '#3e2800'
  on-tertiary-container: '#c48800'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d7e2ff'
  primary-fixed-dim: '#abc7ff'
  on-primary-fixed: '#001b3f'
  on-primary-fixed-variant: '#26467a'
  secondary-fixed: '#d4e3ff'
  secondary-fixed-dim: '#a5c8ff'
  on-secondary-fixed: '#001c3a'
  on-secondary-fixed-variant: '#004785'
  tertiary-fixed: '#ffdead'
  tertiary-fixed-dim: '#ffba3b'
  on-tertiary-fixed: '#281900'
  on-tertiary-fixed-variant: '#604100'
  background: '#f8f9fa'
  on-background: '#191c1d'
  surface-variant: '#e1e3e4'
  surface-white: '#FFFFFF'
  border-subtle: '#E5E7EB'
  text-main: '#111827'
  text-muted: '#4B5563'
typography:
  headline-xl:
    fontFamily: Inter
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Inter
    fontSize: 28px
    fontWeight: '700'
    lineHeight: 36px
  headline-md:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  headline-sm:
    fontFamily: Inter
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
  body-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  label-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.05em
  label-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  container-max: 1280px
  gutter: 1.5rem
  margin-mobile: 1rem
  margin-desktop: 2.5rem
  stack-xs: 0.5rem
  stack-md: 1.5rem
  stack-xl: 4rem
---

## Brand & Style

This design system establishes a formal, authoritative, and highly structured visual language tailored for the **UNEFA - Extensión San Casimiro**. The brand personality is rooted in institutional pride, military discipline, and academic progress. It seeks to evoke feelings of stability, trust, and clarity for a diverse user base including students, faculty, and administrative staff.

The chosen style is **Corporate / Modern**. It prioritizes high legibility and functional efficiency through a rigorous layout engine. By utilizing a "content-first" approach with generous white space and sharp contrasts, the design system ensures that critical academic information is accessible to all users, regardless of their technical proficiency or device.

## Colors

The color palette is strictly aligned with the institutional identity of UNEFA. The **Institutional Navy Blue** serves as the foundation, used for structural elements like headers and navigation to anchor the interface in tradition and authority. 

**Secondary Light Blue** is reserved exclusively for interactive elements—buttons, links, and active states—ensuring a clear cognitive path for user actions. The **Gold/Yellow Accent** is used sparingly for highlights, alerts, and critical calls-to-action to provide high-visibility contrast without overwhelming the professional tone. 

Backgrounds utilize a tiered system of pure white and light gray to create subtle depth and separate content blocks without the need for heavy borders.

## Typography

The design system employs **Inter** for all typographic roles. Inter’s tall x-height and neutral character make it exceptionally legible for data-heavy portals and academic text.

- **Headlines:** Use Bold (700) or SemiBold (600) weights in Institutional Navy Blue to establish a clear hierarchy.
- **Body Text:** Standardized at 16px for optimal readability. Use a slightly lighter gray (#4B5563) for secondary information to reduce visual fatigue.
- **Labels:** Uppercase styling is recommended for `label-md` to denote section headers or metadata, increasing the "institutional" feel.

## Layout & Spacing

This design system uses a **Fluid Grid** model with a maximum container width of 1280px to maintain line-length readability on ultra-wide monitors.

- **Desktop:** 12-column grid with 24px (1.5rem) gutters.
- **Tablet:** 8-column grid with 24px gutters.
- **Mobile:** 4-column grid with 16px (1rem) gutters.

Vertical rhythm is maintained through a base-8 spacing scale. Content sections should be separated by `stack-xl` to ensure the interface feels "clean" and "modern" despite the high density of information typically found in university portals.

## Elevation & Depth

Visual hierarchy is conveyed through **Tonal Layers** and **Low-Contrast Outlines** rather than heavy shadows, maintaining a clean, academic look.

- **Surface Levels:** The main background is `neutral-color-hex`. Interactive cards and containers use `surface-white` to "pop" from the background.
- **Borders:** Use 1px solid `border-subtle` for cards and input fields. This creates structure without adding visual noise.
- **Interactive Depth:** Only use ambient shadows (0px 4px 12px rgba(0,0,0,0.05)) on hovered elements or modal windows to indicate interactivity or focus.

## Shapes

The design system utilizes **Soft** roundedness (0.25rem). This subtle rounding softens the institutional rigidity of the Navy Blue palette, making the software feel modern and accessible while retaining a professional, serious silhouette.

- **Buttons & Inputs:** 0.25rem (Soft).
- **Cards & Modals:** 0.5rem (Large).
- **Avatars:** Circular (Full) to distinguish people from data objects.

## Components

### Buttons
- **Primary:** Solid `secondary_color_hex` with white text. High-contrast and clearly actionable.
- **Secondary:** Ghost style with a `secondary_color_hex` border and text.
- **Alert:** Solid `tertiary_color_hex` with Navy Blue text for maximum attention.

### Cards
Cards should be white with a subtle border. Header sections within cards may use a light gray background to separate title metadata from the body content.

### Input Fields
Inputs use a white background, 1px gray border, and 16px internal padding. Labels should always be visible above the field in `label-sm` style for accessibility.

### Navigation
The Navbar must use `primary_color_hex` with white text. Active links are indicated by a `tertiary_color_hex` bottom border (3px) to provide a clear sense of location within the portal.

### Status Chips
Use chips for "Approved," "Pending," or "Enrolled" statuses. These should use low-saturation versions of semantic colors (Green, Yellow, Blue) with high-contrast text.