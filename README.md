# IEG: International Export Gateway

A full-stack B2B export management platform that connects exporters, buyers, shippers and administrators in one place. Built as the graduation project of the Digital Pioneers Initiative (Digilians) full-stack program, April to June 2026.

## Overview

Each type of user has their own portal:

- **Exporters**: manage a product catalog, answer buyer quote requests, track orders, upload export documents, view their wallet and revenue.
- **Buyers**: browse and search the marketplace, request quotes, place and track orders, follow shipments.
- **Shippers**: create shipments for orders, update shipment stages and location.
- **Administrators**: manage users, review verification (KYB) requests and documents, view reports and platform settings.

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | React, Vite, Zustand, Axios |
| Backend | Node.js, Express.js |
| Database | MongoDB |
| Auth | JWT access tokens + httpOnly refresh cookies, role-based authorization |
| Real time | Socket.io (B2B chat, order updates) |

## Features

- JWT authentication with refresh tokens, password reset, and role-based route protection on both API and UI
- Responsive dashboards for exporters, buyers, shippers and admins
- Product marketplace with search and filters
- Order lifecycle and quote requests
- Shipment tracking with stage history
- Wallet and payments with an escrow-style flow
- Export document upload and admin review workflow
- Business verification (KYB) review queue
- In-app notifications and real-time B2B messaging
- Security middleware: Helmet, CORS, rate limiting, Joi validation, NoSQL injection sanitizing, bcrypt password hashing

## Repositories

- [ieg-backend](https://github.com/alaaalsayed39/ieg-backend): REST API (Express + MongoDB), auth, orders, shipments, payments, documents, admin and Socket.io server
- [ieg-frontend](https://github.com/alaaalsayed39/ieg-frontend): React web app with the role portals
- [ieg-platformv3](https://github.com/alaaalsayed39/ieg-platformv3): platform version of the project

## Team

- Aya Ahmed Shafiq: team leader, full-stack development
- Alaa Elsayed
- aya Ibrahim 
- Reem Shahd
- Shahd abd elmoeaz
