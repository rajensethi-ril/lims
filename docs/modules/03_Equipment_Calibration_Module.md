# Equipment & Calibration Management Module
## Detailed Requirements Document

**Version:** 1.0  
**Module:** Equipment & Calibration Management  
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
The Equipment & Calibration Management Module ensures proper tracking, maintenance, and calibration of laboratory equipment. It is critical for NABL compliance and ensures equipment availability and traceability to national/international standards.

### 1.2 Scope
This module covers:
- Equipment master data management
- Equipment calibration scheduling and tracking
- Calibration certificate management
- Equipment status management
- Maintenance tracking
- Calibration alerts and notifications
- Equipment utilization tracking
- Impact assessment on test assignments

### 1.3 Key Features
- Equipment master with complete details
- Calibration schedule management
- Automatic calibration alerts
- Calibration certificate storage
- Equipment status tracking
- Maintenance history
- Equipment-test linkage
- Calibration compliance reporting

---

## 2. Functional Requirements

### 2.1 Equipment Master Management

#### 2.1.1 Equipment Basic Information
**FR-EM-001**: System shall maintain equipment master with:

**Identification:**
- **Equipment ID**: Auto-generated unique identifier
- **Equipment Code**: Unique code (e.g., EQ-001)
- **Equipment Name**: Name of equipment
- **Manufacturer**: Equipment manufacturer
- **Model Number**: Model number
- **Serial Number**: Serial number (unique)
- **Asset Number**: Internal asset number
- **Purchase Date**: Date of purchase
- **Purchase Cost**: Purchase price
- **Warranty Period**: Warranty duration
- **Warranty Expiry**: Warranty expiry date

**Location & Status:**
- **Location**: Storage/installation location
- **Department**: Department using equipment
- **Status**: Active, Inactive, Under Maintenance, Calibration Due, Out of Service, Retired
- **Current User**: Currently assigned to (user)

**Calibration Details:**
- **Calibration Required**: Yes/No flag
- **Calibration Frequency**: Days/Months (e.g., 365 days, 12 months)
- **Calibration Type**: Internal, External, Both
- **Last Calibration Date**: Date of last calibration
- **Next Calibration Due Date**: Calculated automatically
- **Calibration Certificate Number**: Latest certificate number
- **Calibration Vendor**: External calibration vendor (if applicable)
- **Traceability Standard**: Reference to national/international standard

**Technical Specifications:**
- **Equipment Type**: Category (Balance, Spectrophotometer, etc.)
- **Measurement Range**: Measurement range
- **Accuracy**: Equipment accuracy
- **Resolution**: Equipment resolution
- **Specifications Document**: Uploaded document

**Maintenance:**
- **Maintenance Required**: Yes/No
- **Maintenance Frequency**: Frequency in days/months
- **Last Maintenance Date**: Last maintenance date
- **Next Maintenance Due**: Next maintenance due date
- **Maintenance Vendor**: Maintenance service provider

#### 2.1.2 Equipment Documents
**FR-EM-002**: System shall allow uploading equipment documents:
- User manual
- Calibration certificates
- Maintenance records
- Purchase documents
- Warranty documents
- Service reports

#### 2.1.3 Equipment-Test Linkage
**FR-EM-003**: System shall link equipment to tests:
- Define which equipment is required for which tests
- Mark equipment as mandatory or optional for tests
- Track equipment utilization by tests

### 2.2 Calibration Management

#### 2.2.1 Calibration Schedule
**FR-EM-004**: System shall maintain calibration schedule:
- Calculate next calibration due date based on frequency
- Track calibration history
- Support different calibration frequencies per equipment
- Handle calibration extensions (if approved)

#### 2.2.2 Calibration Alerts
**FR-EM-005**: System shall send calibration alerts:
- **Upcoming Calibration**: Alert X days before due date (configurable)
- **Due Calibration**: Alert on due date
- **Overdue Calibration**: Alert for overdue calibrations
- **Daily/Weekly Summary**: Summary of calibrations due

**Alert Methods:**
- Email notification
- System notification (in-app)
- SMS notification (optional)
- Dashboard alerts

