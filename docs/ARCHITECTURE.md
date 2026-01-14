# Finance Health - Architecture Documentation

## System Architecture

### High-Level Overview

Finance Health follows a modern **JAMstack architecture** with a serverless backend:

```
┌────────────────────────────────────────────────────────────────────────┐
│                           PRESENTATION LAYER                            │
├────────────────────────────────┬───────────────────────────────────────┤
│         React Web App          │       React Native Mobile App          │
│    ┌─────────────────────┐     │     ┌─────────────────────┐           │
│    │ Material-UI + MUI   │     │     │ React Native Paper  │           │
│    │ Recharts            │     │     │ Gifted Charts       │           │
│    │ i18next (6 langs)   │     │     │ Expo Router         │           │
│    │ Context API         │     │     │ Context API         │           │
│    └─────────────────────┘     │     └─────────────────────┘           │
└────────────────────────────────┴───────────────────────────────────────┘
                                    │
                                    │ HTTPS / WebSocket
                                    ▼
┌────────────────────────────────────────────────────────────────────────┐
│                           BACKEND LAYER (Supabase)                      │
├────────────────────────────────────────────────────────────────────────┤
│  ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────────────┐  │
│  │    Auth    │ │  Real-time │ │   Storage  │ │   Edge Functions   │  │
│  │   (JWT)    │ │ (WebSocket)│ │   (S3)     │ │   (Serverless)     │  │
│  └────────────┘ └────────────┘ └────────────┘ └────────────────────┘  │
├────────────────────────────────────────────────────────────────────────┤
│                         PostgreSQL Database                             │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │              Row-Level Security (Multi-tenant Isolation)          │  │
│  └──────────────────────────────────────────────────────────────────┘  │
└────────────────────────────────────────────────────────────────────────┘
```

---

## Frontend Architecture

### Component Hierarchy

```
App (Root)
├── ThemeProvider
│   └── Provides dark/light theme context
├── AuthProvider
│   └── Manages authentication state
├── HouseholdProvider
│   └── Manages multi-household context
├── DirectionProvider
│   └── Manages RTL/LTR based on language
└── BrowserRouter
    ├── PublicRoutes
    │   ├── /login
    │   ├── /signup
    │   └── /forgot-password
    └── ProtectedRoutes (RequireAuth wrapper)
        ├── /dashboard
        ├── /transactions
        ├── /fixed-income
        ├── /fixed-expenses
        ├── /categories
        ├── /projects
        ├── /quotations
        ├── /reports
        ├── /activity-log
        ├── /weekly-goals
        └── /profile
```

### State Management Pattern

```
┌─────────────────────────────────────────────────────────────────┐
│                      GLOBAL STATE (Context API)                  │
├─────────────────┬─────────────────┬─────────────────────────────┤
│   AuthContext   │ HouseholdContext│     ThemeContext            │
│ ├─ user         │ ├─ households   │ ├─ mode (light/dark)        │
│ ├─ session      │ ├─ currentHH    │ └─ toggleTheme()            │
│ ├─ loading      │ └─ switchHH()   │                             │
│ └─ signOut()    │                 │                             │
└─────────────────┴─────────────────┴─────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    COMPONENT LOCAL STATE                         │
│  useState() - Form data, UI state, local filters                │
│  useEffect() - Data fetching, subscriptions, side effects       │
└─────────────────────────────────────────────────────────────────┘
```

### Service Layer Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         COMPONENTS                               │
│  Dashboard.jsx  │  Transactions.jsx  │  Projects.jsx  │  etc.   │
└────────┬────────┴────────┬───────────┴────────┬───────┴─────────┘
         │                 │                    │
         ▼                 ▼                    ▼
