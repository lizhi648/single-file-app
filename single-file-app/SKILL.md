---
name: single-file-app
description: Build premium, minimalist single-file HTML apps — one .html, zero dependencies, dual light/dark theme, local persistence, silent degradation with toast feedback. Use when the user asks for a 单文件应用 / 单页小工具 / 双击即用的网页, an offline personal app with no build step, or wants the warm-paper DayDuck-style design system applied to a web app.
argument-hint: <app idea or existing single-file app to upgrade>
---

# Single-File App

## Overview

Produce a complete personal web app as ONE `.html` file that runs by double-clicking: no server, no build step, no CDN, no framework. Refined warm-paper aesthetics, dual theme, durable local data, graceful failure. Patterns are battle-tested in a shipped 7-schema-version productivity app.

## Hard Rules

1. **One file.** All CSS and JS inline. No external requests at runtime: system font stacks only, inline SVG icons, data-URI textures.
2. **Local data only.** JSON state in namespaced localStorage; blobs (images/audio) in IndexedDB with a capped base64 fallback. Never require a backend.
3. **Silent degradation + toast.** Every storage/permission/API failure degrades quietly and surfaces via toast. Never `alert()`, never a blocking error screen, never an unhandled rejection.
4. **Dual theme.** `data-theme` on `<html>`, light + night token sets, `auto` follows `prefers-color-scheme`. Theme choice persists.
5. **Mobile-first.** Usable at 360px wide; `viewport-fit=cover` + safe-area insets; no horizontal scroll.
6. **Verify before done.** Open the file in a real browser: exercise the golden path, both themes, reload persistence, and an empty first-run. Zero console errors. If you cannot test in a browser, say so explicitly.

## Workflow

1. **Start from the skeleton.** Copy `assets/starter.html` as the base — it already wires tokens, theme switching, namespaced storage with schema versioning, and toast with undo. Rename the app, storage prefix, and schema constant.
2. **Apply the design system.** Load `references/design-system.md`. Keep the token architecture; adapt hue values to the product's mood, but preserve the restraint rules (≤1 accent hue, alpha lines, two-layer shadows, one playful motif max).
3. **Implement features.** Render from a single state object `S`; every mutation calls `save(key)` then re-renders. Escape all user-controlled strings before `innerHTML` (the starter's `esc()`).
4. **Wire persistence & failure paths.** Load `references/data-and-errors.md` for quota handling, schema migration, multi-tab sync, and the IndexedDB fallback chain. Add a settings area showing storage usage and an export/import backup path for any app holding meaningful data.
5. **Verify.** Desktop + mobile viewports, both themes, reload, first-run with empty storage, destructive action → undo. Fix every console error before reporting done.

## Aesthetic Defaults

Warm paper background, ink-toned text, one amber-family accent; serif display face for headings/numbers, system sans for body; generous whitespace; 12px radii; subtle paper-noise overlay. Playfulness is allowed only as a single mascot/accent motif — never scattered decoration. Deviate only when the user's spec says otherwise.

## Resources

- `assets/starter.html` — tested working skeleton (theme + storage + toast + demo list). Copy, don't rewrite.
- `references/design-system.md` — full token sets, typography, component patterns. Load when styling.
- `references/data-and-errors.md` — persistence, migration, quota, sync, toast/undo contracts. Load when wiring data.