---
name: ui-component-libraries
description: "React UI component libraries from Vincent's bookmarks: Sonner toasts, cmdk command menu, Input OTP, NumberFlow, Embla Carousel, dnd-kit, React Day Picker, React Dropzone, TanStack Table and Floating UI. Use when choosing or implementing toasts, command palettes, OTP inputs, animated numbers, carousels, drag and drop, date pickers, uploads, data tables, tooltips, popovers or menus."
---

# UI Component Libraries

- Source: Vincent's X bookmarks, installed 2026-12-25 as an adapted instructions-only index skill. Every bookmarked item in this group is listed below with its URL. No upstream code, scripts, hooks, binaries, assets, templates or premium/paid text was copied or run.
- Ten bookmarked UI repos, indexed so the right primitive is picked first instead of hand-rolling complex interaction or accessibility behaviour.

## When and how to use
- Pick by interaction, not fashion: toast vs inline error, palette vs search page, carousel vs grid, table vs cards. One library per job; do not stack overlapping primitives.
- Before coding, check the current official docs/API, licence, maintenance, bundle size and React/framework version compatibility; install only with Vincent's approval, pinned version.
- Design every state: empty, loading, error, disabled, long content, small screens; test keyboard, focus order, labels/live regions and reduced-motion.
- Keep Vincent's visual standard: realistic, world-class, sharp text, simple solid backgrounds, no overflow; restyle primitives with tokens rather than shipping default demo looks.

## Items (10)

### 1. emilkowalski/sonner
- URL: https://github.com/emilkowalski/sonner
- Purpose: Toast notifications for React, by Emil Kowalski (see also existing emilkowalski_skills skill).
- When/how: Use for success/error/info toasts in React products; keep messages short, actionable, and timed so they can be read; pair with inline errors for form problems, not toasts alone.
- Caution: Verify the repo licence, current version/API, maintenance and bundle size before installing; install only with Vincent's approval from the official package/repo, pinned version, and keep attribution. Check keyboard, focus, labels/live regions, reduced-motion and mobile behaviour in the real build; do not ship on demo behaviour alone.

### 2. dip/cmdk
- URL: https://github.com/dip/cmdk
- Purpose: Command menu (Cmd+K palette) component for React.
- When/how: Use for keyboard-first search/navigation/action palettes in dashboards and tools; index real routes/actions, group results, show shortcuts, and test empty/loading states.
- Caution: Verify the repo licence, current version/API, maintenance and bundle size before installing; install only with Vincent's approval from the official package/repo, pinned version, and keep attribution. Check keyboard, focus, labels/live regions, reduced-motion and mobile behaviour in the real build; do not ship on demo behaviour alone.

### 3. guilhermerodz/input-otp
- URL: https://github.com/guilhermerodz/input-otp
- Purpose: One-time-password / verification code input for React.
- When/how: Use for OTP entry in auth flows; support paste, auto-advance, SMS autofill attributes where appropriate, clear error and resend states, and never log or echo codes.
- Caution: Verify the repo licence, current version/API, maintenance and bundle size before installing; install only with Vincent's approval from the official package/repo, pinned version, and keep attribution. Check keyboard, focus, labels/live regions, reduced-motion and mobile behaviour in the real build; do not ship on demo behaviour alone. Never ask Vincent or a user to paste a real OTP into chat or a demo.

### 4. barvian/number-flow
- URL: https://github.com/barvian/number-flow
- Purpose: Animated number transitions for React (prices, counters, metrics).
- When/how: Use for KPI, price and counter changes where the change itself matters; format currency/locale correctly, avoid animating essential values so fast they cannot be read, and provide the final value to assistive tech.
- Caution: Verify the repo licence, current version/API, maintenance and bundle size before installing; install only with Vincent's approval from the official package/repo, pinned version, and keep attribution. Respect prefers-reduced-motion and never animate invented metrics.

