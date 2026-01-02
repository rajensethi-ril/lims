# Party/Customer Management Module
## Detailed Requirements Document

**Version:** 1.0  
**Module:** Party/Customer Management  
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
The Party/Customer Management Module manages all customer/party information including contact details, GST information, TDS settings, billing preferences, and transaction history. It is essential for billing, invoicing, and compliance.

### 1.2 Scope
This module covers:
- Party/customer master data
- Contact information management
- GST details and validation
- TDS configuration
- Billing preferences (currency, language)
- Credit limits and payment terms
- Party-wise statistics and history

### 1.3 Key Features
- Complete party master with all details
- GSTIN validation
- TDS configuration per party
- Multi-address support
- Credit limit management
- Payment terms configuration
- Party-wise analytics

---

## 2. Functional Requirements

### 2.1 Party Master Management

#### 2.1.1 Basic Information
**FR-PM-001**: System shall maintain party master with:

**Identification:**
- **Party ID**: Auto-generated unique identifier
- **Party Code**: Unique code (e.g., PRT-001)
- **Party Name**: Legal name of party (mandatory)
- **Display Name**: Short name for display
- **Party Type**: Customer, Vendor, Both
- **Business Type**: Company, Individual, Partnership, etc.
- **Industry**: Industry sector
- **Registration Number**: Company registration number
- **PAN**: PAN number (if applicable)
- **Status**: Active, Inactive, Blocked, Suspended

**Contact Information:**
- **Contact Person**: Primary contact person name
- **Designation**: Contact person designation
- **Phone**: Primary phone number
- **Mobile**: Mobile number
- **Email**: Primary email address
- **Alternate Email**: Secondary email
- **Website**: Website URL
- **Fax**: Fax number

**Addresses:**
- **Billing Address**: Complete billing address
  - Address Line 1, 2, 3
  - City
  - State
  - Pincode
  - Country (default: India)
  
- **Shipping Address**: Shipping/delivery address (can be same as billing)
  - Address Line 1, 2, 3
  - City
  - State
  - Pincode
  - Country

- **Registered Address**: Registered office address (if different)
- Support for multiple addresses per party

#### 2.1.2 GST Information
**FR-PM-002**: System shall maintain GST details:

**GST Details:**
- **GSTIN**: 15-character GST Identification Number
- **GST Registration Type**: 
  - Regular
  - Composition
  - Unregistered
  - SEZ (Special Economic Zone)
  - Exempt
- **State Code**: State code (first 2 digits of GSTIN)
- **GST Registration Date**: Date of GST registration
- **GST Certificate**: Upload GST certificate (optional)
- **Place of Supply**: Default place of supply

**GSTIN Validation:**
- **FR-PM-003**: System shall validate GSTIN:
  - Format validation (15 characters)
  - Checksum validation (15th character)
  - State code validation
  - PAN validation (characters 3-12)
  - Error message if invalid

#### 2.1.3 TDS Configuration
**FR-PM-004**: System shall configure TDS for each party:

**TDS Settings:**
- **TDS Applicable**: Yes/No flag
- **TDS Section Code**: 
  - 194A: Interest other than interest on securities
  - 194C: Payments to contractors
  - 194J: Fees for professional or technical services
  - 194H: Commission or brokerage
  - Custom section codes
- **TDS Rate**: Percentage rate (e.g., 2%, 10%)
- **TDS Threshold**: Threshold amount (if applicable)
- **TDS Certificate Required**: Yes/No
- **TDS PAN**: PAN for TDS (if different from party PAN)

#### 2.1.4 Billing Preferences
**FR-PM-005**: System shall maintain billing preferences:

**Preferences:**
- **Currency Preference**: Default currency (INR, USD, EUR, etc.)
- **Language Preference**: Default language (English, Hindi, etc.)
- **Invoice Format**: Preferred invoice format/template
- **Payment Terms**: 
  - Net 15, Net 30, Net 45, Net 60
  - Due on receipt
  - Custom terms
- **Credit Limit**: Maximum credit amount allowed
- **Credit Period**: Maximum credit period in days
- **Discount Approval Required**: Yes/No
- **Auto Invoice**: Auto-generate invoice on completion (Yes/No)

