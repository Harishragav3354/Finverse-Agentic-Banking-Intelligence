---
name: FINVERSE Core
colors:
  surface: '#141313'
  surface-dim: '#141313'
  surface-bright: '#3a3939'
  surface-container-lowest: '#0e0e0e'
  surface-container-low: '#1c1b1b'
  surface-container: '#201f1f'
  surface-container-high: '#2b2a2a'
  surface-container-highest: '#353434'
  on-surface: '#e5e2e1'
  on-surface-variant: '#c7c6ca'
  inverse-surface: '#e5e2e1'
  inverse-on-surface: '#313030'
  outline: '#919094'
  outline-variant: '#46464a'
  surface-tint: '#c8c6c7'
  primary: '#c8c6c7'
  on-primary: '#313031'
  primary-container: '#0a0a0b'
  on-primary-container: '#7a797a'
  inverse-primary: '#5f5e5f'
  secondary: '#ddfcff'
  on-secondary: '#00363a'
  secondary-container: '#00f1fe'
  on-secondary-container: '#006a70'
  tertiary: '#00e639'
  on-tertiary: '#003907'
  tertiary-container: '#000e01'
  on-tertiary-container: '#008d1f'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#e5e2e3'
  primary-fixed-dim: '#c8c6c7'
  on-primary-fixed: '#1c1b1c'
  on-primary-fixed-variant: '#474647'
  secondary-fixed: '#74f5ff'
  secondary-fixed-dim: '#00dbe7'
  on-secondary-fixed: '#002022'
  on-secondary-fixed-variant: '#004f54'
  tertiary-fixed: '#72ff70'
  tertiary-fixed-dim: '#00e639'
  on-tertiary-fixed: '#002203'
  on-tertiary-fixed-variant: '#00530e'
  background: '#141313'
  on-background: '#e5e2e1'
  surface-variant: '#353434'
typography:
  display-lg:
    fontFamily: Geist
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Geist
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Geist
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  headline-md:
    fontFamily: Geist
    fontSize: 24px
    fontWeight: '500'
    lineHeight: 32px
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
  label-mono:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.05em
  data-numeral:
    fontFamily: Geist
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 24px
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
  margin-desktop: 40px
  margin-mobile: 16px
  container-max: 1440px
---

## Brand & Style
The design system embodies a high-fidelity, agentic environment where precision meets foresight. The brand personality is **Visionary** and **Reliable**, leaning into a sophisticated "Dark Mode" aesthetic that prioritizes data density without compromising clarity.

The visual style is a fusion of **Apple-level minimalism** and **Futuristic Glassmorphism**. It utilizes deep obsidian voids and semi-transparent layers to create a sense of infinite depth. High-performance interactions should feel "weightless" yet grounded in enterprise-grade stability, mirroring the software aesthetics of aerospace and high-end electric vehicles. The emotional response is one of total control, intelligence, and premium exclusivity.

## Colors
The palette is rooted in **Deep Obsidian (#0A0A0B)** to minimize visual fatigue and maximize the pop of data-driven accents. 

- **Primary & Surfaces:** Deep Obsidian serves as the base. Glassmorphic surfaces use a semi-transparent version of this base with high-intensity backdrop blurs (20px-40px).
- **Agentic Accents:** **Electric Cyan** is the primary driver for AI activity, focus states, and primary actions. **Matrix Green** is reserved strictly for positive growth, "active" system states, and successful AI executions.
- **Risk & Alert:** **Amber Glow** is used for warnings and market volatility, while **Crimson Alert** is used for critical failures or high-risk financial exposure.
- **Contrast:** Maintain a minimum 7:1 contrast ratio for all primary data points against the obsidian background to ensure "Bloomberg-level" legibility.

## Typography
The typography strategy prioritizes systematic clarity and technical precision. 

- **Geist** is used for headlines and display-level data to provide a sharp, modern, and slightly technical feel.
- **Inter** handles all body copy and prose, ensuring high legibility across dense financial reports.
- **JetBrains Mono** is utilized for metadata, timestamps, and ticker symbols to reinforce the platform's analytical, "agentic" nature. 
- **Tabular Numerals:** All financial figures must use tabular lining to ensure numbers align vertically in data tables and dashboards.

## Layout & Spacing
This design system utilizes a **12-column fluid grid** for desktop and a **4-column grid** for mobile. The spacing rhythm is based on a **4px baseline**, with standard increments (8px, 16px, 24px, 32px, 48px, 64px) used to define hierarchy.

- **Data Density:** In analytical views, use "Compact" spacing (8px gutters). In executive summaries, use "Comfortable" spacing (24px gutters) to allow the "Glass-Obsidian" surfaces to breathe.
- **Safe Areas:** Maintain a 40px outer margin on desktop to create a "letterboxed" premium feel, reminiscent of high-end cinematic interfaces.

## Elevation & Depth
Depth is created through **Tonal Layering** and **Backdrop Blurs** rather than traditional drop shadows.

1.  **Floor:** The Obsidian base (#0A0A0B).
2.  **Level 1 (Cards):** Glassmorphism with `background: rgba(255, 255, 255, 0.03)` and `backdrop-filter: blur(20px)`.
3.  **Level 2 (Modals/Popovers):** Higher opacity glass with a subtle 1px inner border of `rgba(255, 255, 255, 0.1)` to simulate a light-catching edge.
4.  **Glowing State:** Active AI insights or focused elements use a "Glow" effect—a soft, Electric Cyan outer neon blur (`box-shadow: 0 0 15px rgba(0, 242, 255, 0.3)`).

## Shapes
The shape language is **Soft** but precise. Elements utilize a consistent **4px to 8px radius** to maintain a professional, architectural feel. Avoid fully rounded pill shapes for buttons to keep the aesthetic "enterprise-grade"; instead, use subtle rounding that suggests high-precision machining. Large container cards may use a slightly larger 12px radius to soften the high-contrast visuals.

## Components
- **Dynamic Cards:** Use a 1px stroke of `rgba(255, 255, 255, 0.08)`. When AI is processing data within a card, the border should animate with a subtle Electric Cyan "pulse."
- **AI Insight Banners:** Distinctive horizontal modules with a Matrix Green left-accent bar and a very faint green gradient wash (2% opacity).
- **Buttons:** 
    - *Primary:* Electric Cyan background with Obsidian text. 
    - *Ghost:* 1px Cyan border with transparent background.
- **Data Visualizations:** Charts should use "Glow Lines"—thin, vibrant paths with a soft outer glow. Avoid solid fills; use 10% opacity gradients beneath line graphs.
- **Inputs:** Darker than the card surface (#050505) with a 1px focus ring of Electric Cyan. Use JetBrains Mono for input text to signify data entry precision.
- **Complex Graphs:** Radar charts and flow graphs must be interactive, utilizing backdrop-blur on hover tooltips to maintain the "depth" narrative.