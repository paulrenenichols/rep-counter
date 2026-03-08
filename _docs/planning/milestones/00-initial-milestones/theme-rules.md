# Theme rules

Colors and theme tokens for light and dark mode. Used by Tailwind and any CSS variables we expose. See [ui-rules.md](ui-rules.md) for usage.

---

## Design sense

- **Light:** Energetic, approachable—“You’re here to win—let’s do this.”
- **Dark:** Focused, intense—“Late-night grind—quiet power.”

---

## Light mode

| Role        | Token / value   | Hex       | Usage |
|-------------|-----------------|-----------|--------|
| Primary     | emerald-500     | `#10b981` | Main actions, key UI (e.g. Start, links) |
| Accent      | blue-500        | `#3b82f6` | Secondary emphasis, links, info |
| Background  | gray-50         | `#f9fafb` | Page background |
| Text        | gray-900        | `#111827` | Primary text |
| Text muted  | gray-600        | —         | Secondary text |
| Cards/overlays | white       | `#ffffff` | Panels, drawer, cards |

Tailwind: use `bg-gray-50`, `text-gray-900`, `bg-white`, `text-emerald-500`, `bg-blue-500` (or extend theme in config with named tokens like `primary` / `accent` for consistency).

---

## Dark mode

| Role        | Token / value   | Hex       | Usage |
|-------------|-----------------|-----------|--------|
| Primary     | emerald-400     | `#34d399` | Main actions |
| Accent      | blue-400        | `#60a5fa` | Secondary emphasis |
| Background  | gray-900        | `#111827` | Page background |
| Text        | gray-100        | `#f3f4f6` | Primary text |
| Text muted  | gray-400        | —         | Secondary text |
| Cards/overlays | gray-800     | `#1f2937` | Panels, drawer, cards |

Use `dark:bg-gray-900`, `dark:text-gray-100`, `dark:bg-gray-800`, `dark:text-emerald-400`, etc., with Tailwind’s dark mode (class strategy).

---

## Application

- **Strategy:** `class`-based dark mode. Root element (e.g. `html` or `#root`) gets a class like `dark` when the user chooses dark or “system” and system prefers dark. Toggle writes preference to `localStorage` and sets/removes the class.
- **System preference:** On first load, if no saved preference, use `prefers-color-scheme: dark` to set initial theme.
- **Tokens in code:** Prefer Tailwind theme extension in `tailwind.config` (e.g. `colors.primary`, `colors.accent`) so we can alias these hex values and keep theme-rules as single source of truth.

---

## Typography and spacing

- **Font:** Prefer a clear, modern sans (e.g. system UI stack or Inter / similar). Large, bold for counter and timer; regular for body and list.
- **Spacing:** Generous padding and gaps; rounded corners (e.g. `rounded-lg` or `rounded-xl`) for cards and buttons.
- **Borders:** Subtle in light (e.g. gray-200); subtle in dark (e.g. gray-700) for separation.

---

## Summary

- Light: emerald primary, blue accent, light gray bg, dark text, white cards.
- Dark: softer emerald/blue, dark gray bg, light text, gray-800 cards.
- Persist choice in `localStorage`; respect system preference when “system” is selected.