#### 2.1.5 Communication Preferences
**FR-PM-006**: System shall maintain communication preferences:
- **Email Notifications**: Enable/disable
- **SMS Notifications**: Enable/disable
- **Report Delivery**: Email, Physical, Both
- **Invoice Delivery**: Email, Physical, Both
- **Notification Frequency**: Daily, Weekly, Monthly

### 2.2 Party Contact Management

#### 2.2.1 Multiple Contacts
**FR-PM-007**: System shall support multiple contacts per party:
- Contact person name
- Designation
- Department
- Phone
- Mobile
- Email
- Is Primary: Yes/No flag
- Status: Active, Inactive

#### 2.2.2 Contact History
**FR-PM-008**: System shall maintain contact history:
- Communication log
- Email sent/received
- Phone calls
- Meetings
- Notes and remarks

### 2.3 Party Statistics

#### 2.3.1 Transaction Statistics
**FR-PM-009**: System shall track party statistics:
- Total samples received
- Total tests performed
- Total revenue
- Outstanding amount
- Average order value
- Last sample date
- Last payment date
- Payment history

#### 2.3.2 Performance Metrics
**FR-PM-010**: System shall calculate performance metrics:
- On-time delivery percentage
- Test completion rate
- Payment delay average
- Credit utilization percentage

### 2.4 Party Documents

#### 2.4.1 Document Management
**FR-PM-011**: System shall allow uploading party documents:
- GST certificate
- PAN card
- Registration certificate
- Agreement/MOU
- Credit limit approval
- Other documents

**Document Types:**
- PDF, JPG, PNG formats
- Maximum file size: 10MB per file
- Maximum 10 files per party

### 2.5 Party Status Management

#### 2.5.1 Status Types
**FR-PM-012**: System shall support party statuses:
- **Active**: Party is active and can transact
- **Inactive**: Party temporarily inactive
- **Blocked**: Party blocked (no new transactions)
- **Suspended**: Party suspended (investigation)
- **Blacklisted**: Party blacklisted

#### 2.5.2 Status Change
**FR-PM-013**: System shall allow status change:
- Change status with reason (mandatory)
- Block/unblock party
- Prevent new transactions if blocked
- Notify relevant users on status change

---

## 3. User Stories

### US-PM-001: Party Registration
**As a** Billing Staff  
**I want to** register a new party/customer  
**So that** samples can be received and invoices can be generated

**Acceptance Criteria:**
- Party code is auto-generated
- GSTIN is validated
- All mandatory fields are filled
- Party status is set to "Active"

### US-PM-002: GSTIN Validation
**As a** System  
**I want to** validate GSTIN format and checksum  
**So that** invalid GSTINs are not saved

**Acceptance Criteria:**
- GSTIN format is validated (15 characters)
- Checksum is validated
- Error message shown if invalid
- Valid GSTIN is saved

### US-PM-003: TDS Configuration
**As a** Billing Staff  
**I want to** configure TDS settings for a party  
**So that** TDS is automatically calculated on invoices

**Acceptance Criteria:**
- TDS section code is selected
- TDS rate is entered
- TDS is applied on invoices automatically

### US-PM-004: Credit Limit Check
**As a** System  
**I want to** check credit limit before invoice generation  
**So that** credit limits are not exceeded

**Acceptance Criteria:**
- Current outstanding is checked
- New invoice amount is added
- Alert shown if limit exceeded
- Invoice generation blocked if limit exceeded

---

## 4. Data Model