#### 2.2.3 Calibration Record
**FR-EM-006**: System shall record calibration details:

**Calibration Information:**
- **Calibration ID**: Unique identifier
- **Equipment**: Link to equipment
- **Calibration Date**: Date of calibration
- **Calibration Type**: Internal/External
- **Calibrated By**: Internal technician or external vendor
- **Calibration Vendor**: External vendor details (if applicable)
- **Certificate Number**: Calibration certificate number
- **Certificate File**: Upload certificate (PDF/image)
- **Validity From**: Certificate validity start date
- **Validity To**: Certificate validity end date
- **Next Due Date**: Next calibration due date (calculated)
- **Traceability**: Reference to standard (NPL, NIST, etc.)
- **Calibration Cost**: Cost of calibration
- **Calibration Results**: Key calibration parameters/results
- **Remarks**: Additional notes

**Calibration Parameters:**
- Parameter name
- Before calibration value
- After calibration value
- Adjustment made
- Pass/Fail status

#### 2.2.4 Calibration Certificate Management
**FR-EM-007**: System shall manage calibration certificates:
- Upload certificate (PDF, image)
- Store certificate file
- Link certificate to calibration record
- View/download certificate
- Certificate validity tracking
- Certificate expiry alerts

#### 2.2.5 Calibration History
**FR-EM-008**: System shall maintain complete calibration history:
- All past calibrations
- Calibration trends
- Calibration costs over time
- Vendor performance (if multiple vendors)
- Calibration frequency analysis

### 2.3 Equipment Status Management

#### 2.3.1 Status Types
**FR-EM-009**: System shall support equipment statuses:
- **Active**: Equipment is operational and calibrated
- **Inactive**: Equipment not in use (temporary)
- **Under Maintenance**: Equipment being serviced
- **Calibration Due**: Calibration due soon or overdue
- **Out of Service**: Equipment not operational
- **Retired**: Equipment retired/disposed

#### 2.3.2 Status Change
**FR-EM-010**: System shall allow status change:
- Change status with reason (mandatory)
- Set expected return date (for maintenance)
- Notify relevant users on status change
- Update equipment availability

#### 2.3.3 Impact Assessment
**FR-EM-011**: System shall assess impact of equipment unavailability:
- List tests that require the equipment
- List pending test assignments
- List samples affected
- Estimate impact on completion dates
- Suggest alternative equipment (if available)

### 2.4 Equipment Availability

#### 2.4.1 Availability Check
**FR-EM-012**: System shall check equipment availability:
- Check if equipment is active
- Check if equipment is calibrated (not expired)
- Check if equipment is under maintenance
- Check if equipment is out of service
- Prevent test assignment if equipment unavailable

#### 2.4.2 Equipment Utilization
**FR-EM-013**: System shall track equipment utilization:
- Number of tests using equipment
- Hours of usage
- Utilization percentage
- Peak usage times
- Idle time analysis

### 2.5 Maintenance Management

#### 2.5.1 Maintenance Schedule
**FR-EM-014**: System shall track maintenance:
- Maintenance frequency
- Last maintenance date
- Next maintenance due date
- Maintenance alerts
- Maintenance history

#### 2.5.2 Maintenance Record
**FR-EM-015**: System shall record maintenance details:
- Maintenance date
- Maintenance type (Preventive, Corrective, Emergency)
- Maintenance performed by (internal/external)
- Maintenance vendor (if external)
- Maintenance cost
- Parts replaced
- Maintenance description
- Next maintenance due date
- Maintenance documents

### 2.6 Calibration Vendor Management

#### 2.6.1 Vendor Master
**FR-EM-016**: System shall maintain calibration vendor master:
- Vendor name
- Contact person
- Contact details (phone, email, address)
- GSTIN (if applicable)
- Services provided
- Accreditation status (NABL, etc.)
- Performance rating
- Status (Active, Inactive)

#### 2.6.2 Vendor Performance
**FR-EM-017**: System shall track vendor performance:
- On-time delivery
- Quality of calibration
- Cost analysis
- Response time
- Customer satisfaction

---

## 3. User Stories

