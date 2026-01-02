# Billing & Invoicing Module
## Detailed Requirements Document

**Version:** 1.0  
**Module:** Billing & Invoicing  
**Last Updated:** 2024

---

## Table of Contents

1. [Overview](#1-overview)
2. [Functional Requirements](#2-functional-requirements)
3. [User Stories](#3-user-stories)
4. [Data Model](#4-data-model)
5. [User Interface Requirements](#5-user-interface-requirements)
6. [Business Rules](#6-business-rules)
7. [Workflows](#7-workflows)
8. [Integration Points](#8-integration-points)
9. [Reports](#9-reports)

---

## 1. Overview

### 1.1 Purpose
The Billing & Invoicing Module handles invoice generation, payment tracking, and financial management. It integrates with pricing, GST, TDS, and multi-currency modules to generate compliant invoices.

### 1.2 Scope
This module covers:
- Proforma invoice generation
- Final invoice generation
- Invoice amendment and cancellation
- Credit note generation
- Payment entry and tracking
- Outstanding management
- Invoice templates
- Multi-currency invoicing

### 1.3 Key Features
- Automatic invoice generation
- Party-wise pricing application
- Discount application
- GST calculation
- TDS deduction
- Multi-currency support
- Payment tracking
- Outstanding reports

---

## 2. Functional Requirements

### 2.1 Invoice Generation

#### 2.1.1 Proforma Invoice
**FR-BI-001**: System shall generate proforma invoices:
- **Invoice Number**: Auto-generated (format: PRO-YYYY-XXXXX)
- **Invoice Date**: Invoice date
- **Party**: Selected party
- **Samples**: Linked samples
- **Tests**: Tests performed with rates
- **Subtotal**: Sum of test charges
- **Discount**: Applied discounts
- **Tax**: GST calculation
- **TDS**: TDS deduction (if applicable)
- **Total**: Final amount
- **Currency**: Invoice currency
- **Payment Terms**: Payment terms
- **Due Date**: Calculated due date

#### 2.1.2 Final Invoice
**FR-BI-002**: System shall convert proforma to final invoice:
- Convert proforma invoice number to final
- Generate final invoice number (format: INV-YYYY-XXXXX)
- Lock invoice (cannot be modified)
- Generate invoice PDF
- Send invoice to party (if configured)

#### 2.1.3 Auto Invoice Generation
**FR-BI-003**: System shall support auto invoice generation:
- Auto-generate on test completion (if configured)
- Auto-generate on sample approval
- Batch invoice generation
- Scheduled invoice generation

#### 2.1.4 Invoice Items
**FR-BI-004**: System shall include invoice items:
- Sample number
- Test code and name
- Quantity
- Rate (party-wise or standard)
- Amount (Quantity × Rate)
- Discount (if applicable)
- Net amount
- HSN code
- Tax rate
- Tax amount

### 2.2 Invoice Calculation

#### 2.2.1 Rate Application
**FR-BI-005**: System shall apply rates:
- Check party-wise rate first
- If not found, use standard rate
- Apply rate from effective date
- Support multiple currencies

#### 2.2.2 Discount Application
**FR-BI-006**: System shall apply discounts:
- Automatic discount application
- Manual discount override
- Discount on subtotal or items
- Maximum discount limit check

#### 2.2.3 Tax Calculation
**FR-BI-007**: System shall calculate taxes (see GST Module):
- CGST + SGST for intra-state
- IGST for inter-state
- Zero-rated for exports/SEZ
- Tax breakdown in invoice

#### 2.2.4 TDS Deduction
**FR-BI-008**: System shall deduct TDS (see TDS Module):
- Check if TDS applicable for party
- Calculate TDS amount
- Deduct from invoice amount
- Show TDS details in invoice

#### 2.2.5 Currency Conversion
**FR-BI-009**: System shall handle currency conversion:
- Convert rates to invoice currency
- Use exchange rate at invoice date
- Display amounts in invoice currency
- Show base currency equivalent (optional)

### 2.3 Invoice Management

#### 2.3.1 Invoice Amendment
**FR-BI-010**: System shall support invoice amendment:
- Amend proforma invoice
- Create amendment invoice
- Link to original invoice
- Maintain amendment history

#### 2.3.2 Invoice Cancellation
**FR-BI-011**: System shall support invoice cancellation:
- Cancel invoice with reason
- Generate cancellation document
- Reverse accounting entries
- Update party outstanding

#### 2.3.3 Credit Note
**FR-BI-012**: System shall generate credit notes:
- **Credit Note Number**: Auto-generated (format: CN-YYYY-XXXXX)
- **Credit Note Date**: Date
- **Linked Invoice**: Original invoice reference
- **Reason**: Reason for credit note
- **Amount**: Credit amount
- **Tax**: Tax reversal
- **Total**: Total credit amount

### 2.4 Payment Management

#### 2.4.1 Payment Entry
**FR-BI-013**: System shall record payments:
- **Payment ID**: Auto-generated
- **Payment Date**: Payment date
- **Party**: Party who paid
- **Payment Mode**: Cash, Cheque, NEFT, RTGS, UPI, Credit Card, etc.
- **Reference Number**: Cheque number, transaction ID, etc.
- **Amount**: Payment amount
- **Currency**: Payment currency
- **Exchange Rate**: If different currency
- **Bank Account**: Bank account (if applicable)
- **Remarks**: Additional notes

#### 2.4.2 Payment Allocation
**FR-BI-014**: System shall allocate payments to invoices:
- Manual allocation to specific invoices
- Automatic allocation (FIFO, LIFO, or custom)
- Partial payment allocation
- Advance payment handling
- Payment adjustment

#### 2.4.3 Payment Receipt
**FR-BI-015**: System shall generate payment receipts:
- Receipt number (auto-generated)
- Payment details
- Invoice references
- Receipt PDF
- Print receipt

### 2.5 Outstanding Management

#### 2.5.1 Outstanding Calculation
**FR-BI-016**: System shall calculate outstanding:
- Sum of unpaid invoices
- Minus payments received
- Minus credit notes
- Plus advance payments
- Real-time outstanding amount

#### 2.5.2 Credit Limit Check
**FR-BI-017**: System shall check credit limit:
- Check current outstanding
- Add new invoice amount
- Compare with credit limit
- Alert if limit exceeded
- Block invoice (if configured)

#### 2.5.3 Payment Reminders
**FR-BI-018**: System shall send payment reminders:
- Overdue invoice reminders
- Due date reminders
- Custom reminder schedule
- Email/SMS reminders

### 2.6 Invoice Templates

#### 2.6.1 Template Management
**FR-BI-019**: System shall support invoice templates:
- Default invoice template
- Custom templates per party
- Multi-language templates
- Company logo and branding
- Custom fields

#### 2.6.2 Template Customization
**FR-BI-020**: System shall allow template customization:
- Header and footer
- Logo placement
- Field visibility
- Layout options
- Color scheme

---

## 3. User Stories

### US-BI-001: Invoice Generation
**As a** Billing Staff  
**I want to** generate invoice for completed tests  
**So that** party can be billed

**Acceptance Criteria:**
- Invoice is generated with correct rates
- Discounts are applied
- GST is calculated correctly
- TDS is deducted (if applicable)
- Invoice PDF is generated

### US-BI-002: Payment Entry
**As a** Billing Staff  
**I want to** record payment received  
**So that** outstanding is updated

**Acceptance Criteria:**
- Payment is recorded
- Payment is allocated to invoice(s)
- Outstanding is updated
- Receipt is generated

### US-BI-003: Outstanding Check
**As a** System  
**I want to** check credit limit before invoice  
**So that** credit limits are not exceeded

**Acceptance Criteria:**
- Current outstanding is calculated
- New invoice amount is added
- Credit limit is checked
- Alert is shown if exceeded

---

## 4. Data Model

### 4.1 Invoice Master Table
```sql
CREATE TABLE invoices (
    invoice_id BIGSERIAL PRIMARY KEY,
    invoice_number VARCHAR(50) UNIQUE NOT NULL,
    invoice_type VARCHAR(20) NOT NULL,
    invoice_date DATE NOT NULL,
    party_id BIGINT REFERENCES parties(party_id),
    currency_code VARCHAR(10) DEFAULT 'INR',
    exchange_rate DECIMAL(10,4) DEFAULT 1,
    
    -- Amounts
    subtotal DECIMAL(12,2) NOT NULL,
    discount_amount DECIMAL(12,2) DEFAULT 0,
    tax_amount DECIMAL(12,2) DEFAULT 0,
    cgst_amount DECIMAL(12,2) DEFAULT 0,
    sgst_amount DECIMAL(12,2) DEFAULT 0,
    igst_amount DECIMAL(12,2) DEFAULT 0,
    tds_amount DECIMAL(12,2) DEFAULT 0,
    total_amount DECIMAL(12,2) NOT NULL,
    paid_amount DECIMAL(12,2) DEFAULT 0,
    outstanding_amount DECIMAL(12,2) NOT NULL,
    
    -- Terms
    payment_terms VARCHAR(50),
    due_date DATE,
    
    -- Status
    status VARCHAR(20) DEFAULT 'Draft',
    payment_status VARCHAR(20) DEFAULT 'Unpaid',
    
    -- References
    proforma_invoice_id BIGINT REFERENCES invoices(invoice_id),
    credit_note_id BIGINT REFERENCES credit_notes(credit_note_id),
    e_invoice_irn VARCHAR(100),
    
    -- Metadata
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by BIGINT REFERENCES users(user_id),
    modified_date TIMESTAMP,
    modified_by BIGINT REFERENCES users(user_id),
    approved_date TIMESTAMP,
    approved_by BIGINT REFERENCES users(user_id),
    cancelled_date TIMESTAMP,
    cancelled_by BIGINT REFERENCES users(user_id),
    cancellation_reason TEXT,
    is_active BOOLEAN DEFAULT TRUE
);

CREATE INDEX idx_invoices_number ON invoices(invoice_number);
CREATE INDEX idx_invoices_party ON invoices(party_id);
CREATE INDEX idx_invoices_date ON invoices(invoice_date);
CREATE INDEX idx_invoices_status ON invoices(status);
CREATE INDEX idx_invoices_payment_status ON invoices(payment_status);
```

### 4.2 Invoice Items Table
```sql
CREATE TABLE invoice_items (
    item_id BIGSERIAL PRIMARY KEY,
    invoice_id BIGINT REFERENCES invoices(invoice_id) ON DELETE CASCADE,
    sample_id BIGINT REFERENCES samples(sample_id),
    test_id BIGINT REFERENCES tests(test_id),
    item_description VARCHAR(500),
    quantity DECIMAL(10,3) DEFAULT 1,
    rate DECIMAL(10,2) NOT NULL,
    discount_percentage DECIMAL(5,2) DEFAULT 0,
    discount_amount DECIMAL(10,2) DEFAULT 0,
    amount DECIMAL(12,2) NOT NULL,
    hsn_code VARCHAR(10),
    tax_rate DECIMAL(5,2),
    tax_amount DECIMAL(12,2) DEFAULT 0,
    display_order INTEGER DEFAULT 0
);

CREATE INDEX idx_invoice_items_invoice ON invoice_items(invoice_id);
CREATE INDEX idx_invoice_items_test ON invoice_items(test_id);
```

### 4.3 Payments Table
```sql
CREATE TABLE payments (
    payment_id BIGSERIAL PRIMARY KEY,
    payment_number VARCHAR(50) UNIQUE NOT NULL,
    payment_date DATE NOT NULL,
    party_id BIGINT REFERENCES parties(party_id),
    payment_mode VARCHAR(50) NOT NULL,
    reference_number VARCHAR(100),
    amount DECIMAL(12,2) NOT NULL,
    currency_code VARCHAR(10) DEFAULT 'INR',
    exchange_rate DECIMAL(10,4) DEFAULT 1,
    bank_account_id BIGINT REFERENCES bank_accounts(account_id),
    remarks TEXT,
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by BIGINT REFERENCES users(user_id),
    is_active BOOLEAN DEFAULT TRUE
);

CREATE INDEX idx_payments_number ON payments(payment_number);
CREATE INDEX idx_payments_party ON payments(party_id);
CREATE INDEX idx_payments_date ON payments(payment_date);
```

### 4.4 Payment Allocations Table
```sql
CREATE TABLE payment_allocations (
    allocation_id BIGSERIAL PRIMARY KEY,
    payment_id BIGINT REFERENCES payments(payment_id) ON DELETE CASCADE,
    invoice_id BIGINT REFERENCES invoices(invoice_id),
    allocated_amount DECIMAL(12,2) NOT NULL,
    allocation_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    allocated_by BIGINT REFERENCES users(user_id)
);

CREATE INDEX idx_payment_allocations_payment ON payment_allocations(payment_id);
CREATE INDEX idx_payment_allocations_invoice ON payment_allocations(invoice_id);
```

### 4.5 Credit Notes Table
```sql
CREATE TABLE credit_notes (
    credit_note_id BIGSERIAL PRIMARY KEY,
    credit_note_number VARCHAR(50) UNIQUE NOT NULL,
    credit_note_date DATE NOT NULL,
    invoice_id BIGINT REFERENCES invoices(invoice_id),
    party_id BIGINT REFERENCES parties(party_id),
    reason TEXT NOT NULL,
    subtotal DECIMAL(12,2) NOT NULL,
    tax_amount DECIMAL(12,2) DEFAULT 0,
    total_amount DECIMAL(12,2) NOT NULL,
    status VARCHAR(20) DEFAULT 'Active',
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by BIGINT REFERENCES users(user_id),
    is_active BOOLEAN DEFAULT TRUE
);

CREATE INDEX idx_credit_notes_number ON credit_notes(credit_note_number);
CREATE INDEX idx_credit_notes_invoice ON credit_notes(invoice_id);
CREATE INDEX idx_credit_notes_party ON credit_notes(party_id);
```

---

## 5. User Interface Requirements

### 5.1 Invoice Generation Screen

**Layout:**
- Party selection
- Sample selection (multi-select)
- Test selection (auto-populated from samples)
- Invoice items table:
  - Test, Quantity, Rate, Amount, Discount, Net Amount
- Summary section:
  - Subtotal, Discount, Tax, TDS, Total
- Payment terms
- Due date

**Actions:**
- Add Item: Add test to invoice
- Remove Item: Remove test
- Calculate: Recalculate amounts
- Save Proforma: Save as proforma
- Generate Final: Generate final invoice
- Preview: Preview invoice PDF
- Cancel: Discard changes

### 5.2 Invoice List Screen

**Filters:**
- Date range
- Party
- Status
- Payment Status
- Invoice Number (search)

**Columns:**
- Invoice Number
- Date
- Party
- Amount
- Paid
- Outstanding
- Status
- Actions

**Actions:**
- New Invoice: Generate new invoice
- View: View invoice details
- Edit: Edit invoice (if proforma)
- Print: Print invoice
- Email: Email invoice
- Record Payment: Record payment
- Cancel: Cancel invoice

### 5.3 Payment Entry Screen

**Layout:**
- Party selection
- Payment date
- Payment mode
- Amount
- Reference number
- Bank account (if applicable)
- Invoice allocation table:
  - Invoice, Amount, Allocated
- Remarks

**Actions:**
- Allocate: Allocate to invoices
- Auto Allocate: Automatic allocation
- Save: Save payment
- Generate Receipt: Generate receipt
- Cancel: Discard changes

---

## 6. Business Rules

### BR-BI-001: Invoice Number Format
- Proforma: PRO-YYYY-XXXXX
- Final: INV-YYYY-XXXXX
- Credit Note: CN-YYYY-XXXXX
- Sequential, reset each year

### BR-BI-002: Invoice Status
- Draft → Proforma → Final → Paid/Cancelled
- Proforma can be edited
- Final cannot be edited (only cancelled)

### BR-BI-003: Payment Allocation
- Payment amount = Sum of allocations
- Cannot allocate more than invoice outstanding
- Cannot allocate more than payment amount

### BR-BI-004: Credit Limit
- Outstanding + New Invoice ≤ Credit Limit
- Alert at 80% of limit
- Block at 100% of limit (if configured)

---

## 7. Workflows

### 7.1 Invoice Generation Workflow
```
1. User selects party
2. User selects samples/tests
3. System fetches rates:
   - Check party-wise rate
   - If not found, use standard rate
4. System applies discounts
5. System calculates subtotal
6. System calculates GST (see GST Module)
7. System calculates TDS (see TDS Module)
8. System calculates total
9. System checks credit limit
10. If limit exceeded: Show alert
11. User saves as proforma or final
12. System generates invoice number
13. System creates invoice record
14. System updates party outstanding
15. System generates invoice PDF
```

### 7.2 Payment Entry Workflow
```
1. User selects party
2. User enters payment details
3. System shows unpaid invoices
4. User allocates payment to invoices
5. System validates:
   - Allocation amount ≤ Payment amount
   - Allocation amount ≤ Invoice outstanding
6. User saves payment
7. System creates payment record
8. System creates allocation records
9. System updates invoice payment status
10. System updates party outstanding
11. System generates receipt
```

---

## 8. Integration Points

### 8.1 Pricing Module
- Get rates for tests
- Apply discounts
- Calculate final amounts

### 8.2 GST Module
- Calculate GST
- Get tax rates
- Generate tax breakdown

### 8.3 TDS Module
- Check TDS applicability
- Calculate TDS
- Deduct TDS

### 8.4 Party Module
- Get party details
- Check credit limit
- Update outstanding

### 8.5 Multi-Currency Module
- Convert amounts
- Get exchange rates

---

## 9. Reports

### 9.1 Invoice Register
**Purpose**: List all invoices  
**Filters**: Date range, Party, Status  
**Columns**: Invoice Number, Date, Party, Amount, Paid, Outstanding, Status  
**Export**: Excel, PDF

### 9.2 Outstanding Report
**Purpose**: Party-wise outstanding  
**Filters**: Party, Date range  
**Columns**: Party, Invoice, Date, Amount, Days Overdue, Status  
**Export**: Excel, PDF

### 9.3 Payment Register
**Purpose**: Payment history  
**Filters**: Date range, Party, Payment Mode  
**Columns**: Payment Number, Date, Party, Amount, Mode, Invoices  
**Export**: Excel, PDF

### 9.4 Revenue Report
**Purpose**: Revenue analysis  
**Filters**: Date range, Party, Test  
**Columns**: Period, Invoice Count, Revenue, Tax, Net Revenue  
**Export**: Excel, PDF

---

## 10. Error Handling

### 10.1 Validation Errors
- Invoice amount must be > 0
- Payment amount must be > 0
- Allocation cannot exceed payment
- Credit limit exceeded

### 10.2 Business Rule Violations
- Cannot edit final invoice
- Cannot allocate more than outstanding
- Cannot cancel paid invoice

---

## 11. Security Requirements

### 11.1 Access Control
- Only authorized users can generate invoices
- Only authorized users can record payments
- Invoice cancellation requires approval
- Audit trail for all transactions

---

## 12. Performance Requirements

### 12.1 Response Time
- Invoice generation: < 3 seconds
- Payment entry: < 2 seconds
- Outstanding calculation: < 1 second
- Invoice list load: < 3 seconds (1000 records)

---

**End of Document**

