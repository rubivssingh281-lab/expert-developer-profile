# Local-First Web Architecture, Partial Prerendering (PPR) & Tailwind CSS v4

Authoritative guide for Next.js Partial Prerendering streaming shells, CSS-first Tailwind v4 design systems, and local-first optimistic UI synchronization in the browser.

---

## 1. Partial Prerendering (PPR) & Streaming Suspense Boundaries

Combine static CDN edge speed with dynamic personalized content on the same route using React `<Suspense>` boundaries:
- The static shell (navigation, layout, skeleton chrome) renders instantaneously from the Edge CDN.
- Personalized data streams into `<Suspense fallback={<Skeleton />}>` slots without blocking Time to First Byte (TTFB).

---

## 2. Tailwind CSS v4 (CSS-First Configuration)

Tailwind v4 eliminates legacy `tailwind.config.js` boilerplate in favor of native CSS `@import "tailwindcss";` and `@theme` design tokens powered by the Rust Oxide engine:

```css
/* app/globals.css */
@import "tailwindcss";

@theme {
  --color-brand-primary: oklch(0.58 0.21 262);
  --color-surface-card: oklch(0.99 0.005 260);
  --font-display: "Inter", system-ui, sans-serif;
  --radius-card: 0.75rem;
}
```

---

## 3. Local-First Optimistic UX (`useOptimistic`)

Treat network mutations as background synchronization rather than blocking the UI thread. Pair React 19 `useOptimistic` with idempotent Server Actions (or IndexedDB/OPFS local caches for offline resilience) so interactions settle in `< 16ms`:

```tsx
"use client";

import { useOptimistic } from "react";
import { toggleTaskAction } from "@/actions/task.actions";

export function TaskToggle({ id, initialDone, label }: { id: string; initialDone: boolean; label: string }) {
  const [optimisticDone, setOptimisticDone] = useOptimistic(initialDone);

  async function handleToggle() {
    setOptimisticDone(!optimisticDone);
    await toggleTaskAction(id, !optimisticDone);
  }

  return (
    <button type="button" onClick={handleToggle} aria-pressed={optimisticDone} className="flex items-center gap-2">
      <span>{optimisticDone ? "[x]" : "[ ]"}</span>
      <span>{label}</span>
    </button>
  );
}
```
