# Finance Health - Feature Documentation

## Core Features

### 1. Dashboard & Analytics

**Purpose**: Provide at-a-glance financial health overview

**Components**:
- **KPI Cards**: Income, Expenses, Savings, Savings Rate
- **Expense Breakdown**: Interactive donut chart by category
- **Trend Analysis**: 6-month line chart showing financial trajectory
- **Weekly Goals**: Bar chart with traffic light indicators

**Technical Implementation**:
- Real-time data via Supabase subscriptions
- Recharts for visualizations
- Responsive grid layout
- Glassmorphism design with backdrop blur

---

### 2. Transaction Management

**Purpose**: Track all income and expense transactions

**Capabilities**:
- Create, read, update, delete transactions
- Category and subcategory assignment
- Date selection with locale support
- Amount validation and formatting
- Search and filter functionality

**Data Model**:
```
Transaction {
  id: UUID
  household_id: UUID (FK)
  amount: DECIMAL
  category_id: UUID (FK)
  subcategory_id: UUID (FK, optional)
  description: TEXT
  transaction_date: DATE
  created_at: TIMESTAMP
  updated_at: TIMESTAMP
}
```

---

### 3. Fixed Income Management

**Purpose**: Track recurring monthly income sources

**Features**:
- Multiple income sources (salary, rental, investments)
- Active/inactive toggle for calculations
- Automatic inclusion in dashboard totals
- Historical tracking

**Use Cases**:
- Primary employment salary
- Secondary job income
- Rental property income
- Investment dividends
- Government benefits

---

### 4. Fixed Expenses Management

**Purpose**: Track recurring monthly expenses

**Features**:
- Category-based organization
- Active/inactive toggle
- Premium confirmation dialogs
- Automatic dashboard integration

**Common Categories**:
- Housing (mortgage, rent)
- Utilities (electricity, water, gas)
- Insurance (health, car, home)
- Subscriptions (streaming, gym)
- Loans (car, personal)

---

### 5. Category Management

**Purpose**: Organize transactions with customizable categories

**Structure**:
```
Categories (30+ default)
├── Housing
│   ├── Rent
│   ├── Mortgage
│   └── Maintenance
├── Food
│   ├── Groceries
│   ├── Restaurants
│   └── Delivery
├── Transportation
│   ├── Fuel
│   ├── Public Transit
│   └── Parking
└── ... (27+ more)
```

**Features**:
- Emoji icons for visual identification
- Parent-child relationships
- Custom category creation
- Usage statistics

---

### 6. Project Budget Tracking

**Purpose**: Plan and track project-based budgets

**Components**:

#### Projects Dashboard
- List all projects with status
- Budget vs actual visualization
- Progress percentage
- Quick actions (edit, delete)

#### Budget Allocations
- Category-based budget assignment
- Forecasting based on allocations
- Overspending alerts
- Reallocation support

#### Milestones
- Define project milestones
- Target date tracking
- Completion toggles
- Progress visualization

#### Project Templates
- Save project structures
- Reuse for similar projects
- Pre-defined allocations
- Quick project creation

---

### 7. OCR Quotation System

**Purpose**: Automatically extract data from PDF quotations

**Workflow**:
```
Upload PDF → Detect Type → Extract Text → Process Fields → Validate → Save
```

**Extracted Fields**:
| Field | Required | Validation |
|-------|----------|------------|
| Supplier Name | Yes | Non-empty string |
| Total Amount | Yes | Positive number |
| Quotation Number | No | Alphanumeric |
| Quotation Date | No | Valid date |
| Supplier Email | No | Email format |
| Supplier Phone | No | Phone format |
| Contact Person | No | Non-empty string |
| Delivery Days | No | Positive integer |

**Confidence Indicators**:
- 🟢 Green (70-100%): High confidence
- 🟡 Yellow (40-69%): Review suggested
- 🔴 Red (0-39%): Manual entry required

---

### 8. Reports & Analytics

**Purpose**: Generate financial insights and reports

**Report Types**:

#### Income vs Expenses
- Side-by-side comparison
- Monthly/yearly views
- Trend analysis

#### Category Breakdown
- Spending by category
- Visual charts
- Percentage allocation

#### Top Expenses
- Sortable table
- Filterable by date range
- Export capability

**Date Range Options**:
- Single month
- Multi-month
- Year-to-date
- Custom range

---

### 9. Activity Logging

**Purpose**: Audit trail for all data changes

**Logged Events**:
- Transaction CRUD operations
- Category changes
- Project modifications
- User actions

**Log Entry Structure**:
```
ActivityLog {
  id: UUID
  household_id: UUID
  user_id: UUID
  action: ENUM (create, update, delete)
  entity_type: STRING
  entity_id: UUID
  changes: JSONB
  created_at: TIMESTAMP
}
```

---

### 10. Weekly Expense Goals

**Purpose**: Set and track weekly spending limits

**Features**:
- Weekly budget setting
- Daily expense tracking
- Visual progress bars
- Goal vs actual comparison

**Visual Indicators**:
- 🟢 Under 70%: On track
- 🟡 70-90%: Caution
- 🔴 Over 90%: Overspending

---

### 11. User Profile & Settings

**Purpose**: Manage user preferences and account

**Settings**:
- Profile information
- Language preference (6 options)
- Theme selection (light/dark)
- Notification preferences
- Password change
- Account deletion

---

### 12. Authentication System

**Purpose**: Secure user access

**Features**:
- Email/password authentication
- Email verification
- Password reset flow
- Session management
- Auto-logout at 7 AM

**Security Measures**:
- JWT tokens
- Secure password hashing
- Rate limiting
- HTTPS enforcement

---

### 13. Multi-Household Support

**Purpose**: Support family financial management

**Features**:
- Create multiple households
- Invite family members
- Role-based permissions (admin/member)
- Complete data isolation
- Household switching

---

### 14. Theming System

**Purpose**: Customizable visual appearance

**Themes**:
- **Light Mode**: Clean, bright interface
- **Dark Mode**: Eye-friendly, OLED optimized

**Design Elements**:
- Glassmorphism cards
- Consistent color palette
- Material Design principles
- Responsive layouts

---

### 15. Internationalization

**Purpose**: Multi-language support

**Supported Languages**:
| Code | Language | RTL |
|------|----------|-----|
| en | English | No |
| he | Hebrew | Yes |
| de | German | No |
| es | Spanish | No |
| fr | French | No |
| ru | Russian | No |

**Localized Elements**:
- UI text
- Date formats
- Currency symbols
- Number formatting
- Error messages

---

## Mobile-Specific Features

### Biometric Authentication
- Face ID (iOS)
- Fingerprint (Android)
- Secure token storage

### Offline Support
- Local data caching
- Sync on reconnection
- Conflict resolution

### Orientation Support
- Portrait optimized
- Landscape layouts
- Dynamic chart sizing

### Native Gestures
- Swipe navigation
- Pull to refresh
- Haptic feedback

---

## Security Features

### Data Protection
- HTTPS/TLS encryption
- Row-Level Security
- Parameterized queries
- Input sanitization

### Access Control
- JWT authentication
- Role-based permissions
- Session management
- Household isolation

### Privacy
- No third-party analytics
- Local OCR processing
- GDPR-ready architecture
- Data export capability
