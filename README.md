<div align="center">

# Finance Health

### Enterprise-Grade Personal Finance Management Platform

[![React](https://img.shields.io/badge/React-18.2.0-61DAFB?logo=react&logoColor=white)](https://react.dev)
[![React Native](https://img.shields.io/badge/React_Native-0.81.5-61DAFB?logo=react&logoColor=white)](https://reactnative.dev)
[![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL-3ECF8E?logo=supabase&logoColor=white)](https://supabase.com)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0-3178C6?logo=typescript&logoColor=white)](https://typescriptlang.org)
[![Expo](https://img.shields.io/badge/Expo-54.0-000020?logo=expo&logoColor=white)](https://expo.dev)

[Live Demo](https://financehealth.org) | [Features](#-features) | [Architecture](#%EF%B8%8F-architecture) | [Tech Stack](#-tech-stack)

<br/>

![Finance Health Platform](screenshots/hero-collage.png)

*A comprehensive financial management ecosystem featuring real-time analytics, AI-powered OCR document processing, and full Hebrew RTL support.*

</div>

---

## Key Highlights

| Metric | Value |
|--------|-------|
| **Components** | 700+ React & React Native components |
| **Database** | 15+ tables with Row-Level Security |
| **Languages** | 7 languages with full RTL support |
| **Security** | Enterprise-grade auth & data isolation |
| **Platforms** | Web + iOS + Android |
| **OCR Accuracy** | 85-90% on Hebrew & English documents |

---

## Features

### Dashboard & Analytics

The dashboard provides real-time financial insights with interactive charts and smart AI-powered analysis.

| KPI Cards | Smart Analysis | Monthly Trends |
|-----------|----------------|----------------|
| ![KPI Cards](screenshots/dashboard-kpi-cards.png) | ![Smart Analysis](screenshots/dashboard-smart-analysis.png) | ![Monthly Trends](screenshots/dashboard-monthly-trend.png) |

| Income vs Expenses | Weekly Goals | Goal Notifications |
|--------------------|--------------|-------------------|
| ![Comparison](screenshots/dashboard-income-expense-comparison.png) | ![Weekly Goals](screenshots/dashboard-weekly-goal-chart.png) | ![Notifications](screenshots/dashboard-weekly-goal-notification.png) |

---

### Transaction Management

Full CRUD operations with smart categorization, filtering, and multi-currency support.

| Transaction List | Add Transaction | Transaction Details |
|------------------|-----------------|---------------------|
| ![List](screenshots/transactions-main-screen.png) | ![Form 1](screenshots/transaction-form1.png) | ![Form 2](screenshots/transaction-form2.png) |

---

### Project Budget Tracking

Track large purchases and projects with milestones, allocations, and quotation management.

| Projects Overview | Allocations | Milestones |
|-------------------|-------------|------------|
| ![Projects](screenshots/projects-main-screen.png) | ![Allocations](screenshots/project-allocations.png) | ![Milestones](screenshots/project-milestones.png) |

| Analytics | Quotations | OCR Upload |
|-----------|------------|------------|
| ![Analytics](screenshots/project-analytics.png) | ![Quotations](screenshots/project-quotations.png) | ![Upload](screenshots/project-quotation-upload.png) |

---

### Reports & Analytics

Comprehensive financial reporting with customizable date ranges, category breakdowns, and trend analysis.

| Report Filters & Charts | Income & Expense Trends |
|-------------------------|-------------------------|
| ![Reports 1](screenshots/reports-main-screen1.png) | ![Reports 2](screenshots/reports-main-screen2.png) |

**Features:**
- Filter by date range (week/month/year/custom)
- Breakdown by categories and projects
- Income vs. expense trend visualization
- Export capabilities

---

### Fixed Income Management

Manage recurring income sources with monthly tracking and override capabilities.

| Income Overview | Add/Edit Income |
|-----------------|-----------------|
| ![Fixed Income](screenshots/fixed-income-main-screen.png) | ![Income Form](screenshots/fixed-income-form.png) |

**Features:**
- Track salaries, rental income, investments
- Monthly override system for variable income
- Automatic balance calculations

---

### Fixed Expenses Management

Track recurring expenses with smart categorization and monthly adjustments.

| Expenses Overview | Add/Edit Expense |
|-------------------|------------------|
| ![Fixed Expenses](screenshots/fixed-expenses-main-screen.png) | ![Expense Form](screenshots/fixed-expenses-form.png) |

**Features:**
- Manage bills, subscriptions, loan payments
- Monthly expense overrides
- Category-based organization

---

### Category Management

Customizable expense and income categories with icon selection and color coding.

| Categories List | Add/Edit Category |
|-----------------|-------------------|
| ![Categories](screenshots/categories-main-screen.png) | ![Category Form](screenshots/categories-form.png) |

**Features:**
- Custom category creation
- Icon and color selection
- Category-based reporting integration

---

### Household Management

Multi-user household support with role-based permissions and shared financial tracking.

| Household Members |
|-------------------|
| ![Household](screenshots/household-main-screen.png) |

**Features:**
- Invite family members to shared household
- Role-based permissions (Owner/Member)
- Shared transaction visibility
- Individual privacy controls

---

### Profile & Settings

Comprehensive user profile management with security, preferences, and data controls.

| Profile Picture | Security Settings | Preferences |
|-----------------|-------------------|-------------|
| ![Profile 1](screenshots/profile-settings1.png) | ![Profile 2](screenshots/profile-settings2.png) | ![Profile 3](screenshots/profile-settings3.png) |

| Data Management | Account Settings |
|-----------------|------------------|
| ![Profile 4](screenshots/profile-settings4.png) | ![Profile 5](screenshots/profile-settings5.png) |

**Features:**
- Avatar customization with gallery
- Security settings (password, 2FA)
- Language & currency preferences
- Data export & account management
- GDPR-compliant data controls

---

### Activity Log & Audit Trail

Complete audit logging for household activities with filtering and export.

| Activity Log |
|--------------|
| ![Activity Log](screenshots/activity-log-main-screen.png) |

**Features:**
- Track all user actions (login, transactions, changes)
- Filter by action type and date
- Export audit logs
- GDPR compliance support

---

### Multi-Language Support

Full internationalization with 7 languages and complete RTL support for Hebrew.

| Language Switcher |
|-------------------|
| ![Language Bar](screenshots/language-bar.png) |

**Supported Languages:**

| Language | Code | Direction |
|----------|------|-----------|
| English | en | LTR |
| British English | en-GB | LTR |
| Hebrew | he | RTL |
| French | fr | LTR |
| German | de | LTR |
| Spanish | es | LTR |
| Russian | ru | LTR |

---

## Architecture

### System Overview

```
+---------------------------------------------------------------------------+
|                              CLIENT LAYER                                  |
+-----------------------------------+---------------------------------------+
|         WEB APPLICATION           |           MOBILE APPLICATION          |
|  +-----------------------------+  |  +----------------------------------+ |
|  |  React 18 + Vite + MUI      |  |  |  React Native + Expo 54 + Paper | |
|  |  - Glassmorphism UI         |  |  |  - iOS & Android                | |
|  |  - i18next (7 languages)    |  |  |  - Biometric Authentication     | |
|  |  - RTL/LTR Support          |  |  |  - Offline Capability           | |
|  +-----------------------------+  |  +----------------------------------+ |
+-----------------------------------+---------------------------------------+
                                     |
                                     v
+---------------------------------------------------------------------------+
|                              API LAYER                                     |
|  +---------------------------------------------------------------------+  |
|  |                    Vercel Serverless Functions                      |  |
|  |  +---------------------+    +---------------------------------+     |  |
|  |  |  OCR API Endpoint   |    |  Security Middleware            |     |  |
|  |  |  - Google Cloud     |    |  - JWT Validation               |     |  |
|  |  |    Vision API       |    |  - Rate Limiting (10 req/min)   |     |  |
|  |  |  - SHA-256 Caching  |    |  - CORS Whitelist               |     |  |
|  |  +---------------------+    +---------------------------------+     |  |
|  +---------------------------------------------------------------------+  |
+---------------------------------------------------------------------------+
                                     |
                                     v
+---------------------------------------------------------------------------+
|                            DATABASE LAYER                                  |
|  +---------------------------------------------------------------------+  |
|  |                    Supabase (PostgreSQL)                            |  |
|  |  +----------------+  +----------------+  +---------------------+    |  |
|  |  |  User Domain   |  | Financial Data |  |  Project Domain     |    |  |
|  |  |  - profiles    |  |  - transactions|  |  - projects         |    |  |
|  |  |  - households  |  |  - fixed_income|  |  - milestones       |    |  |
|  |  |  - consent     |  |  - fixed_expense| |  - quotations       |    |  |
|  |  +----------------+  +----------------+  +---------------------+    |  |
|  |                                                                     |  |
|  |  Row-Level Security (RLS) on ALL tables - Household isolation       |  |
|  |  Realtime subscriptions for live updates                            |  |
|  +---------------------------------------------------------------------+  |
+---------------------------------------------------------------------------+
```

### Data Flow

```
User Action --> React/RN Component --> Supabase Client --> RLS Policy Check --> PostgreSQL
                                                                                    |
                    +---------------------------------------------------------------+
                    v
            Realtime Subscription --> State Update --> UI Re-render
```

---

## Tech Stack

### Frontend (Web)

| Technology | Purpose |
|------------|---------|
| ![React](https://img.shields.io/badge/React-18.2.0-61DAFB?logo=react&logoColor=white) | UI Framework with Hooks & Context API |
| ![Vite](https://img.shields.io/badge/Vite-5.0.8-646CFF?logo=vite&logoColor=white) | Lightning-fast build tool |
| ![Material UI](https://img.shields.io/badge/MUI-5.14.20-007FFF?logo=mui&logoColor=white) | Component library with custom glassmorphism theme |
| ![i18next](https://img.shields.io/badge/i18next-25.7.2-26A69A?logo=i18next&logoColor=white) | Internationalization (7 languages, RTL support) |
| ![Recharts](https://img.shields.io/badge/Recharts-2.10.3-FF6384?logo=chartdotjs&logoColor=white) | Data visualization & charts |

### Mobile

| Technology | Purpose |
|------------|---------|
| ![React Native](https://img.shields.io/badge/React_Native-0.81.5-61DAFB?logo=react&logoColor=white) | Cross-platform mobile framework |
| ![Expo](https://img.shields.io/badge/Expo-54.0.30-000020?logo=expo&logoColor=white) | Development platform & native APIs |
| ![React Native Paper](https://img.shields.io/badge/Paper-5.14.5-6200EE?logo=material-design&logoColor=white) | Material Design components |
| ![Reanimated](https://img.shields.io/badge/Reanimated-4.1.1-FF4081?logo=react&logoColor=white) | Smooth 60fps animations |

### Backend & Database

| Technology | Purpose |
|------------|---------|
| ![Supabase](https://img.shields.io/badge/Supabase-2.80.0-3ECF8E?logo=supabase&logoColor=white) | PostgreSQL database with realtime & auth |
| ![Vercel](https://img.shields.io/badge/Vercel-Serverless-000000?logo=vercel&logoColor=white) | Edge functions & deployment |
| ![Google Cloud](https://img.shields.io/badge/Cloud_Vision-4.0.0-4285F4?logo=google-cloud&logoColor=white) | OCR document processing |

### Security & DevOps

| Technology | Purpose |
|------------|---------|
| ![JWT](https://img.shields.io/badge/JWT-Auth-000000?logo=json-web-tokens&logoColor=white) | Secure authentication tokens |
| ![RLS](https://img.shields.io/badge/RLS-PostgreSQL-336791?logo=postgresql&logoColor=white) | Row-Level Security for data isolation |
| ![DOMPurify](https://img.shields.io/badge/DOMPurify-3.3.1-FF6B6B?logo=html5&logoColor=white) | XSS attack prevention |

---

## Technical Deep-Dive: OCR Pipeline

The most technically challenging feature - a 7-stage document processing pipeline that achieves **85-90% accuracy** on Hebrew and English financial documents.

### Pipeline Architecture

```
+-------------+    +-------------+    +-------------+    +-------------+
|   UPLOAD    |--->|  MULTI-PASS |--->|   GOOGLE    |--->|   HEBREW    |
|   Image/PDF |    |     OCR     |    |   CLOUD     |    |   PATTERN   |
|             |    |  (rotation) |    |   VISION    |    |   MATCHER   |
+-------------+    +-------------+    +-------------+    +-------------+
                                                                |
+-------------+    +-------------+    +-------------+           |
|   FINAL     |<---|  CONFIDENCE |<---|    FIELD    |<---+------+
|   OUTPUT    |    |   SCORER    |    |DISAMBIGUATOR|    |
|             |    | (4D scoring)|    | (30+ rules) |    |
+-------------+    +-------------+    +-------------+    |
                                                         |
                                      +-------------+    |
                                      |  SPATIAL    |<---+
                                      | EXTRACTOR   |
                                      |(bounding box)|
                                      +-------------+
```

### Stage Breakdown

| Stage | Component | Purpose |
|-------|-----------|---------|
| 1 | **Multi-Pass OCR** | 3 rotation attempts (0, 90, 270 degrees) for optimal text extraction |
| 2 | **Google Cloud Vision** | Primary OCR engine with word-level bounding boxes |
| 3 | **Hebrew Pattern Matcher** | 90+ Hebrew keyword patterns for field identification |
| 4 | **Spatial Extractor** | Analyzes document layout using coordinate geometry |
| 5 | **Field Disambiguator** | 30+ exclusion rules to resolve ambiguous extractions |
| 6 | **Confidence Scorer** | 4-dimensional scoring (text match, position, format, context) |
| 7 | **Line Item Extractor** | Table detection and row/column parsing |

### Key Challenges Solved

| Challenge | Solution |
|-----------|----------|
| **Hebrew RTL text mixed with LTR numbers** | Bidirectional text normalization algorithm |
| **Inconsistent invoice formats** | Template fingerprinting with fuzzy matching |
| **Ambiguous field labels** | Context-aware disambiguation with exclusion rules |
| **Low-quality scans** | Multi-pass rotation + contrast enhancement |
| **Caching for performance** | SHA-256 hash-based result caching |

### Performance Metrics

| Metric | Value |
|--------|-------|
| Accuracy (English docs) | ~90% |
| Accuracy (Hebrew docs) | ~85% |
| Average processing time | < 3 seconds |
| Cache hit rate | ~40% (repeat documents) |

---

## Security Features

Built with enterprise-grade security practices from day one.

### Authentication & Authorization

| Layer | Implementation |
|-------|----------------|
| **Authentication** | Supabase Auth with JWT tokens |
| **Session Management** | Secure httpOnly cookies, auto-logout at 7 AM daily |
| **Mobile Auth** | Biometric authentication (Face ID / Fingerprint) |
| **Password Security** | Bcrypt hashing, minimum complexity requirements |

### Data Protection

| Feature | Description |
|---------|-------------|
| **Row-Level Security (RLS)** | All 15+ tables protected - users can ONLY access their household's data |
| **Multi-Tenant Isolation** | Household-based data separation at database level |
| **Input Sanitization** | DOMPurify on all user-generated content (XSS prevention) |
| **SQL Injection Prevention** | Parameterized queries via Supabase client |

### API Security

| Protection | Implementation |
|------------|----------------|
| **Rate Limiting** | 10 requests/minute per user on OCR endpoint |
| **CORS Whitelist** | Only approved domains can access API |
| **JWT Validation** | All API routes verify Supabase JWT tokens |
| **Environment Secrets** | All credentials in environment variables, never in code |

### Compliance

| Standard | Implementation |
|----------|----------------|
| **GDPR** | User consent tracking, data export, right to deletion |
| **Audit Trail** | Complete activity logging for all user actions |
| **Legal Documents** | Version-controlled privacy policy & terms of service |

### RLS Policy Example

```sql
-- Users can only see transactions from their household
CREATE POLICY "household_isolation" ON transactions
FOR ALL USING (
  household_id IN (
    SELECT household_id FROM user_profiles
    WHERE id = auth.uid()
  )
);
```

---

## Technical Challenges Solved

Real engineering problems encountered and solved during development.

### 1. Hebrew OCR with Mixed RTL/LTR Content

**Problem:** Hebrew text reads right-to-left, but numbers and English words read left-to-right. Standard OCR engines return jumbled text.

**Solution:**
- Built bidirectional text normalization algorithm
- Created 90+ Hebrew-specific regex patterns for financial terms
- Implemented spatial analysis to detect text direction by position

**Result:** 85% accuracy on Hebrew invoices (industry average: ~60%)

---

### 2. Real-Time Multi-Tenant Data Isolation

**Problem:** Multiple household members need to see shared data instantly, but must never see other households' data.

**Solution:**
- RLS policies on ALL tables with household_id checks
- Supabase Realtime subscriptions scoped to household
- Optimistic UI updates with server reconciliation

**Result:** Zero data leakage incidents, <100ms sync latency

---

### 3. Cross-Platform UI Consistency

**Problem:** Maintaining identical UX across Web (React), iOS, and Android with shared business logic.

**Solution:**
- Shared service layer for API calls
- Platform-agnostic state management patterns
- Unified design system (Glassmorphism) adapted per platform
- Custom hooks for responsive behavior (`useResponsiveLayout`, `useIsRTL`)

**Result:** 95% feature parity across all platforms

---

### 4. Full RTL Support Without Breaking LTR

**Problem:** Hebrew users need complete RTL interface, but app must work perfectly in 6 LTR languages too.

**Solution:**
- `useDirection()` hook - never hardcode `dir="rtl"`
- Conditional flexbox direction (`row` vs `row-reverse`)
- RTL-aware icon positioning
- Separate CSS logical properties where supported

**Result:** Seamless language switching, zero layout bugs

---

### 5. Multi-Currency with Intelligent Detection

**Problem:** Users worldwide need to see amounts in their local currency with proper formatting (symbol position, decimal separators).

**Solution:**
- IP-based currency auto-detection on first visit (Country.is API)
- 22 supported currencies with locale-aware formatting
- User preference persistence to database
- Real-time currency display updates across all components

**Result:** Automatic localization for users in 22+ countries

---

## Project Scale

| Metric | Count |
|--------|-------|
| React & React Native Components | 700+ |
| Database Tables | 15+ |
| Database Migrations | 40+ |
| Supported Languages | 7 |
| Supported Currencies | 22 |
| Platforms | 3 (Web, iOS, Android) |
| RLS-Protected Tables | 100% |
| Development Period | 6 months |
| Production Status | Live at [financehealth.org](https://financehealth.org) |

---

## About the Developer

I built Finance Health to solve my own household's financial tracking needs, and it evolved into a comprehensive platform showcasing modern full-stack development practices.

### What This Project Demonstrates

- **End-to-end product ownership** - From concept to production deployment
- **Complex system design** - Multi-tier architecture with security at every layer
- **Cross-platform development** - Single codebase philosophy, platform-specific optimizations
- **Internationalization expertise** - Full RTL support, 7 languages
- **AI/ML integration** - OCR pipeline with intelligent document processing

### Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?logo=linkedin&logoColor=white)](https://linkedin.com/in/YOUR_PROFILE)
[![Email](https://img.shields.io/badge/Email-Contact-EA4335?logo=gmail&logoColor=white)](mailto:your.email@example.com)

---

## License

This repository showcases the architecture and features of Finance Health.
The source code is proprietary and not included in this repository.

2024-2025 All rights reserved.
