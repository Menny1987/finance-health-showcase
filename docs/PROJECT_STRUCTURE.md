# Finance Health - Project Structure

## Repository Overview

```
finance-health/
├── frontend/                    # React 18 Web Application
├── mobile/                      # React Native + Expo Mobile App
├── database/                    # Database schemas and migrations
├── supabase/                    # Supabase configuration
├── docs/                        # Documentation
├── scripts/                     # Utility scripts
└── [config files]               # Various configuration files
```

---

## Frontend Structure (React Web App)

```
frontend/
├── public/
│   ├── index.html
│   └── favicon.ico
├── src/
│   ├── components/              # Reusable UI components
│   │   ├── common/              # Shared components
│   │   │   ├── Button.jsx
│   │   │   ├── Card.jsx
│   │   │   ├── Modal.jsx
│   │   │   ├── Table.jsx
│   │   │   └── Loading.jsx
│   │   ├── layout/              # Layout components
│   │   │   ├── Header.jsx
│   │   │   ├── Sidebar.jsx
│   │   │   ├── Footer.jsx
│   │   │   └── PageContainer.jsx
│   │   ├── dashboard/           # Dashboard-specific
│   │   │   ├── KPICard.jsx
│   │   │   ├── ExpenseChart.jsx
│   │   │   ├── TrendChart.jsx
│   │   │   └── WeeklyGoals.jsx
│   │   ├── transactions/        # Transaction components
│   │   │   ├── TransactionForm.jsx
│   │   │   ├── TransactionList.jsx
│   │   │   └── TransactionFilters.jsx
│   │   ├── projects/            # Project management
│   │   │   ├── ProjectCard.jsx
│   │   │   ├── AllocationForm.jsx
│   │   │   └── MilestoneTracker.jsx
│   │   ├── quotations/          # OCR quotation system
│   │   │   ├── QuotationUpload.jsx
│   │   │   ├── ExtractionPreview.jsx
│   │   │   ├── ConfidenceBadge.jsx
│   │   │   └── ManualCorrection.jsx
│   │   └── forms/               # Form components
│   │       ├── CategorySelect.jsx
│   │       ├── DatePicker.jsx
│   │       └── AmountInput.jsx
│   ├── contexts/                # React Context providers
│   │   ├── AuthContext.jsx
│   │   ├── HouseholdContext.jsx
│   │   ├── ThemeContext.jsx
│   │   └── DirectionContext.jsx
│   ├── hooks/                   # Custom React hooks
│   │   ├── useAuth.js
│   │   ├── useHousehold.js
│   │   ├── useTransactions.js
│   │   ├── useRealtime.js
│   │   └── useDirection.js
│   ├── services/                # API service layer
│   │   ├── supabaseClient.js
│   │   ├── authService.js
│   │   ├── transactionService.js
│   │   ├── projectService.js
│   │   ├── quotationService.js
│   │   ├── dashboardService.js
│   │   ├── categoryService.js
│   │   └── ocrService.js
│   ├── utils/                   # Utility functions
│   │   ├── formatters.js
│   │   ├── validators.js
│   │   ├── dateUtils.js
│   │   └── ocrExtractor.js
│   ├── pages/                   # Page components
│   │   ├── Dashboard.jsx
│   │   ├── Transactions.jsx
│   │   ├── FixedIncome.jsx
│   │   ├── FixedExpenses.jsx
│   │   ├── Categories.jsx
│   │   ├── Projects.jsx
│   │   ├── Quotations.jsx
│   │   ├── Reports.jsx
│   │   ├── ActivityLog.jsx
│   │   ├── WeeklyGoals.jsx
│   │   ├── Profile.jsx
│   │   ├── Login.jsx
│   │   ├── Signup.jsx
│   │   └── ForgotPassword.jsx
│   ├── i18n/                    # Internationalization
│   │   ├── index.js
│   │   └── locales/
│   │       ├── en.json
│   │       ├── he.json
│   │       ├── de.json
│   │       ├── es.json
│   │       ├── fr.json
│   │       └── ru.json
│   ├── theme/                   # Theme configuration
│   │   ├── lightTheme.js
│   │   ├── darkTheme.js
│   │   └── commonStyles.js
│   ├── App.jsx                  # Root component
│   ├── main.jsx                 # Entry point
│   └── routes.jsx               # Route definitions
├── package.json
├── vite.config.js
└── .env.example
```

---

## Mobile Structure (React Native + Expo)

