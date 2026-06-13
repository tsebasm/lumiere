---
name: Ethereal Dental
colors:
  surface: '#fbf9f5'
  surface-dim: '#dbdad6'
  surface-bright: '#fbf9f5'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f5f3ef'
  surface-container: '#efeeea'
  surface-container-high: '#eae8e4'
  surface-container-highest: '#e4e2de'
  on-surface: '#1b1c1a'
  on-surface-variant: '#4d4540'
  inverse-surface: '#30312e'
  inverse-on-surface: '#f2f0ed'
  outline: '#7e756f'
  outline-variant: '#cfc4bd'
  surface-tint: '#635d5a'
  primary: '#181512'
  on-primary: '#ffffff'
  primary-container: '#2d2926'
  on-primary-container: '#96908b'
  inverse-primary: '#cdc5c0'
  secondary: '#775a19'
  on-secondary: '#ffffff'
  secondary-container: '#fed488'
  on-secondary-container: '#785a1a'
  tertiary: '#171510'
  on-tertiary: '#ffffff'
  tertiary-container: '#2c2923'
  on-tertiary-container: '#959088'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#e9e1dc'
  primary-fixed-dim: '#cdc5c0'
  on-primary-fixed: '#1e1b18'
  on-primary-fixed-variant: '#4b4642'
  secondary-fixed: '#ffdea5'
  secondary-fixed-dim: '#e9c176'
  on-secondary-fixed: '#261900'
  on-secondary-fixed-variant: '#5d4201'
  tertiary-fixed: '#e8e1d9'
  tertiary-fixed-dim: '#ccc6bd'
  on-tertiary-fixed: '#1e1b16'
  on-tertiary-fixed-variant: '#4a4640'
  background: '#fbf9f5'
  on-background: '#1b1c1a'
  surface-variant: '#e4e2de'
  dental-teal: '#1A4D4E'
  muted-text: '#71717A'
typography:
  display-lg:
    fontFamily: EB Garamond
    fontSize: 64px
    fontWeight: '500'
    lineHeight: 72px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: EB Garamond
    fontSize: 40px
    fontWeight: '500'
    lineHeight: 48px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: EB Garamond
    fontSize: 32px
    fontWeight: '400'
    lineHeight: 40px
  headline-sm:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
    letterSpacing: -0.01em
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
  label-caps:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '700'
    lineHeight: 16px
    letterSpacing: 0.1em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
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

The design system is engineered for a premium dental clinic that balances clinical excellence with a boutique, hospitality-driven experience. The target audience seeks high-end aesthetic and restorative care, valuing discretion, hygiene, and modern technology.

The design style is **Corporate Modern with a Minimalist lean**. It prioritizes heavy white space and a structured grid to evoke a sense of clinical sterility, softened by elegant serif accents and organic shapes to maintain a welcoming, human-centric feel. The emotional response should be one of immediate calm, professional trust, and a "spa-like" dental journey.

## Colors

The palette is rooted in high-contrast neutrals and sophisticated metallics. 

- **Primary:** A deep, near-black charcoal used for high-impact typography and primary brand elements, ensuring a grounded, authoritative presence.
- **Secondary (Accent):** A refined gold used sparingly for Call to Actions (CTAs) and premium highlights, signaling excellence and aesthetic focus.
- **Tertiary & Neutral:** Warm off-whites and soft bone tones replace harsh pure whites to create a more inviting, premium atmosphere that feels "clean" without being "cold."
- **Functional Accent:** A deep teal is introduced for subtle trust-building elements (icons, small labels) to lean into traditional medical cues while maintaining the high-fashion aesthetic.

## Typography

This design system utilizes a high-contrast pairing between a classic serif and a utilitarian sans-serif.

- **Headline Serif (EB Garamond):** Used for large displays and editorial storytelling. It provides the "premium" and "established" feel required for high-end dentistry.
- **Body Sans-Serif (Inter):** Chosen for its exceptional legibility and modern, clinical precision. Used for all functional text, navigation, and labels.
- **Visual Hierarchy:** Large display headers should utilize tighter letter-spacing and lighter weights. Labels and captions should be tracked out for improved scannability in dense functional areas.

## Layout & Spacing

The layout follows a **Fixed Grid** approach for desktop to maintain a highly controlled, editorial composition, while transitioning to a fluid, single-column model for mobile.

- **Grid System:** A 12-column grid on desktop with generous gutters (24px) to ensure no element feels crowded.
- **Hero Construction:** A two-column split: left for compelling serif typography and CTAs, right for high-quality lifestyle or clinical photography.
- **Vertical Rhythm:** A base-8 spacing system is strictly enforced. Section gaps are intentionally large (120px+) to emphasize a premium, unhurried user experience.
- **Mobile First:** On mobile devices, margins shrink to 20px, and grid items stack vertically. Touch targets are prioritized with a minimum height of 48px.

## Elevation & Depth

To maintain a clean and modern aesthetic, depth is achieved through **Tonal Layers** and **Soft Ambient Shadows** rather than heavy borders.

- **Surface Levels:** The base level is the neutral off-white. Secondary surfaces (like cards) use the tertiary beige or pure white to subtly lift off the page.
- **Shadows:** Use extremely diffused shadows (Blur: 30px+, Opacity: 4-6%) with a slight tint of the primary charcoal color. This creates a "soft lift" effect that feels airy and light.
- **Glassmorphism:** Navigation bars should utilize a backdrop blur (20px) with a semi-transparent off-white fill to maintain context of the underlying content while scrolling.

## Shapes

The shape language is characterized by **Generous Roundedness**, leaning into the "2xl" (1.5rem / 24px) request for primary containers and images.

- **Primary Radius:** Large containers, cards, and hero images should use a 24px (1.5rem) radius to soften the clinical feel.
- **Interactive Elements:** Buttons and input fields use a slightly smaller radius (12px to 16px) to maintain structural integrity while remaining friendly.
- **Iconography:** Use "Linear" style icons with rounded caps and a 1.5pt stroke weight to match the Inter typeface's geometry.

## Components

- **Buttons:**
    - *Primary:* Solid Gold (#C5A059) with white or deep charcoal text. High-contrast, 16px padding (top/bottom), 32px (left/right).
    - *Secondary:* Ghost style with a Primary Charcoal border (1px) and subtle hover fill.
- **Cards:** Elevated with soft shadows and 24px internal padding. Used for "Services" and "Testimonials." Images within cards must inherit the top-roundedness of the container.
- **Input Fields:** Soft beige backgrounds with a subtle 1px border that darkens on focus. Use Inter Medium for labels.
- **Chips:** Small, pill-shaped tags used for dental categories (e.g., "Aesthetics," "Surgery"). Use the deep teal or muted gray for the text color on a light tertiary background.
- **Lists:** Service lists should use gold-colored checkmarks or custom bullet points to reinforce the premium brand color throughout informative text blocks.