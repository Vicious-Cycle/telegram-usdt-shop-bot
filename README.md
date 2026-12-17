# Zero-Fee USDT Telegram Shop Bot (Direct Trust Wallet Checkout)

> Sell digital goods, licenses, accounts, or subscriptions inside Telegram with **0% gateway fees, zero KYC, and instant direct-to-wallet settlement** on **Polygon** and **TRC20**.

<p align="center">
  <img src="docs/demo.gif" alt="Live Telegram USDT Checkout Demo" width="320" />
</p>

---

## Why Merchants Switch to Direct USDT Checkout

Telegram Stars takes roughly **30% effective fees** and holds payouts for **21 days**. Third-party crypto processors require KYC and can freeze balances. This turnkey storefront connects directly to your **self-custody wallet (Trust Wallet, MetaMask, TronLink, Ledger)** in **read-only mode** — your private keys never touch the server.

| Feature | Telegram Stars | 3rd-Party Crypto Gateways | This Turnkey Bot |
| :--- | :---: | :---: | :---: |
| **Gateway Fee** | ~30% | 0.5% – 2%+ | **0%** |
| **Payout Speed** | 21-day hold | Delayed / custodial | **Instant to your wallet** |
| **KYC Required** | Yes | Usually yes | **No** |
| **Private Keys on Server** | N/A | Custodial risk | **Never (read-only RPC)** |
| **Hosting Cost** | N/A | N/A | **Runs on 1 GB RAM VPS or cPanel** |

---

## Key Features

- **One-Tap Trust Wallet Deep Link** — Automatically opens Trust Wallet with the exact network, USDT token contract, wallet address, and invoice amount pre-filled.
- **One-Tap Copy Buttons** — Built with Telegram Bot API 9.4+ `copy_text` and colored action buttons (`Open in Trust Wallet`, `Copy Address`, `Copy Amount`, `Check Payment`, `Submit TxHash`, `Cancel Order`).
- **Dual On-Chain Verification** —
  1. **Automatic unique micro-amount matching** (e.g. `1.0718 USDT`) polled every 20 seconds via official Polygon RPC / TronGrid API.
  2. **Manual TxHash fallback** if a buyer sends a rounded amount.
- **Anti-Double-Spend Protection** — Every confirmed `TxHash` is permanently locked inside sharded SQLite storage to prevent replay attacks.
- **Instant Digital Delivery & Admin Panel** — Auto-delivers license keys/payloads immediately after confirmation, tracks stock, updates buyer history, and sends real-time sale alerts to admins.
- **Ultra-Lightweight Architecture** — Powered by [`shirdal`](https://github.com/Vicious-Cycle/shirdal) (async Telegram Bot API + `shircrypt` Rust core) and [`yasinql`](https://github.com/Vicious-Cycle/yasinql) (`durability="strict"` sharded SQLite). No Docker, Redis, or PostgreSQL required.

---

## Checkout Flow Overview

<p align="center">
  <img src="docs/overview.gif" alt="3-Step USDT Checkout Overview" width="320" />
</p>

---

## Live Demo

Try the live storefront flow directly in Telegram: **[@transferhsdtbot](https://t.me/transferhsdtbot)**

---

## Packages & Turnkey Deployment (Paid in USDT)

*This repository is a showcase & demo preview. The full production codebase and turnkey installation are delivered privately after order confirmation.*

| Package | What's Included | Delivery | Price (USDT) |
| :--- | :--- | :---: | :---: |
| **Quick Setup** | Full deployment on your VPS or cPanel + 1 USDT network (`Polygon` or `TRC20`) + live checkout test | 24–48 hrs | **150 – 220 USDT** |
| **Standard Store** | Multi-network USDT (`Polygon` + `TRC20`) + custom branding + auto-delivery + admin panel + docs | 2–3 days | **380 – 550 USDT** |
| **Pro / Custom Build** | Telegram Mini App catalog + extra chains (`BEP20` / `TON` / `Solana`) + CRM/API webhooks + analytics | 5–7 days | **750 – 1,100 USDT** |

*Optional ongoing maintenance, server monitoring & updates: **50 – 80 USDT / month**.*

---

## Order / Custom Setup

- **Telegram:** `@WhrAmIGoing` *(replace with your real Telegram handle before pushing)*
- **Payment Terms:** **50% upfront USDT** (`Polygon` / `TRC20`), **50% after live demo verification** before final deployment on your server.
