# Chargze — EV Charging Platform

<p align="center">
  <strong>Find a charger, scan its QR code, pay, and charge. One app for EV drivers, one dashboard for the people who run the stations.</strong>
</p>

<p align="center">
  React Native · TypeScript · GraphQL · Node.js · PostgreSQL · OCPP 1.6 · Razorpay
</p>

<p align="center">
  <a href="https://github.com/ashutosh-rootandleaves/Chargze-Showcase/releases/latest/download/Chargze.apk">
    <img src="https://img.shields.io/badge/Download-Android%20APK-2ea44f?style=for-the-badge&logo=android&logoColor=white" alt="Download the Android APK"/>
  </a>
  &nbsp;
  <a href="https://admin.chargze.com/">
    <img src="https://img.shields.io/badge/Open-Admin%20Dashboard-0969da?style=for-the-badge" alt="Open the admin dashboard"/>
  </a>
</p>

---

## What Chargze is

Chargze is an electric-vehicle charging network based in India. It has three users:

| Who | What they use | What they do |
|---|---|---|
| **EV drivers** | Android app | Find nearby stations, start a charge by scanning the charger's QR code, pay by wallet or Razorpay, and get a GST invoice |
| **Station owners and fleet operators** | Web dashboard (CMS) | Add stations and chargers, set prices, issue RFID cards, view transactions and reports |
| **Chargers** | OCPP connection | Report their live status, meter readings and sessions, and accept start and stop commands |

The app is live and charging real cars at stations in Delhi NCR.

---

## How a charging session works

```text
 Driver opens app ──► finds a station on the map ──► scans the charger's QR code
                                                          │
                                                          ▼
                              picks an amount, pays (wallet / Razorpay UPI · card)
                                                          │
                                                          ▼
 Backend sends "RemoteStartTransaction" to the charger over OCPP
                                                          │
                                                          ▼
 Charger streams meter values ──► app shows live kWh, cost and battery %
                                                          │
                                                          ▼
 Session stops (driver, full battery, or amount used up) ──► unused balance refunded
                                                          │
                                                          ▼
                                    GST invoice emailed to the driver
```

Drivers can also charge by tapping an RFID card issued through the dashboard. Payment, refunds and wallet credits are handled only on the server; the app never holds a payment secret.

---

## Mobile app (Android)

<p align="center">
  <img src="./assets/mobile-home.jpeg" alt="Home screen" width="200"/>
  &nbsp;
  <img src="./assets/nearby-charging-stations.jpeg" alt="Nearby charging stations" width="200"/>
  &nbsp;
  <img src="./assets/charging-station.jpeg" alt="Charging station details" width="200"/>
</p>
<p align="center">
  <img src="./assets/payment.jpeg" alt="Payment screen" width="200"/>
  &nbsp;
  <img src="./assets/wallet.jpeg" alt="Wallet" width="200"/>
  &nbsp;
  <img src="./assets/profile.jpeg" alt="Profile" width="200"/>
</p>

- **Login** with mobile number and OTP
- **Map** of nearby stations with live charger availability and directions
- **Scan & Charge**: scan the charger's QR code, choose an amount, start charging
- **Live session**: energy delivered, running cost, and battery level (on DC chargers that report it)
- **Wallet** with Razorpay top-up, automatic refund of unused balance
- **Invoices** with GST, emailed as PDF; a business can add its GSTIN to claim input tax credit
- **Push notifications** for session start, stop and payment events

### Install the APK

