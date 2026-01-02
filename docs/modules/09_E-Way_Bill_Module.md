# E-Way Bill Module
## Detailed Requirements Document

**Version:** 1.0  
**Module:** E-Way Bill Management  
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
The E-Way Bill Module handles generation, tracking, and management of E-Way Bills for sample dispatch. It integrates with the GST E-Way Bill portal to generate compliant E-Way Bills as per Indian GST regulations.

### 1.2 Scope
This module covers:
- E-Way Bill generation via GST portal API
- E-Way Bill tracking and management
- Transporter management
- E-Way Bill cancellation
- E-Way Bill printing
- E-Way Bill validity tracking

### 1.3 Key Features
- Automatic E-Way Bill generation
- GST portal API integration
- Transporter management
- E-Way Bill cancellation
- E-Way Bill printing
- Validity tracking

---

## 2. Functional Requirements

### 2.1 E-Way Bill Generation

#### 2.1.1 Generation Trigger
**FR-EWB-001**: System shall generate E-Way Bill:
- On sample dispatch
- Manually on demand
- Batch generation for multiple dispatches
- Auto-generate if configured

#### 2.1.2 Required Data
**FR-EWB-002**: System shall collect E-Way Bill data:
- **Invoice Details**:
  - Invoice number
  - Invoice date
  - Invoice value
- **Item Details**:
  - HSN codes
  - Item descriptions
  - Quantity
  - Taxable value
  - Tax amount
- **Transporter Details**:
  - Transporter GSTIN
  - Transporter name
  - Vehicle number
  - Distance (km)
- **Location Details**:
  - Place of dispatch (lab address)
  - Place of delivery (party address)
  - Dispatch date/time
- **Party Details**:
  - Party GSTIN (if registered)
  - Party name
  - Delivery address

#### 2.1.3 API Integration
**FR-EWB-003**: System shall integrate with GST E-Way Bill portal:
- **API Endpoint**: GST E-Way Bill generation API
- **Authentication**: OAuth 2.0 / API credentials
- **Request Format**: JSON as per GST portal specification
- **Response Handling**: Parse response and store E-Way Bill number
- **Error Handling**: Handle API errors and retries

#### 2.1.4 E-Way Bill Number
**FR-EWB-004**: System shall store E-Way Bill details:
- **E-Way Bill Number**: Received from GST portal
- **E-Way Bill Date**: Generation date
- **Validity**: Validity period
- **Status**: Active, Cancelled, Expired
- **QR Code**: QR code for E-Way Bill

### 2.2 Transporter Management

#### 2.2.1 Transporter Master
**FR-EWB-005**: System shall maintain transporter master:
- **Transporter ID**: Auto-generated
- **Transporter Name**: Name of transporter
- **GSTIN**: Transporter GSTIN (if registered)
- **Contact Person**: Contact person name
- **Phone**: Contact number
- **Email**: Email address
- **Address**: Transporter address
- **Status**: Active, Inactive

#### 2.2.2 Vehicle Management
**FR-EWB-006**: System shall track vehicles:
- **Vehicle Number**: Registration number
- **Vehicle Type**: Truck, Van, etc.
- **Transporter**: Link to transporter
- **Status**: Active, Inactive

### 2.3 E-Way Bill Tracking

#### 2.3.1 Status Tracking
**FR-EWB-007**: System shall track E-Way Bill status:
- **Generated**: E-Way Bill generated
- **Active**: E-Way Bill active and valid
- **In Transit**: Sample in transit
- **Delivered**: Sample delivered
- **Cancelled**: E-Way Bill cancelled
- **Expired**: E-Way Bill expired

#### 2.3.2 Validity Management
**FR-EWB-008**: System shall track E-Way Bill validity:
- **Validity Period**: Based on distance
  - Upto 100 km: 1 day
  - 100-300 km: 3 days
  - 300-500 km: 5 days
  - Above 500 km: 7 days
