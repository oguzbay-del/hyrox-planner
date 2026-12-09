---
name: "Schiphol Hyrox Wayfinding"
description: "High-contrast airport wayfinding design system built for the HYROX Training Planner & Gym TV Display."
---

## Overview

**Schiphol Hyrox Wayfinding** translates Amsterdam Schiphol Airport's iconic signage clarity into an athletic training planner and live gym board. Built for HYROX athletes and coaches, the interface prioritizes instant scanability, deterministic training math, and zero visual clutter. Crisp light surfaces host the planning workspace, while deep asphalt-charcoal header bars and signal-yellow wayfinding badges anchor critical metrics, phase transitions, and station loads.

## Colors

The palette pairs Schiphol **Signal Yellow** (`#FFD100`) for high-visibility wayfinding badges, active station tags, and primary highlights with a deep **Asphalt Ink** (`#1F1B10`) and crisp warm-white planning surfaces (`#FFFFFF`, `#FFF8F0`, `#F6EDDB`). Semantic phase and status colors (`wayfinding-green`, `wayfinding-amber`, `error`) are reserved strictly for training phases (Base, Build, Peak, Taper) and active states.

```yaml
colors:
  signal-yellow: "#FFD100"
  on-signal-yellow: "#1F1B10"
  wayfinding-green: "#286044"
  on-wayfinding-green: "#FFFFFF"
  wayfinding-amber: "#A15C07"
  on-wayfinding-amber: "#FFFFFF"
  switch-off: "#666666"
  switch-on: "#286044"
  switch-thumb: "#FFFFFF"
  switch-disabled: "#AAAAAA"
  light:
    primary: "#725C00"
    on-primary: "#FFFFFF"
    primary-container: "#FFD100"
    on-primary-container: "#231B00"
    secondary: "#6F5D1C"
    on-secondary: "#FFFFFF"
    secondary-container: "#FBE192"
    on-secondary-container: "#3C2F00"
    tertiary: "#006972"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#CCF9FF"
    on-tertiary-container: "#00363C"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#F7F5F0"
    on-background: "#1F1B10"
    surface: "#FFFDF9"
    surface-dim: "#E8E2D5"
    surface-bright: "#FFFFFF"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F8F4EC"
    surface-container: "#F2ECE0"
    surface-container-high: "#EBE3D3"
    surface-container-highest: "#E3DAC7"
    on-surface: "#1F1B10"
    surface-variant: "#EDE2C6"
    on-surface-variant: "#4D4632"
    outline: "#7F765F"
    outline-variant: "#D1C6AB"
    inverse-surface: "#1E1C18"
    inverse-on-surface: "#F9F0DD"
    inverse-primary: "#FFD100"
  dark:
    primary: "#FFD100"
    on-primary: "#231B00"
    primary-container: "#564500"
    on-primary-container: "#FFE07F"
    secondary: "#DDC579"
    on-secondary: "#3C2F00"
    secondary-container: "#584705"
    on-secondary-container: "#FBE192"
    tertiary: "#8DF2FF"
    on-tertiary: "#00363C"
    tertiary-container: "#004F56"
    on-tertiary-container: "#CCF9FF"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#14120E"
    on-background: "#EBE2CF"
    surface: "#181611"
    surface-dim: "#12100C"
    surface-bright: "#2E2A22"
    surface-container-lowest: "#100E0A"
    surface-container-low: "#1E1C16"
    surface-container: "#24211A"
    surface-container-high: "#2E2A22"
    surface-container-highest: "#39342B"
    on-surface: "#F5EFE0"
    surface-variant: "#4D4632"
    on-surface-variant: "#D1C6AB"
    outline: "#9A9077"
    outline-variant: "#4D4632"
    inverse-surface: "#EBE2CF"
    inverse-on-surface: "#1F1B10"
    inverse-primary: "#725C00"
```

## Typography

A three-font technical hierarchy: **Albert Sans** for geometric, signage-grade headlines and section titles; **Commissioner** for clean, open-counter body copy and table cells; and **Source Code Pro** with `tabular-nums` for all paces, weights, percentages, week numbers, and TV board timers.

