---
name: Dopadone
description: Personal task and project manager with a warm-desk metaphor
colors:
  oatmeal: "#f4efe5"
  linen: "#faf7f0"
  sandstone: "#ece7da"
  warm-border: "#cfc7b4"
  mist-border: "#e2dbd0"
  espresso: "#1c1712"
  muted-bark: "#5c4e40"
  dry-leaf: "#736151"
  burnt-umber: "#5c4a38"
  soft-umber: "#7a6150"
typography:
  display:
    fontFamily: "'IBM Plex Sans', Helvetica Neue, Arial, sans-serif"
    fontSize: "15px"
    fontWeight: 600
    letterSpacing: "0.06em"
  headline:
    fontFamily: "'IBM Plex Sans', Helvetica Neue, Arial, sans-serif"
    fontSize: "13px"
    fontWeight: 600
    letterSpacing: "0.10em"
  title:
    fontFamily: "'IBM Plex Sans', Helvetica Neue, Arial, sans-serif"
    fontSize: "14px"
    fontWeight: 400
    lineHeight: "1.4"
  body:
    fontFamily: "'IBM Plex Sans', Helvetica Neue, Arial, sans-serif"
    fontSize: "14px"
    fontWeight: 400
    lineHeight: "1.4"
  label:
    fontFamily: "'IBM Plex Sans', Helvetica Neue, Arial, sans-serif"
    fontSize: "10px"
    fontWeight: 600
    letterSpacing: "0.10em"
rounded:
  sharp: "1px"
  subtle: "2px"
  soft: "4px"
  gentle: "6px"
spacing:
  xs: "4px"
  sm: "8px"
  md: "16px"
  lg: "20px"
  xl: "28px"
  xxl: "32px"
components:
  button-primary:
    backgroundColor: "{colors.burnt-umber}"
    textColor: "{colors.linen}"
    rounded: "{rounded.sharp}"
    padding: "7px 18px"
  button-primary-hover:
    backgroundColor: "{colors.soft-umber}"
  button-ghost:
    backgroundColor: "transparent"
    textColor: "{colors.muted-bark}"
    rounded: "{rounded.sharp}"
    padding: "5px 13px"
  button-ghost-hover:
    backgroundColor: "{colors.sandstone}"
    textColor: "{colors.espresso}"
  modal-input:
    backgroundColor: "transparent"
    textColor: "{colors.espresso}"
    rounded: "0"
    padding: "8px 0"
  column-tab-active:
    backgroundColor: "{colors.linen}"
    textColor: "{colors.espresso}"
    rounded: "{rounded.soft}"
---

# Design System: Dopadone

## 1. Overview

**Creative North Star: "A warm desk"**

An open notebook on a desk, in the morning. Order, silence, everything in its place. An intimate workspace where you feel calm and in control. Not a dashboard, not a team tool. A personal ecosystem of tasks and projects that breathes with you throughout the day.

The visual system is deliberately restrained: a warm palette of oat and espresso, almost sharp edges, IBM Plex Sans as the only type family. Depth through tonal layers of paper, not through shadows. Motion only on state changes, never decorative. Every pixel intentional, every design decision serves the user's calm.

This system consciously rejects the aesthetic of SaaS dashboards (Todoist, Asana, Monday), corporate project managers (Jira, ClickUp), and gamification (Habitica, Forest). Zero gradients, zero dark sidebars, zero everywhere-onboarding.

**Key Characteristics:**
- Warm "paper" palette with shades of oat, linen, and espresso
- Almost sharp edges (1px radius) as an expression of precision
- A single type family with hierarchy through weight, size, and tracking
- Tonal depth (paper layers), not shadow-based depth
- Motion only on state changes (0.1–0.2s), zero choreography

## 2. Colors: The Oatmeal Palette

The palette draws from physical materials: unprinted paper, natural fibers, burnt umber. All neutrals shifted toward warm brown, not gray.

