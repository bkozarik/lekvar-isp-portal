# Lekvar ISP — Corporate Website & Customer Self-Service Portal

> Full-cycle development of a corporate website and customer portal for a Ukrainian internet service provider operating xPON technology in Khust. Includes a responsive landing page, authenticated client dashboard, LiqPay billing integration, equipment registry, and live support chat.

**Live site:** [lekvar.net.ua](https://lekvar.net.ua)  
**Client portal:** [b.lekvar.net.ua:9443](https://b.lekvar.net.ua:9443)

---

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Corporate Website](#corporate-website)
- [Customer Portal](#customer-portal)
  - [Personal Profile](#personal-profile)
  - [Billing & LiqPay Integration](#billing--liqpay-integration)
  - [Email Reminders](#email-reminders)
  - [Equipment Registry](#equipment-registry)
  - [Connection Info](#connection-info)
  - [Online Support](#online-support)
- [Backend](#backend)
- [Tech Stack](#tech-stack)
- [Challenges & Solutions](#challenges--solutions)

---

## Overview

Lekvar is a Ukrainian ISP providing home internet access via xPON fiber technology in Khust. The project consisted of two interconnected parts:

1. **Corporate landing page** — public-facing website presenting tariff plans, company info, contacts, and a connection request form
2. **Customer portal** — a private authenticated dashboard where subscribers manage their account, pay for internet, track their equipment, and contact support

The goal was to give clients full self-service capability and reduce the load on the support team for routine operations like payments, invoice lookups, and equipment checks.

---

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│              lekvar.net.ua (Landing Page)                │
│         HTML / CSS / JavaScript — static hosted          │
└────────────────────────┬────────────────────────────────┘
                         │ links to
┌────────────────────────▼────────────────────────────────┐
│         b.lekvar.net.ua:9443 (Customer Portal)           │
│              PHP frontend  +  Python backend             │
│                                                          │
│  Auth │ Profile │ Billing │ Equipment │ Support Chat     │
└───────┬──────────────────────────────────┬──────────────┘
        │                                  │
        ▼                                  ▼
   LiqPay API                        SMTP (email)
   (payment processing)              (reminders & receipts)
```

---

## Corporate Website

A fully custom static website built in HTML, CSS, and vanilla JavaScript — no frameworks, no templates.

**Sections:**

- Hero with CTA (connect today / choose tariff)
- About the company — xPON technology description, service area
- Tariff plans — two product lines: *Dostupný* (50 Mb/s) and *Maximálny* (100 Mb/s), with feature comparison
- News section
- Contacts with phone numbers and support hours
- Connection request form

**Design decisions:**

- Mobile-first responsive layout
- Smooth scroll navigation (single-page structure)
- Lightweight — no JS frameworks, fast load time on rural/mobile connections relevant to the service area
- Ukrainian-language content throughout

---

## Customer Portal

A server-rendered web application running PHP on the frontend and Python on the backend, served over HTTPS on a custom port. Clients log in with their subscriber credentials and get access to their personal dashboard.

---

### Personal Profile

Each authenticated subscriber sees their personal account page:

- Full name, address, subscriber ID
- Current tariff plan and its parameters (speed, price, validity)
- Account status (active / suspended / debt)
- Payment history — list of past transactions with dates and amounts
- Option to update contact details

---

### Billing & LiqPay Integration

Internet payments are handled through **LiqPay** — a Ukrainian payment gateway widely used by local businesses.

**Payment flow:**

1. Client opens the "Pay" section and sees their current balance and next payment date
2. Selects a payment amount (or chooses a predefined period — 1 / 3 / 6 months)
3. Gets redirected to LiqPay checkout with a pre-filled payment form
4. After successful payment, LiqPay sends a server-side callback (webhook) to the backend
5. Backend verifies the callback signature, updates the subscriber's balance in the database, and sends a payment confirmation email

**Security:**
- LiqPay callback signature is verified using HMAC-SHA1 before any database write
- Payment amounts are validated server-side — client-side values are never trusted

---

### Email Reminders

Python handles automated email notifications via SMTP:

- **Payment reminder** — sent N days before the subscription expires (configurable per subscriber)
- **Payment confirmation** — sent immediately after a successful LiqPay callback
- **Account suspension warning** — sent when the balance reaches zero
- **Support ticket reply** — notifies the client when support responds

Emails are sent in Ukrainian with the subscriber's name, current balance, and a direct link to the payment page.

---

### Equipment Registry

Each subscriber has a list of registered home equipment tied to their account:

- Router model and MAC address
- Connection point / ONU device identifier
- Date of installation
- Equipment status (active / faulty / replaced)

This gives both the client and the support team a single source of truth for what hardware is installed at a given address — useful for diagnosing connectivity issues without a phone call.

---

### Connection Info

The dashboard displays real-time and static connection parameters for the subscriber:

- **Address** — installation location
- **Connection type** — xPON (GPON/EPON)
- **Tariff speed** — contracted download/upload speed
- **Current speed** — live throughput reading from the network side (if available via the billing system API)
- **Signal level** — ONU optical signal strength where exposed by the backend

---

### Online Support

An in-portal support system allowing clients to contact the ISP without leaving the dashboard:

- Client opens a support ticket with a subject and message
- Support team sees incoming tickets in an admin panel
- Replies are delivered back to the client inside the portal and via email notification
- Ticket history is preserved per account

---

## Backend

The backend is written in Python and handles:

- Business logic layer (balance calculation, subscription status, payment processing)
- LiqPay webhook receiver and signature verification
- Email sending queue (SMTP)
- Scheduled tasks — reminder emails, status checks, subscription expiry processing
- REST-like internal API consumed by the PHP frontend layer

PHP handles:
- Session management and authentication
- Server-side rendering of dashboard pages
- Form handling and input validation
- Routing

The split was practical: PHP handled the web layer quickly, while Python handled async tasks, scheduled jobs, and payment logic cleanly.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Landing page | HTML, CSS, JavaScript |
| Portal frontend | PHP |
| Portal backend | Python |
| Payment gateway | LiqPay API (HMAC-SHA1 webhook verification) |
| Email | SMTP (Python smtplib) |
| Database | MySQL |
| Server | Linux, custom port (9443), HTTPS |
| Language | Ukrainian |

---

## Challenges & Solutions

**LiqPay webhook security**  
Payment callbacks from LiqPay must be verified before any database action. Implemented HMAC-SHA1 signature verification on every incoming webhook — if the signature doesn't match, the request is rejected with no database write.

**Async tasks in a PHP/Python hybrid**  
Email reminders and subscription expiry checks need to run on a schedule, not tied to HTTP requests. Solved by running Python scripts via cron — separated the async workload cleanly from the synchronous web layer.

**Equipment data consistency**  
Router and ONU records needed to stay accurate as hardware gets replaced or upgraded. Built an equipment history model — each device entry has an installation date and status, so the full hardware timeline per subscriber is preserved rather than overwritten.

**Low-bandwidth target audience**  
The landing page needed to load fast on mobile connections in a regional Ukrainian city. Kept the page fully static with no external JS dependencies, optimized images, and minimal render-blocking resources.
