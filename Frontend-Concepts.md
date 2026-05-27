# Ultimate Lead/Expert Frontend Checklist
# 1. [Javascript concepts](https://github.com/rs-hash/EXPERT/wiki/JS-CONCEPTS-ANSWERS)
1. Execution Model
1. Execution Context
1. Call Stack
1. Memory (stack vs heap)
1. Garbage Collection
1. Scope and Closures
> 1. Block / Function Scope
> 1. Lexical Scope
> 1. Closure Patterns
> 1. Memory Leak via Closure
1. this & Binding
> 1. Default / Implicit / Explicit / New Binding
> 1. Arrow vs Regular Functions
1. Object Model & OOP
> 1. Prototype Chain
> 1. Classes vs Functions
> 1. Encapsulation / Inheritance / Polymorphism
> 1. Composition Patterns
1. Functional Programming
> 1. map / filter / reduce
> 1. Currying
> 1. Composition
> 1. Async & Concurrency
> 1. Event Loop
> 1. Microtask vs Macrotask
> 1. Promises
> 1. async/await
> 1. Race Conditions
> 1. AbortController
1. Must Implement
> 1. Debounce / Throttle
> 1. Deep Clone
> 1. Memoization
> 1. Promise APIs
> 1. Event Emitter (Pub/Sub)
> 1. Concurrency Limiter
1. Advanced JS Topics
> 1. Generators & Iterators
> 1. Proxy & Reflect API
> 1. Symbols & well-known symbols
> 1. BigInt / Advanced number handling
> 1. Temporal API
> 1. Optional chaining / Nullish coalescing
> 1. Event loop internals (task queue, job queue)
> 1. Memory optimization patterns & WeakMap / WeakSet
> 1. WebAssembly basics
> 1. Object pooling

***

# 2. Browser & DOM
1. DOM Fundamentals & Manipulation
1. DOM Tree
1. Rendering Pipeline
> 1. Layout / Reflow
> 1. Paint / Composite
1. Events System
> 1. Capturing / Bubbling
> 1. Event Delegation
1. Browser APIs
> 1. IntersectionObserver, ResizeObserver, MutationObserver
> 1. LocalStorage / SessionStorage
> 1. WebSockets
> 1. Service Workers / PWA caching
> 1. Web Workers / Shared Workers / OffscreenCanvas
1. Advanced Browser Topics
> 1. Shadow DOM / Web Components
> 1. Critical Rendering Path & Resource Hints
> 1. Performance APIs (PerformanceObserver, LongTask API)
> 1. Navigation Timing / Resource Timing API
> 1. HTTP/2, HTTP/3 optimizations
> 1. Prefetch / Preload / Preconnect
> 1. CSSOM & JS interaction for optimization

***

# 3. React

1. Core

> 1. Functional Components
> 1. Hooks: useState, useEffect, useRef

1. Advanced Hooks

> 1. useMemo, useCallback, useReducer, custom hooks

1. Internals

> 1. Reconciliation
> 1. Fiber
> 1. Rendering lifecycle

1. State Management

> 1. Context API
> 1. Redux / Zustand
> 1. React Query / Server state

1. Patterns

> 1. Container vs Presentational
> 1. Compound Components
> 1. Controlled vs Uncontrolled

1. Advanced React Topics

> 1. Concurrent React / Suspense / Lazy hydration
> 1. Server Components (RSC)
> 1. Error Boundaries & Advanced Error Handling
> 1. Profiler API
> 1. React Portals
> 1. StrictMode advanced usage
> 1. SSR hydration issues & pitfalls
> 1. Memoization pitfalls (stale closures, reference equality)

***

# 4. UI Architecture
1. Component design, Reusability, Separation of Concerns
1. Design System
1. Atomic Design
1. Theming
1. App Architecture
1. Feature-based structure
1. Microfrontend
1. API Layer Separation
1. Advanced Topics
1. Microfrontend communication patterns (iframe, module federation, events)
1. State co-location vs lifting
1. Responsive & adaptive design strategies
1. CSS-in-JS patterns (Emotion, Styled-components)
1. UI composition patterns beyond atomic
1. Design tokens & scaling

***

# 5. Data Transformation
1. Basic: map / filter / reduce, groupBy, flatten, deduplication
1. Complex: Normalize API responses, Tree → Flat data
1. Advanced: Immutable.js / Immer patterns, Streaming / incremental transformations, Observables / RxJS, Complex tree diffing algorithms


***

# 6. Performance Engineering

1. React Optimization

> 1. Memoization
> 1. Avoid unnecessary re-renders

1. Frontend Optimization

> 1. Lazy Loading
> 1. Code Splitting
> 1. Virtualization
> 1. Debounce / Throttle

