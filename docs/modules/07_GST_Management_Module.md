# GST Management Module
## Detailed Requirements Document

**Version:** 1.0  
**Module:** GST Management  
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
The GST Management Module handles all GST-related functionality including tax calculation, GSTIN validation, tax invoice generation, e-invoice integration, and GSTR filing data export. It ensures compliance with Indian GST regulations.

### 1.2 Scope
This module covers:
- Lab GST configuration
- GSTIN validation
- Tax calculation (CGST, SGST, IGST)
- Tax invoice generation
- E-invoice generation (IRN)
- GSTR-1 data export
- HSN code management
- Tax reports

### 1.3 Key Features
- Automatic tax calculation
- Intra-state and inter-state tax handling
- E-invoice integration
- GSTR-1 export
- HSN code mapping
- Tax compliance reporting

---

## 2. Functional Requirements

### 2.1 Lab GST Configuration

#### 2.1.1 Lab Details
**FR-GST-001**: System shall maintain lab GST details:
- **Lab GSTIN**: 15-character GSTIN
- **Lab Name**: Legal name
- **State Code**: State code (first 2 digits of GSTIN)
- **Registration Type**: Regular, Composition, SEZ
- **Registration Date**: GST registration date
- **Address**: Registered address
- **Contact**: Contact details

#### 2.1.2 Tax Rates Configuration
**FR-GST-002**: System shall maintain tax rates:
- **CGST Rate**: Central GST rate (e.g., 9%)
- **SGST Rate**: State GST rate (e.g., 9%)
- **IGST Rate**: Integrated GST rate (e.g., 18%)
- **Cess Rate**: Cess rate (if applicable)
- **Rate by HSN**: Different rates for different HSN codes

### 2.2 GSTIN Validation

#### 2.2.1 Validation Rules
**FR-GST-003**: System shall validate GSTIN:
- **Format**: 15 characters exactly
- **Structure**: 
  - Characters 1-2: State code (01-37)
  - Characters 3-12: PAN (10 characters)
  - Character 13: Entity number (1-9, A-Z)
  - Character 14: Default 'Z'
  - Character 15: Checksum digit
- **Checksum**: Validate checksum algorithm
- **PAN Format**: Validate PAN format in GSTIN

#### 2.2.2 Validation Implementation
**FR-GST-004**: System shall implement validation:
- Real-time validation on input
- Error messages for invalid GSTIN
- Success indicator for valid GSTIN
- Auto-extract state code from GSTIN

### 2.3 Tax Calculation

#### 2.3.1 Tax Type Determination
**FR-GST-005**: System shall determine tax type:
- **Intra-state**: Lab and party in same state
  - Apply CGST + SGST
- **Inter-state**: Lab and party in different states
  - Apply IGST
- **Export/SEZ**: Export or SEZ party
  - Zero-rated (0% tax)
- **Unregistered**: Party not registered under GST
  - Apply tax as per rules

#### 2.3.2 Tax Calculation Logic
**FR-GST-006**: System shall calculate tax:
- Get taxable amount (after discounts)
- Get tax rate from HSN code
- Calculate tax amount:
  - Intra-state: CGST = (Amount × CGST Rate) / 100, SGST = (Amount × SGST Rate) / 100
  - Inter-state: IGST = (Amount × IGST Rate) / 100
- Round tax amount to 2 decimal places
- Calculate total with tax

#### 2.3.3 HSN Code Mapping
**FR-GST-007**: System shall map HSN codes:
- Each test linked to HSN/SAC code
- HSN code determines tax rate
- Support multiple HSN codes per invoice
- HSN-wise tax summary

### 2.4 Tax Invoice Generation

#### 2.4.1 Invoice Format
**FR-GST-008**: System shall generate GST-compliant invoices:
- **Invoice Number**: Sequential number
- **Invoice Date**: Invoice date
- **Lab Details**: Name, address, GSTIN
- **Party Details**: Name, address, GSTIN
- **Item Details**: 
  - Description
  - HSN code
  - Quantity
  - Rate
  - Taxable value
  - Tax rate
  - Tax amount (CGST, SGST, IGST)
- **Tax Summary**: 
  - Total taxable value
  - Total CGST
  - Total SGST
  - Total IGST
  - Total tax
  - Grand total
- **Place of Supply**: State name
- **Signature**: Authorized signatory

#### 2.4.2 Invoice Requirements
**FR-GST-009**: System shall include mandatory fields:
- GSTIN of supplier (lab)
- GSTIN of recipient (party, if registered)
- Place of supply
- HSN/SAC code
- Taxable value
- Tax amount (CGST, SGST, IGST)
- Total invoice value

### 2.5 E-Invoice Integration