┌─────────────────────────────────────────────────────────────────┐
│                      SERVICE MODULES                             │
├─────────────────┬─────────────────┬─────────────────────────────┤
│ dashboardService│transactionService│    projectsService         │
│ ├─ getKPIs()    │ ├─ getAll()      │ ├─ getProjects()           │
│ ├─ getTrends()  │ ├─ create()      │ ├─ createProject()         │
│ └─ getBreakdown()│ ├─ update()     │ ├─ getAllocations()        │
│                 │ └─ delete()      │ └─ getMilestones()         │
└─────────────────┴─────────────────┴─────────────────────────────┘
         │                 │                    │
         └─────────────────┼────────────────────┘
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│                    SUPABASE CLIENT                               │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐  │
│  │   Query     │  │  Real-time  │  │       Storage           │  │
│  │  Builder    │  │Subscriptions│  │      Operations         │  │
│  └─────────────┘  └─────────────┘  └─────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Database Architecture

### Entity Relationship Diagram

```
                            ┌─────────────────┐
                            │   households    │
                            │─────────────────│
                            │ id (PK)         │
                            │ name            │
                            │ created_at      │
                            └────────┬────────┘
                                     │
         ┌───────────────────────────┼───────────────────────────┐
         │                           │                           │
         ▼                           ▼                           ▼
┌─────────────────┐      ┌─────────────────┐      ┌─────────────────┐
│household_members│      │  transactions   │      │    projects     │
│─────────────────│      │─────────────────│      │─────────────────│
│ id (PK)         │      │ id (PK)         │      │ id (PK)         │
│ household_id(FK)│      │ household_id(FK)│      │ household_id(FK)│
│ user_id (FK)    │      │ amount          │      │ name            │
│ role            │      │ category_id(FK) │      │ budget          │
│ is_active       │      │ description     │      │ status          │
└─────────────────┘      │ transaction_date│      └────────┬────────┘
                         └─────────────────┘               │
                                                           │
                    ┌──────────────────────────────────────┼─────────┐
                    │                    │                 │         │
                    ▼                    ▼                 ▼         ▼
         ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
         │  allocations    │  │   milestones    │  │   quotations    │
         │─────────────────│  │─────────────────│  │─────────────────│
         │ id (PK)         │  │ id (PK)         │  │ id (PK)         │
         │ project_id (FK) │  │ project_id (FK) │  │ project_id (FK) │
         │ category_id(FK) │  │ name            │  │ supplier_name   │
         │ allocated_amount│  │ target_date     │  │ total_amount    │
         └─────────────────┘  │ is_completed    │  │ pdf_url         │
                              └─────────────────┘  └─────────────────┘
```

### Row-Level Security (RLS) Pattern

```sql
-- Example RLS Policy for transactions table
CREATE POLICY "Users can only access their household's transactions"
ON transactions
FOR ALL
USING (
  household_id IN (
    SELECT household_id
    FROM household_members
    WHERE user_id = auth.uid()
    AND is_active = true
  )
);
```

**Security Flow:**
```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Client    │────▶│  Supabase   │────▶│  RLS Check  │────▶│   Query     │
│   Request   │     │   Auth      │     │  (Policy)   │     │  Execution  │
└─────────────┘     └─────────────┘     └─────────────┘     └─────────────┘
                           │                   │
                           ▼                   ▼
                    Extract user_id      Filter by household_id
                    from JWT token       based on membership
```

---

## OCR System Architecture

### Processing Pipeline