### US-EM-001: Equipment Registration
**As a** Lab Manager  
**I want to** register new equipment in the system  
**So that** it can be tracked and scheduled for calibration

**Acceptance Criteria:**
- Equipment code is auto-generated
- All mandatory fields are filled
- Calibration schedule is set
- Equipment status is set to "Active"

### US-EM-002: Calibration Scheduling
**As a** Quality Manager  
**I want to** schedule equipment calibration  
**So that** equipment remains calibrated and compliant

**Acceptance Criteria:**
- Calibration due dates are calculated
- Alerts are sent before due date
- Calibration history is maintained

### US-EM-003: Calibration Record Entry
**As a** Lab Technician  
**I want to** record calibration details  
**So that** calibration compliance is maintained

**Acceptance Criteria:**
- Calibration certificate is uploaded
- Calibration details are recorded
- Next due date is calculated
- Equipment status is updated

### US-EM-004: Equipment Availability Check
**As a** Lab Manager  
**I want to** check equipment availability before assigning tests  
**So that** tests are not assigned to unavailable equipment

**Acceptance Criteria:**
- System checks equipment status
- System checks calibration validity
- System prevents assignment if unavailable
- System shows impact if equipment unavailable

---

## 4. Data Model

### 4.1 Equipment Master Table
```sql
CREATE TABLE equipment (
    equipment_id BIGSERIAL PRIMARY KEY,
    equipment_code VARCHAR(50) UNIQUE NOT NULL,
    equipment_name VARCHAR(200) NOT NULL,
    manufacturer VARCHAR(200),
    model_number VARCHAR(100),
    serial_number VARCHAR(100) UNIQUE,
    asset_number VARCHAR(50),
    purchase_date DATE,
    purchase_cost DECIMAL(12,2),
    warranty_period_days INTEGER,
    warranty_expiry_date DATE,
    location VARCHAR(200),
    department VARCHAR(100),
    status VARCHAR(20) DEFAULT 'Active',
    current_user_id BIGINT REFERENCES users(user_id),
    calibration_required BOOLEAN DEFAULT TRUE,
    calibration_frequency_days INTEGER,
    calibration_type VARCHAR(20),
    last_calibration_date DATE,
    next_calibration_due_date DATE,
    calibration_certificate_number VARCHAR(100),
    calibration_vendor_id BIGINT REFERENCES calibration_vendors(vendor_id),
    traceability_standard VARCHAR(200),
    equipment_type VARCHAR(100),
    measurement_range VARCHAR(100),
    accuracy VARCHAR(100),
    resolution VARCHAR(100),
    specifications_document_path VARCHAR(500),
    maintenance_required BOOLEAN DEFAULT FALSE,
    maintenance_frequency_days INTEGER,
    last_maintenance_date DATE,
    next_maintenance_due_date DATE,
    maintenance_vendor_id BIGINT REFERENCES maintenance_vendors(vendor_id),
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    modified_date TIMESTAMP,
    created_by BIGINT REFERENCES users(user_id),
    modified_by BIGINT REFERENCES users(user_id),
    is_active BOOLEAN DEFAULT TRUE
);

CREATE INDEX idx_equipment_code ON equipment(equipment_code);
CREATE INDEX idx_equipment_status ON equipment(status);
CREATE INDEX idx_equipment_calibration_due ON equipment(next_calibration_due_date);
```

### 4.2 Calibration Record Table
```sql
CREATE TABLE calibrations (
    calibration_id BIGSERIAL PRIMARY KEY,
    equipment_id BIGINT REFERENCES equipment(equipment_id) ON DELETE CASCADE,
    calibration_date DATE NOT NULL,
    calibration_type VARCHAR(20) NOT NULL,
    calibrated_by_type VARCHAR(20),
    calibrated_by_user_id BIGINT REFERENCES users(user_id),
    calibration_vendor_id BIGINT REFERENCES calibration_vendors(vendor_id),
    certificate_number VARCHAR(100),
    certificate_file_path VARCHAR(500),
    validity_from DATE,
    validity_to DATE,
    next_due_date DATE,
    traceability_standard VARCHAR(200),
    calibration_cost DECIMAL(10,2),
    calibration_results TEXT,
    remarks TEXT,
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by BIGINT REFERENCES users(user_id)
);

CREATE INDEX idx_calibrations_equipment ON calibrations(equipment_id);
CREATE INDEX idx_calibrations_date ON calibrations(calibration_date);
CREATE INDEX idx_calibrations_due_date ON calibrations(next_due_date);
```

