# Project Decisions & Architecture Log

This file tracks key technical decisions, architectural choices, and coding standards adopted during development.

## 📅 January 23, 2026

### 1. React Imports in Next.js App Router
*   **Decision:** Remove `import React from 'react'` from files where only JSX is used.
*   **Reasoning:** 
    *   Since React 17, the "New JSX Transform" automatically handles JSX compilation without needing the `React` global.
    *   Next.js 16 and React 19 fully support this pattern.
    *   Removing it cleans up the code and fixes TypeScript error `TS6133` ("declared but never read").
*   **Exception:** `import { useState, useEffect, ... } from 'react'` is still required when using Hooks.

### 2. Rate Limiting Strategy
*   **Decision:** Implemented a custom `rateLimit` helper in `lib/rate-limit.ts`.
*   **Implementation:** 
    *   In-memory Map to track IP addresses and request timestamps.
    *   **Headers:** API now returns standard `X-RateLimit-*` headers (Limit, Remaining, Reset) for observability.
    *   **Limits:** 
        *   Chat API: 10 req/min (Prevent LLM abuse).
        *   Contact Form: 3 req/hour (Prevent Spam).

### 3. Security Hardening
*   **Decision:** Added strict security headers in `next.config.mjs`.
*   **Headers:** `Strict-Transport-Security`, `X-Frame-Options: SAMEORIGIN`, `X-Content-Type-Options: nosniff`.
*   **Goal:** Protect against Clickjacking, MIME sniffing, and ensure HTTPS enforcement.

## 📅 January 27, 2026

### 4. Brand Color Strategy
*   **Decision:** Reverted `tally-blue` to the original "Darker" slate-blue shade.
*   **Reasoning:** To maintain consistency with the initial design plan and the version currently deployed in Docker.
*   **Color Codes for Reference:**
    *   **Darker Blue (Current / Initial):** `#1c3d5a` (Dark variant: `#163047`) - *Selected for Production*
    *   **Brighter Blue (Reverted):** `#0D47A1` (Dark variant: `#0a3a82`) - *Tried temporarily*

## 📅 January 29, 2026

### 5. Asset Optimization Pipeline
*   **Decision:** Standardized on WebP for all UI assets and SVG for vectors.
*   **Reasoning:** 
    *   **Trimming:** Discovered logos had excessive empty padding. Implemented a `sharp` based trimming script to reduce container "dead space."
    *   **WebP:** Converted high-res PNG logos to WebP to reduce payload from ~1MB to <100KB without visual loss.
*   **Implementation:** `public/images/ui/logo-optimized.webp`.

### 6. Favicon Management
*   **Decision:** Unified all icon assets into a single `favicon.ico` generated from the primary SVG logo.
*   **Reasoning:** Eliminated redundant `.png` and `.svg` icon duplicates in the `public` root to prevent browser cache conflicts and reduce repository clutter.
*   **Implementation:** Removed `apple-touch-icon.png`, `icon-32x32.png`, etc., in favor of a single high-quality ICO file.

### 7. Component-Driven Logo Scaling
*   **Decision:** Moved specific logo sizing (width/height) to the component call site rather than the `Logo` component itself.
*   **Reasoning:** Allows the Header and Footer to have different scaling requirements while sharing the same optimized asset.
*   **Standard Sizes:** 
    *   Header: 65px width.
    *   Footer: 85px width.

## 📅 February 01, 2026

### 8. Mobile UX Refinement (Responsiveness)
*   **Decision:** Implemented targeted mobile-specific UI improvements without altering the desktop experience.
*   **Changes:**
    *   **Chat Widget:** Expanded mobile dimensions to `95vw` width / `85vh` height for an "App-like" feel, replacing the cramped floating window. Desktop remains fixed at `380px`.
    *   **Hero Section:** Adjusted typography (`text-6xl` → `text-4xl`) and aspect ratios for mobile readability.
    *   **Header:** Hid the "Download" button in the mobile slide-out menu to reduce clutter, as the functionality is duplicate.
*   **Technical Approach:** Used Tailwind responsive prefixes (`md:`, `xl:`) to strictly ring-fence desktop styles, ensuring zero regression on larger screens.

### 9. Client-Side Email Handling (Zero Latency)
*   **Decision:** Used standard `mailto:` protocol for the header email button instead of a server-side API or modal.
*   **Reasoning:**
    *   **Latency:** Zero. Opens instantly without server roundtrips.
    *   **UX:** Respects user preference by opening their default configured mail app (Outlook, Apple Mail, Gmail).
    *   **Record:** Ensures the sent email is saved in the user's "Sent Items" folder.
*   **Enhancement:** Added a pre-filled `subject` query parameter ("Inquiry from Tallyworks Website") to reduce user friction.
