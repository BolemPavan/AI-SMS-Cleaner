---
name: AI SMS Cleaner
colors:
  surface: '#faf8ff'
  surface-dim: '#d2d9f4'
  surface-bright: '#faf8ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f2f3ff'
  surface-container: '#eaedff'
  surface-container-high: '#e2e7ff'
  surface-container-highest: '#dae2fd'
  on-surface: '#131b2e'
  on-surface-variant: '#444651'
  inverse-surface: '#283044'
  inverse-on-surface: '#eef0ff'
  outline: '#757682'
  outline-variant: '#c5c5d3'
  surface-tint: '#4059aa'
  primary: '#00236f'
  on-primary: '#ffffff'
  primary-container: '#1e3a8a'
  on-primary-container: '#90a8ff'
  inverse-primary: '#b6c4ff'
  secondary: '#0051d5'
  on-secondary: '#ffffff'
  secondary-container: '#316bf3'
  on-secondary-container: '#fefcff'
  tertiary: '#003120'
  on-tertiary: '#ffffff'
  tertiary-container: '#004a32'
  on-tertiary-container: '#4ac08f'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#dce1ff'
  primary-fixed-dim: '#b6c4ff'
  on-primary-fixed: '#00164e'
  on-primary-fixed-variant: '#264191'
  secondary-fixed: '#dbe1ff'
  secondary-fixed-dim: '#b4c5ff'
  on-secondary-fixed: '#00174b'
  on-secondary-fixed-variant: '#003ea8'
  tertiary-fixed: '#85f8c4'
  tertiary-fixed-dim: '#68dba9'
  on-tertiary-fixed: '#002114'
  on-tertiary-fixed-variant: '#005137'
  background: '#faf8ff'
  on-background: '#131b2e'
  surface-variant: '#dae2fd'
typography:
  display-lg:
    fontFamily: Inter
    fontSize: 44px
    fontWeight: '700'
    lineHeight: 52px
    letterSpacing: -0.02em
  display-sm:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
    letterSpacing: -0.015em
  headline-lg:
    fontFamily: Inter
    fontSize: 28px
    fontWeight: '600'
    lineHeight: 36px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
    letterSpacing: -0.01em
  headline-sm:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
    letterSpacing: 0em
  title-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '600'
    lineHeight: 24px
    letterSpacing: 0em
  title-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '600'
    lineHeight: 24px
    letterSpacing: 0.01em
  title-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.01em
  body-lg:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
    letterSpacing: 0.015em
  body-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
    letterSpacing: 0.015em
  body-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '400'
    lineHeight: 16px
    letterSpacing: 0.02em
  label-lg:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 20px
    letterSpacing: 0.01em
  label-md:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.03em
  label-sm:
    fontFamily: Inter
    fontSize: 11px
    fontWeight: '600'
    lineHeight: 14px
    letterSpacing: 0.04em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  spacing-4xs: 0.125rem
  spacing-3xs: 0.25rem
  spacing-2xs: 0.375rem
  spacing-xs: 0.5rem
  spacing-sm: 0.75rem
  spacing-md: 1rem
  spacing-lg: 1.25rem
  spacing-xl: 1.5rem
  spacing-2xl: 2rem
  spacing-3xl: 2.5rem
  margin-mobile: 1rem
  margin-tablet: 1.5rem
  gutter-mobile: 0.75rem
  gutter-tablet: 1rem
---

## Brand & Style

This design system delivers a focused, high-precision Android utility designed to automate message hygiene and neutralize spam vectors with decisive speed. Rooted in Material Design 3 (Material You) principles, the interface pairs utilitarian efficiency with executive-grade polish, conveying privacy, system-level authority, and frictionless automation.

### Personality & Tone
- **Authoritative & Discreet:** Acts as an invisible, trusted guardian rather than a noisy assistant. Operates without gimmicks, conversational chatbots, or simulated human dialogue.
- **Surgical Precision:** Every touch target, visual token, and layout boundary communicates explicit functional safety, ensuring users feel absolute ownership and control over automated message triage.
- **Native Material Integrity:** Embraces authentic Android patterns—edge-to-edge system chrome, dynamic top app bars, floating action buttons, and responsive bottom navigation bars.