### 4.1 Party Master Table
```sql
CREATE TABLE parties (
    party_id BIGSERIAL PRIMARY KEY,
    party_code VARCHAR(50) UNIQUE NOT NULL,
    party_name VARCHAR(200) NOT NULL,
    display_name VARCHAR(100),
    party_type VARCHAR(20) DEFAULT 'Customer',
    business_type VARCHAR(50),
    industry VARCHAR(100),
    registration_number VARCHAR(50),
    pan VARCHAR(10),
    status VARCHAR(20) DEFAULT 'Active',
    
    -- Contact Information
    contact_person VARCHAR(100),
    designation VARCHAR(100),
    phone VARCHAR(20),
    mobile VARCHAR(20),
    email VARCHAR(100),
    alternate_email VARCHAR(100),
    website VARCHAR(200),
    fax VARCHAR(20),
    
    -- Billing Address
    billing_address_line1 VARCHAR(200),
    billing_address_line2 VARCHAR(200),
    billing_city VARCHAR(100),
    billing_state VARCHAR(100),
    billing_pincode VARCHAR(10),
    billing_country VARCHAR(50) DEFAULT 'India',
    
    -- Shipping Address
    shipping_address_line1 VARCHAR(200),
    shipping_address_line2 VARCHAR(200),
    shipping_city VARCHAR(100),
    shipping_state VARCHAR(100),
    shipping_pincode VARCHAR(10),
    shipping_country VARCHAR(50) DEFAULT 'India',
    shipping_same_as_billing BOOLEAN DEFAULT TRUE,
    
    -- GST Information
    gstin VARCHAR(15),
    gst_registration_type VARCHAR(20),
    state_code VARCHAR(2),
    gst_registration_date DATE,
    gst_certificate_path VARCHAR(500),
    place_of_supply VARCHAR(100),
    
    -- TDS Configuration
    tds_applicable BOOLEAN DEFAULT FALSE,
    tds_section_code VARCHAR(10),
    tds_rate DECIMAL(5,2),
    tds_threshold DECIMAL(12,2),
    tds_certificate_required BOOLEAN DEFAULT TRUE,
    tds_pan VARCHAR(10),
    
    -- Billing Preferences
    currency_preference VARCHAR(10) DEFAULT 'INR',
    language_preference VARCHAR(10) DEFAULT 'English',
    invoice_format VARCHAR(50),
    payment_terms VARCHAR(50),
    credit_limit DECIMAL(12,2) DEFAULT 0,
    credit_period_days INTEGER DEFAULT 30,
    discount_approval_required BOOLEAN DEFAULT FALSE,
    auto_invoice BOOLEAN DEFAULT FALSE,
    
    -- Communication Preferences
    email_notifications BOOLEAN DEFAULT TRUE,
    sms_notifications BOOLEAN DEFAULT FALSE,
    report_delivery VARCHAR(20) DEFAULT 'Email',
    invoice_delivery VARCHAR(20) DEFAULT 'Email',
    
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    modified_date TIMESTAMP,
    created_by BIGINT REFERENCES users(user_id),
    modified_by BIGINT REFERENCES users(user_id),
    is_active BOOLEAN DEFAULT TRUE
);

CREATE INDEX idx_parties_code ON parties(party_code);
CREATE INDEX idx_parties_name ON parties(party_name);
CREATE INDEX idx_parties_gstin ON parties(gstin);
CREATE INDEX idx_parties_status ON parties(status);
CREATE INDEX idx_parties_pan ON parties(pan);
```

### 4.2 Party Contacts Table
```sql
CREATE TABLE party_contacts (
    contact_id BIGSERIAL PRIMARY KEY,
    party_id BIGINT REFERENCES parties(party_id) ON DELETE CASCADE,
    contact_name VARCHAR(100) NOT NULL,
    designation VARCHAR(100),
    department VARCHAR(100),
    phone VARCHAR(20),
    mobile VARCHAR(20),
    email VARCHAR(100),
    is_primary BOOLEAN DEFAULT FALSE,
    status VARCHAR(20) DEFAULT 'Active',
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    modified_date TIMESTAMP
);

CREATE INDEX idx_party_contacts_party ON party_contacts(party_id);
```

### 4.3 Party Documents Table
```sql
CREATE TABLE party_documents (
    document_id BIGSERIAL PRIMARY KEY,
    party_id BIGINT REFERENCES parties(party_id) ON DELETE CASCADE,
    document_type VARCHAR(50),
    document_name VARCHAR(200),
    file_path VARCHAR(500) NOT NULL,
    file_size BIGINT,
    mime_type VARCHAR(100),
    uploaded_by BIGINT REFERENCES users(user_id),
    uploaded_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_party_docs_party ON party_documents(party_id);
```

