# NABL Compliance Module
## Detailed Requirements Document

**Version:** 1.0  
**Module:** NABL Compliance  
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
The NABL Compliance Module ensures compliance with NABL (National Accreditation Board for Testing and Calibration Laboratories) requirements and ISO/IEC 17025 standards. It manages NABL certificate, scope of accreditation, and compliance tracking.

### 1.2 Scope
This module covers:
- NABL certificate management
- Scope of accreditation
- Test accreditation linkage
- Certificate display on reports
- Compliance tracking
- Audit trail maintenance

### 1.3 Key Features
- NABL certificate storage
- Scope of accreditation management
- Test accreditation tracking
- Certificate display on reports
- Compliance reporting
- Audit trail

---

## 2. Functional Requirements

### 2.1 NABL Certificate Management

#### 2.1.1 Certificate Details
**FR-NABL-001**: System shall maintain NABL certificate:
- **Certificate ID**: Auto-generated
- **Certificate Number**: NABL certificate number
- **Certificate File**: Uploaded certificate (PDF/image)
- **Issued Date**: Certificate issue date
- **Valid From**: Validity start date
- **Valid To**: Validity end date
- **Status**: Active, Expired, Suspended, Cancelled
- **Lab Name**: Laboratory name on certificate
- **Lab Address**: Laboratory address
- **Scope**: Scope of accreditation

#### 2.1.2 Certificate Upload
**FR-NABL-002**: System shall allow certificate upload:
- **File Upload**: Upload certificate PDF/image
- **File Validation**: Validate file format and size
- **File Storage**: Secure file storage
- **File Access**: Controlled file access

#### 2.1.3 Certificate Validity
**FR-NABL-003**: System shall track certificate validity:
- **Validity Period**: Track valid from/to dates
- **Expiry Alerts**: Alert before expiry
- **Expiry Status**: Mark as expired after validity
- **Renewal Tracking**: Track certificate renewal

### 2.2 Scope of Accreditation

#### 2.2.1 Scope Management
**FR-NABL-004**: System shall manage scope of accreditation:
- **Scope ID**: Auto-generated
- **Test**: Link to test master
- **Test Method**: Test method reference
- **Standard**: Standard/specification reference
- **Parameter**: Parameters covered
- **Range**: Measurement range (if applicable)
- **Uncertainty**: Measurement uncertainty
- **Accreditation Status**: Accredited, Not Accredited
- **Valid From**: Scope validity start
- **Valid To**: Scope validity end

#### 2.2.2 Test Accreditation
**FR-NABL-005**: System shall link tests to accreditation:
- **Test Linkage**: Link test to NABL scope
- **Accreditation Flag**: Mark test as accredited
- **Scope Reference**: Reference to scope item
- **Validity Check**: Check scope validity

### 2.3 Certificate Display

#### 2.3.1 Report Display
**FR-NABL-006**: System shall display certificate on reports:
- **For Accredited Tests**: Show NABL logo/watermark
- **Accreditation Number**: Display certificate number
- **Scope Reference**: Reference to scope
- **Validity**: Certificate validity period
- **Logo Placement**: Logo/watermark placement
- **Conditional Display**: Only for accredited tests

#### 2.3.2 Certificate Logo
**FR-NABL-007**: System shall manage certificate logo:
- **Logo Upload**: Upload NABL logo
- **Logo Display**: Display on reports
- **Watermark Option**: Watermark option
- **Logo Position**: Configurable position

### 2.4 Compliance Tracking

#### 2.4.1 Compliance Requirements
**FR-NABL-008**: System shall track compliance:
- **Equipment Calibration**: Equipment calibration compliance
- **Personnel Competency**: Personnel competency records
- **Test Methods**: Test method documentation
- **Quality Control**: QC sample tracking
- **Uncertainty**: Measurement uncertainty
- **Audit Trail**: Complete audit trail

#### 2.4.2 Compliance Status
**FR-NABL-009**: System shall track compliance status:
- **Compliant**: Meeting requirements
- **Non-Compliant**: Not meeting requirements
- **Action Required**: Action needed
- **Compliance Score**: Compliance percentage

### 2.5 Audit Trail

#### 2.5.1 Audit Requirements
**FR-NABL-010**: System shall maintain audit trail:
- **All Actions**: Log all critical actions
- **Data Changes**: Track data modifications
- **User Actions**: Track user activities
- **Timestamp**: Accurate timestamps
- **User Identification**: User who performed action
- **Before/After Values**: Track value changes

#### 2.5.2 Audit Log
**FR-NABL-011**: System shall maintain audit log:
- **Log Entry**: Create log entry for each action
- **Log Storage**: Secure log storage
- **Log Retention**: Retain logs for required period
- **Log Access**: Controlled log access

---

## 3. User Stories

### US-NABL-001: Certificate Upload
**As a** Quality Manager  
**I want to** upload NABL certificate  
**So that** certificate is stored in system

**Acceptance Criteria:**
- Certificate is uploaded
- Certificate details are entered
- Certificate is linked to scope
- Certificate is active

### US-NABL-002: Test Accreditation
**As a** Lab Manager  
**I want to** link tests to NABL scope  
**So that** tests are marked as accredited

**Acceptance Criteria:**
- Tests are linked to scope
- Tests are marked as accredited
- Scope validity is checked
- Reports show accreditation

### US-NABL-003: Certificate Display
**As a** System  
**I want to** display NABL certificate on reports  
**So that** reports show accreditation

**Acceptance Criteria:**
- Certificate is displayed for accredited tests
- Certificate number is shown
- Logo/watermark is displayed
- Disclaimer shown for non-accredited tests

---

## 4. Data Model