### Aesthetic Movement
- **Modern Material Precision:** High-clarity tonal layering, subtle hairline borders, and tactile roundness establish an authentic Android utility aesthetic.
- **Clutter Elimination:** Maximum whitespace with rigorous contrast balance, eliminating decorative gradients or superfluous illustrations in favor of dense, legible data presentation.

## Colors

The color architecture is built for immediate functional triage and rigorous light-mode legibility. The palette separates system navigation, safe message verification, and hostile spam detection into explicit, non-overlapping visual lanes.

### System Roles
- **Primary (`#1E3A8A`) & Primary Variant (`#2563EB`):** Grounded deep indigo and royal blue anchor critical interactive states, selected navigation destinations, and confirmed cleaning actions.
- **Surface & Container Hierarchy:**
  - `surface`: `#FFFFFF` (Base card elevation and primary dialog sheets)
  - `surface-container-low`: `#F8FAFC` (Canvas background)
  - `surface-container-high`: `#F1F5F9` (Nested modules, grouped message blocks, and disabled states)
  - `outline`: `#E2E8F0` (Structural separators and unselected state perimeters)

### Status Lanes
- **Kept / Legitimate Lane (Safe):**
  - Text & Glyphs: `#059669` (Organic Emerald)
  - Surface Fill: `#ECFDF5`
  - Stroke: `#A7F3D0`
- **Spam / Quarantined Lane (Destructive):**
  - Text & Glyphs: `#DC2626` (Muted Rose / Crimson)
  - Surface Fill: `#FEF2F2`
  - Stroke: `#FECACA`

### Text & Contrast Hierarchy
- **Primary Text (`#0F172A`):** Used for titles, sender addresses, and interactive text. Exceeds WCAG AAA requirements on white surfaces.
- **Secondary Text (`#475569`):** Applied to SMS message snippets, metadata, timestamps, and active classification labels.
- **Tertiary Text (`#94A3B8`):** Reserved for secondary metadata, subtle counter tags, and structural trailing icons.

## Typography

The type system prioritizes high-speed scanning of message sender IDs, verification badges, and raw SMS previews.

- **System Metric Alignment:** Renders text using strict Android M3 type-scale conventions. Tracking tightens slightly at display sizes for compact visual impact and opens up across small labels for effortless readability under outdoor mobile conditions.
- **Hierarchy Rules:**
  - Sender titles, contact handles, and key numerical statistics enforce `title-md` or `headline-sm` with semi-bold weights.
  - SMS previews enforce `body-md` in `#475569`, limited to 2 lines of truncated copy.
  - Timestamps, category tags, and rule indicators rely strictly on `label-sm` and `label-md` with tabular numerals for alignment across message lists.

## Layout & Spacing

A strictly managed 8pt baseline grid standardizes spacing intervals, providing predictable rhythms across high-density lists, inspection sheets, and dashboard summaries.

### Breakpoints & Geometry
- **Mobile Handsets (< 600dp):** Fluid single-column layout with fixed `16px` outer screen margins. List items stretch continuously across the viewport, bounded only by standard side insets.
- **Foldables & Tablets (600dp - 840dp+):** Two-pane master-detail architecture. The master message queue claims 380dp on the start side, while the inspection canvas occupies the remaining fluid space with `24px` margins.

### System Bar Insets
- Adheres rigidly to Android Edge-to-Edge display policies:
  - Top app bars incorporate the platform status bar inset (`top: windowInsets.statusBar`).
  - Bottom actions, FABs, and navigation elements dynamically calculate home indicator padding (`bottom: windowInsets.navigationBar + 16px`).

## Elevation & Depth

Visual depth is achieved through structural color containers coupled with crisp, low-diffusion ambient shadows. This prevents hazy visual noise and preserves readability.

### Elevation Levels
- **Level 0 (Flat Surface - `#F8FAFC`):** The primary canvas background. Non-interactive.
- **Level 1 (Card & List Item Rest - `#FFFFFF`):**
  - Border: Hairline `1px` solid `#E2E8F0`
  - Shadow: `0 1px 3px rgba(15, 23, 42, 0.04), 0 1px 2px rgba(15, 23, 42, 0.02)`
- **Level 2 (Active Cards & Filtering Chips - `#FFFFFF`):**
  - Border: `1px` solid `#CBD5E1`
  - Shadow: `0 4px 6px -1px rgba(15, 23, 42, 0.06), 0 2px 4px -2px rgba(15, 23, 42, 0.04)`