### 4.3 Calibration Parameters Table
```sql
CREATE TABLE calibration_parameters (
    parameter_id BIGSERIAL PRIMARY KEY,
    calibration_id BIGINT REFERENCES calibrations(calibration_id) ON DELETE CASCADE,
    parameter_name VARCHAR(200) NOT NULL,
    before_value DECIMAL(15,6),
    after_value DECIMAL(15,6),
    adjustment_made VARCHAR(200),
    pass_fail_status VARCHAR(20),
    remarks TEXT
);

CREATE INDEX idx_calibration_params_calibration ON calibration_parameters(calibration_id);
```

### 4.4 Equipment Status History Table
```sql
CREATE TABLE equipment_status_history (
    history_id BIGSERIAL PRIMARY KEY,
    equipment_id BIGINT REFERENCES equipment(equipment_id) ON DELETE CASCADE,
    previous_status VARCHAR(20),
    new_status VARCHAR(20) NOT NULL,
    changed_by BIGINT REFERENCES users(user_id),
    changed_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    reason TEXT,
    expected_return_date DATE,
    remarks TEXT
);

CREATE INDEX idx_equipment_status_history_equipment ON equipment_status_history(equipment_id);
CREATE INDEX idx_equipment_status_history_date ON equipment_status_history(changed_date);
```

### 4.5 Maintenance Record Table
```sql
CREATE TABLE maintenance_records (
    maintenance_id BIGSERIAL PRIMARY KEY,
    equipment_id BIGINT REFERENCES equipment(equipment_id) ON DELETE CASCADE,
    maintenance_date DATE NOT NULL,
    maintenance_type VARCHAR(20),
    performed_by_type VARCHAR(20),
    performed_by_user_id BIGINT REFERENCES users(user_id),
    maintenance_vendor_id BIGINT REFERENCES maintenance_vendors(vendor_id),
    maintenance_cost DECIMAL(10,2),
    parts_replaced TEXT,
    maintenance_description TEXT,
    next_maintenance_due_date DATE,
    maintenance_document_path VARCHAR(500),
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by BIGINT REFERENCES users(user_id)
);

CREATE INDEX idx_maintenance_equipment ON maintenance_records(equipment_id);
CREATE INDEX idx_maintenance_date ON maintenance_records(maintenance_date);
```

### 4.6 Equipment Documents Table
```sql
CREATE TABLE equipment_documents (
    document_id BIGSERIAL PRIMARY KEY,
    equipment_id BIGINT REFERENCES equipment(equipment_id) ON DELETE CASCADE,
    document_type VARCHAR(50),
    document_name VARCHAR(200),
    file_path VARCHAR(500) NOT NULL,
    file_size BIGINT,
    mime_type VARCHAR(100),
    uploaded_by BIGINT REFERENCES users(user_id),
    uploaded_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_equipment_docs_equipment ON equipment_documents(equipment_id);
```

### 4.7 Supporting Tables

#### Calibration Vendors
```sql
CREATE TABLE calibration_vendors (
    vendor_id BIGSERIAL PRIMARY KEY,
    vendor_name VARCHAR(200) NOT NULL,
    contact_person VARCHAR(100),
    phone VARCHAR(20),
    email VARCHAR(100),
    address TEXT,
    gstin VARCHAR(15),
    accreditation_status VARCHAR(100),
    services_provided TEXT,
    performance_rating DECIMAL(3,2),
    status VARCHAR(20) DEFAULT 'Active',
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    is_active BOOLEAN DEFAULT TRUE
);
```

