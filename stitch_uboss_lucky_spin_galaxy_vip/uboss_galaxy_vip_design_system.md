---
name: "UBOSS Galaxy VIP"
description: "Luxury Gaming & Futuristic 3D dark-mode design system for the UBOSS Lucky Spin event, pairing deep midnight navy surfaces with neon cyan energy and metallic gold prestige."
---

## Overview

UBOSS Galaxy VIP is a high-contrast, dark-mode luxury gaming design system built for the **VÒNG QUAY MAY MẮN UBOSS** promotional event. It combines the depth of cosmic midnight navy space with frosted glassmorphism cards, crisp metallic gold highlights, and electric neon cyan calls to action. Every element is designed to draw immediate focus to the central 3D prize wheel while keeping phone verification, prize odds transparency, and Telegram/Zalo reward claim actions effortless on both mobile and desktop.

## Colors

The palette is anchored in deep **Midnight Navy** cosmic backgrounds, electrified by **Neon Cyan** interactive accents and elevated by **Metallic Gold** VIP prize highlights. Text uses **Silver White** and muted cool slate tones for effortless legibility against dark glass surfaces.

- **Primary (Neon Cyan):** High-visibility interactive focus, primary spin CTA, and active glow rings.
- **Secondary (Metallic Gold):** VIP grand prize accents, wheel bezel, and winning celebration highlights.
- **Surface Hierarchy:** Deep cosmic navy (`surface`) stepping outward to frosted card layers (`surface-container` and `surface-container-high`).
- **Channel Accents:** Dedicated Telegram (`telegram`) and Zalo (`zalo`) action colors for direct reward claiming.

```yaml
colors:
  surface: "#070B19"
  on-surface: "#EEF0FF"
  surface-container-low: "#0D1326"
  on-surface-container-low: "#EEF0FF"
  surface-container: "#151B2B"
  on-surface-container: "#EEF0FF"
  surface-container-high: "#1E263D"
  on-surface-container-high: "#F6FDFF"
  on-surface-variant: "#A5ABBF"
  outline: "#2A3040"
  outline-variant: "#1E263D"
  primary: "#00DAF3"
  on-primary: "#001F24"
  primary-container: "#00363D"
  on-primary-container: "#9CF0FF"
  secondary: "#F0C04D"
  on-secondary: "#251A00"
  secondary-container: "#3F2E00"
  on-secondary-container: "#FFDF9D"
  telegram: "#229ED9"
  on-telegram: "#2E2E2E"
  zalo: "#0068FF"
  on-zalo: "#FFFFFF"
  error: "#FF897D"
  on-error: "#410002"
  success: "#00E5A3"
  on-success: "#002116"
```

## Typography

A Vietnamese-native geometric sans-serif pairing (**Space Grotesk** for impactful futuristic headlines and prize numerals, **Be Vietnam Pro** for crystal-clear Vietnamese UI copy with full diacritic support, and **JetBrains Mono** for tabular odds, phone inputs, and USDT figures) ensures crisp rendering across all viewports.

```yaml
typography:
  display-lg:
    fontFamily: "Space Grotesk"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 52px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Space Grotesk"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Space Grotesk"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 40px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Space Grotesk"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 32px
    letterSpacing: 0px
  title-lg:
    fontFamily: "Space Grotesk"
    fontSize: 20px
    fontWeight: 700
    lineHeight: 28px
    letterSpacing: 0px
  title-md:
    fontFamily: "Be Vietnam Pro"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0.1px
  body-lg:
    fontFamily: "Be Vietnam Pro"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Be Vietnam Pro"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Be Vietnam Pro"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.2px
  label-sm:
    fontFamily: "Be Vietnam Pro"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.4px
  mono-md:
    fontFamily: "JetBrains Mono"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
```

## Layout & Spacing

Mobile-first single-column flow expanding into a centered max-1120px desktop showcase. The lucky spin wheel commands the center stage, with phone verification directly accessible above/beside it, followed by the 50 USDT condition notice, the responsive 2-column (mobile) / 3-column (desktop) prize grid, the referral banner, and the centered compliance footer.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 48px
  page-margin: 20px
```

## Elevation & Depth

Depth is achieved through layered **Glassmorphism** (`surface-container` with subtle translucent backdrop blur and fine 1px luminous borders), **3D Metallic Rim Lighting** on the prize wheel and gold reward cards, and controlled **Neon Cyan Ambient Glows** reserved strictly for the primary spin action and winning modal.

## Shapes

Generous, modern futuristic radii anchor the cards and buttons, balancing precision tech edges with approachable touch targets.

```yaml
rounded:
  sm: 6px
  DEFAULT: 12px
  md: 16px
  lg: 20px
  xl: 28px
  full: 9999px
```

## Motion & Micro-interaction

Motion is fluid, GPU-composited (`transform` and `opacity` only), and physically grounded. The wheel spin follows a three-stage inertia curve (smooth ramp-up, high-speed neon-lit cruise, natural deceleration to the exact server-determined prize). Micro-interactions land within 150ms, and `prefers-reduced-motion` is respected.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 280ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 180ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

Copy is written in clear, energetic, trustworthy Vietnamese. Headlines use uppercase display emphasis for event prestige (`VÒNG QUAY MAY MẮN UBOSS`), action buttons use decisive verb phrases (`XÁC NHẬN & QUAY NGAY`, `GỬI ẢNH QUA TELEGRAM`), and prize probabilities and terms (`Lưu ý: Phần thưởng sẽ được cập nhật sau khi đạt đủ tổng nạp tối thiểu 50 USDT.`) are stated transparently without misleading hype.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Modal** → `@components/modal.html` — `modal-standard`, `modal-alert`, `modal-drawer`