```
mobile/
├── app/                         # Expo Router pages
│   ├── (app)/                   # Authenticated routes
│   │   ├── (tabs)/              # Bottom tab navigation
│   │   │   ├── _layout.tsx      # Tab navigator config
│   │   │   ├── dashboard.tsx    # Dashboard screen
│   │   │   ├── transactions.tsx # Transactions screen
│   │   │   ├── projects.tsx     # Projects screen
│   │   │   ├── reports.tsx      # Reports screen
│   │   │   └── more.tsx         # More options screen
│   │   ├── _layout.tsx          # App layout
│   │   ├── categories.tsx       # Category management
│   │   ├── fixed-income.tsx     # Fixed income
│   │   ├── fixed-expenses.tsx   # Fixed expenses
│   │   └── project-details.tsx  # Project details
│   ├── (auth)/                  # Authentication routes
│   │   ├── _layout.tsx          # Auth layout
│   │   ├── login.tsx            # Login screen
│   │   ├── signup.tsx           # Signup screen
│   │   └── forgot-password.tsx  # Password reset
│   ├── _layout.tsx              # Root layout
│   └── index.tsx                # Entry redirect
├── src/
│   ├── components/              # React Native components
│   │   ├── GlassCard.tsx        # Glassmorphism card
│   │   ├── KPICard.tsx          # Dashboard KPI
│   │   ├── LanguageSwitcher.tsx # Language selector
│   │   ├── ResponsiveContainer.tsx
│   │   ├── ResponsiveModal.tsx
│   │   ├── SafeBlurView.tsx
│   │   └── forms/
│   │       └── TransactionForm.tsx
│   ├── contexts/                # Context providers
│   │   ├── AuthContext.tsx
│   │   ├── HouseholdContext.tsx
│   │   └── ThemeContext.tsx
│   ├── hooks/                   # Custom hooks
│   │   ├── useAuth.ts
│   │   ├── useIsRTL.ts
│   │   └── useResponsiveLayout.ts
│   ├── services/                # API services
│   │   ├── supabaseClient.ts
│   │   ├── transactionService.ts
│   │   ├── projectsService.ts
│   │   ├── allocationsService.ts
│   │   └── milestonesService.ts
│   ├── utils/                   # Utilities
│   │   ├── formatters.ts
│   │   └── validators.ts
│   └── i18n/                    # Translations
│       ├── index.ts
│       └── locales/
│           ├── en.json
│           └── he.json
├── assets/                      # Static assets
│   ├── images/
│   └── fonts/
├── app.json                     # Expo config
├── package.json
├── tsconfig.json
└── .env.example
```

---

## Database Structure

```
database/
├── schema/
│   ├── 001_households.sql
│   ├── 002_users.sql
│   ├── 003_categories.sql
│   ├── 004_transactions.sql
│   ├── 005_fixed_income.sql
│   ├── 006_fixed_expenses.sql
│   ├── 007_projects.sql
│   ├── 008_allocations.sql
│   ├── 009_milestones.sql
│   ├── 010_quotations.sql
│   ├── 011_activity_logs.sql
│   └── 012_weekly_goals.sql
├── migrations/
│   └── [40+ migration files]
├── seeds/
│   ├── categories.sql
│   └── default_data.sql
└── policies/
    └── rls_policies.sql
```

---

## Supabase Configuration

```
supabase/
├── config.toml                  # Supabase local config
├── migrations/
│   └── [timestamped migrations]
├── functions/                   # Edge functions (if any)
└── seed.sql                     # Seed data
```

---

## Configuration Files

```
finance-health/
├── .env.example                 # Environment template
├── .gitignore                   # Git ignore rules
├── .prettierrc                  # Prettier config
├── .eslintrc                    # ESLint config
├── vercel.json                  # Vercel deployment
├── package.json                 # Root package.json
└── README.md                    # Project README
```

---

## Key File Descriptions

### Frontend

| File | Purpose |
|------|---------|
| `supabaseClient.js` | Supabase SDK initialization |
| `AuthContext.jsx` | Authentication state management |
| `ocrExtractor.js` | OCR processing logic |
| `transactionService.js` | Transaction CRUD operations |

### Mobile

| File | Purpose |
|------|---------|
| `_layout.tsx` | Navigation and layout setup |
| `GlassCard.tsx` | Glassmorphism UI component |
| `useResponsiveLayout.ts` | Orientation handling |

### Database

| Table | Purpose |
|-------|---------|
| `households` | Multi-tenant root table |
| `transactions` | Financial transactions |
| `projects` | Project budget tracking |
| `quotations` | OCR-extracted quotations |

---

## Design Patterns Used

### Service Layer Pattern
```
Component → Service → Supabase Client → Database
```

### Context Provider Pattern
```
App
├── AuthProvider
│   ├── HouseholdProvider
│   │   ├── ThemeProvider
│   │   │   └── [App Content]
```

### Custom Hook Pattern
```javascript
// Example: useTransactions
const useTransactions = (householdId) => {
  const [transactions, setTransactions] = useState([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    // Fetch and subscribe logic
  }, [householdId]);

  return { transactions, loading, refetch };
};
```

---

## Environment Variables

```bash
# Supabase
VITE_SUPABASE_URL=your-project-url
VITE_SUPABASE_ANON_KEY=your-anon-key

# App Configuration
VITE_APP_NAME=Finance Health
VITE_APP_VERSION=1.0.0
```

---

## Build & Deploy

### Development
```bash
# Frontend
cd frontend && npm run dev

# Mobile
cd mobile && npx expo start
```

### Production
```bash
# Frontend (auto-deploys via Vercel)
git push origin main

# Mobile
npx expo build:android
npx expo build:ios
```