#### 2.5.1 E-Invoice Generation
**FR-GST-010**: System shall generate e-invoice:
- **IRN Generation**: Invoice Reference Number via GST portal API
- **API Integration**: Integration with GST e-invoice portal
- **Data Format**: JSON format as per GST portal requirements
- **QR Code**: Generate QR code with IRN
- **IRN Storage**: Store IRN with invoice

#### 2.5.2 E-Invoice Data
**FR-GST-011**: System shall prepare e-invoice data:
- Supplier details
- Recipient details
- Document details (invoice number, date, type)
- Item details (HSN, quantity, rate, tax)
- Document totals
- Additional details (if required)

#### 2.5.3 E-Invoice Workflow
**FR-GST-012**: System shall handle e-invoice workflow:
- Generate invoice in system
- Prepare e-invoice JSON
- Call GST portal API
- Receive IRN
- Store IRN with invoice
- Generate QR code
- Print invoice with QR code

### 2.6 GSTR-1 Export

#### 2.6.1 GSTR-1 Data Preparation
**FR-GST-013**: System shall prepare GSTR-1 data:
- **B2B Invoices**: Invoices to registered parties
- **B2C Invoices**: Invoices to unregistered parties
- **HSN Summary**: HSN-wise summary
- **Document Summary**: Document-wise summary

#### 2.6.2 Export Format
**FR-GST-014**: System shall export in required format:
- **JSON Format**: As per GST portal format
- **Excel Format**: For manual upload
- **Date Range**: Selectable date range
- **Validation**: Validate data before export

#### 2.6.3 GSTR-1 Sections
**FR-GST-015**: System shall export GSTR-1 sections:
- **B2B**: Invoices to registered taxpayers
- **B2CL**: Invoices to unregistered (inter-state, > 2.5L)
- **B2CS**: Invoices to unregistered (others)
- **HSN**: HSN-wise summary
- **Documents**: Credit/Debit notes

---

## 3. User Stories

### US-GST-001: Tax Calculation
**As a** System  
**I want to** calculate GST automatically  
**So that** invoices have correct tax

**Acceptance Criteria:**
- Tax type is determined correctly
- Tax amount is calculated correctly
- Tax breakdown is shown in invoice

### US-GST-002: E-Invoice Generation
**As a** Billing Staff  
**I want to** generate e-invoice  
**So that** invoice is compliant with GST rules

**Acceptance Criteria:**
- IRN is generated via API
- IRN is stored with invoice
- QR code is generated
- Invoice PDF includes QR code

### US-GST-003: GSTR-1 Export
**As a** Accounts Staff  
**I want to** export GSTR-1 data  
**So that** I can file GST returns

**Acceptance Criteria:**
- Data is exported in correct format
- All invoices in date range are included
- Data is validated before export

---

## 4. Data Model

### 4.1 Lab GST Configuration Table
```sql
CREATE TABLE lab_gst_config (
    config_id BIGSERIAL PRIMARY KEY,
    lab_gstin VARCHAR(15) UNIQUE NOT NULL,
    lab_name VARCHAR(200) NOT NULL,
    state_code VARCHAR(2) NOT NULL,
    registration_type VARCHAR(20),
    registration_date DATE,
    address_line1 VARCHAR(200),
    address_line2 VARCHAR(200),
    city VARCHAR(100),
    state VARCHAR(100),
    pincode VARCHAR(10),
    phone VARCHAR(20),
    email VARCHAR(100),
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    modified_date TIMESTAMP
);
```

### 4.2 Tax Rates Table
```sql
CREATE TABLE tax_rates (
    rate_id BIGSERIAL PRIMARY KEY,
    hsn_code VARCHAR(10),
    cgst_rate DECIMAL(5,2),
    sgst_rate DECIMAL(5,2),
    igst_rate DECIMAL(5,2),
    cess_rate DECIMAL(5,2),
    effective_from DATE NOT NULL,
    effective_to DATE,
    status VARCHAR(20) DEFAULT 'Active',
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_tax_rates_hsn ON tax_rates(hsn_code);
CREATE INDEX idx_tax_rates_effective ON tax_rates(effective_from, effective_to);
```

### 4.3 E-Invoice Table
```sql
CREATE TABLE e_invoices (
    einvoice_id BIGSERIAL PRIMARY KEY,
    invoice_id BIGINT REFERENCES invoices(invoice_id) UNIQUE,
    irn VARCHAR(100) UNIQUE,
    ack_no VARCHAR(100),
    ack_date TIMESTAMP,
    qr_code_path VARCHAR(500),
    einvoice_json TEXT,
    status VARCHAR(20),
    error_message TEXT,
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by BIGINT REFERENCES users(user_id)
);

CREATE INDEX idx_einvoices_invoice ON e_invoices(invoice_id);
CREATE INDEX idx_einvoices_irn ON e_invoices(irn);
```

