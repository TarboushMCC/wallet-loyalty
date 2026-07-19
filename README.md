# Wallet Loyalty

A digital loyalty platform where the customer's loyalty card lives in Apple Wallet and Google Wallet — no app to install, no paper punch card. Staff scan a QR from the customer's wallet pass; points and rewards update on the pass itself, pushed live to the phone.

> **Note:** This repository currently contains documentation only. The source code will be published at a later date. Passion project — not built for a specific business.

## How it works

1. **Enroll** — a customer opens a link, and saves a branded pass to Apple or Google Wallet. No account, no app.
2. **Earn** — at the counter, staff scan the pass QR (phone camera or USB HID scanner) to pull up the customer and record a purchase.
3. **Update** — the pass balance updates in the customer's wallet via APNs push (Apple) / Wallet Objects API (Google).
4. **Redeem** — rewards are redeemed from the same staff screen, with a full transaction trail.

## Surfaces

- **Customer** — enrollment/save-to-wallet landing page (per-customer link)
- **Staff** — scanner + dashboard, customer detail with add-purchase and redeem
- **Admin** — metrics overview, customers, transactions, rewards, staff management, wallet-pass configuration, analytics

## Tech stack

| Layer | Choice |
|---|---|
| Framework | Next.js 16 (App Router) |
| Language | TypeScript |
| Styling | Tailwind CSS v4 + shadcn/ui |
| Auth | Clerk |
| Database | Prisma 7 (driver adapters) + PostgreSQL |
| Apple Wallet | passkit-generator (.pkpass signing) + raw APNs HTTP/2 push |
| Google Wallet | Wallet Objects REST API + Save-to-Wallet JWT |
| QR | qrcode (generate), html5-qrcode (camera scan); USB scanners work as HID keyboards |
| State / validation | Zustand, Zod, React Hook Form |
| Testing | Vitest + Playwright E2E |
| Deployment | Docker + docker-compose |

## Notable engineering

- Wallet passes are the product: pass generation, signing, and push-update plumbing for **both** ecosystems, from one codebase.
- USB barcode scanners need zero integration code — they type the decoded token into the focused input, so the scan screen treats keyboard and camera input identically.
- Full test pyramid: unit/integration with Vitest, end-to-end flows with Playwright.
