---
name: Solis Advisory
colors:
  surface: '#0c1324'
  surface-dim: '#0c1324'
  surface-bright: '#32394c'
  surface-container-lowest: '#070e1f'
  surface-container-low: '#141b2d'
  surface-container: '#181f31'
  surface-container-high: '#232a3c'
  surface-container-highest: '#2d3448'
  on-surface: '#dbe2fb'
  on-surface-variant: '#c6c6cc'
  inverse-surface: '#dbe2fb'
  inverse-on-surface: '#293043'
  outline: '#909096'
  outline-variant: '#46464c'
  surface-tint: '#c2c6da'
  primary: '#c2c6da'
  on-primary: '#2b303f'
  primary-container: '#0a0f1d'
  on-primary-container: '#777b8d'
  inverse-primary: '#595e6f'
  secondary: '#e9c349'
  on-secondary: '#3c2f00'
  secondary-container: '#af8d11'
  on-secondary-container: '#342800'
  tertiary: '#e9c176'
  on-tertiary: '#412d00'
  tertiary-container: '#170e00'
  on-tertiary-container: '#987734'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#dee2f6'
  primary-fixed-dim: '#c2c6da'
  on-primary-fixed: '#161b2a'
  on-primary-fixed-variant: '#424657'
  secondary-fixed: '#ffe088'
  secondary-fixed-dim: '#e9c349'
  on-secondary-fixed: '#241a00'
  on-secondary-fixed-variant: '#574500'
  tertiary-fixed: '#ffdea5'
  tertiary-fixed-dim: '#e9c176'
  on-tertiary-fixed: '#261900'
  on-tertiary-fixed-variant: '#5d4201'
  background: '#0c1324'
  on-background: '#dbe2fb'
  surface-variant: '#2d3448'
typography:
  display-lg:
    fontFamily: Playfair Display
    fontSize: 64px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 40px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.3'
  title-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1.5'
    letterSpacing: 0.1em
  body-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.7'
  body-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-caps:
    fontFamily: Plus Jakarta Sans
    fontSize: 12px
    fontWeight: '500'
    lineHeight: '1.0'
    letterSpacing: 0.15em
spacing:
  unit: 8px
  gutter: 24px
  margin-desktop: 80px
  margin-mobile: 20px
  grid-cols-desktop: '12'
  grid-cols-mobile: '4'
---

## Brand & Style
The design system embodies the intersection of architectural precision and high-end editorial luxury. It is tailored for an elite audience of real estate investors and legal entities, requiring a visual language that conveys authority, legacy, and meticulous attention to detail.

The aesthetic follows a **Luxury Minimalist** direction with **Architectural** influences. It rejects common "app-like" trends—such as heavy shadows and soft rounded corners—in favor of a structured, grid-based layout that mirrors technical blueprints and premium physical journals. The UI uses sharp lines, generous negative space, and disciplined typography to create a sense of expansive, quiet confidence.

## Colors
The palette is rooted in a deep, nocturnal foundation to establish immediate prestige.

- **Surface & Background:** The primary canvas is a Deep Midnight Navy (#0A0F1D). This provides a high-contrast base for typography and gold accents.
- **Accents:** Warm Sand and Champagne Gold are used sparingly for emphasis, interaction states, and fine architectural lines.
- **Containers:** Muted Stone Gray (#141B2D) is used for secondary surfaces and cards to create depth without relying on shadows.
- **Typography:** Pure White is reserved for primary headlines, while a desaturated secondary white is used for body text to reduce eye strain and maintain the editorial feel.

## Typography
The typographic hierarchy creates a dialogue between tradition and modernity.

- **Headlines:** Playfair Display provides a sophisticated, editorial character. Use tight letter-spacing for large display sizes to emphasize the high-contrast strokes of the serif.
- **Body & Technical Data:** Plus Jakarta Sans is used for its geometric clarity and legibility. 
- **Metadata & Labels:** Use the `label-caps` style for coordinates, architectural data, and category tags. The increased letter spacing is essential to maintain the "blueprint" aesthetic.

## Layout & Spacing
This design system utilizes a **Rigid Geometric Grid**. 

- **The Blueprint Overlay:** Every layout should feel like it is placed on a master plan. Use 1px vertical and horizontal lines (at 20% opacity of the Gold accent) to define major sections. 
- **Rhythm:** All spacing is derived from a strict 8px base unit. 
- **Alignment:** Content is strictly aligned to the grid. Avoid centering elements; favor asymmetrical, left-aligned compositions that leave intentional "voids" or white space to suggest luxury.
- **Breakpoints:** On desktop, use a 12-column grid with wide margins. On mobile, transition to a 4-column grid with reduced margins, but maintain the 1px line separators between sections.

## Elevation & Depth
Depth is achieved through **Tonal Layering** and **Architectural Outlines** rather than physical light simulation.

- **No Shadows:** Drop shadows are strictly prohibited. 
- **Z-Axis:** Layers are defined by the transition from the primary background (#0A0F1D) to the Stone Gray (#141B2D) container.
- **Borders:** Use fine 1px lines in either the muted gold accent or a subtle white-alpha (10%) to delineate sections. 
- **Overlays:** Technical details like geographic coordinates or serial numbers should be placed in the corners of containers, mimicking the annotations on an architectural draft.

## Shapes
The shape language is entirely **Sharp and Euclidean**. 

- **Zero Radius:** All buttons, cards, and input fields must have a 0px corner radius. This reinforces the architectural and professional nature of the consulting firm.
- **Aspect Ratios:** Favor cinematic or formal aspect ratios for imagery (e.g., 16:9 or 3:2) to maintain the editorial journal feel.

## Components
- **Buttons:** Primary buttons are solid Sand (#D4AF37) with black text. Secondary buttons are "Ghost" style: 1px gold border, sharp corners, and white text. No hover lifts; use a subtle background-color shift on interaction.
- **Cards:** Cards are Stone Gray (#141B2D) with a 1px border. They should lack any rounding or shadows. Header areas within cards should be separated by a fine 1px horizontal line.
- **Input Fields:** Bottom-border only or full 1px border. Floating labels should use the `label-caps` typography style.
- **Architectural Markers:** Small '+' icons or coordinate strings (e.g., "LAT 40.7128 / LON 74.0060") should be used as decorative anchors in the corners of sections to reinforce the real estate/location focus.
- **Lists:** Separated by 1px horizontal rules spanning the full width of the container. Use the Gold accent for bullet points or numbering to add a touch of luxury.