- **Level 3 (Floating Action Button & Sticky Controls):**
  - Surface: `#1E3A8A`
  - Shadow: `0 10px 15px -3px rgba(30, 58, 138, 0.20), 0 4px 6px -4px rgba(30, 58, 138, 0.15)`
- **Level 4 (Bottom Sheets & Confirmation Dialogs):**
  - Surface: `#FFFFFF`
  - Backdrop Scrim: `rgba(15, 23, 42, 0.40)`
  - Shadow: `0 20px 25px -5px rgba(15, 23, 42, 0.12), 0 8px 10px -6px rgba(15, 23, 42, 0.08)`

## Shapes

The shape system employs deliberate corner radius shifts to distinguish structural layouts from quick-tap actions and metadata tags.

- **Primary Cards & Message Clusters:** `rounded-2xl` (16px to 20px) to establish soft, distinct containers against the light neutral surface.
- **Utility Buttons & Primary Actions:** `rounded-full` (9999px) for single-action triggers, floating action bars, and primary triage CTAs.
- **Chips, Badges & Micro-tags:** `rounded-xl` (12px) to prevent small items from degenerating into unreadable pills while retaining a modern tactile curve.
- **Bottom Sheets:** Top-start and top-end radii set to `28px`, flush at horizontal screen edges.

## Components

### Buttons
- **Filled Primary Button:**
  - Container: `#1E3A8A`, text: `#FFFFFF`, height: `48px`, shape: `rounded-full`. Hover/Pressed: `#2563EB`. Padding: `0 24px`.
- **Destructive Action Button (Spam Purge):**
  - Container: `#DC2626`, text: `#FFFFFF`, shape: `rounded-full`.
- **Tonal / Ghost Button:**
  - Container: `#F1F5F9`, text: `#0F172A`, shape: `rounded-full`. Used for secondary non-destructive choices ("Whitelist Contact").

### Filter & Category Chips
- **Resting:** Background `#FFFFFF`, border `1px solid #E2E8F0`, text `#475569`, shape `rounded-xl`, height `32px`.
- **Selected:** Background `#1E3A8A`, border `1px solid transparent`, text `#FFFFFF`. Leading category count wrapped in high-contrast neutral badge.

### Message Triage Lists
- **Container:** `#FFFFFF`, border `1px solid #E2E8F0`, `rounded-2xl`, margin-bottom `8px`.
- **Content Organization:**
  - Row 1: Sender identification (`title-md` `#0F172A`), verification badge icon, timestamp (`label-sm` `#94A3B8`).
  - Row 2: 2-line preview of message body (`body-md` `#475569`).
  - Row 3: Status state chip (`#ECFDF5` for Safe/Kept, `#FEF2F2` for Spam) alongside rapid swipe affordance cues.

### Checkboxes & Selection Controls
- **Unchecked:** `20px` square, `rounded-md`, border `2px solid #94A3B8`.
- **Checked:** Background `#2563EB`, border `2px solid #2563EB`, checkmark glyph `#FFFFFF`.
- **Destructive Group Select:** Checked background `#DC2626`, checkmark glyph `#FFFFFF`.

### Input & Search Fields
- **Container:** Outlined M3 search bar, height `56px`, shape `rounded-full`, background `#FFFFFF`, border `1px solid #E2E8F0`.
- **Icons:** Leading search lens in `#475569`, trailing filter/clear button in `#475569`.
- **Focus State:** Border expands to `2px solid #2563EB`, no drop shadows.

### Bottom Navigation Bar
- **Specs:** Height `80px`, surface `#FFFFFF`, top border `1px solid #E2E8F0`.
- **Active Pill Indicator:** Height `32px`, width `64px`, background `#F1F5F9`, icon `#1E3A8A`. Text label shifts to `label-sm` bold.

### Metric Overview Cards (Dashboard)
- **Container:** `#FFFFFF`, `rounded-2xl`, border `1px solid #E2E8F0`, padding `16px`.
- **Visuals:** Features an oversized metric numeral (`display-sm` `#0F172A`) paired with a colored categorization strip (`#059669` or `#DC2626`) along the top inner edge.