1. Advanced Topics

> 1. Chrome DevTools / Lighthouse profiling
> 1. Virtual DOM diff optimization
> 1. Idle callbacks / requestIdleCallback
> 1. Web Vitals monitoring (LCP, FID, CLS)
> 1. Critical CSS extraction / Tree shaking / Bundle analysis
> 1. Resource prioritization (fonts, images, scripts)
> 1. Intersection-based lazy loading

***

# 7. UI Component System

1. Core UI

> 1. Modal, Dropdown, Tabs, Accordion

1. Advanced UI

> 1. Autocomplete, Multi-select, Date Picker, Tree View

1. Complex Systems

> 1. Infinite scroll, Virtualized list, Kanban board, Chat UI, Dashboard

1. Advanced Component Topics

> 1. Drag-and-drop implementations
> 1. Context-aware components
> 1. Multi-level nested menus
> 1. Accessibility for complex components

***

# 8. System Design

1. Applications

> 1. Netflix, Chat system, Data Dashboard, Large tables

1. Core Concepts

> 1. Caching strategy
> 1. Pagination vs infinite scroll
> 1. Optimistic UI
> 1. Request deduplication
> 1. Error handling

1. Advanced System Design

> 1. Offline-first architecture / IndexedDB caching
> 1. Event sourcing patterns
> 1. WebSockets / SSE scaling considerations
> 1. Rate limiting & backoff strategies
> 1. GraphQL / gRPC client considerations
> 1. CDN & cache invalidation strategies
> 1. Observability & logging in frontend
> 1. Distributed frontend architecture / Microfrontends at scale
> 1. Frontend-side state event replay & time travel debugging

***

# 9. Testing
1. Unit Testing
1. Integration Testing
1. Mocking APIs
1. Edge Cases

1. Advanced Testing

> 1. E2E (Cypress / Playwright)
> 1. Visual Regression (Percy, Chromatic)
> 1. Performance Testing (Lighthouse CI)
> 1. Accessibility Testing (axe-core, pa11y)
> 1. Mutation Testing & Test Coverage Analysis

***

# 10. Accessibility
1. ARIA Roles
1. Keyboard Navigation
1. Semantic HTML

1. Advanced Accessibility

> 1. Focus management in SPAs
> 1. Screen reader testing & advanced ARIA patterns
> 1. Dynamic content updates & live regions
> 1. High contrast / dark mode support


***

# 11. Security
1. XSS, CSRF, Input Sanitization, Secure storage

1. Advanced Security

> 1. Content Security Policy (CSP)
> 1. Subresource Integrity (SRI)
> 1. OAuth / JWT handling
> 1. Secure cookies & SameSite attributes
> 1. Clickjacking prevention
> 1. Secure headers (Referrer-Policy, Feature-Policy)
> 1. Advanced token refresh strategies
> 1. Frontend-side encryption & secrets handling

***

# 12. Networking
1. HTTP / HTTPS basics, REST APIs, Fetch / XMLHttpRequest, AbortController
1. CORS & preflight requests
1. WebSockets / SSE basics
1. Polling vs streaming

1. Advanced Networking

> 1. Rate limiting & throttling
> 1. Retry / backoff strategies
> 1. CDN & edge caching considerations
> 1. GraphQL / Apollo / Relay
> 1. Offline & slow network handling
> 1. HTTP/2 & HTTP/3 features
> 1. Prefetch / preload / server push

***

# 13. Tooling & DevOps
1. NPM / Yarn, Module resolution, Tree shaking
1. Webpack / Vite / Rollup basics
1. ESLint / Prettier / Code formatting
1. Git workflows (branching, PRs, merging)

1. Advanced Tooling

> 1. CI/CD pipelines for frontend
> 1. Automated deployment & build optimizations
> 1. Feature flags / environment config management
> 1. Source maps & error reporting (Sentry, LogRocket)
> 1. Monorepo tooling (Nx, Turborepo, Lerna)
> 1. Advanced bundling & caching strategies
> 1. Frontend observability & analytics


***

# 14. Monitoring & Observability
1. Frontend Monitoring Tools: Sentry, LogRocket, Raygun, Rollbar, Bugsnag
1. Metrics & Dashboards: Grafana, Kibana, Datadog, Prometheus, New Relic
1. Real-time Logging & Tracing: Console + remote logging, network tracing, user session replay, performance metrics (FPS, LCP, FID, CLS)
1. Error Handling & Alerts: Aggregation, automated alerts via Slack/Email/Teams
1. Advanced Observability Patterns: Correlating frontend & backend traces, Real-user monitoring (RUM), Synthetic monitoring, Anomaly detection & proactive performance tuning