#### Maintenance Vendors
```sql
CREATE TABLE maintenance_vendors (
    vendor_id BIGSERIAL PRIMARY KEY,
    vendor_name VARCHAR(200) NOT NULL,
    contact_person VARCHAR(100),
    phone VARCHAR(20),
    email VARCHAR(100),
    address TEXT,
    gstin VARCHAR(15),
    services_provided TEXT,
    status VARCHAR(20) DEFAULT 'Active',
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    is_active BOOLEAN DEFAULT TRUE
);
```

---

## 5. User Interface Requirements

### 5.1 Equipment Master Screen

**Tabs:**
1. **Basic Information**: Code, name, manufacturer, model, serial number
2. **Location & Status**: Location, department, status
3. **Calibration**: Calibration details, schedule, history
4. **Maintenance**: Maintenance details, schedule, history
5. **Documents**: Uploaded documents
6. **Tests**: Linked tests
7. **History**: Status and calibration history

**Actions:**
- Save: Save equipment
- Change Status: Change equipment status
- Schedule Calibration: Schedule next calibration
- Record Calibration: Record calibration details
- Record Maintenance: Record maintenance
- Upload Documents: Upload files
- View History: View complete history

### 5.2 Equipment List Screen

**Filters:**
- Status
- Equipment Type
- Department
- Location
- Calibration Due (Date range)
- Search by name/code

**Columns:**
- Equipment Code
- Equipment Name
- Manufacturer
- Location
- Status
- Last Calibration
- Next Calibration Due
- Actions

**Actions:**
- New Equipment: Register new equipment
- Bulk Import: Import from Excel
- Export: Export to Excel
- Calibration Due Report: View calibration due report

### 5.3 Calibration Record Screen

**Form Fields:**
- Equipment (read-only, auto-populated)
- Calibration Date
- Calibration Type (Internal/External)
- Calibrated By (User/Vendor)
- Certificate Number
- Upload Certificate
- Validity From/To
- Traceability Standard
- Calibration Cost
- Calibration Results
- Remarks

**Calibration Parameters Section:**
- Add parameters
- Before/After values
- Adjustment made
- Pass/Fail status

**Actions:**
- Save: Save calibration record
- Calculate Next Due: Calculate next due date
- Cancel: Discard changes

### 5.4 Calibration Due Dashboard

**Sections:**
- Due Today
- Due This Week
- Due This Month
- Overdue
- Upcoming (next 30 days)

**Actions:**
- Schedule Calibration: Schedule calibration
- Record Calibration: Record completed calibration
- Send Reminder: Send reminder to vendor/user
- Export Report: Export calibration due report

---

## 6. Business Rules

### BR-EM-001: Equipment Code Format
- Format: EQ-XXXX or custom format
- Must be unique
- Auto-generated or manual

### BR-EM-002: Calibration Due Date Calculation
- Next Due Date = Last Calibration Date + Calibration Frequency
- If calibration is done before due date, Next Due Date = Calibration Date + Frequency
- If calibration is overdue, alert is sent

### BR-EM-003: Equipment Status Rules
- Equipment must be "Active" and calibrated to be used for tests
- Equipment with expired calibration cannot be used
- Equipment under maintenance cannot be assigned
- Status change requires reason

### BR-EM-004: Calibration Certificate Validity
- Certificate must be valid (not expired)
- Certificate file must be uploaded
- Certificate number must be recorded
- Validity dates must be within calibration date range

### BR-EM-005: Equipment Availability
- System checks status before test assignment
- System checks calibration validity
- System prevents assignment if unavailable
- System shows impact assessment

---

## 7. Workflows

### 7.1 Equipment Registration Workflow
```
1. User clicks "New Equipment"
2. User enters equipment details
3. User sets calibration frequency
4. System validates:
   - Serial number uniqueness
   - Required fields
5. System calculates next calibration due date
6. User saves equipment
7. System sets status to "Active"
8. System creates audit log
9. System displays success message
```

### 7.2 Calibration Record Workflow
```
1. User selects equipment
2. User clicks "Record Calibration"
3. User enters calibration details:
   - Calibration date
   - Certificate number
   - Upload certificate
   - Validity dates
   - Calibration results
4. System validates:
   - Certificate file uploaded
   - Validity dates are valid
5. System calculates next due date
6. User saves calibration record
7. System updates equipment:
   - Last calibration date
   - Next due date
   - Certificate number
   - Status (if was "Calibration Due")
8. System creates audit log
9. System sends notification (if configured)
```

