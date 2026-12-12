# Phase 1: foundations (Week 2)

Tasks 1 and 2, in Week 2 alongside Audits 2 and 3. By the end of the week
your lab looks like Doshomik, works in both themes, and has the navigation
every page will use.

System design chapter for this phase:
[07 Frontend architecture](../system-design/07-frontend-architecture.md).

---

## Task 1: Design system

### Learn first

1. **Next.js App Router basics:** `src/app/`, `layout.tsx` vs `page.tsx`, Server Components by default
2. **CSS custom properties** and the cascade: a token defined on `:root`, overridden on `html.dark`
3. **Tailwind v4:** CSS-first config, `@import "tailwindcss"`, `@theme inline` to expose your tokens as utilities
4. **`next/font`:** self-hosted fonts, CSS variables for font families, no layout shift
5. **The theme flash problem:** React hydrates after the first paint, so a theme set in `useEffect` arrives too late
6. **`localStorage` and `prefers-color-scheme`:** saved choice first, system setting second
7. **Contrast:** WCAG AA (4.5:1 for normal text, 3:1 for large text)

### Read

- [Next.js: Project structure](https://nextjs.org/docs/app/getting-started/project-structure) and [Layouts and pages](https://nextjs.org/docs/app/getting-started/layouts-and-pages)
- [Tailwind: Theme variables](https://tailwindcss.com/docs/theme)
- [Next.js: Font optimization](https://nextjs.org/docs/app/getting-started/fonts)
- [MDN: Using CSS custom properties](https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties)
- [WebAIM contrast checker](https://webaim.org/resources/contrastchecker/)

### In the real system

| File | Look for |
|---|---|
| `src/app/globals.css` | The `--st-*` tokens, the `html.dark` block, the `@theme inline` mapping |
| `src/app/layout.tsx` | How the three fonts are loaded and the inline theme script in `<head>` |

### Build order

1. `create-next-app` with TypeScript, Tailwind, ESLint, App Router, `src/`; deploy the empty app to Vercel first
2. Tokens in `globals.css` (light on `:root`, dark on `html.dark`) and the `@theme inline` mapping
3. Fonts with `next/font`, exposed as CSS variables
4. The blocking theme script in `<head>`
5. The toggle (a Client Component) that flips the class and saves the choice
6. The style-guide page; check contrast of every text/background pair

### Self-check

- Why must the theme script run before the body paints, and why can't it be a React effect?
- What does `suppressHydrationWarning` on `<html>` do, and why is it needed here?
- What happens on first visit when nothing is saved in `localStorage`?
- How does `bg-background` end up reading `--st-bg`?
- Why do we keep colours in tokens instead of writing hex values in components?

### Common mistakes

- Setting the theme in `useEffect`: works, but flashes white on every reload
- Hard-coding colours in components, so dark mode misses some of them
- A toggle built from a `<div>` with `onClick`: not reachable by keyboard, no accessible name
- Forgetting that `localStorage` can throw (private mode): wrap it in `try`/`catch`

### Stretch

- A third "system" option in the toggle that follows OS changes live (`matchMedia` listener)
- A `prefers-reduced-motion` rule that turns off the body colour transition

---

## Task 2: App shell

### Learn first

1. **Layouts that persist:** the shell lives in the root layout so it does not re-render on navigation
2. **Client vs Server Components:** only the parts that need scroll position or the current path are client code
3. **`usePathname`** to mark the active link, and `aria-current="page"`
4. **Scroll listeners** done cheaply: passive listeners, a boolean state, no work on every pixel
5. **Mobile layout:** `position: fixed` tab bar, `env(safe-area-inset-bottom)`, `viewport-fit=cover`
6. **Motion preferences:** `@media (prefers-reduced-motion: reduce)`
7. **Single source of truth:** one nav array used by two components
8. **Not-found handling:** `not-found.tsx` and `notFound()`

### Read

- [Next.js: Linking and navigating](https://nextjs.org/docs/app/getting-started/linking-and-navigating)
- [Next.js: `not-found.js`](https://nextjs.org/docs/app/api-reference/file-conventions/not-found)
- [MDN: `env()`](https://developer.mozilla.org/en-US/docs/Web/CSS/env)
- [WAI-ARIA APG: Landmarks](https://www.w3.org/WAI/ARIA/apg/practices/landmark-regions/)
- [Lighthouse accessibility scoring](https://developer.chrome.com/docs/lighthouse/accessibility/scoring)

### In the real system

| File | Look for |
|---|---|
| `src/components/Navbar.tsx` | The scroll threshold and how the "pill" class is applied |
| `src/components/MobileTabBar.tsx` | Fixed positioning, safe area, active tab |
| `src/lib/mobile-nav.ts` | Nav items kept as data, outside the components |
| `src/components/Footer.tsx` | Bottom padding so the tab bar never covers content |

### Build order

1. The nav items array in `src/lib/`
2. A static navbar and footer in the root layout
3. The mobile tab bar, then hide desktop links under 768px
4. The scroll "pill" effect with a reduced-motion fallback
5. `aria-current`, focus styles, skip link
6. The public pages and `not-found.tsx`; check 360px width for sideways scroll

### Self-check

- Why does the navbar need `"use client"` but the footer does not?
- How do you stop the scroll handler from re-rendering on every pixel?
- What is the safe area, and on which phones does it matter?
- Why is the nav array in `src/lib/` and not inside `Navbar.tsx`?
- What does a screen reader announce for your current tab?

### Common mistakes

- Animating `width`/`height`/`top` instead of `transform` and `opacity`, which janks on low-end phones
- Footer content hidden behind the fixed tab bar
- Horizontal scroll at 360px caused by a fixed-width element or a long word
- Tab bar icons without visible text labels

### Stretch

- Hide the tab bar while the on-screen keyboard is open
- A "skip to content" link that becomes visible on focus

---

## End of Phase 1 checklist

- [ ] Both tasks submitted on the board
- [ ] Lighthouse accessibility ≥ 95 on `/`
- [ ] You can explain the [Apprentice skills](../roadmap/skills.md#apprentice-tasks-12-accepted)

Next: [Phase 2: data and auth](../week-5/learning-path.md).
