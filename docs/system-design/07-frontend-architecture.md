# 07 · Frontend architecture

## Rendering model

Next.js App Router components are **Server Components by default**. They run
on the server, can call services directly, and send HTML plus a small
payload. Only components that need the browser (state, effects, event
handlers, `window`) are **Client Components** (`"use client"`).

```mermaid
flowchart TB
  subgraph Server
    L[Root layout<br/>fonts, theme script, shell]
    P[Page: /study/flashcards/setId<br/>getSession, getSet]
  end
  subgraph Client
    N[Navbar: scroll + pathname]
    T[Theme toggle]
    F[FlashcardStudy<br/>useFlashcardStudy, useSwipeCard]
  end
  L --> N
  L --> T
  L --> P
  P -->|words as props| F
```

Push `"use client"` as far down the tree as possible. The page fetches the
words on the server and passes them as props; only the interactive study
widget ships JavaScript.

| Put it in… | When |
|---|---|
| Server Component | Reads data, renders mostly static UI |
| Client Component | Needs state, effects, event handlers, browser APIs |
| Custom hook | Screen state and actions for one interactive widget |
| `src/lib` pure function | Any rule or maths: swipe threshold, scoring, shuffling, formatting |

## Design tokens

```mermaid
flowchart LR
  T[":root / html.dark<br/>--st-fg, --st-bg, --st-muted,<br/>--st-border, --st-green, --st-accent"] --> TH["@theme inline<br/>--color-foreground: var(--st-fg) …"]
  TH --> TW["Tailwind classes<br/>text-foreground, bg-background"]
  T --> CC["Component classes<br/>.btn-dark, .btn-outline"]
```

| Token | Light | Dark | Use |
|---|---|---|---|
| `--st-fg` | `#0c0c0c` | `#e2e4ef` | Main text |
| `--st-bg` | `#ffffff` | `#0d0f18` | Page background |
| `--st-muted` | `#6b6b6b` | `#7a88a8` | Secondary text |
| `--st-border` | `rgba(0,0,0,.09)` | `rgba(255,255,255,.07)` | Borders |
| `--st-green` | `#15803d` | `#15803d` | Success |
| `--st-accent` | `#1e40af` | `#1e40af` | Links and info |

Fonts: IBM Plex Sans (body), Spectral (display), IBM Plex Mono (labels, code).

Rules: every colour comes from a token; no inline styles; no hex values in
components. A new colour is a new token with a light and a dark value, both
checked for contrast.

## Theme without a flash

```mermaid
sequenceDiagram
  participant B as Browser
  participant H as head inline script
  participant R as React

  B->>H: Parse <head>
  H->>H: saved = localStorage.theme (try/catch)
  H->>H: dark = saved ? saved === "dark" : matchMedia(prefers dark)
  H->>B: document.documentElement.classList.toggle("dark", dark)
  B->>B: First paint, already in the right theme
  B->>R: Hydrate (toggle reads the class, not the other way round)
```

The script must be tiny, synchronous and in `<head>`. Add
`suppressHydrationWarning` to `<html>` because its class differs between the
server HTML and the client.

## Interactive widgets as hook + pure helper

The flashcard screen is the model for every interactive screen:

| Piece | Owns | Tested by |
|---|---|---|
| `src/lib/swipe.ts` | Threshold maths: given drag distance and card width, is it "know", "learning" or "snap back"? | Unit tests |
| `src/hooks/use-swipe-card.ts` | Pointer events, drag offset | Hook tests or manual |
| `src/hooks/use-flashcard-study.ts` | Index, flipped, results, finish, calling the APIs | Hook tests with mocked `fetch` |
| `src/lib/haptics.ts` | `navigator.vibrate` if supported and motion allowed | Unit tests |
| The component | Rendering and wiring keys to actions | Manual: keyboard, screen reader, phone |

## Mobile first

Most learners use low-end Android phones on mobile data.

| Concern | Practice |
|---|---|
| Layout | Design at 360px, then add `md:` and `lg:` rules |
| Navigation | Bottom tab bar under 768px, respecting `env(safe-area-inset-bottom)` |
| Touch | Targets at least 44 × 44px; swipe with `touch-action: pan-y` so vertical scroll still works |
| Motion | Animate `transform` and `opacity` only; respect `prefers-reduced-motion` |
| Weight | Few client components, no UI kits or animation libraries, `next/font`, `next/image` |
| Network | Optimistic updates; never block the next card on a request |

## Accessibility checklist

- Real `<button>` and `<a>` elements, never clickable `<div>`s
- Visible focus on every interactive element, in both themes
- `aria-current="page"` on the active nav item
- `aria-live` for feedback (quiz result, card side, timer milestones)
- Labels on every input; errors linked with `aria-describedby`
- Information never by colour alone
- Contrast: WCAG AA (4.5:1 text, 3:1 large text and UI parts) in light and dark
- Test with keyboard only, and with TalkBack (Android) or VoiceOver once per task

## Performance budget

| Metric | Target |
|---|---|
| Lighthouse performance and accessibility | > 90 (accessibility ≥ 95 on `/`) |
| Largest Contentful Paint | < 2.5 s on a mid-range phone |
| Cumulative Layout Shift | < 0.1 (fonts via `next/font` help) |
| Dashboard data | < 1 s on the demo |