- **Validity Date**: Calculate based on distance
- **Expiry Alerts**: Alert before expiry
- **Expiry Status**: Mark as expired after validity

### 2.4 E-Way Bill Cancellation

#### 2.4.1 Cancellation Rules
**FR-EWB-009**: System shall support E-Way Bill cancellation:
- Cancel before validity expires
- Cancel via GST portal API
- Cancellation reason (mandatory)
- Update status to "Cancelled"

#### 2.4.2 Cancellation Workflow
**FR-EWB-010**: System shall handle cancellation:
- User initiates cancellation
- System calls GST portal cancellation API
- System receives cancellation confirmation
- System updates E-Way Bill status
- System creates cancellation record

### 2.5 E-Way Bill Printing

#### 2.5.1 Print Format
**FR-EWB-011**: System shall print E-Way Bill:
- **E-Way Bill Number**: Prominently displayed
- **QR Code**: QR code for scanning
- **Invoice Details**: Invoice number, date, value
- **Item Details**: HSN, description, value
- **Transporter Details**: Name, GSTIN, vehicle number
- **Location Details**: Dispatch and delivery addresses
- **Validity**: Validity period
- **Lab Details**: Lab name, GSTIN, address

#### 2.5.2 Print Options
**FR-EWB-012**: System shall provide print options:
- Print E-Way Bill only
- Print with dispatch documents
- Print with invoice
- Email E-Way Bill

---

## 3. User Stories

### US-EWB-001: E-Way Bill Generation
**As a** Dispatch Staff  
**I want to** generate E-Way Bill for sample dispatch  
**So that** samples can be dispatched legally

**Acceptance Criteria:**
- E-Way Bill is generated via API
- E-Way Bill number is received
- E-Way Bill is linked to dispatch
- E-Way Bill can be printed

### US-EWB-002: E-Way Bill Tracking
**As a** Dispatch Staff  
**I want to** track E-Way Bill status  
**So that** I know if E-Way Bill is valid

**Acceptance Criteria:**
- E-Way Bill status is displayed
- Validity date is shown
- Expiry alerts are sent
- Status is updated automatically

### US-EWB-003: E-Way Bill Cancellation
**As a** Dispatch Staff  
**I want to** cancel E-Way Bill if needed  
**So that** incorrect E-Way Bills are cancelled

**Acceptance Criteria:**
- E-Way Bill is cancelled via API
- Cancellation is confirmed
- Status is updated to "Cancelled"
- Cancellation reason is recorded

---

## 4. Data Model

### 4.1 E-Way Bills Table
```sql
CREATE TABLE eway_bills (
    ewaybill_id BIGSERIAL PRIMARY KEY,
    ewaybill_number VARCHAR(50) UNIQUE NOT NULL,
    invoice_id BIGINT REFERENCES invoices(invoice_id),
    dispatch_id BIGINT REFERENCES sample_dispatch(dispatch_id),
    invoice_number VARCHAR(50),
    invoice_date DATE NOT NULL,
    invoice_value DECIMAL(12,2) NOT NULL,
    
    -- Party Details
    party_id BIGINT REFERENCES parties(party_id),
    party_gstin VARCHAR(15),
    party_name VARCHAR(200),
    
    -- Transporter Details
    transporter_id BIGINT REFERENCES transporters(transporter_id),
    transporter_gstin VARCHAR(15),
    transporter_name VARCHAR(200),
    vehicle_number VARCHAR(50),
    distance_km INTEGER,
    
    -- Location Details
    place_of_dispatch VARCHAR(200),
    dispatch_state_code VARCHAR(2),
    place_of_delivery VARCHAR(200),
    delivery_state_code VARCHAR(2),
    dispatch_date TIMESTAMP,
    
    -- Validity
    validity_from TIMESTAMP,
    validity_to TIMESTAMP,
    
    -- Status
    status VARCHAR(20) DEFAULT 'Generated',
    
    -- API Details
    api_request_json TEXT,
    api_response_json TEXT,
    error_message TEXT,
    
    -- Metadata
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by BIGINT REFERENCES users(user_id),
    cancelled_date TIMESTAMP,
    cancelled_by BIGINT REFERENCES users(user_id),
    cancellation_reason TEXT
);

CREATE INDEX idx_ewaybills_number ON eway_bills(ewaybill_number);
CREATE INDEX idx_ewaybills_invoice ON eway_bills(invoice_id);
CREATE INDEX idx_ewaybills_dispatch ON eway_bills(dispatch_id);
CREATE INDEX idx_ewaybills_status ON eway_bills(status);
CREATE INDEX idx_ewaybills_validity ON eway_bills(validity_to);
```