```
┌──────────────────────────────────────────────────────────────────────────┐
│                           OCR PROCESSING PIPELINE                         │
└──────────────────────────────────────────────────────────────────────────┘

Step 1: Input Detection
┌─────────────┐     ┌─────────────────────┐     ┌─────────────────────────┐
│   Upload    │────▶│   PDF Type Check    │────▶│ Digital: Use PDF.js     │
│    PDF      │     │                     │     │ Scanned: Use Tesseract  │
└─────────────┘     └─────────────────────┘     └─────────────────────────┘

Step 2: Text Extraction
┌─────────────────────────────────────────────────────────────────────────┐
│                        EXTRACTION LAYER                                  │
├─────────────────────────────┬───────────────────────────────────────────┤
│     PDF.js (Digital)        │        Tesseract.js (Scanned)             │
│  • Fast, accurate text      │  • Hebrew + English recognition           │
│  • Preserves formatting     │  • Image preprocessing                    │
│  • Extracts coordinates     │  • Confidence scores per word             │
└─────────────────────────────┴───────────────────────────────────────────┘

Step 3: Field Extraction (4-Layer System)
┌─────────────────────────────────────────────────────────────────────────┐
│ Layer 1: KEYWORD MATCHING                                                │
│ • 90+ keyword variations (Hebrew + English)                             │
│ • Fuzzy matching for OCR errors                                         │
│ • Bidirectional text handling                                           │
├─────────────────────────────────────────────────────────────────────────┤
│ Layer 2: SPATIAL CONTEXT                                                 │
│ • Zone detection (header/body/footer)                                   │
│ • Distance-based scoring                                                │
│ • Position-aware field location                                         │
├─────────────────────────────────────────────────────────────────────────┤
│ Layer 3: DISAMBIGUATION RULES                                            │
│ • 30+ exclusion rules                                                   │
│ • False positive prevention                                             │
│ • Business logic validation                                             │
├─────────────────────────────────────────────────────────────────────────┤
│ Layer 4: CONFIDENCE SCORING                                              │
│ • OCR confidence (0-100%)                                               │
│ • Pattern match score                                                   │
│ • Context match score                                                   │
│ • Business rules score                                                  │
│ • Final weighted average                                                │
└─────────────────────────────────────────────────────────────────────────┘

Step 4: Output & Validation
┌─────────────────────────────────────────────────────────────────────────┐
│                         EXTRACTED FIELDS                                 │
├─────────────────┬─────────────────┬─────────────────────────────────────┤
│ supplier_name   │ total_amount    │ quotation_number                    │
│ quotation_date  │ supplier_email  │ supplier_phone                      │
│ contact_person  │ delivery_days   │ warranty_months                     │
└─────────────────┴─────────────────┴─────────────────────────────────────┘
                              │
                              ▼
                    ┌─────────────────┐
                    │   Validation    │
                    │ • Amount range  │
                    │ • Date sanity   │
                    │ • Phone format  │
                    │ • Required flds │
                    └─────────────────┘
```

### Confidence Scoring Algorithm

```
Final Confidence = Weighted Average of:
┌──────────────────────────────────────────────────────────────┐
│ Component              │ Weight │ Description                │
├────────────────────────┼────────┼────────────────────────────┤
│ OCR Confidence         │  25%   │ Tesseract word confidence  │
│ Pattern Match          │  30%   │ Regex pattern strength     │
│ Context Match          │  25%   │ Spatial zone accuracy      │
│ Business Rules         │  20%   │ Validation pass rate       │
└────────────────────────┴────────┴────────────────────────────┘

Visual Indicator:
• Green (70-100%): High confidence, auto-fill
• Yellow (40-69%): Medium confidence, review suggested
• Red (0-39%): Low confidence, manual entry required
```

---

## Mobile Architecture

### React Native Structure

```
mobile/
├── app/                          # Expo Router pages
│   ├── (app)/                    # Authenticated routes
│   │   ├── (tabs)/               # Bottom tab navigation
│   │   │   ├── dashboard.tsx
│   │   │   ├── transactions.tsx
│   │   │   ├── projects.tsx
│   │   │   ├── reports.tsx
│   │   │   └── more.tsx
│   │   ├── categories.tsx
│   │   ├── fixed-income.tsx
│   │   └── fixed-expenses.tsx
│   ├── (auth)/                   # Auth routes
│   │   ├── login.tsx
│   │   ├── signup.tsx
│   │   └── forgot-password.tsx
│   └── _layout.tsx               # Root layout
├── src/
│   ├── components/               # Reusable components
│   │   ├── GlassCard.tsx
│   │   ├── KPICard.tsx
│   │   └── LanguageSwitcher.tsx
│   ├── contexts/                 # Context providers
│   ├── hooks/                    # Custom hooks
│   ├── services/                 # API services
│   └── i18n/                     # Translations
└── assets/                       # Images, fonts
```

