# Adelante AI Marketplace

Standalone storefront for **Adelante A.I. and Robotics** — four flagship AI
applications and two books, sold direct. This replaces the Shopify direction
entirely; nothing here depends on Shopify.

Developed by Anthony Rene Castro — Adelante A.I. and Robotics / Axiom Zeta Innovations.

## Structure

- `index.html` — the entire site. Single page, no build step, inline CSS/JS.
- `vercel.json` — minimal Vercel config (clean URLs). No framework preset needed.

## Checkout configuration

All prices and checkout links live in ONE place: the `CONFIG` object at the
top of the `<script>` block in `index.html`.

Per product:

- `price` — a number, or `null`. `null` renders "Price to be announced"
  (both books are set to 15.99, per Zebulon's 2026-12-08 call).
- `checkoutUrl` — a Stripe payment link, or `""`. Empty renders a disabled
  "Checkout opening soon" button — never a dead link. Paste the Stripe
  payment link in and that product's buy button goes live automatically.

No prices or links are hardcoded anywhere else in the markup; cards and
detail sections render from `CONFIG`.

## Deploy notes (Vercel)

1. Import this folder as a new Vercel project (framework preset: "Other" /
   no build command, no output directory — it is a plain static site).
2. Deploy. The site is fully static; there are no environment variables,
   no server code, and no secrets.
3. Custom domain `adelanteair.com` is to be attached in the Vercel project
   settings, with DNS pointed from GoDaddy (per Zebulon's direction —
   moving the domain to this site ends its use as the Shopify storefront's
   primary domain).

## Before launch

- [x] Book prices set in `CONFIG` ($15.99 each, 2026-12-08)
- [x] Paste in all six Stripe
      payment links.
- [ ] Real book manuscript files are still needed for delivery (the earlier
      `.docx` uploads were OneDrive sign-in pages, not manuscripts).
- [x] API-key / access model wording confirmed (2026-12-08): bring your
      own Gemini key, stated in the FAQ and on all four app cards;
      RE-Genesis also offers local Ollama with no key.

## Pricing model (set by Zebulon, 2026-12-08)
Apps are MONTHLY SUBSCRIPTIONS: CAMILA $30.99/mo, STAR B.O.R.N.-A $25.99/mo,
Ameterasu $19.99/mo, RE-Genesis $32.99/mo. Books are one-time: $15.99 each.
(Supersedes the original one-time app prices.) Stripe payment links for the
apps must therefore be subscription links.
