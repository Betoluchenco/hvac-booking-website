# HVAC company · website with bookings and light CRM

**Live:** [pghvacrspecialist.com](https://pghvacrspecialist.com/) · **Portfolio:** [betoluchenco.es/home/en](https://betoluchenco.es/home/en/)

> 🔒 Source code is private (client project). This repository is a case study: what the product does and how it was built.

Complete website for a heating and air-conditioning (HVAC-R) company in Michigan, USA. Online booking, customer accounts verified by email, an admin panel with a light CRM (WhatsApp, call and email straight from each request), in-app notifications and native Web Push to alert the owner instantly, full ES/EN across the public site and customer area, and automatic dark mode. Original design with its own palette, logo and content.

| | | |
|---|---|---|
| ![Screenshot 1](img/01.webp) | ![Screenshot 2](img/02.webp) | ![Screenshot 3](img/03.webp) |

## Highlights

- **Online bookings** — Sign-up, email verification and service booking with a preferred date. Customer history plus an admin panel with every request.
- **Notifications + admin Web Push** — In-app bell for customers and native Web Push (no Firebase) to alert the admin about new requests instantly.
- **Light CRM in the admin panel** — Customer record with full history, copy email/phone, and direct links to WhatsApp and phone calls.
- **Full ES/EN i18n** — 15 pages translated and checked, including the whole accounts and bookings layer — not just the marketing site.
- **Audited security** — Real rate limiting behind Cloudflare, account-enumeration protection, CSRF on every change, secure email and password changes.
- **Dark mode + responsive** — Automatic dark mode (prefers-color-scheme) and mobile-first design on all 15 pages.

## Stack

PHP 8 · MariaDB · PDO prepared statements · VAPID Web Push · Brevo SMTP · CSRF tokens · DB rate limiting · Cloudflare

<details>
<summary><strong>🇪🇸 Español</strong></summary>

Web completa para una empresa de climatización en Michigan (EE. UU.): citas online, cuentas de cliente verificadas por email, panel de administración con CRM ligero, Web Push para el administrador, ES/EN completo y modo oscuro.

El código es privado: este repositorio es la ficha del proyecto.
</details>

---
Built end to end by [Alberto](https://github.com/Betoluchenco) · [LinkedIn](https://www.linkedin.com/in/betoluchenco/)