### 4.1 NABL Certificates Table
```sql
CREATE TABLE nabl_certificates (
    certificate_id BIGSERIAL PRIMARY KEY,
    certificate_number VARCHAR(100) UNIQUE NOT NULL,
    certificate_file_path VARCHAR(500),
    issued_date DATE,
    valid_from DATE NOT NULL,
    valid_to DATE NOT NULL,
    lab_name VARCHAR(200),
    lab_address TEXT,
    status VARCHAR(20) DEFAULT 'Active',
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by BIGINT REFERENCES users(user_id),
    modified_date TIMESTAMP,
    modified_by BIGINT REFERENCES users(user_id),
    is_active BOOLEAN DEFAULT TRUE
);

CREATE INDEX idx_nabl_certificates_number ON nabl_certificates(certificate_number);
CREATE INDEX idx_nabl_certificates_validity ON nabl_certificates(valid_from, valid_to);
```

### 4.2 NABL Scope Table
```sql
CREATE TABLE nabl_scope (
    scope_id BIGSERIAL PRIMARY KEY,
    certificate_id BIGINT REFERENCES nabl_certificates(certificate_id),
    test_id BIGINT REFERENCES tests(test_id),
    test_method VARCHAR(200),
    standard_reference VARCHAR(200),
    parameters TEXT,
    measurement_range VARCHAR(200),
    uncertainty VARCHAR(200),
    accreditation_status VARCHAR(20) DEFAULT 'Accredited',
    valid_from DATE,
    valid_to DATE,
    status VARCHAR(20) DEFAULT 'Active',
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by BIGINT REFERENCES users(user_id)
);

CREATE INDEX idx_nabl_scope_certificate ON nabl_scope(certificate_id);
CREATE INDEX idx_nabl_scope_test ON nabl_scope(test_id);
CREATE INDEX idx_nabl_scope_validity ON nabl_scope(valid_from, valid_to);
```

### 4.3 Compliance Tracking Table
```sql
CREATE TABLE nabl_compliance (
    compliance_id BIGSERIAL PRIMARY KEY,
    requirement_type VARCHAR(50),
    requirement_description TEXT,
    compliance_status VARCHAR(20),
    compliance_score DECIMAL(5,2),
    last_audit_date DATE,
    next_audit_date DATE,
    remarks TEXT,
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_date TIMESTAMP
);

CREATE INDEX idx_nabl_compliance_status ON nabl_compliance(compliance_status);
```

---

## 5. User Interface Requirements

### 5.1 NABL Certificate Screen

**Layout:**
- Certificate details form
- Certificate upload
- Validity dates
- Status
- Scope list

**Actions:**
- Upload Certificate: Upload certificate file
- Save: Save certificate details
- View Certificate: View uploaded certificate
- Edit: Edit certificate
- Activate/Deactivate: Change status

### 5.2 Scope Management Screen

**Layout:**
- Scope list
- Scope details form
- Test linkage
- Validity dates

**Actions:**
- Add Scope: Add scope item
- Link Test: Link test to scope
- Edit: Edit scope
- Delete: Delete scope
- View Tests: View accredited tests

---

## 6. Business Rules

### BR-NABL-001: Certificate Validity
- Certificate must be valid (not expired)
- Expired certificate cannot be used
- Certificate renewal must be tracked

### BR-NABL-002: Test Accreditation
- Test must be linked to valid scope
- Scope must be within certificate validity
- Only accredited tests show certificate

### BR-NABL-003: Certificate Display
- Certificate displayed only for accredited tests
- Certificate must be valid
- Disclaimer for non-accredited tests

---

## 7. Workflows

### 7.1 Certificate Upload Workflow
```
1. User uploads certificate file
2. User enters certificate details
3. System validates:
   - File format
   - Certificate number
   - Validity dates
4. System stores certificate
5. System creates certificate record
6. System links to scope (if exists)
7. System activates certificate
```

### 7.2 Test Accreditation Workflow
```
1. User selects test
2. User links to NABL scope
3. System validates:
   - Scope is valid
   - Certificate is valid
4. System marks test as accredited
5. System updates test master
6. System creates scope linkage
```

---

## 8. Integration Points

### 8.1 Test Management Module
- Link tests to accreditation
- Mark tests as accredited
- Check accreditation status

### 8.2 Report Generation Module
- Display certificate on reports
- Show accreditation number
- Include scope reference

### 8.3 Equipment Module
- Track equipment calibration
- Ensure calibration compliance

### 8.4 User Module
- Track personnel competency
- Maintain competency records

---

## 9. Reports

### 9.1 NABL Certificate Report
**Purpose**: Certificate details  
**Filters**: Status, Validity  
**Columns**: Certificate Number, Issue Date, Valid From, Valid To, Status  
**Export**: Excel, PDF

### 9.2 Scope of Accreditation Report
**Purpose**: Accredited tests  
**Filters**: Certificate, Test Category  
**Columns**: Test, Method, Standard, Parameters, Status  
**Export**: Excel, PDF

### 9.3 Compliance Report
**Purpose**: Compliance status  
**Filters**: Requirement Type  
**Columns**: Requirement, Status, Score, Last Audit, Next Audit  
**Export**: Excel, PDF

---

## 10. Error Handling

### 10.1 Validation Errors
- Invalid certificate number
- Expired certificate
- Invalid scope linkage
- Missing certificate file

---

## 11. Security Requirements

### 11.1 Access Control
- Only authorized users can manage certificates
- Certificate files secured
- Audit trail maintained

### 11.2 Data Protection
- Certificate files encrypted
- Secure file storage
- Access logging

---

## 12. Performance Requirements

### 12.1 Response Time
- Certificate upload: < 5 seconds
- Scope linkage: < 2 seconds
- Certificate display: < 1 second

---

**End of Document**

