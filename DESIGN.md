---
name: Safarnama Design System
colors:
  surface: '#fff8f2'
  surface-dim: '#e0d9d0'
  surface-bright: '#fff8f2'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#faf2e9'
  surface-container: '#f5ede4'
  surface-container-high: '#efe7de'
  surface-container-highest: '#e9e1d8'
  on-surface: '#1e1b16'
  on-surface-variant: '#574239'
  inverse-surface: '#34302a'
  inverse-on-surface: '#f8efe6'
  outline: '#8b7268'
  outline-variant: '#dec0b4'
  surface-tint: '#a23f00'
  primary: '#9e3d00'
  on-primary: '#ffffff'
  primary-container: '#c05419'
  on-primary-container: '#fffbff'
  inverse-primary: '#ffb595'
  secondary: '#605e58'
  on-secondary: '#ffffff'
  secondary-container: '#e7e2da'
  on-secondary-container: '#67645e'
  tertiary: '#5d5c5b'
  on-tertiary: '#ffffff'
  tertiary-container: '#757474'
  on-tertiary-container: '#f7feff'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdbcd'
  primary-fixed-dim: '#ffb595'
  on-primary-fixed: '#360f00'
  on-primary-fixed-variant: '#7c2e00'
  secondary-fixed: '#e7e2da'
  secondary-fixed-dim: '#cac6bf'
  on-secondary-fixed: '#1d1c17'
  on-secondary-fixed-variant: '#494741'
  tertiary-fixed: '#e5e2e1'
  tertiary-fixed-dim: '#c8c6c5'
  on-tertiary-fixed: '#1c1b1b'
  on-tertiary-fixed-variant: '#474746'
  background: '#fff8f2'
  on-background: '#1e1b16'
  surface-variant: '#e9e1d8'
typography:
  display-lg:
    fontFamily: Archivo Narrow
    fontSize: 80px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  display-md:
    fontFamily: Archivo Narrow
    fontSize: 56px
    fontWeight: '700'
    lineHeight: '1.1'
  headline-lg:
    fontFamily: Archivo Narrow
    fontSize: 40px
    fontWeight: '600'
    lineHeight: '1.2'
  headline-lg-mobile:
    fontFamily: Archivo Narrow
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Archivo Narrow
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Sora
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Sora
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-lg:
    fontFamily: Sora
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1.0'
    letterSpacing: 0.05em
  label-md:
    fontFamily: Sora
    fontSize: 12px
    fontWeight: '500'
    lineHeight: '1.0'
rounded:
  sm: 0.5rem
  DEFAULT: 1rem
  md: 1.5rem
  lg: 2rem
  xl: 3rem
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
The design system for this GenAI travel platform is rooted in a **Modern Editorial** aesthetic, blending the nostalgia of a physical travelogue with the precision of generative technology. It evokes a sense of confidence, curiosity, and literary depth.

The interface prioritizes storytelling through a "High-Contrast & Bold" approach. Large-scale imagery and assertive typography create an immersive experience that feels more like a curated magazine than a utilitarian tool. The primary mode is light and airy, utilizing a warm cream base to feel approachable and organic. A specialized "Dark Mode" is reserved exclusively for long-form storytelling ("Read the Safarnama"), shifting the environment into an intimate, focused reading space.

## Colors
The palette is anchored by a warm cream background that removes the clinical coldness of pure white. The primary accent, a rich terracotta, provides a high-energy contrast used for calls to action and key brand moments.

**Functional Categories:**
Specific interest categories utilize a "Color-Blocked" system to aid cognitive mapping:
- **Heritage:** Sage Green (#A3B18A)
- **Food:** Mustard Yellow (#E9C46A)
- **Hidden Gems:** Dusty Blue (#9EB3C2)
- **Events:** Soft Lavender (#B8AED2)
- **Nature:** Muted Teal (#84A59D)

**The Storytelling Mode:**
When transitioning to 'Read the Safarnama' content, the UI flips to a dark theme using a deep charcoal (#1A1A1A) background with cream text to minimize eye strain and enhance the evocative atmosphere of the narrative.

## Typography
The typographic hierarchy relies on the tension between the industrial, condensed nature of **Archivo Narrow** and the open, friendly geometry of **Sora**.

- **Display & Headlines:** Use Archivo Narrow in bold weights. For larger display sizes, use tight tracking (-0.02em) to mimic editorial mastheads.
- **Body Text:** Sora is utilized for all long-form and UI text to ensure maximum readability and a modern, high-tech feel that balances the traditional editorial style.
- **Labels:** Use Sora in uppercase with slight letter spacing for categories and small navigational elements.

## Layout & Spacing
This design system uses a **Fluid Grid** with generous white space to reinforce the editorial feel. 

- **Grid:** A 12-column grid on desktop, transitioning to 4 columns on mobile. 
- **Rhythm:** A base-8 unit system governs all spacing.
- **Composition:** Elements are often intentionally offset or use "broken grid" techniques where images bleed off the side of the container to create a dynamic, travelogue-like flow. 
- **Sectioning:** Large vertical gaps (120px+) are used between major content sections to allow the design to breathe and prevent the information-heavy GenAI data from feeling overwhelming.

## Elevation & Depth
The system avoids heavy drop shadows in favor of **Tonal Layers** and **Bold Outlines**.

- **Surfaces:** Depth is created by placing cards on the cream background using either subtle 1px borders (#1A1A1A at 10% opacity) or distinct color-blocking.
- **Interactivity:** Elements "lift" slightly on hover using a soft, tinted ambient shadow (Terracotta tint) rather than a neutral grey shadow.
- **Glassmorphism:** Reserved specifically for navigation bars and floating action menus, using a high-intensity backdrop blur (20px) to maintain legibility over vibrant travel photography.

## Shapes
The shape language is a mix of extreme "Pill" shapes for interactive elements and large, "Soft-Square" containers for content.

- **Primary Containers:** Large cards (e.g., travel destination cards) use a `2xl` (1.5rem) or `3xl` (2rem) corner radius.
- **Controls:** Buttons, input fields, and category tags are strictly pill-shaped (fully rounded ends) to create a friendly, modern contrast against the condensed, sharp typography.
- **Media:** Images should mirror the card radius unless they are full-bleed.

## Components

### Buttons
- **Primary:** Pill-shaped, Terracotta (#D9662B) background with cream text. No border.
- **Secondary:** Pill-shaped, transparent background with a 1.5px charcoal border.
- **Tertiary:** Text-only with an underline that expands on hover.

### Cards
- **Destination Cards:** Large-format with a 2rem corner radius. These use "Color-Blocking" at the bottom or as a background tint based on the interest category. 
- **Editorial Cards:** Used in the storytelling mode; these feature high-contrast images and overlap the edge of the text container.

### Chips & Tags
- **Category Chips:** Pill-shaped with a solid background using the Category Colors. Text is always dark charcoal for contrast.

### Input Fields
- **Search:** Large, pill-shaped fields with a subtle cream-to-white gradient and an inset shadow to give a "carved" tactile feel.

### Lists
- **Itinerary Lists:** Use thick, vertical category-colored bars on the left of each list item instead of standard bullets to provide clear visual anchoring.