### Navigation Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        ROOT LAYOUT                               │
│                    (Authentication Check)                        │
└───────────────────────────┬─────────────────────────────────────┘
                            │
            ┌───────────────┴───────────────┐
            ▼                               ▼
    ┌───────────────┐              ┌───────────────┐
    │  AUTH STACK   │              │   APP STACK   │
    │ (Unauthenticated)            │ (Authenticated)│
    ├───────────────┤              ├───────────────┤
    │ • Login       │              │ • Tab Navigator│
    │ • Signup      │              │   ├─ Dashboard │
    │ • Forgot Pass │              │   ├─ Trans.    │
    └───────────────┘              │   ├─ Projects  │
                                   │   ├─ Reports   │
                                   │   └─ More      │
                                   │ • Categories   │
                                   │ • Fixed Income │
                                   │ • Fixed Expense│
                                   └───────────────┘
```

---

## Security Architecture

### Authentication Flow

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Client    │────▶│  Supabase   │────▶│   Verify    │────▶│   Return    │
│   Login     │     │   Auth      │     │  Password   │     │    JWT      │
└─────────────┘     └─────────────┘     └─────────────┘     └─────────────┘
                                                                   │
┌──────────────────────────────────────────────────────────────────┘
│
▼
┌─────────────────────────────────────────────────────────────────────────┐
│                         JWT PAYLOAD                                      │
│ {                                                                        │
│   "sub": "user-uuid",                                                   │
│   "email": "user@example.com",                                          │
│   "role": "authenticated",                                              │
│   "exp": 1234567890                                                     │
│ }                                                                        │
└─────────────────────────────────────────────────────────────────────────┘
```

### Data Access Control

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    MULTI-TENANT DATA ISOLATION                          │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│   User A (Household 1)          User B (Household 2)                    │
│   ┌─────────────────┐           ┌─────────────────┐                     │
│   │ Transactions A  │           │ Transactions B  │                     │
│   │ Projects A      │    ✗      │ Projects B      │                     │
│   │ Quotations A    │◄──────────│ Quotations B    │                     │
│   └─────────────────┘  No Access└─────────────────┘                     │
│                                                                          │
│   RLS Policy: household_id = user's household membership                │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Performance Optimizations

### Frontend
- **Vite** for fast HMR and optimized builds
- **Code splitting** via React Router lazy loading
- **Memoization** with useMemo/useCallback for expensive operations
- **Virtual scrolling** for large lists

### Database
- **Indexes** on frequently queried columns
- **Composite indexes** for multi-column filters
- **Connection pooling** via Supabase
- **Query optimization** with proper JOINs

### Real-time
- **WebSocket connections** for live updates
- **Subscription filtering** to reduce payload
- **Debouncing** for rapid updates
- **Optimistic UI** for perceived performance

---

## Deployment Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         DEPLOYMENT PIPELINE                              │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│   ┌──────────┐     ┌──────────┐     ┌──────────┐     ┌──────────────┐  │
│   │  GitHub  │────▶│  Vercel  │────▶│  Build   │────▶│   Deploy     │  │
│   │   Push   │     │  Webhook │     │  (Vite)  │     │   (CDN)      │  │
│   └──────────┘     └──────────┘     └──────────┘     └──────────────┘  │
│                                                                          │
│   Production: financehealth.org                                         │
│   Preview: pr-{number}.vercel.app                                       │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Future Architecture Considerations

### Planned Enhancements
1. **ML-based OCR** - Train custom models for supplier-specific patterns
2. **Caching layer** - Redis for frequently accessed data
3. **Background jobs** - For PDF processing and reports
4. **API gateway** - For rate limiting and analytics
