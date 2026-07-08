# TEFU MFB Backoffice Portal - Specification

## Overview
Complete web dashboard for TEFU MFB banking operations, compliance, and governance.

**Technology Stack:**
- Next.js 14+ (TypeScript)
- Zustand (State)
- shadcn/ui + Tailwind (UI)
- React Query + axios (Data)
- Recharts (Visualization)

**Timeline:** 6 weeks to production  
**Target:** 50+ staff users  

## 8 Core Modules

### 1. Dashboard
- Real-time KPIs (customers, deposits, loans, transactions, approvals)
- Alert panel (AML risk, pending approvals, KYC due, violations)
- Charts (trends, volume, growth)
- Quick action buttons

### 2. Customer Management
- List with search, filter, sort, bulk export
- 360 profile view (personal info, KYC, risk rating, accounts, loans, flags, audit)
- Edit profile, upload documents, update risk rating
- Customer reports

### 3. Account Management
- Account list with filtering
- Account detail (restrictions, liens, transactions)
- Apply/release restrictions
- Apply/release liens
- Account analytics

### 4. Loan Engine (CRITICAL)
- Application dashboard (new, pending, disbursing, active, defaulted, closed)
- Application list with filtering
- Approval workflow (review → approve/reject)
- Disbursement workflow
- Active loan monitoring & arrears
- Repayment tracking
- Loan reports

### 5. GL Operations
- Chart of accounts
- Account detail with balance & entries
- Manual journal posting (with double-entry validation)
- Trial balance generator
- GL reversals
- Financial reports

### 6. Compliance & Governance
- **AML/CFT:** Suspicious transaction queue, review workflow, STR generation
- **KYC:** Verification queue, document review, approval/rejection
- **Violations:** List, detail, assignment, resolution tracking
- **Shariah:** Product approvals, board management, compliance checklist

### 7. Reporting & Analytics
- Financial reports (trial balance, balance sheet, income statement)
- Operational reports (customers, accounts, transactions, loans)
- Compliance reports (KYC status, AML flags, violations)
- Export to Excel/PDF, email, scheduling

### 8. User Management
- Staff user list, create, edit, deactivate
- Role-based access control (7 predefined roles)
- Custom role creation
- Activity audit log

## API Endpoints

30+ endpoints covering all modules:
- Dashboard: `/admin/dashboard`
- Customers: `/admin/customers/*`
- Accounts: `/admin/accounts/*`
- Loans: `/admin/loans/*`
- GL: `/admin/gl/*`
- Compliance: `/admin/compliance/*`
- Reports: `/admin/reports/*`
- Users: `/admin/users/*`

See backoffice-api-service.ts for complete implementation.

## Implementation Checklist

**Week 1:** Setup, Dashboard, Navigation  
**Week 2:** Customer & Account management, Loan list  
**Week 3:** Loan engine, GL operations  
**Week 4:** Compliance, Reporting  
**Week 5-6:** User management, Testing, Optimization  

See IMPLEMENTATION_CHECKLIST.md for detailed tasks.

## Success Criteria

✅ Dashboard: Real-time KPI updates  
✅ Loan Engine: <2 hour approval time  
✅ GL: Trial balance daily  
✅ Compliance: STR submission <4 hours  
✅ Reports: Generated <5 seconds  
✅ Performance: Page load <2 seconds  
✅ Security: OWASP top 10 audit passed  
✅ Test Coverage: >80%  

## Next Steps

1. Run `npm install` to install dependencies
2. Setup `.env.local` with API_BASE_URL
3. Start dev server: `npm run dev`
4. Begin Week 1 tasks (see IMPLEMENTATION_CHECKLIST.md)

For more details, see the full specification in parent directory.