1. On your Android phone, open the **[direct APK download](https://github.com/ashutosh-rootandleaves/Chargze-Showcase/releases/latest/download/Chargze.apk)** (about 143 MB), or see all builds on the [Releases page](https://github.com/ashutosh-rootandleaves/Chargze-Showcase/releases).
2. Open the downloaded file. Android will ask you to allow installing from this source; allow it for your browser or file manager.
3. Install and open Chargze, then log in with your mobile number.

> You can browse the map and stations without a charger nearby. Starting a session needs a Chargze charger and a real payment.

---

## Admin dashboard (CMS)

<p align="center">
  <img src="./assets/admin-dashboard-dark.png" alt="Chargze admin dashboard" width="900"/>
</p>

The dashboard at **[admin.chargze.com](https://admin.chargze.com/)** is where the network is run:

- **Charging stations and chargers**: onboarding wizard, connectors, per-charger pricing, QR codes, remote start and stop
- **Owners and fleet owners**: business, legal, banking and document details
- **RFID cards**: issue cards, set prepaid balances, refunds
- **Transactions and invoices**: every session with energy, cost, discount, refund and GST
- **Reports**: revenue, energy, customers and station usage
- **Map** of the whole network
- **Roles**: Super Admin, Admin, Manager (view-only), Station Admin (own stations only) and Fleet Admin (own fleet only)

> The dashboard needs a login. Access for reviewers is available on request: open an issue on this repository.

---

## Architecture

```text
   Android app                    Admin dashboard
   (React Native)                 (React + Vite)
        │                               │
        └──────────── GraphQL ──────────┘
                         │
                 Node.js backend  ─────────► Razorpay (payments, webhooks)
                 (GraphQL + Prisma)  ──────► Email / SMS / push notifications
                         │
          ┌──────────────┼──────────────┐
          │              │              │
     PostgreSQL        Redis       OCPP gateway ◄──── WebSocket ──── Chargers
   (Patroni + Citus)  (cache)      (Node.js)                      (OCPP 1.6J)
```

| Layer | Technology |
|---|---|
| Mobile app | React Native, Expo, TypeScript |
| Admin dashboard | React, Vite, Tailwind CSS, Apollo Client |
| API | GraphQL |
| Backend | Node.js, Prisma |
| Database | PostgreSQL, clustered with Patroni and Citus |
| Cache | Redis |
| Charger communication | OCPP 1.6J over WebSocket |
| Payments | Razorpay (UPI, cards, wallet top-up), verified server-side with webhooks |
| Maps | Google Maps Platform |
| Hosting | Linux VPS, nginx, pm2, GitHub Actions deploys |

### Engineering highlights

- **Payments that can't double-credit.** Razorpay payments are verified on the server and recorded idempotently, so a retried webhook or a double tap can never add money twice. A scheduled sweep reconciles any payment whose webhook was missed.
- **Live charger data.** The OCPP gateway keeps a WebSocket open to every charger and pushes status and meter readings to the app in real time.
- **Role-based access, enforced on the server.** Station and fleet partners are limited to their own data by the API itself, not only by hiding buttons.
- **India-ready billing.** GST invoices, GSTIN handling, and Indian formats for mobile, PAN, Aadhaar and IFSC.

---

## Roadmap

### OCPI roaming (in progress)

OCPP connects a charger to its operator. **OCPI** (Open Charge Point Interface) connects one charging network to another. With OCPI 2.2.1, Chargze drivers will be able to find and use partner networks' chargers from the Chargze app, while Chargze settles the bill with the partner.

Chargze will act as the **eMSP** (the provider the driver pays) and connect to partner **CPOs** (the operators who own the chargers):

| OCPI module | What it gives Chargze |
|---|---|
| Credentials | Secure handshake and key exchange with each partner |
| Locations | Partner stations and live charger status on the Chargze map |
| Tariffs | Partner prices, used to calculate the customer price and commission |
| Tokens | Lets partner chargers accept Chargze app users and RFID cards |
| Commands | Start and stop partner chargers from the Chargze app |
| Sessions and CDRs | Live session data and the final charge record used for billing |

Partner stations are added from the dashboard's **Partner Station Map**, which records the partner's details, location and commission terms.

---

## About this repository

This repository is a public showcase of the Chargze platform: documentation, screenshots, architecture and Android demo builds. The source code is private.

| Resource | Link |
|---|---|
| Android APK | [Download latest](https://github.com/ashutosh-rootandleaves/Chargze-Showcase/releases/latest/download/Chargze.apk) |
| All releases | [Releases](https://github.com/ashutosh-rootandleaves/Chargze-Showcase/releases) |
| Admin dashboard | [admin.chargze.com](https://admin.chargze.com/) |
| Website | [chargze.com](https://www.chargze.com/) |
| Source code | Private |

Screenshots, builds and branding are © Chargze Connect Private Limited and are shared for demonstration only.