### 4.4 Party Statistics Table (Computed/Cached)
```sql
CREATE TABLE party_statistics (
    stat_id BIGSERIAL PRIMARY KEY,
    party_id BIGINT REFERENCES parties(party_id) ON DELETE CASCADE,
    total_samples INTEGER DEFAULT 0,
    total_tests INTEGER DEFAULT 0,
    total_revenue DECIMAL(12,2) DEFAULT 0,
    outstanding_amount DECIMAL(12,2) DEFAULT 0,
    average_order_value DECIMAL(12,2) DEFAULT 0,
    last_sample_date DATE,
    last_payment_date DATE,
    on_time_delivery_percentage DECIMAL(5,2),
    payment_delay_days INTEGER,
    credit_utilization_percentage DECIMAL(5,2),
    last_updated TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE UNIQUE INDEX idx_party_statistics_party ON party_statistics(party_id);
```

### 4.5 Party Status History Table
```sql
CREATE TABLE party_status_history (
    history_id BIGSERIAL PRIMARY KEY,
    party_id BIGINT REFERENCES parties(party_id) ON DELETE CASCADE,
    previous_status VARCHAR(20),
    new_status VARCHAR(20) NOT NULL,
    changed_by BIGINT REFERENCES users(user_id),
    changed_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    reason TEXT,
    remarks TEXT
);

CREATE INDEX idx_party_status_history_party ON party_status_history(party_id);
```

---

## 5. User Interface Requirements

### 5.1 Party Master Screen

**Tabs:**
1. **Basic Information**: Code, name, type, registration details
2. **Contact Information**: Primary contact, phone, email
3. **Addresses**: Billing, shipping, registered addresses
4. **GST Information**: GSTIN, registration type, certificate
5. **TDS Configuration**: TDS settings
6. **Billing Preferences**: Currency, language, payment terms, credit limit
7. **Contacts**: Multiple contacts
8. **Documents**: Uploaded documents
9. **Statistics**: Transaction statistics
10. **History**: Status and transaction history

**Actions:**
- Save: Save party
- Save & New: Save and create new
- Cancel: Discard changes
- Change Status: Change party status
- Block/Unblock: Block or unblock party
- View Statistics: View party statistics
- Upload Documents: Upload files

### 5.2 Party List Screen

**Filters:**
- Status
- Party Type
- State
- TDS Applicable
- Credit Limit (range)
- Search by name/code/GSTIN

**Columns:**
- Party Code
- Party Name
- Contact Person
- Phone/Email
- State
- GSTIN
- Status
- Outstanding Amount
- Actions

**Actions:**
- New Party: Register new party
- Bulk Import: Import from Excel
- Export: Export to Excel
- View: View party details
- Edit: Edit party
- Block/Unblock: Change status

### 5.3 GSTIN Validation

**Real-time Validation:**
- Validate on blur/change
- Show validation status (icon)
- Display error message if invalid
- Highlight invalid field

**Validation Rules:**
- 15 characters exactly
- Format: 2 digits (state) + 10 characters (PAN) + 1 character (entity) + 1 character (blank) + 1 character (checksum)
- Checksum validation
- State code validation

---

## 6. Business Rules

### BR-PM-001: Party Code Format
- Format: PRT-XXXX or custom format
- Must be unique
- Auto-generated or manual

### BR-PM-002: GSTIN Validation
- Must be 15 characters
- First 2 digits: Valid state code (01-37)
- Characters 3-12: Valid PAN format
- Character 13: Entity number (1-9, A-Z)
- Character 14: Default 'Z'
- Character 15: Checksum (calculated)

### BR-PM-003: TDS Configuration
- TDS section code is mandatory if TDS applicable
- TDS rate must be between 0 and 100
- TDS threshold is optional
- TDS PAN is mandatory if TDS applicable

### BR-PM-004: Credit Limit
- Credit limit must be >= 0
- Outstanding amount cannot exceed credit limit
- Alert when 80% of limit reached
- Block new invoices when limit exceeded

### BR-PM-005: Status Rules
- Active party can transact
- Blocked party cannot receive new samples
- Status change requires reason
- Cannot delete party with transactions

---

## 7. Workflows