### 7.3 Calibration Alert Workflow
```
1. System runs daily calibration check (scheduled job)
2. System identifies:
   - Equipment due in X days (configurable)
   - Equipment due today
   - Equipment overdue
3. System generates alerts
4. System sends notifications:
   - Email to responsible users
   - In-app notifications
   - SMS (if configured)
5. System updates dashboard
6. System creates alert log
```

### 7.4 Equipment Status Change Workflow
```
1. User selects equipment
2. User clicks "Change Status"
3. User selects new status
4. User enters reason (mandatory)
5. If "Under Maintenance":
   - User enters expected return date
6. System validates status transition
7. System saves status change
8. System creates status history record
9. System assesses impact:
   - Lists affected tests
   - Lists pending assignments
10. System notifies relevant users
11. System creates audit log
```

---

## 8. Integration Points

### 8.1 Test Management Module
- Check equipment availability before test assignment
- Link equipment to test results
- Track equipment utilization by tests

### 8.2 Sample Management Module
- Validate equipment availability for sample testing
- Show equipment status in sample details

### 8.3 Notification Module
- Send calibration alerts
- Send maintenance alerts
- Send status change notifications

### 8.4 Report Generation Module
- Generate calibration reports
- Generate compliance reports
- Generate utilization reports

---

## 9. Reports

### 9.1 Equipment Master Report
**Purpose**: List all equipment  
**Filters**: Status, Type, Department, Location  
**Columns**: Code, Name, Manufacturer, Location, Status, Last Calibration, Next Due  
**Export**: Excel, PDF

### 9.2 Calibration Due Report
**Purpose**: Equipment due for calibration  
**Filters**: Date range, Status  
**Columns**: Equipment, Last Calibration, Next Due, Days Overdue, Status  
**Export**: Excel, PDF

### 9.3 Calibration History Report
**Purpose**: Complete calibration history  
**Filters**: Equipment, Date range, Vendor  
**Columns**: Equipment, Calibration Date, Certificate Number, Validity, Vendor, Cost  
**Export**: Excel, PDF

### 9.4 Calibration Compliance Report
**Purpose**: Calibration compliance status  
**Filters**: Department, Equipment Type  
**Columns**: Equipment, Status, Last Calibration, Next Due, Compliance Status  
**Export**: Excel, PDF

### 9.5 Equipment Utilization Report
**Purpose**: Equipment usage analysis  
**Filters**: Equipment, Date range  
**Columns**: Equipment, Tests Assigned, Hours Used, Utilization %, Idle Time  
**Export**: Excel, PDF

### 9.6 Maintenance Report
**Purpose**: Maintenance history and schedule  
**Filters**: Equipment, Date range, Maintenance Type  
**Columns**: Equipment, Maintenance Date, Type, Cost, Next Due  
**Export**: Excel, PDF

---

## 10. Error Handling

### 10.1 Validation Errors
- Serial number must be unique
- Calibration date cannot be future date
- Validity dates must be valid range
- Certificate file must be uploaded

### 10.2 Business Rule Violations
- Cannot assign test to unavailable equipment
- Cannot change status without reason
- Cannot record calibration without certificate

---

## 11. Security Requirements

### 11.1 Access Control
- Only authorized users can register equipment
- Only authorized users can record calibration
- Only authorized users can change equipment status
- Audit trail for all actions

### 11.2 Data Protection
- Calibration certificates encrypted at rest
- Secure file upload validation
- File size limits enforced

---

## 12. Performance Requirements

### 12.1 Response Time
- Equipment registration: < 2 seconds
- Calibration record entry: < 2 seconds
- Equipment list load: < 3 seconds (1000 records)
- Calibration due check: < 5 seconds (daily batch)

### 12.2 Scalability
- Support 1000+ equipment
- Support 10,000+ calibration records
- Efficient queries with proper indexing

---

**End of Document**