```yaml
typography:
  display-lg:
    fontFamily: "Albert Sans"
    fontSize: 40px
    fontWeight: 800
    lineHeight: 44px
    letterSpacing: -0.75px
  display-lg-mobile:
    fontFamily: "Albert Sans"
    fontSize: 28px
    fontWeight: 800
    lineHeight: 32px
    letterSpacing: -0.5px
  headline-lg:
    fontFamily: "Albert Sans"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.35px
  headline-md:
    fontFamily: "Albert Sans"
    fontSize: 20px
    fontWeight: 700
    lineHeight: 26px
    letterSpacing: -0.2px
  title-md:
    fontFamily: "Albert Sans"
    fontSize: 16px
    fontWeight: 700
    lineHeight: 22px
    letterSpacing: 0px
  body-md:
    fontFamily: "Commissioner"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Commissioner"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0.1px
  label-lg:
    fontFamily: "Albert Sans"
    fontSize: 13px
    fontWeight: 700
    lineHeight: 18px
    letterSpacing: 0.4px
  label-sm:
    fontFamily: "Albert Sans"
    fontSize: 11px
    fontWeight: 700
    lineHeight: 14px
    letterSpacing: 0.6px
  mono-lg:
    fontFamily: "Source Code Pro"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 28px
    letterSpacing: -0.3px
  mono-md:
    fontFamily: "Source Code Pro"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
  mono-sm:
    fontFamily: "Source Code Pro"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.2px
```

## Layout & Spacing

A structured **12-column desktop grid** (max-width `1360px`, `24px` page padding, `16px`–`24px` gutters) that collapses cleanly to a single column on mobile. A strict `4px`/`8px` rhythm keeps tables, input matrices, and TV display cards aligned like airport departure boards.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 40px
  page-margin: 24px
```

## Elevation & Depth

Hierarchy relies on **tonal surface contrast** (`surface-container-lowest` cards resting on `background`) and crisp `1px` `outline-variant` borders rather than heavy drop shadows. High-priority wayfinding headers and the Gym TV Board switch to `inverse-surface` (`#1E1C18`) for unmistakable physical-signage contrast.

## Shapes

Crisp, architectural geometry: `4px` (`sm`) for station code badges and table pills, `8px` (`DEFAULT`) for inputs and buttons, `12px` (`md`) for planning cards and tables, and `9999px` (`full`) only for phase status pills.

```yaml
rounded:
  sm: 4px
  DEFAULT: 8px
  md: 12px
  lg: 16px
  full: 9999px
```

## Motion & Micro-interaction

Mechanical, responsive feedback: tab switches and input recalculations update immediately (`100ms` `ease-out`), while modal/drawer transitions enter smoothly (`220ms`). No decorative looping animations. All transitions MUST respect `prefers-reduced-motion: reduce` (falling back to `0ms` / instant state changes), paired with optional in-app larger-text (`22px`), high-contrast, and reduced-motion accessibility toggles.

```yaml
motion:
  state-change:
    duration: 100ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 220ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  reduced-motion:
    duration: 0ms
    delay: 0ms
    timingFunction: linear
```

## Accessibility, Focus & Switch Contract (Amsterdam Merge)

- **Native Semantics:** Interactive switches MUST use a real `<input type="checkbox" role="switch">` immediately followed by its `<label>` (adjacent sibling selector). Never hide the input with `display: none` or replace it with a decorative `<div>`.
- **Switch Geometry & Focus:** `50px` track width, `22px × 22px` circular thumb, `3px` border/track inset, `#666666` off / `#286044` on / `#AAAAAA` disabled, and `4px` focus `outline-offset`.
- **Instant Binary Settings:** Accessibility and preference switches (Larger Text, High Contrast, Reduced Motion) apply immediately without requiring a "Save" button, and include a "Varsayılanları Geri Yükle" reset action.
- **Asset & License Boundary:** Keep open-source component CSS contracts separate from proprietary or club-specific logos and fonts.

## Voice & Content Strategy

- **Tone:** Direct, coaching-grade Turkish, mirroring official HYROX terminology (`SkiErg`, `Sled Push`, `Compromised Running`, `Zone 2`, `Wall Ball`) alongside clear Turkish labels.
- **Formatting:** All paces use `0.00 dk/km`, weights use `kg` or `BW / Erg`, and dates use `DD MMM YYYY` in Turkish (`Oca`, `Şub`, `Mar`, etc.).
- **Actions:** Action-oriented labels (`Seansı TV Panosuna Aktar`, `Özel Antrenmanı Ekle`, `Varsayılanlara Sıfırla`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Switch** → `@components/switch.html` — `ams-switch`, `ams-switch-disabled`
- **Table** → `@components/table.html` — `table-standard`, `table-interactive`, `table-selectable`
- **Tabs** → `@components/tabs.html` — `tabs-horizontal`, `tabs-with-icon`