### 4.4 GSTR-1 Export Table
```sql
CREATE TABLE gstr1_exports (
    export_id BIGSERIAL PRIMARY KEY,
    export_date DATE NOT NULL,
    from_date DATE NOT NULL,
    to_date DATE NOT NULL,
    export_type VARCHAR(20),
    file_path VARCHAR(500),
    record_count INTEGER,
    status VARCHAR(20),
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by BIGINT REFERENCES users(user_id)
);

CREATE INDEX idx_gstr1_exports_date ON gstr1_exports(export_date);
```

---

## 5. User Interface Requirements

### 5.1 GST Configuration Screen

**Tabs:**
1. **Lab Details**: GSTIN, name, address
2. **Tax Rates**: HSN-wise tax rates
3. **E-Invoice Settings**: API credentials, settings

**Actions:**
- Save: Save configuration
- Test API: Test e-invoice API connection
- Cancel: Discard changes

### 5.2 Tax Calculation Display

**In Invoice Screen:**
- Tax breakdown section:
  - Taxable Amount
  - CGST Rate and Amount
  - SGST Rate and Amount
  - IGST Rate and Amount
  - Total Tax
  - Grand Total

### 5.3 E-Invoice Generation

**Actions:**
- Generate E-Invoice: Generate IRN
- View IRN: Display IRN
- Print QR Code: Print QR code
- Regenerate: Regenerate if failed

### 5.4 GSTR-1 Export Screen

**Layout:**
- Date range selection
- Export type selection
- Preview data
- Export button

**Actions:**
- Preview: Preview export data
- Export: Export to file
- Download: Download exported file

---

## 6. Business Rules

### BR-GST-001: Tax Type Determination
- Same state: CGST + SGST
- Different state: IGST
- Export/SEZ: Zero-rated
- Unregistered: As per rules

### BR-GST-002: Tax Calculation
- Tax on taxable amount (after discounts)
- Round to 2 decimal places
- Total = Subtotal + Tax

### BR-GST-003: E-Invoice
- Mandatory for invoices > threshold (if applicable)
- IRN must be generated before invoice dispatch
- IRN cannot be modified

### BR-GST-004: GSTR-1
- Export all invoices in date range
- Include cancelled invoices (with cancellation details)
- Validate data before export

---

## 7. Workflows

### 7.1 Tax Calculation Workflow
```
1. System receives invoice data
2. System gets lab state code
3. System gets party state code
4. System compares states
5. If same state:
   - Apply CGST + SGST
6. If different state:
   - Apply IGST
7. If export/SEZ:
   - Apply zero rate
8. System gets tax rate from HSN
9. System calculates tax amount
10. System rounds tax to 2 decimals
11. System adds tax to invoice
```

### 7.2 E-Invoice Generation Workflow
```
1. User generates final invoice
2. System prepares e-invoice JSON
3. System calls GST portal API
4. System receives IRN
5. System stores IRN
6. System generates QR code
7. System updates invoice with IRN
8. System includes QR code in PDF
```

---

## 8. Integration Points

### 8.1 Party Module
- Get party GSTIN
- Get party state code
- Get party registration type

### 8.2 Billing Module
- Calculate tax on invoice
- Include tax in invoice
- Generate tax invoice

### 8.3 Test Module
- Get HSN code for test
- Get tax rate for HSN

### 8.4 GST Portal API
- Generate IRN
- Validate GSTIN
- Get tax rates (if available)

---

## 9. Reports

### 9.1 Tax Summary Report
**Purpose**: Tax collected summary  
**Filters**: Date range, Tax Type  
**Columns**: Period, Taxable Amount, CGST, SGST, IGST, Total Tax  
**Export**: Excel, PDF

### 9.2 HSN-wise Tax Report
**Purpose**: HSN-wise tax summary  
**Filters**: Date range, HSN Code  
**Columns**: HSN, Description, Quantity, Taxable Amount, Tax Amount  
**Export**: Excel, PDF

### 9.3 E-Invoice Status Report
**Purpose**: E-invoice generation status  
**Filters**: Date range, Status  
**Columns**: Invoice, IRN, Status, Date, Error  
**Export**: Excel, PDF

---

## 10. Error Handling

### 10.1 Validation Errors
- Invalid GSTIN format
- Invalid state code
- Missing HSN code
- Tax calculation errors

### 10.2 API Errors
- E-invoice API failure
- Network errors
- Retry mechanism
- Error logging

---

## 11. Security Requirements

### 11.1 API Security
- Secure API credentials storage
- Encrypted API communication
- API key rotation

### 11.2 Data Protection
- GSTIN data encrypted
- Secure e-invoice storage

---

## 12. Performance Requirements

### 12.1 Response Time
- Tax calculation: < 1 second
- E-invoice generation: < 5 seconds
- GSTR-1 export: < 30 seconds (1000 invoices)

---

**End of Document**