### 4.2 E-Way Bill Items Table
```sql
CREATE TABLE ewaybill_items (
    item_id BIGSERIAL PRIMARY KEY,
    ewaybill_id BIGINT REFERENCES eway_bills(ewaybill_id) ON DELETE CASCADE,
    hsn_code VARCHAR(10) NOT NULL,
    item_description VARCHAR(500),
    quantity DECIMAL(10,3),
    unit VARCHAR(20),
    taxable_value DECIMAL(12,2),
    tax_rate DECIMAL(5,2),
    tax_amount DECIMAL(12,2),
    total_value DECIMAL(12,2)
);

CREATE INDEX idx_ewaybill_items_ewaybill ON ewaybill_items(ewaybill_id);
```

### 4.3 Transporters Table
```sql
CREATE TABLE transporters (
    transporter_id BIGSERIAL PRIMARY KEY,
    transporter_name VARCHAR(200) NOT NULL,
    gstin VARCHAR(15),
    contact_person VARCHAR(100),
    phone VARCHAR(20),
    email VARCHAR(100),
    address TEXT,
    status VARCHAR(20) DEFAULT 'Active',
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    is_active BOOLEAN DEFAULT TRUE
);

CREATE INDEX idx_transporters_name ON transporters(transporter_name);
CREATE INDEX idx_transporters_gstin ON transporters(gstin);
```

### 4.4 Vehicles Table
```sql
CREATE TABLE vehicles (
    vehicle_id BIGSERIAL PRIMARY KEY,
    vehicle_number VARCHAR(50) UNIQUE NOT NULL,
    vehicle_type VARCHAR(50),
    transporter_id BIGINT REFERENCES transporters(transporter_id),
    status VARCHAR(20) DEFAULT 'Active',
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    is_active BOOLEAN DEFAULT TRUE
);

CREATE INDEX idx_vehicles_number ON vehicles(vehicle_number);
CREATE INDEX idx_vehicles_transporter ON vehicles(transporter_id);
```

---

## 5. User Interface Requirements

### 5.1 E-Way Bill Generation Screen

**Layout:**
- Dispatch selection
- Invoice details (auto-populated)
- Transporter selection
- Vehicle selection
- Distance input
- Item details (auto-populated from invoice)
- Generate button

**Actions:**
- Generate: Generate E-Way Bill
- Preview: Preview E-Way Bill data
- Cancel: Discard changes

### 5.2 E-Way Bill List Screen

**Filters:**
- Date range
- Status
- Transporter
- E-Way Bill number (search)

**Columns:**
- E-Way Bill Number
- Invoice Number
- Date
- Transporter
- Vehicle
- Status
- Validity
- Actions

**Actions:**
- View: View E-Way Bill details
- Print: Print E-Way Bill
- Cancel: Cancel E-Way Bill
- Email: Email E-Way Bill

### 5.3 Transporter Master Screen

**Layout:**
- Transporter details form
- Vehicle list
- Add vehicle button

**Actions:**
- Save: Save transporter
- Add Vehicle: Add vehicle
- Edit: Edit transporter
- Delete: Delete transporter

---

## 6. Business Rules

