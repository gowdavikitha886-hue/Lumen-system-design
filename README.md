# Lumen-system-design
# Lumen Design System

A small, working design system built for a UX/UI Design internship. It covers design tokens, reusable components with variants, usage guidelines, and the beginner UX deliverables (persona, wireframes, hi-fi mockups, rationale and handoff notes), all in one responsive HTML page.

**Live demo:** https://claude.ai/artifact/6fCuUC4zJoByKbdo8BkX11

## Features

- **Design tokens:** colors, a 4px spacing scale and a type scale, with a button that copies them as JSON
- **Components with variants:** buttons (5 types, 3 sizes, hover, focus and disabled states), form elements, cards and badges
- **Usage guidelines:** do and don't rules for color, typography, buttons, forms, spacing and cards
- **UX deliverables:** user persona, 3-screen low-fi wireframes, hi-fi onboarding and settings mockups, and a design rationale
- **Developer handoff:** spec table and handoff checklist
- **Light and dark themes**, keyboard-friendly focus states, and print-ready PDF export

## Project structure

```
lumen-design-system/
├── design-system.html                   # Full website (HTML, CSS, JS in one file)
├── Lumen-Design-System-Guidelines.pdf   # PDF guidelines
├── screenshots/                         # Component and section screenshots
└── README.md
```

## Getting started

1. Clone or download this repository.
2. Open `design-system.html` in any modern browser. No build step or dependencies needed.
3. Use **Toggle theme** to switch light and dark, and **Save PDF** to export the guidelines.

## Design tokens

| Group | Values |
|---|---|
| Primary | `#4F46E5` (hover `#4338CA`) |
| Accent | `#0EA5A4` |
| Success / Warning / Danger | `#16A34A` / `#D97706` / `#DC2626` |
| Spacing | 4, 8, 12, 16, 24, 32, 48 px |
| Type scale | 12, 14, 16, 20, 28, 40 px (Inter) |
| Radius | 12 px |

All tokens are CSS custom properties defined on `:root`, with dark values under `prefers-color-scheme` and a manual theme toggle.

## Deliverables

- Design system website (this repo)
- PDF guidelines
- Component screenshots
- Persona, wireframes, hi-fi mockups and design rationale

## Tools and tech

HTML5, CSS3 (custom properties, grid, flexbox), vanilla JavaScript. Designed using Figma-style principles: tokens, variants, Auto Layout thinking and WCAG AA contrast.

## Author

Vikitha A S, UX/UI Design Internship
