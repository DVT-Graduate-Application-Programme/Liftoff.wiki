# Theming Guide

This guide explains how theming works in this project and how to update or add themes. It is based on the project's `src/app/globals.css` implementation which uses CSS custom properties and Tailwind token mapping.

## How theming works
- The project defines semantic CSS custom properties (variables) in `:root` for the default (light) theme.
- Dark-mode overrides are provided under the selectors `.dark` and `[data-theme="dark"]`.
- Tailwind-facing tokens are created via `@theme inline` which maps CSS variables to token names (for example `--color-background: var(--background)`).
- Components consume Tailwind utilities and tokens (not hard-coded colors). Switching theme only requires updating the CSS variables.

## File locations
- Main theme file: `src/app/globals.css`
- Token sources (placeholders): `tokens/colors.json`, `tokens/spacing.json`, `tokens/typography.json`
- Theme controller (example): `src/utils/theme.ts`
- Component usage: `src/components/*`

## Themed tokens (overview)
The following semantic tokens are defined and used by components:
- background, foreground, card, card-foreground, popover, popover-foreground
- primary, primary-foreground, secondary, secondary-foreground
- muted, muted-foreground, accent, accent-foreground
- destructive, destructive-foreground
- border, input, ring
- chart-1 .. chart-5
- sidebar, sidebar-foreground, sidebar-primary, sidebar-primary-foreground
- sidebar-accent, sidebar-accent-foreground, sidebar-border, sidebar-ring
- radius, radius-sm..radius-4xl
- Additional brand tokens: color-dvt-midnight, color-dvt-steel, color-dvt-primary, color-dvt-accent, radius-dvt

## Dark mode strategy
- Dark mode is implemented by overriding the same CSS variables used in the default theme.
- Supported toggles:
  - Add the `.dark` class to a root ancestor (commonly `<html>` or `<body>`)
  - Set the attribute `data-theme="dark"` on a root ancestor

Example selectors in `globals.css`:
- Default: `:root { ... }`
- Dark: `.dark, [data-theme="dark"] { ... }`

## How to add or change tokens
1. Add or update the semantic variable in `:root` (default) and in the dark-mode overrides.
2. If you add a new semantic token, add a mapping in the `@theme inline` block if necessary.
3. Use the token throughout components using Tailwind utilities that reference those tokens.

## Minimal examples

### CSS (root + dark)
```css
:root {
  --background: hsl(210 33% 96%);
  --foreground: hsl(222 47% 11%);
  --primary: hsl(199 100% 36%);
  --border: hsl(214 32% 91%);
  --ring: hsl(199 100% 36%);
  --card: hsl(0 0% 100%);
  --card-foreground: hsl(222 47% 11%);
  --radius: 0.875rem;
  /* ...other tokens... */
}

/* Dark overrides */
.dark, [data-theme="dark"] {
  --background: hsl(222 47% 6%);
  --foreground: hsl(210 33% 96%);
  --primary: hsl(199 100% 36%);
  --border: hsl(222 45% 15%);
  --ring: hsl(199 100% 36%);
  --card: hsl(222 45% 10%);
  --card-foreground: hsl(210 33% 96%);
  /* ...other overrides... */
}
```

### Tailwind token mapping (example from `globals.css`)
```css
@theme inline {
  --color-background: var(--background);
  --color-foreground: var(--foreground);
  --color-primary: var(--primary);
  --color-border: var(--border);
  --color-ring: var(--ring);
  --color-card: var(--card);
  --color-card-foreground: var(--card-foreground);
  --radius-md: calc(var(--radius) * 0.8);
  /* ...additional mappings... */
}
```

### Component usage (CSS)
```css
.card {
  background: var(--color-card);
  color: var(--color-card-foreground);
  padding: 1rem;
  border-radius: var(--radius-md);
}

body {
  background: var(--color-background);
  color: var(--color-foreground);
}
```

## How to toggle theme in app code (example)
Use either class-based or attribute-based toggling. Example helper functions:

```ts
const THEME_KEY = 'app_theme';

export function applyTheme(name: string) {
  const root = document.documentElement;
  // remove existing theme-* classes
  root.classList.forEach(c => {
    if (c.startsWith('theme-') || c === 'dark') root.classList.remove(c);
  });
  // If your app uses `.dark` specifically for dark mode:
  if (name === 'dark') {
    root.classList.add('dark');
    root.setAttribute('data-theme', 'dark');
  } else {
    root.classList.remove('dark');
    root.removeAttribute('data-theme');
  }
  localStorage.setItem(THEME_KEY, name);
}

export function loadThemeOnStartup(defaultTheme = 'light') {
  const saved = localStorage.getItem(THEME_KEY);
  const prefersDark = window.matchMedia && window.matchMedia('(prefers-color-scheme: dark)').matches;
  const theme = saved || (prefersDark ? 'dark' : defaultTheme);
  applyTheme(theme);
}
```

Notes:
- The project supports both `.dark` class and `data-theme="dark"` attribute; the helper above sets both for compatibility.
- For SSR, set the appropriate root class/attribute server-side or inline critical CSS variables to avoid flicker.

## Accessibility checklist
- Ensure text color / background color combos meet WCAG AA (4.5:1 for normal text).
- Verify focus states and ring contrast in both light and dark modes.
- Provide a high-contrast theme if needed.

## Troubleshooting
- If tokens don't appear to change:
  - Ensure the root element has the `.dark` class or `data-theme="dark"` attribute when expecting dark mode.
  - Verify no component is using hard-coded colors instead of token-based utilities.
  - For SSR flicker, inline theme choice in the initial HTML head or render root class server-side.

## Checklist before merging theme changes
- [ ] Token file added/updated and documented
- [ ] Theme values updated for both light and dark modes
- [ ] Component references validated (no hard-coded colors)
- [ ] Accessibility contrast checks passed
- [ ] SSR/hydration behavior validated

## Next steps
- Replace token placeholders in this document with references to the actual token files (if you maintain separate JSON token files).
- Add framework-specific code samples (React/Next.js) for SSR integration if desired.
