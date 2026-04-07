# 30 GOD-MODE Frontend Topics for Senior Roles

No basics. No fluff. Pure practical warfare.

---

## TIER 1 — Rendering & Hydration (The Money Topics)

### 1. Hydration Strategies
- Full hydration vs Progressive hydration vs Partial hydration (Astro Islands)
- Resumability (Qwik's approach — zero hydration cost)
- React Server Components — what runs where, serialization boundary
- Hydration mismatch debugging — `suppressHydrationWarning` is a code smell

### 2. Streaming SSR
- `renderToPipeableStream` / `renderToReadableStream`
- Selective hydration with `<Suspense>` boundaries
- Out-of-order streaming — how shells render before data resolves
- Edge SSR (Vercel Edge, Cloudflare Workers) vs Node SSR trade-offs

### 3. React Server Components (RSC) Architecture
- Server vs Client component boundaries — `"use client"` / `"use server"` directives
- Serialization rules — what can/can't cross the boundary
- Server Actions — form mutations without API routes
- RSC payload format vs HTML — how the router patches the DOM

### 4. Static vs Dynamic Rendering Decisions
- ISR (Incremental Static Regeneration) — stale-while-revalidate at build level
- PPR (Partial Prerendering) — static shell + dynamic holes
- On-demand revalidation (`revalidatePath` / `revalidateTag`)
- When SSG breaks: personalization, A/B tests, auth-gated content

---

## TIER 2 — Performance That Actually Ships

### 5. Core Web Vitals — Diagnosis, Not Definition
- INP (Interaction to Next Paint) — long tasks, yield strategies (`scheduler.yield()`)
- LCP debugging — preload scanner, fetchpriority, resource hints
- CLS — layout shift sources: web fonts, dynamic content, images without dimensions

### 6. Bundle Architecture
- Route-based splitting vs component-based splitting — when each wins
- Shared chunks strategy — `splitChunks` optimization, duplication detection
- `modulepreload` vs `prefetch` vs `preload` — browser priority behavior
- Analyzing bundles: source maps explorer, `why-did-you-render`

### 7. Rendering Performance Patterns
- Virtualization (windowing) — `tanstack-virtual`, custom implementations
- `startTransition` and `useDeferredValue` — concurrent rendering in practice
- Offscreen rendering and `content-visibility: auto`
- Avoiding re-renders: `useMemo`/`useCallback` audit, compiler (React Compiler/Forget)

### 8. Image & Asset Strategy
- `<picture>` + `srcset` + `sizes` — art direction vs resolution switching
- AVIF > WebP > JPEG — format negotiation via CDN
- Lazy loading below-the-fold, eager loading LCP image
- Font loading: `font-display: optional` + `preload` eliminates CLS

### 9. Network Performance
- HTTP/2 multiplexing vs HTTP/3 QUIC — how it changes bundling strategy
- Resource hints: `dns-prefetch`, `preconnect`, `prefetch`, `prerender` (Speculation Rules API)
- Service Worker caching strategies — stale-while-revalidate, cache-first, network-first
- `103 Early Hints` — sending preloads before the response

---

## TIER 3 — Architecture Patterns (Interview Differentiators)

### 10. Micro-Frontend Architecture
- Module Federation (Webpack 5 / Rspack) — shared dependencies, version negotiation
- Build-time vs runtime composition — tradeoffs
- Shared state across micro-frontends — event bus, custom events, shared stores
- CSS isolation — Shadow DOM, CSS Modules, naming conventions

### 11. State Machines & Finite Automata in UI
- XState — modeling complex flows (multi-step forms, media players, auth)
- Why `useState` + `useEffect` chains break — impossible states problem
- State charts vs ad-hoc boolean flags

### 12. Optimistic UI & Real-Time Patterns
- Optimistic updates — rollback on failure, conflict resolution
- WebSocket vs SSE vs Long Polling — when to use each
- CRDT basics — collaborative editing (Yjs, Automerge)
- Multiplayer cursors, presence indicators

### 13. API Layer Architecture
- BFF (Backend for Frontend) — aggregating APIs, reducing waterfalls
- GraphQL fragments colocation — data requirements next to components
- `tRPC` — end-to-end type safety without schema duplication
- Parallel data fetching: `Promise.all` vs React Suspense waterfalls vs `loader` patterns

### 14. Error Boundaries & Resilience
- Granular error boundaries — isolating failure to smallest UI unit
- Retry patterns with exponential backoff
- Fallback UIs vs skeleton screens vs nothing — UX tradeoffs
- Dead code detection and graceful degradation

---

## TIER 4 — DX & Tooling Mastery

### 15. Monorepo Architecture
- Turborepo / Nx — task orchestration, caching, affected detection
- Internal packages — shared configs, UI libraries, utilities
- Dependency management — phantom dependencies, hoisting issues

### 16. Design Tokens & Theming Systems
- Token hierarchy: primitive → semantic → component tokens
- Multi-theme support — CSS custom properties, `color-scheme`, dark mode
- Design-to-code pipeline: Figma tokens → Style Dictionary → CSS/JS

### 17. Testing for Seniors
- Component testing with Testing Library — user-event over fireEvent
- MSW (Mock Service Worker) — API mocking at network level
- Visual regression testing — Chromatic, Percy, Playwright screenshots
- Contract testing — frontend-backend API contract validation

### 18. CI/CD for Frontend
- Preview deployments per PR (Vercel/Netlify pattern)
- Bundle size checks in CI — `bundlewatch`, `size-limit`
- Lighthouse CI — automated performance budgets
- Feature flags — LaunchDarkly/Unleash — deploy ≠ release

---

## TIER 5 — Advanced Browser & Runtime

### 19. Web Workers & Off-Main-Thread
- Comlink — RPC over workers
- Moving computation off main thread — parsing, sorting, encryption
- `SharedArrayBuffer` + Atomics — shared memory between threads

### 20. Paint & Composite Optimization
- Layer promotion — `will-change`, `transform: translateZ(0)`
- Avoiding layout/reflow triggers — which CSS properties trigger what
- `requestAnimationFrame` scheduling vs `requestIdleCallback`
- CSS containment — `contain: layout style paint`

### 21. Advanced CSS Architecture
- Container queries — component-level responsiveness
- `@layer` — cascade control in large codebases and design systems
- View Transitions API — native page transition animations
- Scroll-driven animations — `animation-timeline: scroll()`

### 22. Security in Practice
- CSP (Content Security Policy) — nonce-based, hash-based
- Subresource Integrity (SRI) — CDN tamper protection
- Trusted Types — DOM XSS prevention
- `iframe` sandboxing and `postMessage` security

---

## TIER 6 — System Design Scenarios (Asked in Every Senior Loop)

### 23. Design an Infinite Scroll Feed
- Cursor-based pagination vs offset — why cursors win
- Virtualized list + intersection observer
- Cache invalidation on new posts, scroll position restoration

### 24. Design an Autocomplete/Typeahead
- Debounce + abort controller for stale requests
- Keyboard navigation + ARIA for accessibility
- Client-side caching layer, recent searches

### 25. Design a Real-Time Dashboard
- WebSocket connection management — reconnect, backoff
- Data aggregation on frontend vs backend
- Efficient re-rendering — granular subscriptions, not full state

### 26. Design a WYSIWYG/Rich Text Editor
- ContentEditable vs custom rendering (ProseMirror, Slate, Lexical)
- Operational Transform vs CRDT for collaboration
- Plugin architecture, schema-based validation

### 27. Design a Design System
- Component API design — compound components, polymorphic `as` prop
- Versioning & breaking changes strategy
- Documentation-driven development (Storybook)

---

## TIER 7 — Observability & Production

### 28. Frontend Observability
- Real User Monitoring (RUM) — custom performance marks/measures
- Error tracking — Sentry source maps, breadcrumbs, session replay
- Custom metrics — tracking rage clicks, dead clicks, JS errors per session

### 29. A/B Testing Architecture
- Client-side vs edge-side vs server-side splitting
- Flicker prevention — hiding content until variant resolves
- Statistical significance basics — when to call a test

### 30. Incremental Migration Strategies
- Strangler fig pattern — migrating legacy apps route by route
- Running two frameworks simultaneously (e.g., Angular → React)
- Feature parity tracking, dual-rendering validation

---

## Revision Plan

| Week       | Focus                        | Topics |
|------------|------------------------------|--------|
| **Week 1** | Rendering & Hydration        | 1–4    |
| **Week 2** | Performance                  | 5–9    |
| **Week 3** | Architecture                 | 10–14  |
| **Week 4** | System Design + Production   | 23–30  |
| **Ongoing**| Tooling, CSS, Security       | 15–22  |

> **Each topic = 2-3 hours max.** Build a small demo, not a course. If you can explain it to another engineer at a whiteboard with a concrete example, you own it.
