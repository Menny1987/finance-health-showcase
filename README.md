# Finance Health

> A comprehensive personal finance management platform with OCR-powered quotation processing, multi-platform support, and enterprise-grade security.

[![Live Demo](https://img.shields.io/badge/Live%20Demo-financehealth.org-blue)](https://financehealth.org)
[![React](https://img.shields.io/badge/React-18.2.0-61DAFB?logo=react)](https://reactjs.org/)
[![React Native](https://img.shields.io/badge/React%20Native-0.81.5-61DAFB?logo=react)](https://reactnative.dev/)
[![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL-3ECF8E?logo=supabase)](https://supabase.com/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0-3178C6?logo=typescript)](https://www.typescriptlang.org/)

---

## Overview

**Finance Health** is a full-stack personal finance application that helps users track expenses, manage budgets, process quotations with OCR, and gain insights into their financial health. Built with modern technologies and deployed to production.

### Key Highlights

- **708+ React/React Native components** across web and mobile platforms
- **Advanced OCR system** with 75-80% accuracy for Hebrew and English documents
- **Real-time data sync** using Supabase WebSocket subscriptions
- **Enterprise security** with Row-Level Security policies
- **6 languages supported** including full RTL Hebrew support
- **Production deployed** at [financehealth.org](https://financehealth.org)

---

## Features

### Dashboard & Analytics
![Dashboard Preview](screenshots/dashboard.png)

- **KPI Cards** with glassmorphism design showing income, expenses, savings, and savings rate
- **Interactive Charts**: Expense breakdown (donut), 6-month trends (line), weekly goals (bar)
- **Real-time updates** via WebSocket subscriptions
- **Color-coded indicators** (green/yellow/red) for financial health status

### Transaction Management
- Full CRUD operations with real-time validation
- 30+ categories with emoji icons
- Hebrew date format support (DD/MM/YYYY)
- ILS currency formatting
- Searchable transaction history

### OCR Quotation Processing
![OCR System](screenshots/ocr-quotations.png)

**4-Layer Extraction Pipeline:**
1. **Keyword Matching**: 90+ Hebrew/English keyword variations
2. **Spatial Context**: Zone detection with distance-based scoring
3. **Field Disambiguation**: 30+ exclusion rules
4. **Confidence Scoring**: Multi-dimensional accuracy assessment

**Extracts 8 fields automatically:**
- Supplier name & contact details
- Total amount & quotation number
- Payment terms, delivery days, warranty

### Project Budget Tracking
- Budget vs actual visualization
- Category-based allocations
- Milestone tracking with progress bars
- Reusable project templates
- Overspending alerts

### Mobile App (iOS & Android)
![Mobile App](screenshots/mobile-dashboard.jpg)

- Native performance with React Native + Expo
- Biometric authentication (Face ID/Fingerprint)
- Offline-capable with sync
- Landscape mode support
- Haptic feedback

### Multi-Language Support
| Language | RTL Support | Status |
|----------|-------------|--------|
| English | No | Full |
| Hebrew | Yes | Full |
| German | No | Full |
| Spanish | No | Full |
| French | No | Full |
| Russian | No | Full |

---

## Tech Stack

### Frontend (Web)
| Technology | Purpose |
|------------|---------|
| React 18.2 | UI Framework |
| Vite 5.0 | Build Tool |
| Material-UI 5.14 | Component Library |
| Recharts 2.10 | Data Visualization |
| i18next 25.7 | Internationalization |
| Tesseract.js 6.0 | OCR Engine |

### Mobile
| Technology | Purpose |
|------------|---------|
| React Native 0.81 | Cross-platform Framework |
| Expo 54 | Development Platform |
| Expo Router | Navigation |
| React Native Paper | UI Components |
| Gifted Charts | Data Visualization |

### Backend & Database
| Technology | Purpose |
|------------|---------|
| Supabase | Backend-as-a-Service |
| PostgreSQL 12+ | Database |
| Row-Level Security | Multi-tenant Security |
| WebSocket | Real-time Subscriptions |

### DevOps
| Technology | Purpose |
|------------|---------|
| Vercel | Hosting & CDN |
| GitHub Actions | CI/CD |
| Custom Domain | financehealth.org |

---

## Architecture

### System Overview
```
┌─────────────────────────────────────────────────────────────────┐
│                         CLIENTS                                  │
├─────────────────────┬───────────────────────────────────────────┤
│    React Web App    │         React Native Mobile App           │
│   (financehealth.org)│           (iOS / Android)                 │
└─────────┬───────────┴───────────────────┬───────────────────────┘
          │                               │
          │         HTTPS/WSS             │
          ▼                               ▼
┌─────────────────────────────────────────────────────────────────┐
│                      SUPABASE PLATFORM                          │
├─────────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐ │
│  │   Auth      │  │  Real-time  │  │      Storage            │ │
│  │  (JWT)      │  │  (WebSocket)│  │   (PDFs, Images)        │ │
│  └─────────────┘  └─────────────┘  └─────────────────────────┘ │
├─────────────────────────────────────────────────────────────────┤
│                    PostgreSQL Database                          │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Row-Level Security (RLS) - Household-based isolation   │   │
│  └─────────────────────────────────────────────────────────┘   │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐  │
│  │households│ │transactions│ │projects│ │quotations│ │ logs  │  │
│  └─────────┘ └─────────┘ └─────────┘ └─────────┘ └─────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

### OCR Pipeline
```
┌──────────┐    ┌──────────────┐    ┌─────────────┐    ┌──────────┐
│  Upload  │───▶│ PDF Detection│───▶│   Extract   │───▶│ Validate │
│   PDF    │    │Digital/Scanned│   │    Text     │    │  Fields  │
└──────────┘    └──────────────┘    └─────────────┘    └──────────┘
                                           │
                     ┌─────────────────────┼─────────────────────┐
                     ▼                     ▼                     ▼
              ┌─────────────┐      ┌─────────────┐      ┌─────────────┐
              │   Keyword   │      │   Spatial   │      │   Pattern   │
              │   Matching  │      │   Context   │      │   Rules     │
              │  (90+ vars) │      │  (Zones)    │      │  (30+ rules)│
              └─────────────┘      └─────────────┘      └─────────────┘
                     │                     │                     │
                     └─────────────────────┼─────────────────────┘
                                           ▼
                                    ┌─────────────┐
                                    │ Confidence  │
                                    │   Scoring   │
                                    │  (0-100%)   │
                                    └─────────────┘
```

### Database Schema (Simplified)
```
households
├── household_members
├── transactions
├── fixed_income
├── fixed_expenses
├── categories
│   └── subcategories
├── projects
│   ├── project_allocations
│   ├── project_milestones
│   └── project_quotations
├── weekly_expense_goals
└── activity_logs
```

---

## Development Metrics

| Metric | Value |
|--------|-------|
| Total Commits | 173+ |
| React Components | 708 |
| Service Modules | 30+ |
| Database Tables | 15+ |
| Database Migrations | 40+ |
| Languages Supported | 6 |
| OCR Accuracy | 75-80% |
| Development Time | 3+ months |

---

## Screenshots

### Web Application
| Dashboard | Transactions | Reports |
|-----------|--------------|---------|
| ![Dashboard](screenshots/dashboard.png) | ![Transactions](screenshots/transactions.png) | ![Reports](screenshots/reports.png) |

| Categories | Projects | OCR Quotations |
|------------|----------|----------------|
| ![Categories](screenshots/categories.png) | ![Projects](screenshots/projects.png) | ![OCR](screenshots/ocr-quotations.png) |

### Mobile Application
| Mobile Dashboard | Profile | Allocations |
|------------------|---------|-------------|
| ![Mobile Dashboard](screenshots/mobile-dashboard.jpg) | ![Profile](screenshots/profile.png) | ![Allocations](screenshots/allocations.png) |

---

## Security Features

- **Authentication**: Supabase Auth with email verification
- **Authorization**: Row-Level Security on all tables
- **Data Isolation**: Household-based multi-tenancy
- **Encryption**: HTTPS/TLS 1.3 via Vercel
- **Session Management**: JWT with auto-logout
- **GDPR Ready**: Privacy-first architecture

---

## Technical Challenges Solved

### 1. Hebrew OCR Accuracy
**Challenge**: Standard OCR engines perform poorly on Hebrew text.
**Solution**: Built custom keyword system with 90+ bidirectional variations and spatial context awareness.

### 2. Real-time Multi-tenant Data
**Challenge**: Secure data isolation with live updates.
**Solution**: Supabase RLS policies + WebSocket subscriptions filtered by household_id.

### 3. Cross-platform Consistency
**Challenge**: Maintaining UI/UX parity across web and mobile.
**Solution**: Shared Supabase backend, common service layer, and design system.

### 4. RTL Language Support
**Challenge**: Hebrew requires complete right-to-left layout.
**Solution**: jss-rtl + stylis-plugin-rtl with conditional styling.

---

## About the Developer

This project was built as a comprehensive demonstration of full-stack development skills including:

- Modern React/React Native development
- Database design and optimization
- OCR and document processing
- Security-first architecture
- Production deployment and DevOps
- International application design

---

## Contact

- **Portfolio**: [Your Portfolio URL]
- **LinkedIn**: [Your LinkedIn]
- **Email**: [Your Email]

---

## License

This repository contains showcase materials only. The source code is proprietary.

© 2024-2025 Finance Health. All rights reserved.
