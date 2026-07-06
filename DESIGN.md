---
name: Warm Sophistication
colors:
  surface: '#fcf9f8'
  surface-dim: '#dcd9d9'
  surface-bright: '#fcf9f8'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f6f3f2'
  surface-container: '#f0eded'
  surface-container-high: '#eae7e7'
  surface-container-highest: '#e5e2e1'
  on-surface: '#1c1b1b'
  on-surface-variant: '#53433d'
  inverse-surface: '#313030'
  inverse-on-surface: '#f3f0ef'
  outline: '#86736c'
  outline-variant: '#d9c2ba'
  surface-tint: '#904c31'
  primary: '#86452a'
  on-primary: '#ffffff'
  primary-container: '#a45c40'
  on-primary-container: '#fff1ec'
  inverse-primary: '#ffb59a'
  secondary: '#685c53'
  on-secondary: '#ffffff'
  secondary-container: '#f0e0d3'
  on-secondary-container: '#6e6259'
  tertiary: '#505b29'
  on-tertiary: '#ffffff'
  tertiary-container: '#68743f'
  on-tertiary-container: '#ecfab8'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdbce'
  primary-fixed-dim: '#ffb59a'
  on-primary-fixed: '#380d00'
  on-primary-fixed-variant: '#72351c'
  secondary-fixed: '#f0e0d3'
  secondary-fixed-dim: '#d3c4b8'
  on-secondary-fixed: '#221a13'
  on-secondary-fixed-variant: '#4f453c'
  tertiary-fixed: '#dbe9a9'
  tertiary-fixed-dim: '#bfcd8f'
  on-tertiary-fixed: '#171e00'
  on-tertiary-fixed-variant: '#404b1b'
  background: '#fcf9f8'
  on-background: '#1c1b1b'
  surface-variant: '#e5e2e1'
typography:
  display-lg:
    fontFamily: Playfair Display
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.3'
  headline-sm:
    fontFamily: Playfair Display
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.5'
  label-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1'
    letterSpacing: 0.05em
  label-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '500'
    lineHeight: '1'
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 8px
  container-max: 1280px
  gutter: 24px
  margin-desktop: 64px
  margin-mobile: 20px
  section-gap: 120px
---

## Brand & Style

This design system is built to evoke the sensation of a curated, high-end showroom that feels lived-in and approachable. The brand personality balances Argentinian warmth with international sophistication, targeting a discerning audience looking for both comfort and status.

The visual direction utilizes a **Modern Minimalist** foundation infused with **Tactile/Skeuomorphic** nuances. It avoids the coldness of traditional tech minimalism by employing soft shadows, organic textures, and a "physical" depth that mirrors the quality of the furniture itself. The emotional goal is to move the user from "browsing a catalog" to "visualizing a home."

## Colors

The palette is rooted in the natural landscapes of Argentina—terracotta clays and sandy neutrals. 

- **Primary (Terracotta):** Used for key calls-to-action and brand moments. It provides a warm, earth-bound energy.
- **Secondary (Sand/Cream):** The core background and container color. It is softer than pure white, reducing eye strain and feeling more premium.
- **Tertiary (Olive/Clay):** Used sparingly for accent labels or subtle environmental cues.
- **Neutral (Charcoal):** Provides high-contrast legibility for typography and icon paths, ensuring the professional edge remains sharp.

## Typography

The typographic hierarchy relies on the contrast between the editorial elegance of **Playfair Display** and the functional clarity of **Inter**. 

Headlines should use Playfair Display to establish a literary, high-fashion tone. Large display titles use tight letter spacing for a modern look. Body copy is set in Inter with generous line-height to ensure readability during long browsing sessions. Labels and secondary navigation items utilize Inter in uppercase with slight tracking (letter-spacing) to signify a functional, UI-driven role distinct from narrative content.

## Layout & Spacing

The layout philosophy follows a **Fixed-Fluid Hybrid** model. While the content is constrained to a 1280px max-width on desktop to maintain an editorial feel, the internal grid utilizes wide gutters (24px) to allow product photography to "breathe."

- **Whitespace:** Emphasize large vertical gaps between sections (120px+) to prevent the premium products from feeling crowded.
- **Photography:** Product images should often break the grid or use asymmetrical alignments to mimic a boutique interior design magazine.
- **Mobile:** Transition to a single-column layout with 20px side margins, prioritizing large-scale imagery that spans the full width of the viewport where possible.

## Elevation & Depth

To achieve a "warm and modern" feel, depth is created through **Ambient Shadows** and **Tonal Layering** rather than harsh borders.

1.  **Surfaces:** Use the secondary "Sand" color to create subtle containers against the "Off-white" background.
2.  **Shadows:** Shadows should be extremely soft, using a hint of the primary terracotta color in the shadow's tint (e.g., `rgba(164, 92, 64, 0.08)`) to maintain warmth.
3.  **Active States:** When a user interacts with a product card, the elevation should increase slightly with a subtle scale transform (1.02x) and a more pronounced, diffused shadow to simulate the object being "lifted" toward the viewer.

## Shapes

The design system uses **Soft (Level 1)** roundedness. While sharp corners feel too aggressive and pill-shaped corners feel too "techy" or playful, a 0.25rem (4px) to 0.75rem (12px) radius provides a human touch that aligns with the craftsmanship of furniture. 

Product cards and primary buttons should use the standard 4px radius, while larger hero sections or decorative background containers can utilize the 12px (rounded-xl) radius to soften the overall composition.

## Components

### Buttons
- **Primary:** Solid terracotta background, white text. No border. High-padding (16px 32px) to feel substantial.
- **Secondary (WhatsApp):** Charcoal background with a subtle green accent icon. This is the "Inquiry" button and should feel authoritative and reliable.
- **Ghost:** Thin 1px charcoal border with Playfair Display text for "View Collection" actions.

### Cards
Product cards are minimal. The image is the hero, with a 4px corner radius. The price and title are set in Inter, with the price slightly bolder to aid conversion. Information is left-aligned to mirror editorial standards.

### Input Fields
Soft cream background (`#F2EBE5`) with a 1px border that darkens on focus. Labels are always visible and set in `label-sm` above the field.

### Chips & Tags
Used for "New In" or "Natural Wood" categories. These use the Tertiary color with low opacity backgrounds and dark text to remain subtle.

### WhatsApp Inquiry Float
A persistent, branded float in the bottom right corner. It uses a "Soft" rounded square shape (not a circle) to distinguish it from generic chat widgets and align with the design system's structural language.