# TDS Management Module
## Detailed Requirements Document

**Version:** 1.0  
**Module:** TDS Management  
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
The TDS Management Module handles Tax Deducted at Source (TDS) calculation, deduction, certificate generation, and compliance reporting. It ensures proper TDS handling as per Indian tax regulations.

### 1.2 Scope
This module covers:
- TDS configuration
- TDS calculation on invoices
- TDS certificate generation (Form 16A)
- TDS payment tracking
- TDS return preparation
- TDS compliance reporting

### 1.3 Key Features
- Automatic TDS calculation
- TDS certificate generation
- TDS payment tracking
- TDS return data export
- TDS compliance reports

---

## 2. Functional Requirements

### 2.1 TDS Configuration

#### 2.1.1 TDS Section Master
**FR-TDS-001**: System shall maintain TDS section master:
- **Section Code**: TDS section code (194A, 194C, 194J, etc.)
- **Section Description**: Description of section
- **Default Rate**: Default TDS rate for section
- **Threshold**: Threshold amount (if applicable)
- **Status**: Active, Inactive

#### 2.1.2 Party TDS Configuration
**FR-TDS-002**: System shall configure TDS per party:
- **TDS Applicable**: Yes/No flag
- **TDS Section**: Section code applicable
- **TDS Rate**: Rate for the party (can override default)
- **TDS Threshold**: Threshold amount
- **TDS PAN**: PAN for TDS (if different from party PAN)
- **Certificate Required**: Whether TDS certificate is required

#### 2.1.3 TDS Rate Configuration
**FR-TDS-003**: System shall maintain TDS rates:
- **Section-wise Rates**: Default rates by section
- **Party-wise Rates**: Custom rates per party
- **Effective Dates**: Rate effective dates
- **Rate History**: Historical rate changes

### 2.2 TDS Calculation

#### 2.2.1 Calculation Logic
**FR-TDS-004**: System shall calculate TDS:
- Check if TDS applicable for party
- Get TDS rate (party-wise or section default)
- Check threshold (if applicable)
- Calculate TDS amount:
  - TDS = (Invoice Amount × TDS Rate) / 100
- Round TDS to nearest rupee
- Deduct TDS from invoice amount

#### 2.2.2 Threshold Check
**FR-TDS-005**: System shall check TDS threshold:
- If threshold configured:
  - Check cumulative amount for financial year
  - If cumulative < threshold: No TDS
  - If cumulative ≥ threshold: Apply TDS
- If no threshold: Always apply TDS (if applicable)

#### 2.2.3 TDS on Different Components
**FR-TDS-006**: System shall handle TDS on:
- **On Invoice Amount**: TDS on total invoice amount
- **On Taxable Amount**: TDS on amount before tax
- **On Service Amount**: TDS on service charges only

### 2.3 TDS Certificate Generation

#### 2.3.1 Form 16A Generation
**FR-TDS-007**: System shall generate TDS certificates (Form 16A):
- **Certificate Number**: Auto-generated unique number
- **Certificate Date**: Date of certificate
- **Financial Year**: FY (e.g., 2024-25)
- **Quarter**: Quarter (Q1, Q2, Q3, Q4)
- **Deductor Details**: Lab details (name, PAN, TAN)
- **Deductee Details**: Party details (name, PAN)
- **TDS Details**:
  - Section code
  - TDS rate
  - Amount paid/credited
  - TDS amount
  - Date of payment/credit
- **Challan Details**: TDS payment challan details
- **Signature**: Authorized signatory

#### 2.3.2 Certificate Data
**FR-TDS-008**: System shall include in certificate:
- All invoices with TDS in the period
- Invoice-wise TDS details
- Total TDS for the period
- Challan numbers and dates
- Bank details

#### 2.3.3 Certificate Format
**FR-TDS-009**: System shall generate certificate in:
- **PDF Format**: Printable PDF
- **Form 16A Format**: As per income tax department format
- **Company Branding**: Logo and letterhead
- **Digital Signature**: If available

### 2.4 TDS Payment Tracking

#### 2.4.1 Payment Entry
**FR-TDS-010**: System shall track TDS payments:
- **Challan Number**: TDS challan number
- **Challan Date**: Date of payment
- **BSR Code**: Bank branch code
- **Payment Amount**: TDS amount paid
- **Bank**: Bank name
- **Financial Year**: FY
- **Quarter**: Quarter
- **Section**: TDS section

#### 2.4.2 Payment Allocation
**FR-TDS-011**: System shall allocate payments:
- Link challan to certificates
- Allocate payment to parties
- Track unallocated payments
- Payment reconciliation

### 2.5 TDS Return Preparation

#### 2.5.1 Return Data
**FR-TDS-012**: System shall prepare TDS return data:
- **Form 26Q**: TDS on salaries (if applicable)
- **Form 27Q**: TDS on non-residents (if applicable)
- **Form 24Q**: TDS on salaries (if applicable)
- **Quarterly Summary**: Quarter-wise summary
- **Party-wise Summary**: Party-wise TDS details

