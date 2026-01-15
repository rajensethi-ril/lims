# LIMS HTML Mockups

This directory contains HTML mockup screens for Phase 1 and Phase 2 modules of the Laboratory Information Management System (LIMS).

## 📋 Overview

These mockups demonstrate the user interface and workflow for all Phase 1 and Phase 2 modules:

**Phase 1 - Core Modules:**
- Sample Management
- Test Management
- Dynamic Rules Engine
- Equipment & Calibration
- User & Role Management

**Phase 2 - Customer & Billing:**
- Party/Customer Management
- Pricing & Discount Management
- Billing & Invoicing

## 🚀 Getting Started

1. Open `login.html` in your web browser to start (or `index.html` to skip login)
2. Navigate between screens using the top navigation bar
3. All screens are interconnected with proper links

## 📁 File Structure

### Authentication
- **login.html** - User login screen with demo accounts

### Dashboard
- **index.html** - Main dashboard with overview statistics and recent activities

### Sample Management
- **sample-registration.html** - Register new samples
- **sample-list.html** - List all samples with filters (includes Prepared, Archived, Disposed statuses)
- **sample-details.html** - View sample details, assigned tests, and history (with Preparation and Archive/Disposal tabs)
- **sample-preparation.html** - Track sample preparation steps, equipment, and reagents
- **sample-disposal.html** - Dispose samples with authorization and documentation
- **sample-archiving.html** - Archive samples with retention management

### Test Management
- **test-master.html** - Test master list with filters (test catalog)
- **test-master-create.html** - Create/edit test master with tabs (Basic, Method, Pricing, Parameters, Equipment, NABL)
- **test-assignment.html** - Assign tests to samples
- **test-workbench.html** - Technician view of assigned tests
- **result-entry.html** - Enter test results with Dynamic Rules validation
- **result-approval.html** - Review and approve test results

### Dynamic Rules Engine
- **rules-list.html** - List all rules with filters
- **rule-builder.html** - Create/edit rules with conditions and actions
- **rule-assignment.html** - Assign rules to tests, categories, or global scope

### Equipment & Calibration
- **equipment-list.html** - List all equipment with calibration status
- **equipment-master.html** - Equipment master list with filters
- **equipment-master-create.html** - Create/edit equipment master with tabs (Basic, Calibration, Technical Specs, Maintenance)

### Reports
- **reports.html** - Comprehensive reports dashboard with categories:
  - Sample Reports (Register, Status, Dispatch)
  - Test Reports (Execution, Results, Performance)
  - Equipment Reports (Status, Calibration, Maintenance)
  - User & Activity Reports (Activity, Audit Trail)
  - Summary & Analytics (Dashboard Summary, Trend Analysis)

### User & Role Management
- **user-management.html** - Manage users and roles

### Party/Customer Management (Phase 2)
- **party-list.html** - List all parties with filters (Status, Type, State, TDS, Credit Limit)
- **party-create.html** - Create/edit party with tabs (Basic, Contact, Addresses, GST, TDS, Billing Preferences, Contacts, Documents, Statistics, History)

### Pricing & Discount Management (Phase 2)
- **rate-card-standard.html** - Standard rate card list with filters
- **rate-card-standard-create.html** - Create/edit standard rate card with rate history
- **rate-card-party.html** - Party-wise rate card list
- **rate-card-party-create.html** - Create/edit party rate card with bulk rate entry
- **discount-list.html** - Discount rules list with filters
- **discount-create.html** - Create/edit discount with tabs (Basic, Applicability, Validity, Rules, Approval)

### Billing & Invoicing (Phase 2)
- **invoice-list.html** - Invoice list with filters (Date Range, Party, Status, Payment Status)
- **invoice-create.html** - Invoice generation with party selection, sample selection, items table, and real-time calculation
- **invoice-view.html** - Invoice view/print screen with payment history
- **payment-entry.html** - Payment entry with invoice allocation and auto-allocation
- **outstanding-report.html** - Outstanding report dashboard with aging analysis
- **credit-note-create.html** - Credit note generation from invoices

## 🎨 Features Demonstrated

### Sample Management Flow
1. Register Sample → View Sample List → View Sample Details
2. Prepare Sample (if required) → Track preparation steps → Validate preparation
3. Assign Tests to Sample
4. Track sample status and chain of custody
5. Archive Sample (based on retention) or Dispose Sample (with authorization)

### Test Management Flow
1. Assign Tests → Technician Workbench → Enter Results → Approval
2. Dynamic Rules Engine integration shown in Result Entry and Approval screens
3. Equipment validation and calibration checks

### Dynamic Rules Engine
1. View Rules List → Create/Edit Rule → Assign Rule
2. Rule execution visualization in Result Entry and Approval screens
3. Different rule types: Validation, Calculation, Workflow, Business Logic

### Equipment Management
1. View equipment master list with filters
2. Create/edit equipment with detailed specifications
3. Calibration schedule and alerts
4. Maintenance tracking
5. Equipment status tracking

### User Management
1. User list with roles and permissions
2. Role-based access control (RBAC)
3. User status management

## 🔧 Mock Data

