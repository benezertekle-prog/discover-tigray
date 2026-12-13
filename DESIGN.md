---
name: Discover Tigray
description: An editorial field guide to Tigray's destinations, heritage, food, and traditions.
colors:
  forest: "#183d32"
  forest-hover: "#285b49"
  heritage-gold: "#c69c45"
  heritage-gold-readable: "#8b641e"
  heritage-gold-hover: "#76551e"
  warm-paper: "#f8f6f0"
  white: "#ffffff"
  charcoal: "#333333"
typography:
  body:
    fontFamily: "Arial, sans-serif"
    fontSize: "1.0625rem"
    fontWeight: 400
    lineHeight: 1.65
  display:
    fontFamily: "Georgia, Times New Roman, serif"
    fontSize: "clamp(2rem, 5vw, 3.5rem)"
    fontWeight: 700
    lineHeight: 1.08
    letterSpacing: "-0.02em"
  heading:
    fontFamily: "Georgia, Times New Roman, serif"
    fontSize: "clamp(1.875rem, 3.3vw, 2.5rem)"
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: "-0.02em"
  label:
    fontFamily: "Arial, sans-serif"
    fontSize: "0.9375rem"
    fontWeight: 600
    lineHeight: 1.4
rounded:
  sm: "0.375rem"
  md: "0.75rem"
spacing:
  section: "clamp(3rem, 6vw, 5rem)"
  page-gutter: "clamp(1.25rem, 5.5vw, 5rem)"
  card-gap: "1.5rem"
components:
  button-primary:
    backgroundColor: "{colors.heritage-gold-readable}"
    textColor: "{colors.white}"
    rounded: "{rounded.sm}"
    padding: "0.75rem 1.5rem"
  button-primary-hover:
    backgroundColor: "{colors.heritage-gold-hover}"
  skip-link:
    backgroundColor: "{colors.forest}"
    textColor: "{colors.white}"
    rounded: "{rounded.md}"
    padding: "0.875rem 1rem"
---

# Design System: Discover Tigray

## Overview
**Creative North Star: "Tigray Field Guide"**

The shared system frames the existing tourism content as an editorial field guide. Georgia headlines bring a bookish, geographic character; Arial remains in the body and navigation for familiar reading. Forest green anchors the frame, warm paper carries the page, and heritage gold marks navigation and actions.

The shared typography, spacing, surfaces, and interaction states carry across all five pages. Each page has its own editorial composition: a scenic home hero, an image-led destinations feature, alternating culture stories, a featured Tihlo section, and a text-first travel guide.

**Key Characteristics:**
- Georgia headlines create an editorial field-guide voice; Arial keeps long copy and navigation familiar.
- Forest green anchors navigation, headings, and the footer; warm paper grounds the reading surface.
- Heritage gold remains the identity accent, with darker accessible gold shades for text and button surfaces.
- Shared spacing and content widths make five pages feel related without changing their individual layouts.

## Colors
The palette keeps forest green and heritage gold recognizable while using dark gold for interactive text that needs stronger contrast.