### 5. davidjerleke/embla-carousel
- URL: https://github.com/davidjerleke/embla-carousel
- Purpose: Lightweight, extensible carousel/slider engine for web frameworks.
- When/how: Use for product galleries, testimonial and card sliders; add visible controls, keyboard support, pause for autoplay, and real images with alt text; test touch and overflow on small screens.
- Caution: Verify the repo licence, current version/API, maintenance and bundle size before installing; install only with Vincent's approval from the official package/repo, pinned version, and keep attribution. Check keyboard, focus, labels/live regions, reduced-motion and mobile behaviour in the real build; do not ship on demo behaviour alone.

### 6. clauderic/dnd-kit
- URL: https://github.com/clauderic/dnd-kit
- Purpose: Drag and drop toolkit for React (sortable lists, boards, builders).
- When/how: Use for kanban boards, reorderable lists and builders; always provide a keyboard/non-drag alternative, clear drop indicators, and persist order from real state.
- Caution: Verify the repo licence, current version/API, maintenance and bundle size before installing; install only with Vincent's approval from the official package/repo, pinned version, and keep attribution. Check keyboard, focus, labels/live regions, reduced-motion and mobile behaviour in the real build; do not ship on demo behaviour alone.

### 7. gpbl/react-day-picker
- URL: https://github.com/gpbl/react-day-picker
- Purpose: Date picker / calendar component for React.
- When/how: Use for booking, scheduling and date-range inputs; handle locale, time zone, disabled/past dates, range rules and typed-date fallback explicitly.
- Caution: Verify the repo licence, current version/API, maintenance and bundle size before installing; install only with Vincent's approval from the official package/repo, pinned version, and keep attribution. Check keyboard, focus, labels/live regions, reduced-motion and mobile behaviour in the real build; do not ship on demo behaviour alone.

### 8. react-dropzone/react-dropzone
- URL: https://github.com/react-dropzone/react-dropzone
- Purpose: Drag-and-drop file upload zone for React.
- When/how: Use for file/image upload UX; validate type/size on client and server, show progress/errors per file, support click-to-browse and keyboard, and never trust client validation alone.
- Caution: Verify the repo licence, current version/API, maintenance and bundle size before installing; install only with Vincent's approval from the official package/repo, pinned version, and keep attribution. Treat uploaded files as untrusted; scan/serve safely and check storage/privacy terms.

### 9. TanStack/table
- URL: https://github.com/TanStack/table
- Purpose: Headless table/datagrid logic (sorting, filtering, pagination, virtualisation patterns) for React and other frameworks.
- When/how: Use for data-heavy dashboards and admin tables; design the visual layer to Vincent's standard, keep sorting/filter state in the URL where useful, and test with long names, empty and huge datasets.
- Caution: Verify the repo licence, current version/API, maintenance and bundle size before installing; install only with Vincent's approval from the official package/repo, pinned version, and keep attribution. Headless means accessibility and styling are your responsibility.

### 10. floating-ui/floating-ui
- URL: https://github.com/floating-ui/floating-ui
- Purpose: Positioning engine for tooltips, popovers, dropdowns and menus.
- When/how: Use under menus/tooltips/popovers that must flip/shift near viewport edges; manage focus, Escape/outside-click, and collision behaviour, and test inside scroll containers and iframes.
- Caution: Verify the repo licence, current version/API, maintenance and bundle size before installing; install only with Vincent's approval from the official package/repo, pinned version, and keep attribution. Check keyboard, focus, labels/live regions, reduced-motion and mobile behaviour in the real build; do not ship on demo behaviour alone.

## Cautions
- Verify current licence, pricing, terms, maintenance and ownership on the official source before any client or commercial use; do not assume a bookmark means free.
- Instructions only: no upstream code, scripts, hooks, binaries, templates, prompts or premium/paid content was copied or run for this skill. Install or submit only with Vincent's approval, from the official source, pinned/checked version where code is involved.
- Never use a resource to evade paywalls, rate limits, account limits, review rules or platform terms, and never invent clients, metrics, reviews or launch results.
- Complex primitives carry accessibility and edge-case risk (focus traps, drag alternatives, date/time zones, upload security); budget QA time and test with real data.

## Vincent standard
Realistic, world-class, human touch, sharp text, simple solid background, avatar where social, no overflow, QA before delivery, no invented clients/metrics, no em dashes in replies.