All screens contain realistic mock data including:
- Sample IDs (SMP-2024-XXXXX)
- Test codes (TST-XXX)
- Equipment codes (EQ-XXX)
- Rule codes (RULE-XXX)
- Party codes (PRT-XXX)
- Invoice numbers (INV-2024-XXXXX, PRO-2024-XXXXX)
- Payment numbers (PAY-2024-XXXXX)
- Credit note numbers (CN-2024-XXXXX)
- Discount codes (DISC-XXX)
- User accounts with different roles
- Status badges and indicators
- Dates and timestamps
- GSTINs in correct format (15 characters)
- Indian business addresses and details

## 🎯 Key Workflows Demonstrated

### Complete Testing Workflow
1. **Login** - Authenticate user with role-based access
2. **Party Management** - Register and manage customers/parties with GST, TDS, and credit limit details
3. **Test Master Setup** - Create/configure test master with parameters, pricing, and NABL details
4. **Rate Card Setup** - Configure standard rates and party-specific rates
5. **Discount Configuration** - Set up discount rules for parties, tests, or categories
6. **Equipment Master Setup** - Register equipment with calibration and maintenance schedules
7. **Sample Registration** - Register new sample with party selection and party details display
8. **Sample Preparation** - Prepare sample (if required) with SOP tracking
9. **Test Assignment** - Assign tests to sample
10. **Test Workbench** - Technician views assigned tests
11. **Result Entry** - Enter results with Dynamic Rules validation and Instrument Integration
12. **Result Approval** - Reviewer approves results with Dynamic Rules workflow
13. **Invoice Generation** - Generate proforma or final invoice with automatic rate and discount application
14. **Payment Entry** - Record payments and allocate to invoices
15. **Sample Archiving/Disposal** - Archive or dispose sample based on retention requirements
16. **Reports** - Generate various reports for analysis and compliance

### Billing & Invoicing Workflow (Phase 2)
1. **Party Registration** - Register party with complete details (GST, TDS, Credit Limit)
2. **Rate Card Configuration** - Set standard rates and party-specific rates
3. **Discount Setup** - Configure discount rules (percentage, amount, volume-based)
4. **Invoice Generation** - Create invoice from completed tests with automatic rate and discount application
5. **Proforma to Final** - Convert proforma invoice to final invoice
6. **Payment Entry** - Record payments and allocate to outstanding invoices
7. **Outstanding Management** - Track outstanding amounts with aging analysis
8. **Credit Note** - Generate credit notes for cancellations or adjustments

### Dynamic Rules Engine Integration
- Rules execute automatically on result entry
- Validation rules check parameter ranges
- Workflow rules route approvals
- Business logic rules flag OOS conditions
- Visual indicators show rule execution status

### Sample Preparation & Processing
- Track preparation steps with SOP reference
- Record equipment and reagents used
- Monitor preparation conditions (temperature, humidity)
- Validate preparation before testing
- Link preparation to test assignments

### Sample Disposal & Archiving
- Dispose samples with proper authorization
- Multiple disposal methods (Incinerate, Autoclave, Chemical, etc.)
- Archive samples with retention management
- Auto-archival based on retention expiry
- Archive retrieval for testing
- Generate disposal and archive certificates

## 📱 Responsive Design

All screens are designed to be:
- Clean and professional
- Easy to navigate
- Consistent styling across all modules
- Mobile-friendly layout

## 🔗 Navigation

All screens have consistent navigation:
- Top header with user information
- Navigation bar with links to all modules
- Breadcrumb-style navigation where applicable
- Action buttons for common tasks

## 💡 Notes

- These are static HTML mockups with no backend functionality
- Forms are for demonstration only (no actual submission)
- All data is mock data for visualization purposes
- Links between screens are functional for navigation
- Dynamic Rules Engine execution is shown visually but not functional
- Login screen includes demo accounts for quick access (click to login)
- Test Master and Equipment Master screens support full CRUD operations (UI only)
- Reports screen provides comprehensive report categories with export options (PDF/Excel)
- Party Management includes GSTIN validation with visual feedback
- Invoice generation includes real-time calculation (JavaScript)
- Payment allocation validates totals automatically
- Rate cards support versioning and history tracking
- Discount rules support multiple applicability criteria

## 🎨 Color Scheme

- Primary: #2c3e50 (Dark Blue)
- Secondary: #3498db (Blue)
- Success: #27ae60 (Green)
- Warning: #f39c12 (Orange)
- Danger: #e74c3c (Red)
- Background: #f5f5f5 (Light Gray)

## 📝 Next Steps

These mockups can be used to:
1. Understand the complete Phase 1 and Phase 2 workflow
2. Review UI/UX design
3. Validate requirements
4. Demonstrate to stakeholders
5. Guide development implementation

## 🔄 Phase 2 Integration

Phase 2 screens are fully integrated with Phase 1:
- Sample registration includes party selection with party details display
- Invoice generation links to samples and tests
- Payment entry links to invoices
- Dashboard includes Phase 2 widgets (Parties, Outstanding, Invoices)
- All navigation bars include Phase 2 links

---

**Created:** 2024  
**Version:** 2.0  
**Phase:** Phase 1 (Core Modules) + Phase 2 (Customer & Billing)