#### 2.5.2 Export Format
**FR-TDS-013**: System shall export return data:
- **Excel Format**: For manual entry
- **Text Format**: For e-filing
- **JSON Format**: For API integration (if available)
- **Validation**: Validate data before export

### 2.6 TDS Compliance

#### 2.6.1 Compliance Tracking
**FR-TDS-014**: System shall track compliance:
- TDS deducted vs TDS paid
- Certificate generation status
- Return filing status
- Due dates tracking
- Penalty tracking (if any)

#### 2.6.2 Alerts
**FR-TDS-015**: System shall send alerts:
- TDS payment due dates
- Certificate generation due dates
- Return filing due dates
- Compliance reminders

---

## 3. User Stories

### US-TDS-001: TDS Calculation
**As a** System  
**I want to** calculate TDS automatically on invoices  
**So that** TDS is deducted correctly

**Acceptance Criteria:**
- TDS is calculated if party has TDS applicable
- TDS rate is applied correctly
- TDS is deducted from invoice amount
- TDS details are shown in invoice

### US-TDS-002: TDS Certificate Generation
**As a** Accounts Staff  
**I want to** generate TDS certificates  
**So that** parties receive their certificates

**Acceptance Criteria:**
- Certificate is generated in Form 16A format
- All invoices with TDS are included
- Certificate number is generated
- Certificate PDF is generated

### US-TDS-003: TDS Return Export
**As a** Accounts Staff  
**I want to** export TDS return data  
**So that** I can file TDS returns

**Acceptance Criteria:**
- Data is exported in correct format
- All TDS transactions are included
- Data is validated before export

---

## 4. Data Model

### 4.1 TDS Section Master Table
```sql
CREATE TABLE tds_sections (
    section_id BIGSERIAL PRIMARY KEY,
    section_code VARCHAR(10) UNIQUE NOT NULL,
    section_description VARCHAR(200),
    default_rate DECIMAL(5,2) NOT NULL,
    threshold_amount DECIMAL(12,2),
    status VARCHAR(20) DEFAULT 'Active',
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_tds_sections_code ON tds_sections(section_code);
```

### 4.2 TDS Certificates Table
```sql
CREATE TABLE tds_certificates (
    certificate_id BIGSERIAL PRIMARY KEY,
    certificate_number VARCHAR(50) UNIQUE NOT NULL,
    certificate_date DATE NOT NULL,
    financial_year VARCHAR(10) NOT NULL,
    quarter VARCHAR(2) NOT NULL,
    party_id BIGINT REFERENCES parties(party_id),
    party_pan VARCHAR(10),
    section_code VARCHAR(10),
    tds_rate DECIMAL(5,2),
    total_amount_paid DECIMAL(12,2),
    total_tds_deducted DECIMAL(12,2),
    certificate_file_path VARCHAR(500),
    status VARCHAR(20) DEFAULT 'Active',
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by BIGINT REFERENCES users(user_id)
);

CREATE INDEX idx_tds_certificates_number ON tds_certificates(certificate_number);
CREATE INDEX idx_tds_certificates_party ON tds_certificates(party_id);
CREATE INDEX idx_tds_certificates_fy ON tds_certificates(financial_year, quarter);
```

### 4.3 TDS Certificate Items Table
```sql
CREATE TABLE tds_certificate_items (
    item_id BIGSERIAL PRIMARY KEY,
    certificate_id BIGINT REFERENCES tds_certificates(certificate_id) ON DELETE CASCADE,
    invoice_id BIGINT REFERENCES invoices(invoice_id),
    invoice_date DATE,
    invoice_amount DECIMAL(12,2),
    tds_rate DECIMAL(5,2),
    tds_amount DECIMAL(12,2),
    date_of_payment DATE
);

CREATE INDEX idx_tds_cert_items_cert ON tds_certificate_items(certificate_id);
CREATE INDEX idx_tds_cert_items_invoice ON tds_certificate_items(invoice_id);
```

### 4.4 TDS Payments Table
```sql
CREATE TABLE tds_payments (
    payment_id BIGSERIAL PRIMARY KEY,
    challan_number VARCHAR(50) UNIQUE NOT NULL,
    challan_date DATE NOT NULL,
    bsr_code VARCHAR(10),
    payment_amount DECIMAL(12,2) NOT NULL,
    bank_name VARCHAR(200),
    financial_year VARCHAR(10) NOT NULL,
    quarter VARCHAR(2) NOT NULL,
    section_code VARCHAR(10),
    status VARCHAR(20) DEFAULT 'Active',
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by BIGINT REFERENCES users(user_id)
);

CREATE INDEX idx_tds_payments_challan ON tds_payments(challan_number);
CREATE INDEX idx_tds_payments_fy ON tds_payments(financial_year, quarter);
```

