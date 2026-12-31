<div align="center">

# Laundry · House Cleaning · Event Planning — Nationwide Nigeria

### Laundry, a clean home, and events handled — without the stress, anywhere in Nigeria.

**Book online in minutes, see your price calculated live, confirm on WhatsApp.**

[![Book on WhatsApp](https://img.shields.io/badge/Book_on_WhatsApp-%2B234_803_730_1346-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/2348037301346)
[![Call Us](https://img.shields.io/badge/Call-%2B234_803_730_1346-0f5132?style=for-the-badge&logo=phone&logoColor=white)](tel:+2348037301346)
[![Coverage](https://img.shields.io/badge/Coverage-All_36_States_%2B_FCT-c9a227?style=for-the-badge&logo=googlemaps&logoColor=white)](#-where-we-clean)

**Live site:** https://destinedai.github.io/awka-home-cleaning-website/

</div>

---

> **Status:** Live. Business name is still a placeholder and a custom domain
> will be added later. The business specialises in **Laundry, House Cleaning
> and Event Planning**. House-cleaning prices are calculated live on the site;
> laundry and event-planning prices are confirmed by quote on WhatsApp
> (owner price list for those two is still to be supplied — no prices are
> invented on the site).

## Design — new generation

A **new-generation** layout benchmarked against established Nigerian cleaning
websites (instant booking, priced services, plans, trust and coverage
sections) and rebuilt with current design patterns: **white with deep teal**
bento layout, sticky header and sticky mobile booking bar, and a hero that
pairs **real human cleaning video** with an **instant price widget** (service,
bedrooms and state → live price → book). Priced service cards, frequency /
subscription plans, a three-step how-it-works, trust and nationwide coverage
sections, FAQ and a full footer complete the page. Four more real duty clips —
vacuuming, window-wiping, spray-and-shine and bathroom scrubbing — play live
with poster fallbacks. No cartoons, no AI-looking people: real customers
patronise this business, so real human beings clean on the site. Warm human
copy and prominent WhatsApp contact for talking to a real person. Scroll
reveals, parallax, spring micro-interactions, animated price transitions and
view transitions between booking → payment → receipt; respects
`prefers-reduced-motion` and stays smooth on phones.

## Live price database

The site carries a built-in price database (`PRICE_DB` in `index.html`, one
editable place) that calculates the total **before** payment:

- **Per-bedroom rates by service** — e.g. regular cleaning **₦12,000 per
  bedroom**, so a 2-bedroom home is ₦24,000 before other lines.
- Bathrooms, extras, frequency discounts and **state travel fees** are added
  or deducted line by line.
- A **₦50 bank/transfer charge** is shown as its own line.
- The itemised breakdown updates live as the customer chooses, and the final
  total carries into the payment page and the saved receipt.

Rates are a starting price list — adjust them in `PRICE_DB` and merge to
`main` to update the live site.

## Services — three specialities

1. **Laundry** — wash, iron and fold with pickup & delivery. Book a pickup
   on the site; price confirmed by quote on WhatsApp.
2. **House Cleaning** — regular home cleaning · deep cleaning · move-in /
   move-out · kitchen · bathroom · office & shop cleaning, with live
   calculated prices (see price database below).
3. **Event Planning** — birthdays, weddings and corporate events:
   decoration and coordination. Tell us about your event on the site; price
   confirmed by quote on WhatsApp.

## How booking works — nationwide

Anyone in **any part of Nigeria** can order:

1. Tap **Book a cleaning** and fill the order form — name, phone, service,
   bedrooms/bathrooms, date/time, **state (all 36 states + FCT), city/town,
   correct street address and nearest landmark** — **no ZIP/postal code**.
2. Watch the live price breakdown calculate your total.
3. Continue to the payment page: bank-transfer details plus a booking
   reference to use as transfer narration.
4. After transferring, tap **I have paid** for a receipt page you can save
   to your phone, then send proof of payment on WhatsApp
   **[+234 803 730 1346](https://wa.me/2348037301346)**.
   A manual transfer cannot be auto-confirmed by a website, so the receipt
   honestly reads **"Payment submitted — awaiting confirmation"** until we
   confirm. A payment gateway (e.g. Xpress Payments) for instant automatic
   confirmation is planned later.

## Customer support & smart chat

- **Customer support section** with WhatsApp/call contact and help topics.
- **Unmissable "Chat with us" button** (pulsing, bottom-right, with a greeting bubble) opens the live chat assistant, which answers questions about services,
  prices, coverage, booking, payment and rescheduling, with quick-reply
  chips — and hands over to a human on WhatsApp whenever it is unsure.
  It is a built-in smart assistant (no external AI API key on a static
  site) and can be upgraded to a real AI backend later.

## Cookies & company policies

The site shows a **cookie consent banner** (Accept / Decline, remembered)
and readable **Privacy Policy, Terms of Service, Refund/Cancellation Policy
and Cookie Policy** views, written for a Nigerian home-cleaning company and
honest about manual-transfer payment and WhatsApp communication.

## Owner transaction email (not shown to customers)

Every booking/transaction is automatically emailed to the owner via
FormSubmit. The owner's email **does not appear in the customer UI**.

**Activation (one time):** the first transaction submission sends an
activation email to the owner inbox — open it and click **Activate Form**.
After activation, transaction emails arrive automatically.

**Hiding the address fully:** after activation, FormSubmit provides a
hashed endpoint (a random string instead of the email). Swap that hashed
endpoint into the `OWNER_NOTIFY_ENDPOINT` constant in `index.html` so the
plain email no longer appears anywhere in the page source, then merge to
`main`.

## Security

Hardened for a static site: Content-Security-Policy, no customer data stored
in the browser beyond cookie-consent choice, input validation and output
escaping (XSS-safe rendering), payment details shown only on the payment
step with anti-phishing guidance ("only pay to the account shown on this
website"), and HTTPS enforced by GitHub Pages. No passwords are collected.
A static site cannot be made hack-proof — keep the GitHub account secured
with a strong password + two-factor authentication, and never commit
secrets to this repository.

## Where we clean

**All 36 states of Nigeria + the FCT (Abuja).** Enter your correct state,
city/town, street address and landmark; coverage for your exact location is
confirmed on WhatsApp before work begins.

## About this website

- **One self-contained file:** `index.html` — landing, order, payment,
  receipt, policies, support and chat in a single file. No build step.
- **Hosted on GitHub Pages from `main`**; every merge to `main` redeploys.
- **Mobile-first**, tap-to-call and tap-to-WhatsApp throughout.

## Custom domain (later)

Currently https://destinedai.github.io/awka-home-cleaning-website/ . When a
domain is bought: **Settings → Pages → Custom domain**, add the DNS records
GitHub shows at the registrar, then tick **Enforce HTTPS**.

## Repository contents

| File | Purpose |
|---|---|
| `index.html` | Complete website in one file |
| `README.md` | This document |
| `.gitignore` | Keeps local clutter out of the repository |

## Contact

- **WhatsApp / Phone:** [+234 803 730 1346](https://wa.me/2348037301346)
- **Coverage:** Nationwide Nigeria — all 36 states + FCT

<div align="center">

**Laundry · House Cleaning · Event Planning — without the stress.**

</div>
