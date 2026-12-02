# Conteúdo modularizado

(`adapters.firebase.native.ts` via Metro's `.native.ts` resolution, or a `Platform.OS` switch) so
the **registry, `track` fan-out, consent gate, taxonomy, and `useAnalytics` hook never change**
across platforms. Verify Firebase event-name/parameter restrictions and reserved names for the pinned SDK. Snake_case is this taxonomy convention, not the full provider validation contract. Gate `initFirebaseAnalytics()` on consent (§6) — Firebase also exposes
`setAnalyticsCollectionEnabled(false)` to harden the opt-out.

**Why this shape:** analytics is the _last_ thing that should crash an app. A vendor script that
fails to load, a global that isn't there yet, an adapter that throws on a malformed prop — all are
contained. The registry being exported and mutable makes dispatch unit-testable without mounting any
provider.

---

## 4. The provider + hook (SSR-safe entry)

A `'use client'` context exposes `track` through `useAnalytics()`. Outside a provider (tests,
server) it returns a **no-op**, so instrumented components never throw in isolation.

```tsx
// providers/AnalyticsProvider.tsx
"use client";
import { createContext, useContext, useMemo, type ReactNode } from "react";
import { track as trackEvent } from "@/services/analytics";
import type { AnalyticsEvent } from "@/constants/analytics";

interface AnalyticsContextValue {
  track: (event: AnalyticsEvent, props?: Record<string, unknown>) => void;
}
const AnalyticsContext = createContext<AnalyticsContextValue | null>(null);

export function AnalyticsProvider({ children }: { children: ReactNode }) {
  // Stable context value avoids context-identity updates; other renders still occur.
  const value = useMemo<AnalyticsContextValue>(
    () => ({ track: trackEvent }),
    [],
  );
  return (
    <AnalyticsContext.Provider value={value}>
      {children}
    </AnalyticsContext.Provider>
  );
}

const NOOP: AnalyticsContextValue = { track: () => undefined };
export function useAnalytics(): AnalyticsContextValue {
  return useContext(AnalyticsContext) ?? NOOP; // safe outside a provider / on server
}
```

```tsx
// a tracked leaf — Server Components can't use the hook, so wrap in a thin client component
"use client";
export function TrackedGithubLink({ href, children }: Props) {
  const { track } = useAnalytics();
  return (
    <a
      href={href}
      onClick={() => track(ANALYTICS_EVENTS.GITHUB_CLICK, { url: href })}
    >
      {children}
    </a>
  );
}
```

The provider does **no work during render** — `track` is stable and adapters guard their own
`window` access — but still verify the framework-specific client boundary and actual initialization effects.

---

## 5. Real-user Core Web Vitals (the lab/field loop)

Report field vitals through the **same fan-out**. This is the complement to the lighthouse skill:
the lab gate sets the budget; the field tells you whether real users hit it.

```ts
// services/analytics/web-vitals.ts
import { onLCP, onINP, onCLS, onFCP, onTTFB, type Metric } from "web-vitals";
import { ANALYTICS_EVENTS } from "@/constants/analytics";
import { track } from "./track";

export function reportWebVitals(): void {
  const send = (m: Metric) =>
    track(ANALYTICS_EVENTS.WEB_VITAL, {
      name: m.name, // LCP | INP | CLS | FCP | TTFB
      value: m.value, // native units: CLS dimensionless; others milliseconds
      rating: m.rating, // good | needs-improvement | poor
      id: m.id,
    });
  onLCP(send);
  onINP(send);
  onCLS(send);
  onFCP(send);
  onTTFB(send);
}
```

- Call `reportWebVitals()` once on the client (e.g. in the analytics provider's effect, or Next.js `useReportWebVitals`).
- For field Core Web Vitals, assess LCP ≤2500ms, INP ≤200ms and CLS ≤0.1 at the relevant 75th percentile; do not compare a CLS×1000 value to0.1 or treat a single observation as the population. Lighthouse does not directly measure real-user INP.
- Lab budget green + field "poor" = a gap between your test conditions and real devices/networks — exactly what field RUM exists to reveal.

---

## 6. Consent and privacy gating

Telemetry fires only after opt-in, checked **once at the fan-out boundary** (§3) — not duplicated at
every call site.

```ts
// services/analytics/consent.ts
let granted = false; // hydrate from a stored consent cookie/localStorage on init
export function setConsent(value: boolean): void {
  granted = value;
}
export function hasConsent(): boolean {
  return granted;
}
```

**Hard rules:**

- `track()` early-returns when consent is absent — no events, no vitals, no error PII before opt-in.
- Keep `props` PII-light: ids and enums, not emails/names/free text. Treat anything user-entered as sensitive.
- Respect "Do Not Track" / regional regimes (GDPR/CCPA) by defaulting consent to `false` where required.
- Error reports must scrub PII before leaving the device.

---

## 7. Error reporting at boundaries

Caught render errors and unhandled rejections go through the same fan-out (or a dedicated Sentry
adapter), at **deliberate boundaries** — not a global swallow.

```tsx
// error/ErrorBoundary.tsx (essence)
componentDidCatch(error: Error, info: ErrorInfo) {
  track(ANALYTICS_EVENTS.CLIENT_ERROR, {
    error_code: classifyKnownError(error), // allowlisted code, not raw error message
    boundary: "route", // bounded label, not a raw component stack
  }); // or sentryAdapter(error, info)
}
```

- Place boundaries at route/segment level (per the frontend-architecture page-directory model), so a crash degrades one surface, not the app.
- Pair with the data layer's typed `ApiError` (frontend-data-contracts §6): report _unexpected_ errors; expected ones (validation, 404) are handled, not reported as crashes.

---

## 8. Provider & framework adapters

The taxonomy + fan-out are constant; each provider needs a pinned-version adapter and its own initialization, opt-out and payload controls.

| Provider               | Adapter call                                                                 |
| ---------------------- | ---------------------------------------------------------------------------- |
| **Firebase (web)**     | `logEvent(analytics, name, props)` (`firebase/analytics`, lazy browser init) |
| **Firebase (RN/Expo)** | `analytics().logEvent(name, props)` (`@react-native-firebase/analytics`)     |
| **GA4**                | `window.gtag("event", name, props)`                                          |
| **Microsoft Clarity**  | `window.clarity("event", name)`                                              |
| **PostHog**            | `window.posthog?.capture(name, props)`                                       |
| **OpenPanel**          | `op("track", name, props)` or `op.track(name, props)`                        |
| **Sentry**             | `Sentry.captureException(error)` (error adapter)                             |

| Framework                | Wiring                                                                                                                                                                                                                                                                                                                                                        |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Next.js**              | `AnalyticsProvider` in the root layout (client boundary); call `initFirebaseAnalytics()` in a client effect; vitals via `useReportWebVitals`.                                                                                                                                                                                                                 |
| **React + Vite / Remix** | provider at app root; `initFirebaseAnalytics()` + `reportWebVitals()` in a top-level effect.                                                                                                                                                                                                                                                                  |
| **Expo / React Native**  | swap the web-vitals source for RN performance APIs and the web provider scripts for native SDKs (**`@react-native-firebase/analytics`**, Amplitude, PostHog-RN); the **taxonomy, `track` fan-out, consent gate, and `useAnalytics` hook are unchanged**. The Firebase adapter is the same shape — it guards the native module instead of `window` (see §3.1). |

---

## 9. Conventions checklist (enforce in review)

- [ ] Event names are canonical constants with a union type — zero inline event strings.
- [ ] `track()` is the single entry point; reached via `useAnalytics()` (no-op outside a provider/SSR).
- [ ] Every adapter guards its provider global and no-ops when absent or on the server.
- [ ] Each adapter call is individually try/caught — one provider can't break the app or the others.
- [ ] Consent is checked once at the fan-out; nothing fires before opt-in.
- [ ] `props` are PII-light (ids/enums, not emails/names); error reports scrub PII.
- [ ] Real-user Web Vitals report through the same fan-out, with native units and a declared field population.
- [ ] Error boundaries are placed per route/segment and report unexpected errors only.
- [ ] The provider does no render-time work; the context value is memoized/stable.
- [ ] Mutating the adapter registry (tests) is the dispatch-observation seam — no real provider mounted in tests.

---

## 10. How to apply this skill

**Adding analytics to a project:** create `constants/analytics.ts` (taxonomy), `services/analytics/`
(track + adapters + consent), and `AnalyticsProvider`. Mount the provider at the root; wrap tracked
leaves in thin client components.

**Adding an event:** add a constant to `ANALYTICS_EVENTS`, then `track(ANALYTICS_EVENTS.NEW_ONE, props)`
at the interaction. Never inline the string.

**Wiring Firebase Analytics (web + RN):** add a `firebaseAdapter` to the registry using the
platform-resolved files in §3.1 (`firebase/analytics` on web behind a lazy browser-only
`initFirebaseAnalytics()`; `@react-native-firebase/analytics` on native). Gate init on consent. The
taxonomy and fan-out are untouched — Firebase is just one more entry in `analyticsAdapters`.

**Closing the lab/field loop:** wire `reportWebVitals()` and compare field ratings against the
lighthouse skill's budgets; investigate any "lab green / field poor" gap.

**Reviewing observability:** run the checklist in §9. The highest-value catches are inline event
strings (taxonomy drift), an un-guarded adapter (a provider that can crash the app), and telemetry
firing before consent.

---

## Publishing / installing this skill

This skill follows the Anthropic `SKILL.md` format and is portable across agents.

1. Keep it under `skills/frontend-observability/SKILL.md` in a public GitHub repo.
2. Keep the frontmatter `name` and high-signal `description` — discovery indexes match against it.
3. Install with: `npx skills add <org>/<repo> --skill "frontend-observability"`.
4. Non-`SKILL.md` agents can be pointed here from `AGENTS.md` / `CLAUDE.md`; Kiro can mirror it as a steering file.

## Limitations

- Use this skill only when the task clearly matches its upstream source and local project context.
- Verify commands, generated code, dependencies, credentials, and external service behavior before applying changes.
- Do not treat examples as a substitute for environment-specific tests, security review, or user approval for destructive or costly actions.