### Primary
- **Highland Forest** (#183d32): Header, footer, section headings, focus ring on light surfaces, and secondary actions.
- **Forest Hover** (#285b49): Hover state for forest-green actions.

### Secondary
- **Heritage Gold** (#c69c45): Navigation hover/current state and small identity accents on forest green.
- **Readable Heritage Gold** (#8b641e): Hero button surface and destination links on white.
- **Deep Heritage Gold** (#76551e): Hero button hover surface.

### Neutral
- **Warm Paper** (#f8f6f0): Page background.
- **White** (#ffffff): Introduction panels and destination cards; header and footer text.
- **Charcoal** (#333333): Body text.

### Named Rules
**The Forest and Gold Rule.** Keep forest green structural and gold as the interactive accent. Use the readable dark-gold tokens where gold carries text or a button background.

## Typography
**Display / Body / Label Fonts:** Georgia with a Times New Roman serif fallback for major headings; Arial with a sans-serif fallback for body text, navigation, and labels. The contrast in voice makes page hierarchy visible while keeping paragraphs easy to read.

### Hierarchy
- **Display** (bold, `clamp(2rem, 5vw, 3.5rem)`, 1.08 line-height, -0.02em tracking): Home hero heading.
- **Heading** (bold, `clamp(1.875rem, 3.3vw, 2.5rem)`, 1.15 line-height): Section and introduction headings.
- **Wordmark / Card Title** (bold, 1.625rem / 1.375rem): Site name and destination card titles.
- **Body** (400, 1.0625rem, 1.65 line-height): Page copy; cards use 1rem and hero copy uses 1.125rem.
- **Label** (600, 0.9375rem, 1.4 line-height): Navigation links and compact supporting text.

## Layout
The site uses a full-width shared header and footer. Shared content is capped at 78rem and reading copy at 54rem. The homepage pairs a left-aligned scenic Aksum hero with an editorial introduction and an asymmetric destination layout: Gheralta leads, Aksum is an open text feature, and Debre Damo has a compact image feature.

The Destinations page uses a large Aksum image-and-text feature, followed by Gheralta and Debre Damo as supporting image-and-copy sections. The History & Culture page alternates image and text placement across the Aksum, Rock-Hewn Churches, and Religious Heritage sections, then closes with a forest-green Cultural Identity section. The Food & Traditions page gives Tihlo a large split feature, presents Himbasha and the Coffee Ceremony as supporting editorial features, and ends with a forest-green Traditions and Hospitality section. The Travel Guide is text-first: its travel tips use separated advice rows, followed by a distinct responsible-visiting section and a forest-green What Makes Tigray Special close.

Section spacing uses `clamp(3rem, 6vw, 5rem)` and page gutters use `clamp(1.25rem, 5.5vw, 5rem)`. At 900px the shared header stacks and page-specific grids adjust their proportions; at 600px content layouts stack and navigation wraps inside a bounded centered region. At 380px navigation gaps and labels reduce slightly to keep all links visible.

## Elevation & Depth
Depth stays restrained. The homepage's large and compact destination features use a soft forest-tinted shadow (`0 8px 24px rgba(24, 61, 50, 0.1)`). Other page sections rely on whitespace, image scale, and color surfaces rather than repeated card shadows.

**Shadow Vocabulary:**
- `0 8px 24px rgba(24, 61, 50, 0.1)` — homepage destination features.

**The Light Lift Rule.** Keep the homepage feature shadow soft and singular; avoid adding decorative elevation to the editorial sections on other pages.

## Shapes
Buttons and the focused skip link use gently rounded corners (6px); image-led feature panels use a 12px radius and clip their image edges. The visual system relies on clean surfaces and photographic crops rather than decorative shapes.

## Components
**Header and Navigation.** A forest-green header aligns the Georgia wordmark with semibold Arial links on wide screens, then stacks at tablet widths. The mobile link group is centered and bounded; links wrap with deliberate row and column gaps. Hover and current-page states use heritage gold, and current page also has an underline. Keyboard focus remains visible with a 3px outline.

**Primary Call to Action.** The hero link uses white text on readable heritage gold (#8b641e), with a deeper gold hover surface (#76551e), 12px by 24px padding, and a 6px radius. The introduction link uses forest green and darkens on hover. Both retain visible keyboard focus.

**Skip Link.** “Skip to main content” is visually hidden until keyboard focus. When focused, it appears at the upper left with white text on forest green, a heritage-gold outline, and a direct link to the page's `<main>` landmark.

**Page-specific editorial features.** Images use deliberate `object-fit: cover` crops within softly rounded frames. Feature sections pair large photographs with Georgia headings and readable Arial copy; supporting sections use lighter image-and-text treatments. The layouts vary by page while sharing the same content width, spacing, palette, and heading hierarchy. Hover motion stays subtle and respects reduced-motion preferences.

**Footer.** A forest-green full-width band centers white text, uses compact consistent paragraph spacing, and has a thin heritage-gold top rule.

## Do's and Don'ts

### Do:
- **Do** use Georgia for major headings and Arial for body, navigation, and labels.
- **Do** reserve #c69c45 for accents on forest green; use #8b641e for gold text or button surfaces on light backgrounds.
- **Do** retain the `aria-current="page"` underline and visible `:focus-visible` outlines.
- **Do** preserve the five-page structure and use page-specific compositions that remain responsive and content-led.

### Don't:
- **Don't** reduce body copy below the established 1rem card / 1.0625rem page sizes to force a layout fit.
- **Don't** use the light heritage-gold token behind white text or for text on white surfaces.
- **Don't** remove or obscure current-page or keyboard-focus states when refining navigation.