### 4.5 TDS Payment Allocations Table
```sql
CREATE TABLE tds_payment_allocations (
    allocation_id BIGSERIAL PRIMARY KEY,
    payment_id BIGINT REFERENCES tds_payments(payment_id) ON DELETE CASCADE,
    certificate_id BIGINT REFERENCES tds_certificates(certificate_id),
    allocated_amount DECIMAL(12,2) NOT NULL,
    allocation_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    allocated_by BIGINT REFERENCES users(user_id)
);

CREATE INDEX idx_tds_payment_alloc_payment ON tds_payment_allocations(payment_id);
CREATE INDEX idx_tds_payment_alloc_cert ON tds_payment_allocations(certificate_id);
```

---

## 5. User Interface Requirements

### 5.1 TDS Configuration Screen

**Tabs:**
1. **Section Master**: TDS sections and rates
2. **Party Configuration**: Party-wise TDS settings
3. **Rate History**: Historical rate changes

**Actions:**
- Add Section: Add new TDS section
- Edit Rate: Edit TDS rate
- Configure Party: Configure party TDS
- Save: Save configuration

### 5.2 TDS Certificate Generation Screen

**Layout:**
- Party selection
- Financial year selection
- Quarter selection
- Invoice list (with TDS)
- Certificate preview
- Generate button

**Actions:**
- Generate: Generate certificate
- Preview: Preview certificate
- Print: Print certificate
- Email: Email certificate

### 5.3 TDS Payment Entry Screen

**Layout:**
- Challan number
- Challan date
- Payment amount
- Bank details
- Financial year/Quarter
- Section code
- Allocation to certificates

**Actions:**
- Save: Save payment
- Allocate: Allocate to certificates
- Cancel: Discard changes

---

## 6. Business Rules

### BR-TDS-001: TDS Calculation
- TDS applicable only if party has TDS configured
- TDS calculated on invoice amount (or taxable amount)
- TDS rounded to nearest rupee
- Threshold check before TDS application

### BR-TDS-002: TDS Certificate
- Certificate generated quarterly
- Certificate includes all invoices with TDS in period
- Certificate number is unique
- Certificate cannot be modified after generation

### BR-TDS-003: TDS Payment
- Payment must be allocated to certificates
- Payment amount = Sum of allocations
- Challan number must be unique

---

## 7. Workflows

### 7.1 TDS Calculation Workflow
```
1. System receives invoice data
2. System checks party TDS configuration
3. If TDS applicable:
   - Get TDS rate
   - Check threshold (if configured)
   - Calculate TDS amount
   - Round to nearest rupee
   - Deduct from invoice amount
4. System includes TDS in invoice
5. System creates TDS record
```

### 7.2 TDS Certificate Generation Workflow
```
1. User selects party
2. User selects financial year and quarter
3. System fetches all invoices with TDS in period
4. System calculates total TDS
5. User reviews invoice list
6. User generates certificate
7. System generates certificate number
8. System creates certificate record
9. System generates certificate PDF
10. System links invoices to certificate
```

---

## 8. Integration Points

### 8.1 Party Module
- Get party TDS configuration
- Get party PAN
- Update party TDS settings

### 8.2 Billing Module
- Calculate TDS on invoice
- Deduct TDS from invoice
- Include TDS in invoice

### 8.3 Report Generation Module
- Generate TDS certificates
- Generate TDS reports
- Export TDS return data

---

## 9. Reports

### 9.1 TDS Deduction Report
**Purpose**: TDS deducted summary  
**Filters**: Date range, Party, Section  
**Columns**: Invoice, Date, Party, Amount, TDS Rate, TDS Amount  
**Export**: Excel, PDF

### 9.2 TDS Certificate Register
**Purpose**: List of TDS certificates  
**Filters**: Financial Year, Quarter, Party  
**Columns**: Certificate Number, Date, Party, TDS Amount, Status  
**Export**: Excel, PDF

### 9.3 TDS Payment Register
**Purpose**: TDS payment history  
**Filters**: Financial Year, Quarter  
**Columns**: Challan Number, Date, Amount, Bank, Section  
**Export**: Excel, PDF

### 9.4 TDS Return Data
**Purpose**: TDS return preparation  
**Filters**: Financial Year, Quarter  
**Columns**: Party PAN, Section, Amount, TDS  
**Export**: Excel, Text (for e-filing)

---

## 10. Error Handling

### 10.1 Validation Errors
- TDS rate must be between 0 and 100
- TDS amount cannot exceed invoice amount
- Certificate number must be unique
- Challan number must be unique

### 10.2 Business Rule Violations
- Cannot generate certificate without invoices
- Cannot allocate more than payment amount
- Cannot modify certificate after generation

---

## 11. Security Requirements

### 11.1 Access Control
- Only authorized users can generate certificates
- Only authorized users can enter payments
- Audit trail for all TDS transactions

### 11.2 Data Protection
- PAN data encrypted
- Certificate files secured
- Secure payment data storage

---

## 12. Performance Requirements

### 12.1 Response Time
- TDS calculation: < 1 second
- Certificate generation: < 5 seconds
- Return export: < 30 seconds (1000 records)

---

**End of Document**