### Primary
- **Burnt Umber** (#5c4a38): the action accent. Submit buttons, active states, accent elements. Used intentionally on ≤10% of the surface.

### Neutral
- **Oatmeal** (#f4efe5): main background. A warm cream, the base plane of the app.
- **Linen** (#faf7f0): surfaces higher in the hierarchy (header, cards, modals). Slightly lighter than the background.
- **Sandstone** (#ece7da): pressed surfaces, background hover, secondary elements. Darker than the background.
- **Warm Border** (#cfc7b4): boundaries between sections, frames, dividers.
- **Mist Border** (#e2dbd0): subtler boundaries within sections, lighter dividers.

### Text
- **Espresso** (#1c1712): main text. A deep brown with a 17.2:1 contrast on Oatmeal.
- **Muted Bark** (#5c4e40): secondary text. A warm brown with a 7.1:1 contrast.
- **Dry Leaf** (#736151): tertiary text, placeholders, hints. 5.2:1 contrast.

### Named Rules
**The Paper Layer Rule.** Depth is tonal. A surface's lightness defines its position in the hierarchy: Linen (higher) > Oatmeal (base) > Sandstone (lower). Don't use shadows to distinguish surfaces.

**The Espresso Accent Rule.** Burnt Umber (#5c4a38) is the only accent. It appears on ≤10% of the screen: submit buttons, active states, focus rings. Everything else is neutral tones.

## 3. Typography

**Display Font:** IBM Plex Sans (with Helvetica Neue, Arial, sans-serif)
**Body Font:** IBM Plex Sans (with Helvetica Neue, Arial, sans-serif)
**Label Font:** IBM Plex Sans (with Helvetica Neue, Arial, sans-serif)

**Character:** One family, hierarchy through weight and tracking. Elegant restraint: you don't need two fonts to build an expressive typography. Display with wide tracking (0.06em) and heavy weight (600) contrasts with light body (400) and a readable label (600, 10px, wide tracking).

### Hierarchy
- **Display** (600, 15px, uppercase, tracking 0.06em): logo, main headings. Rarely used, highly expressive.
- **Headline** (600, 13px, uppercase, tracking 0.10em): section, modal, and panel headings.
- **Title** (400, 14px, line-height 1.4): task names, projects, list items. The main readable text.
- **Body** (400, 14px, line-height 1.4): descriptions, notes. Maximum line length 65–75ch.
- **Label** (600, 10px, uppercase, tracking 0.10–0.14em): column labels, buttons, tags, micro-interface. Tracking grows as size shrinks.

### Named Rules
**The Weight-And-Tracking Rule.** Hierarchy comes from weight (300–600) + tracking (0.01–0.14em) + size (10–15px), not from different fonts. Don't add a second family.

## 4. Elevation

The system is flat with tonal depth. Shadows appear only on modals and active tabs as a minimal spatial accent.

**Tonal surface hierarchy:**
1. **Linen** (#faf7f0) — highest: header, modals, active cards
2. **Oatmeal** (#f4efe5) — base: main background, column bodies
3. **Sandstone** (#ece7da) — lowest: pressed surfaces, background hover

**Shadow Vocabulary (minimal):**
- **Modal shadow** (`0 2px 8px rgba(28,23,18,0.08), 0 8px 32px rgba(28,23,18,0.10)`): only for modals and overlay panels. Warm tint (28,23,18), never pure black.
- **Tab shadow** (`0 1px 3px rgba(0,0,0,0.10)`): the active tab in a segmented control.

### Named Rules
**The Flat-By-Default Rule.** Surfaces are flat at rest. Shadows appear only on modals and active tabs. Never on task cards, panels, or lists.

## 5. Components

Philosophy: refined and restrained. Distinct enough to see, quiet enough not to distract.

### Buttons
- **Shape:** almost sharp (1px radius)
- **Primary (Submit):** Burnt Umber bg, Linen text, 1px radius, padding 7px 18px, label style (10px, 600, uppercase, tracking 0.10em)
- **Ghost:** transparent bg, Muted Bark text, 1px solid Warm Border, 1px radius, padding 5px 13px
- **Hover:** bg changes to Sandstone (ghost) or Soft Umber (primary). Border-color to Soft Umber. Duration 0.15s.

### Navigation Tabs
- **Area tabs:** text-only with a bottom-border indicator. Active: full-strength text color + 2px bottom border. Padding 12px 18px 10px.
- **Segmented tabs (column tabs):** pill-style in a Sandstone container. Active tab: Linen bg + subtle shadow. Inactive: transparent.
- **Hover:** text color shifts from text-faint to text-muted. Duration 0.2s.

### Inputs / Fields
- **Style:** transparent bg, no border, bottom-only border 1px solid Warm Border, radius 0.
- **Placeholder:** Dry Leaf color, font-weight 300.
- **Focus:** border-bottom changes to Burnt Umber. Duration 0.15s.
- **Modal input:** 15px, font-weight 300, padding 8px 0.

### Modals
- **Overlay:** rgba(28,23,18,0.25) + backdrop-filter blur(2px).
- **Container:** Linen bg, 1px solid Warm Border, 2px radius, padding 32px.
- **Width:** 360px. Shadow: modal-shadow (warm tint).

### Task Items
- **Checkbox:** 14px, accent-color Burnt Umber.
- **Name:** 14px, weight 400, line-height 1.4. Done: line-through + Muted Bark.
- **Priority dot:** 5px circle, color depends on priority.
- **Hover:** text shifts to the right (padding-left 2px → 10px). Duration 0.15s.

### Chips / Pills (Energy, Context)
- **Style:** transparent bg, 1px solid Warm Border, 1px radius, padding 4px 8px.
- **Label:** 10px, 600, tracking 0.04–0.07em.
- **Hover:** bg Sandstone, border Soft Umber.
- **Active:** bg Burnt Umber, text Linen.

## 6. Do's and Don'ts

### Do:
- **Do** use tonal hierarchy (Linen > Oatmeal > Sandstone) to distinguish surface layers.
- **Do** limit the Burnt Umber accent to ≤10% of the screen surface. Its rarity is its strength.
- **Do** use a 1px radius as the default. Sharp edges express precision, not error.
- **Do** use a warm tint in shadows: rgba(28,23,18,...), never pure black.
- **Do** build typographic hierarchy through weight + tracking + size within a single family.
- **Do** use transition durations of 0.1–0.2s, always on state properties (color, background, border-color).

### Don't:
- **Don't** use shadows on task cards, panels, or lists. Shadows are only for modals and active tabs.
- **Don't** add gradients, glassmorphism, or decorative blur (backdrop-filter blur > 2px only on modal overlay).
- **Don't** use dark sidebars, neon colors, or corporate feel. This is not a SaaS dashboard. Rejected: Todoist, Asana, Monday, Jira, ClickUp.
- **Don't** apply gamification: badges, points, streaks, social features. Rejected: Habitica, Forest.
- **Don't** add a second type family. IBM Plex Sans is enough.
- **Don't** use border-left or border-right > 1px as a colored accent bar.
- **Don't** animate layout properties (width, height, top, left). Only color, background, border-color, opacity, transform.
- **Don't** use pure black (#000) or pure white (#fff). Every neutral shifted toward warm brown.
