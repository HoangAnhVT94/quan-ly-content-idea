---
name: Executive Content Engine
colors:
  surface: '#f8f9ff'
  surface-dim: '#ccdbf4'
  surface-bright: '#f8f9ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#eff4ff'
  surface-container: '#e5eeff'
  surface-container-high: '#dce9ff'
  surface-container-highest: '#d4e4fc'
  on-surface: '#0d1c2e'
  on-surface-variant: '#43474e'
  inverse-surface: '#223144'
  inverse-on-surface: '#eaf1ff'
  outline: '#74777f'
  outline-variant: '#c4c6cf'
  surface-tint: '#455f88'
  primary: '#002045'
  on-primary: '#ffffff'
  primary-container: '#1a365d'
  on-primary-container: '#86a0cd'
  inverse-primary: '#adc7f7'
  secondary: '#1960a3'
  on-secondary: '#ffffff'
  secondary-container: '#7db6ff'
  on-secondary-container: '#00477f'
  tertiary: '#321b00'
  on-tertiary: '#ffffff'
  tertiary-container: '#4f2e00'
  on-tertiary-container: '#c6955e'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d6e3ff'
  primary-fixed-dim: '#adc7f7'
  on-primary-fixed: '#001b3c'
  on-primary-fixed-variant: '#2d476f'
  secondary-fixed: '#d3e4ff'
  secondary-fixed-dim: '#a2c9ff'
  on-secondary-fixed: '#001c38'
  on-secondary-fixed-variant: '#004881'
  tertiary-fixed: '#ffddba'
  tertiary-fixed-dim: '#f2bc82'
  on-tertiary-fixed: '#2b1700'
  on-tertiary-fixed-variant: '#633f0f'
  background: '#f8f9ff'
  on-background: '#0d1c2e'
  surface-variant: '#d4e4fc'
typography:
  display-lg:
    fontFamily: Hanken Grotesk
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Hanken Grotesk
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Hanken Grotesk
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  headline-sm:
    fontFamily: Hanken Grotesk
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
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.05em
  headline-lg-mobile:
    fontFamily: Hanken Grotesk
    fontSize: 28px
    fontWeight: '600'
    lineHeight: 36px
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 4px
  xs: 8px
  sm: 16px
  md: 24px
  lg: 40px
  xl: 64px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 48px
---

## Brand & Style

This design system is engineered for a **Content Idea Management** platform, emphasizing clarity, professional momentum, and executive-level organization. The brand personality is efficient and reliable, yet creatively fueled—balancing structured data with the fluid nature of ideation.

The visual style follows a **Modern Corporate** aesthetic. It prioritizes high-quality whitespace to reduce cognitive load during the brainstorming process, utilizing a "canvas" approach where user content is the focal point. Design elements borrow from **Minimalism** to ensure the interface remains unobtrusive, while subtle **Tonal Layers** provide the necessary depth to differentiate between organizational containers and actionable content cards. The overall response should be one of "structured inspiration."

## Colors

The palette is rooted in a deep "Oxford Blue" primary to establish professional trust and authority. This is complemented by a range of functional grays for secondary information and borders.

- **Primary & Secondary:** Used for branding, primary actions, and navigational hierarchy.
- **Accent (Vibrant Orange):** Inspired by the reference image, this high-energy color is reserved exclusively for primary "Add" actions, notifications, or "In-Progress" status indicators to draw the eye immediately.
- **Background vs. Surface:** A soft off-white (`#F7FAFC`) is used for the application background to create a distinct contrast with pure white (`#FFFFFF`) content cards and panels, enhancing the "stacked" physical feeling of the UI.

## Typography

This design system utilizes a dual-font strategy. **Hanken Grotesk** is used for headlines to provide a sharp, contemporary edge that feels modern and precise. **Inter** is used for all body text and UI labels due to its exceptional legibility at small sizes and its neutral, systematic character.

Visual hierarchy is maintained through strict weight differentiation. Display styles use negative letter spacing for a tighter, more "editorial" look, while labels use increased letter spacing and uppercase styling to ensure they are distinct from body content.

## Layout & Spacing

The layout follows a **12-column fluid grid** for desktop and a **4-column grid** for mobile. The system relies on a consistent 8px-based spacing scale to ensure mathematical harmony between elements.

- **Content Density:** In the "Idea Management" view, use a comfortable rhythm (24px padding within cards) to allow images and text to breathe.
- **Sidebars:** Use a fixed-width left navigation (280px) on desktop to provide a persistent anchor for workflow switching.
- **Breakpoints:** 
  - Mobile: < 600px (Margins: 16px)
  - Tablet: 600px - 1024px (Margins: 24px)
  - Desktop: > 1024px (Margins: 48px)

## Elevation & Depth

Hierarchy is established using **Tonal Layers** supplemented by **Ambient Shadows**. Instead of heavy black shadows, this system uses "Tinted Shadows" that incorporate a hint of the primary blue to maintain a clean, professional look.

- **Level 0 (Base):** Background color (`#F7FAFC`). No shadow.
- **Level 1 (Cards):** Surface color (`#FFFFFF`) with a soft, 4px blur shadow, 5% opacity. Used for standard content items.
- **Level 2 (Hover/Active):** Surface color with a 12px blur shadow, 10% opacity. Used when a user interacts with an idea card.
- **Level 3 (Modals/Popovers):** Surface color with a 24px blur shadow, 15% opacity. Requires a 40% opacity neutral backdrop blur (8px) to isolate the focus.

## Shapes

The shape language is defined by **Rounded** corners, striking a balance between the rigid professional world and modern approachable software. 

- **Components (Buttons, Inputs):** 8px (`0.5rem`) corner radius.
- **Containers (Cards, Panels):** 16px (`1rem`) corner radius.
- **Decorative (Chips, Avatars):** Full pill-shape (`rounded-full`) to differentiate them from functional UI blocks.

## Components

### Buttons
- **Primary:** Solid Oxford Blue with white text. High-contrast, 8px radius.
- **Secondary:** Outlined with 1px Oxford Blue border.
- **CTA:** Solid Accent Orange for "Create New Idea" only.

### Cards
Cards are the primary unit of the system. They must feature a 16px corner radius, Level 1 elevation, and a subtle 1px border (`#E2E8F0`) to ensure definition against the background. Top-aligned imagery should have a 16px top-radius to match the container.

### Inputs & Search
Fields use a subtle gray background (`#EDF2F7`) in their default state, shifting to a white background with a 2px Oxford Blue "ring" on focus. Labels always sit above the field in `label-md` style.

### Chips/Tags
Used for content categorization (e.g., "Draft", "Social", "Blog"). These should have low-saturation background tints derived from the category color with high-contrast text.

### Progress Bars
Use a thin 4px track. Completed sections use the `status_success` green, while active/pending ideas use the primary blue or accent orange.