### 7.1 Party Registration Workflow
```
1. User clicks "New Party"
2. User enters basic information
3. User enters contact information
4. User enters addresses
5. User enters GSTIN
6. System validates GSTIN:
   - Format check
   - Checksum validation
7. If invalid: Show error, prevent save
8. If valid: Continue
9. User configures TDS (if applicable)
10. User sets billing preferences
11. User saves party
12. System generates party code
13. System sets status to "Active"
14. System creates audit log
15. System displays success message
```

### 7.2 GSTIN Validation Workflow
```
1. User enters GSTIN
2. System validates format (15 characters)
3. If format invalid: Show error
4. If format valid:
   - Extract state code
   - Validate state code
   - Extract PAN
   - Validate PAN format
   - Calculate checksum
   - Compare with 15th character
5. If checksum invalid: Show error
6. If valid: Show success indicator
7. Auto-populate state code
8. Enable save button
```

### 7.3 Credit Limit Check Workflow
```
1. System calculates current outstanding:
   - Sum of all unpaid invoices
   - Minus payments received
2. User creates new invoice
3. System calculates new outstanding:
   - Current outstanding + Invoice amount
4. System checks against credit limit
5. If exceeds limit:
   - Show warning/error
   - Prevent invoice generation (if configured)
   - Or allow with approval
6. If within limit:
   - Allow invoice generation
7. Update party statistics
```

---

## 8. Integration Points

### 8.1 Sample Management Module
- Get party list for sample registration
- Validate party status before sample receipt
- Update party statistics on sample receipt

### 8.2 Billing Module
- Get party details for invoicing
- Apply TDS based on party configuration
- Check credit limit before invoice
- Use party billing preferences

### 8.3 GST Module
- Get GSTIN for tax calculation
- Get state code for CGST/SGST/IGST
- Get registration type for tax rules

### 8.4 Report Generation Module
- Use party language preference for reports
- Use party currency for invoices
- Include party details in reports

---

## 9. Reports

### 9.1 Party Master Report
**Purpose**: List all parties  
**Filters**: Status, Type, State, TDS Applicable  
**Columns**: Code, Name, Contact, GSTIN, State, Status, Outstanding  
**Export**: Excel, PDF

### 9.2 Party Statistics Report
**Purpose**: Party-wise statistics  
**Filters**: Party, Date range  
**Columns**: Party, Samples, Tests, Revenue, Outstanding, Payment Delay  
**Export**: Excel, PDF

### 9.3 Credit Limit Report
**Purpose**: Credit utilization analysis  
**Filters**: Status, Credit Limit Range  
**Columns**: Party, Credit Limit, Outstanding, Utilization %, Status  
**Export**: Excel, PDF

### 9.4 Outstanding Report
**Purpose**: Party-wise outstanding  
**Filters**: Party, Date range, Amount range  
**Columns**: Party, Invoice, Date, Amount, Days Overdue, Status  
**Export**: Excel, PDF

### 9.5 TDS Applicable Parties Report
**Purpose**: List parties with TDS  
**Filters**: TDS Section, State  
**Columns**: Party, GSTIN, TDS Section, TDS Rate, TDS Amount (period)  
**Export**: Excel, PDF

---

## 10. Error Handling

### 10.1 Validation Errors
- GSTIN format/checksum errors
- Duplicate party code
- Invalid email format
- Invalid phone format
- Credit limit exceeded

### 10.2 Business Rule Violations
- Cannot delete party with transactions
- Cannot change GSTIN if invoices exist
- Cannot exceed credit limit (if configured)

---

## 11. Security Requirements

### 11.1 Access Control
- Only authorized users can create/edit parties
- Only authorized users can change party status
- Audit trail for all changes
- Sensitive data (PAN, GSTIN) encrypted

### 11.2 Data Protection
- Party documents encrypted at rest
- Secure file upload validation
- File size limits enforced

---

## 12. Performance Requirements

### 12.1 Response Time
- Party registration: < 2 seconds
- Party list load: < 3 seconds (1000 records)
- GSTIN validation: < 1 second
- Credit limit check: < 1 second

### 12.2 Scalability
- Support 10,000+ parties
- Efficient search and filtering
- Proper indexing on key fields

---

**End of Document**

