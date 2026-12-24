# Product
agy --conversation=a8c5a2d9-0f6d-49fc-876f-6d24774085ed

<!-- impeccable:product-schema 1 -->

## Platform

web

## Stack

One static `index.html` with inline CSS and JS, no build step, deployed directly to Cloudflare Pages.

## Users

Assumed (not yet confirmed): homelabbers, students, and small AI/ML tinkerers in India shopping for affordable used data-center GPUs (NVIDIA Tesla M60, K80, P4, P40, and similar cards).

## Product Purpose

A small storefront for store@prakashian to showcase and sell used data-center GPUs. Success means a visitor can quickly understand what is in stock, compare cards, pick quantities, and see a clear order total.

## Positioning

A focused, friendly shop for ex-datacenter accelerators that are normally sold through opaque enterprise channels. The storefront makes these cards approachable with plain-language specs and a straightforward cart.

## Operating Context

Visitors browse on desktop and mobile, compare GPU memory and typical use, add cards to a cart, and later pay via Razorpay payment buttons. Until Razorpay is wired, the storefront is frontend-only.

## Capabilities and Constraints

- Catalog: NVIDIA Tesla M60, K80, P4, P40, plus room for more cards in one product list.
- Pricing: USD reference values and INR display prices are static in `index.html`; INR follows USD × 96 × 1.18 + ₹1,000 delivery. There is no remote price feed or refresh mechanism; maintain both displayed values manually.
- Checkout: frontend cart only. Razorpay buttons are a later integration; no live payment, contact channel, or backend exists yet.
- No contact details (WhatsApp, email, social) have been supplied yet.
- Must remain a single static `index.html` with no build step and fast loading.

## Brand Commitments

- Store name: store@prakashian.
- Visual theme inspiration: Microsoft Encarta Kids — explicitly requested by the user.

## Evidence on Hand

- No real product photography, stock counts, testimonials, or contact details yet. Current catalog prices were supplied by the user and are embedded as static values; stock counts and product condition remain unverified.

## Product Principles

- Make unfamiliar datacenter hardware feel friendly and legible.
- Show the real offer immediately: cards, prices, and an unmistakable path to a cart.
- Keep the whole shop in one fast, dependency-light file.
- Leave clean, obvious hooks for real prices and Razorpay buttons later.

## Accessibility & Inclusion

No product-specific requirements confirmed; aim for keyboard-usable controls, readable contrast, and reduced-motion support.
