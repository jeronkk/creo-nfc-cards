# link.creo.farm: NFC identity cards and event check-in

> **Source code is private** (company work at [Creo.Farm](https://creo.farm)). Live at **[link.creo.farm](https://link.creo.farm)**.

A multi-tenant platform behind Creo's NFC products. Tap a card on a phone and its owner's profile opens. The platform also runs event registration, QR check-in and organiser dashboards.

**My role:** founding software engineer and sole developer: product design, client demos, build and production releases.

## Results (production data)

| | |
|---|---|
| NFC cards provisioned | **867** across **5 white-label brands** (Solana Summit, Hypergrowth, Mapletree, Global Connect Nexus, Creo.farm) plus Creo's own cards |
| Accounts | **600+** |
| Logged card taps | **2,500+** |
| *Hot Palette Dinner & Dance* (The Myo Experience) | **246 of 269** guests checked in by phone scanner (91%) |
| *JCI Singapore TOYP 2026 Awards Gala* | 107 guests: party tickets, manual check-in fallback, live dashboard |

## Engineering highlights

- **Tamper-resistant taps.** NTAG424 SUN messages are verified on the server, so a copied URL can't impersonate a card.
- **One codebase, many brands.** Each brand is stored on the tag itself and drives layout, fonts, colours and sign-in flows from a shared registry. Each chip gets a short `/<UID>` address.
- **Event operations.** Guest-list import with chunked commits, batched QR emails with delivery tracking by webhook, a phone camera scanner, scoped staff roles and a live organiser dashboard.
- **Card experiences.** One-time video intros per card, app links, Save contact on iPhone, and privacy-respecting usage statistics.

**Stack:** TypeScript · Next.js · Supabase (Postgres, Auth, Storage) · Cloudflare Pages · Resend · Vitest