### BR-EWB-001: E-Way Bill Generation
- E-Way Bill required for inter-state dispatch (if invoice value > threshold)
- E-Way Bill required for intra-state dispatch (if invoice value > threshold, as per state rules)
- E-Way Bill must be generated before dispatch
- E-Way Bill number must be received from GST portal

### BR-EWB-002: Validity Calculation
- Upto 100 km: 1 day validity
- 100-300 km: 3 days validity
- 300-500 km: 5 days validity
- Above 500 km: 7 days validity
- Validity from dispatch date/time

### BR-EWB-003: Cancellation
- E-Way Bill can be cancelled before expiry
- Cancellation reason is mandatory
- Cancelled E-Way Bill cannot be reused

### BR-EWB-004: Transporter
- Transporter GSTIN is mandatory (if registered)
- Vehicle number is mandatory
- Distance must be > 0

---

## 7. Workflows

### 7.1 E-Way Bill Generation Workflow
```
1. User selects sample dispatch
2. System fetches invoice details
3. User selects transporter
4. User enters vehicle number
5. User enters distance
6. System validates:
   - Invoice value > threshold
   - Transporter details
   - Vehicle number
   - Distance
7. System prepares E-Way Bill JSON
8. System calls GST portal API
9. System receives E-Way Bill number
10. System stores E-Way Bill details
11. System calculates validity
12. System links to dispatch
13. System generates QR code
14. System displays success message
```

### 7.2 E-Way Bill Cancellation Workflow
```
1. User selects E-Way Bill
2. User clicks "Cancel"
3. User enters cancellation reason
4. System validates:
   - E-Way Bill not expired
   - E-Way Bill not already cancelled
5. System calls GST portal cancellation API
6. System receives confirmation
7. System updates status to "Cancelled"
8. System records cancellation details
9. System displays success message
```

---

## 8. Integration Points

### 8.1 Sample Dispatch Module
- Get dispatch details
- Link E-Way Bill to dispatch
- Update dispatch with E-Way Bill number

### 8.2 Billing Module
- Get invoice details
- Get invoice items with HSN codes
- Link E-Way Bill to invoice

### 8.3 Party Module
- Get party GSTIN
- Get party delivery address
- Get party state code

### 8.4 GST Portal API
- Generate E-Way Bill
- Cancel E-Way Bill
- Get E-Way Bill status (if available)

---

## 9. Reports

### 9.1 E-Way Bill Register
**Purpose**: List all E-Way Bills  
**Filters**: Date range, Status, Transporter  
**Columns**: E-Way Bill Number, Invoice, Date, Transporter, Status, Validity  
**Export**: Excel, PDF

### 9.2 E-Way Bill Expiry Report
**Purpose**: E-Way Bills expiring soon  
**Filters**: Days to expiry  
**Columns**: E-Way Bill Number, Invoice, Expiry Date, Days Remaining, Status  
**Export**: Excel, PDF

### 9.3 Transporter Report
**Purpose**: Transporter-wise E-Way Bills  
**Filters**: Transporter, Date range  
**Columns**: Transporter, E-Way Bill Count, Total Value, Status  
**Export**: Excel, PDF

---

## 10. Error Handling

### 10.1 Validation Errors
- Invoice value below threshold
- Missing transporter details
- Invalid vehicle number
- Invalid distance

### 10.2 API Errors
- API connection failure
- Invalid API response
- E-Way Bill generation failure
- Retry mechanism

---

## 11. Security Requirements

### 11.1 API Security
- Secure API credentials storage
- Encrypted API communication
- API key rotation

### 11.2 Data Protection
- E-Way Bill data encrypted
- Secure QR code generation

---

## 12. Performance Requirements

### 12.1 Response Time
- E-Way Bill generation: < 10 seconds (including API call)
- E-Way Bill cancellation: < 5 seconds
- E-Way Bill list load: < 3 seconds (1000 records)

---

**End of Document**

