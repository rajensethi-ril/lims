# Sample Management Module
## Detailed Requirements Document

**Version:** 1.0  
**Module:** Sample Management  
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
The Sample Management Module is the core module of the LIMS that handles the complete lifecycle of samples from receipt to dispatch. It ensures proper tracking, chain of custody, and maintains sample integrity throughout the testing process.

### 1.2 Scope
This module covers:
- Sample registration and receipt
- Sample tracking and status management
- Sample storage and location management
- Chain of custody maintenance
- Sample dispatch and logistics
- Sample history and audit trail

### 1.3 Key Features
- Barcode/QR code generation and scanning
- Bulk sample registration
- Real-time status tracking
- Storage location management
- Dispatch document generation
- E-Way Bill integration for dispatch

---

## 2. Functional Requirements

### 2.1 Sample Registration

#### 2.1.1 Basic Sample Information
**FR-SM-001**: System shall allow registration of samples with mandatory fields:
- **Sample ID**: Auto-generated (format: SMP-YYYY-XXXXX) or manual entry
- **Sample Number**: Unique identifier (if different from Sample ID)
- **Sample Name/Description**: Text field (max 500 characters)
- **Party/Customer**: Dropdown selection from party master (mandatory)
- **Date and Time of Receipt**: Auto-populated with current date/time, editable
- **Sample Type**: Dropdown (Raw Material, Finished Product, Water, Air, Soil, etc.)
- **Quantity**: Numeric field with unit selection
- **Unit of Measurement**: Dropdown (g, kg, ml, l, pieces, etc.)
- **Condition on Receipt**: Text area for remarks
- **Storage Location**: Dropdown from location master
- **Expected Completion Date**: Date picker
- **Special Instructions**: Text area (optional)
- **Received By**: Auto-populated with logged-in user
- **Status**: Default "Received"

#### 2.1.2 Sample Identification
**FR-SM-002**: System shall generate unique barcode/QR code for each sample
- Barcode format: Code 128 or Code 39
- QR code format: Standard QR code
- Barcode/QR code shall include Sample ID
- System shall allow printing barcode labels

**FR-SM-003**: System shall support barcode scanning for:
- Sample lookup
- Sample status update
- Sample transfer
- Sample dispatch

#### 2.1.3 Sample Documents
**FR-SM-004**: System shall allow uploading sample-related documents:
- Sample images (JPG, PNG, max 5MB each)
- Supporting documents (PDF, DOC, max 10MB each)
- Maximum 5 files per sample
- File naming convention: SampleID_DocumentType_Date

#### 2.1.4 Sample Status Management
**FR-SM-005**: System shall track sample status with following states:
- **Received**: Sample received in lab
- **In Progress**: Testing in progress
- **Completed**: All tests completed
- **Approved**: Results approved
- **Dispatched**: Sample dispatched to customer
- **Rejected**: Sample rejected (with reason)
- **On Hold**: Sample testing on hold
- **Cancelled**: Sample cancelled

**FR-SM-006**: System shall maintain status transition history:
- Previous status
- New status
- Changed by (user)
- Changed date/time
- Reason for change (if applicable)

### 2.2 Bulk Sample Registration

#### 2.2.1 Excel Import
**FR-SM-007**: System shall support bulk sample registration via Excel import:
- Excel template download
- Required columns: Sample Name, Party, Sample Type, Quantity, Unit, Expected Completion Date
- Optional columns: Condition, Special Instructions
- Maximum 1000 samples per import
- Validation of data before import
- Error report generation for failed imports
- Success confirmation with count

#### 2.2.2 Import Validation
**FR-SM-008**: System shall validate imported data:
- Party code must exist in system
- Sample type must be valid
- Date format validation
- Required fields check
- Duplicate sample number check

### 2.3 Sample Tracking

#### 2.3.1 Real-time Tracking
**FR-SM-009**: System shall provide real-time sample status tracking:
- Current status display
- Location tracking
- Assigned tests and their status
- Assigned technicians
- Expected vs actual completion dates

#### 2.3.2 Sample History
**FR-SM-010**: System shall maintain complete sample history:
- All status changes
- Test assignments
- Result entries
- Approvals
- Dispatches
- User actions
- Timestamp for each action

#### 2.3.3 Chain of Custody
**FR-SM-011**: System shall maintain chain of custody:
- Who received the sample
- Who handled the sample at each stage
- When sample was transferred
- Where sample is stored
- Who accessed the sample
- Complete audit trail

### 2.4 Sample Storage Management

#### 2.4.1 Storage Location
**FR-SM-012**: System shall manage storage locations:
- Location hierarchy (Room → Rack → Shelf → Box)
- Location master with:
  - Location code
  - Location name
  - Location type (Refrigerator, Freezer, Room Temperature, etc.)
  - Temperature range (if applicable)
  - Capacity
  - Status (Active, Full, Maintenance)

**FR-SM-013**: System shall track sample storage:
- Current storage location
- Storage history (location changes)
- Storage conditions (temperature, humidity)
- Storage duration

#### 2.4.2 Storage Conditions
**FR-SM-014**: System shall monitor storage conditions:
- Temperature logging (if sensors available)
- Humidity logging (if sensors available)
- Alert on condition deviation
- Storage condition history

### 2.5 Sample Transfer

#### 2.5.1 Location Transfer
**FR-SM-015**: System shall allow sample transfer between locations:
- Select source location
- Select destination location
- Transfer reason (mandatory)
- Transferred by (auto-populated)
- Transfer date/time (auto-populated)
- Update sample location

#### 2.5.2 Status Transfer
**FR-SM-016**: System shall allow status change with validation:
- Validate allowed status transitions
- Require reason for status change (if applicable)
- Notify relevant users on status change
- Update related records

### 2.6 Sample Dispatch

#### 2.6.1 Dispatch Preparation
**FR-SM-017**: System shall prepare sample for dispatch:
- Verify all tests are completed
- Verify results are approved
- Generate dispatch documents
- Print dispatch labels
- Update sample status to "Dispatched"

#### 2.6.2 Dispatch Documents
**FR-SM-018**: System shall generate dispatch documents:
- Dispatch challan
- Sample list
- Test report summary
- E-Way Bill (if applicable)
- Courier/transporter details

#### 2.6.3 Dispatch Details
**FR-SM-019**: System shall capture dispatch information:
- Dispatch date
- Dispatch mode (Courier, Hand Delivery, etc.)
- Courier/Transporter name
- Tracking number
- Dispatch address
- Dispatched by (user)
- Expected delivery date

#### 2.6.4 E-Way Bill Integration
**FR-SM-020**: System shall integrate with E-Way Bill module:
- Auto-generate E-Way Bill on dispatch
- Link E-Way Bill number to dispatch
- Print E-Way Bill with dispatch documents
- Track E-Way Bill validity

### 2.7 Sample Rejection

#### 2.7.1 Rejection Process
**FR-SM-021**: System shall allow sample rejection:
- Rejection reason (mandatory, dropdown or text)
- Rejection date
- Rejected by (user)
- Notify party/customer
- Update sample status to "Rejected"
- Prevent test assignment to rejected samples

---

## 3. User Stories

### US-SM-001: Sample Registration
**As a** Lab Technician  
**I want to** register a new sample with all required details  
**So that** the sample can be tracked and tested

**Acceptance Criteria:**
- Sample ID is auto-generated
- All mandatory fields are validated
- Barcode is generated automatically
- Sample status is set to "Received"

### US-SM-002: Bulk Sample Import
**As a** Lab Manager  
**I want to** import multiple samples from Excel  
**So that** I can save time on bulk registrations

**Acceptance Criteria:**
- Excel template is available for download
- Import validates all data
- Error report is generated for invalid records
- Successfully imported samples are registered

### US-SM-003: Sample Tracking
**As a** Customer  
**I want to** track my sample status  
**So that** I know when results will be ready

**Acceptance Criteria:**
- Sample status is visible in real-time
- Test progress is shown
- Expected completion date is displayed

### US-SM-004: Sample Dispatch
**As a** Dispatch Staff  
**I want to** generate dispatch documents and E-Way Bill  
**So that** samples can be dispatched to customers

**Acceptance Criteria:**
- All tests are completed before dispatch
- Dispatch documents are generated
- E-Way Bill is auto-generated
- Sample status is updated

---

## 4. Data Model

### 4.1 Sample Table
```sql
CREATE TABLE samples (
    sample_id BIGSERIAL PRIMARY KEY,
    sample_number VARCHAR(50) UNIQUE NOT NULL,
    sample_name VARCHAR(500) NOT NULL,
    party_id BIGINT REFERENCES parties(party_id),
    sample_type_id BIGINT REFERENCES sample_types(sample_type_id),
    quantity DECIMAL(10,3),
    unit_id BIGINT REFERENCES units(unit_id),
    received_date TIMESTAMP NOT NULL,
    condition_on_receipt TEXT,
    storage_location_id BIGINT REFERENCES storage_locations(location_id),
    expected_completion_date DATE,
    special_instructions TEXT,
    status VARCHAR(20) NOT NULL DEFAULT 'Received',
    received_by BIGINT REFERENCES users(user_id),
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    modified_date TIMESTAMP,
    created_by BIGINT REFERENCES users(user_id),
    modified_by BIGINT REFERENCES users(user_id),
    is_active BOOLEAN DEFAULT TRUE
);

CREATE INDEX idx_samples_party ON samples(party_id);
CREATE INDEX idx_samples_status ON samples(status);
CREATE INDEX idx_samples_received_date ON samples(received_date);
```

### 4.2 Sample Documents Table
```sql
CREATE TABLE sample_documents (
    document_id BIGSERIAL PRIMARY KEY,
    sample_id BIGINT REFERENCES samples(sample_id) ON DELETE CASCADE,
    document_type VARCHAR(50),
    file_name VARCHAR(255) NOT NULL,
    file_path VARCHAR(500) NOT NULL,
    file_size BIGINT,
    mime_type VARCHAR(100),
    uploaded_by BIGINT REFERENCES users(user_id),
    uploaded_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_sample_docs_sample ON sample_documents(sample_id);
```

### 4.3 Sample Status History Table
```sql
CREATE TABLE sample_status_history (
    history_id BIGSERIAL PRIMARY KEY,
    sample_id BIGINT REFERENCES samples(sample_id) ON DELETE CASCADE,
    previous_status VARCHAR(20),
    new_status VARCHAR(20) NOT NULL,
    changed_by BIGINT REFERENCES users(user_id),
    changed_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    reason TEXT,
    remarks TEXT
);

CREATE INDEX idx_sample_status_history_sample ON sample_status_history(sample_id);
CREATE INDEX idx_sample_status_history_date ON sample_status_history(changed_date);
```

### 4.4 Sample Storage History Table
```sql
CREATE TABLE sample_storage_history (
    storage_history_id BIGSERIAL PRIMARY KEY,
    sample_id BIGINT REFERENCES samples(sample_id) ON DELETE CASCADE,
    from_location_id BIGINT REFERENCES storage_locations(location_id),
    to_location_id BIGINT REFERENCES storage_locations(location_id),
    transfer_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    transfer_reason TEXT,
    transferred_by BIGINT REFERENCES users(user_id),
    temperature DECIMAL(5,2),
    humidity DECIMAL(5,2)
);

CREATE INDEX idx_sample_storage_history_sample ON sample_storage_history(sample_id);
```

### 4.5 Sample Dispatch Table
```sql
CREATE TABLE sample_dispatch (
    dispatch_id BIGSERIAL PRIMARY KEY,
    sample_id BIGINT REFERENCES samples(sample_id) ON DELETE CASCADE,
    dispatch_date TIMESTAMP NOT NULL,
    dispatch_mode VARCHAR(50),
    courier_name VARCHAR(200),
    tracking_number VARCHAR(100),
    dispatch_address TEXT,
    expected_delivery_date DATE,
    ewaybill_id BIGINT REFERENCES eway_bills(ewaybill_id),
    dispatched_by BIGINT REFERENCES users(user_id),
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    remarks TEXT
);

CREATE INDEX idx_sample_dispatch_sample ON sample_dispatch(sample_id);
CREATE INDEX idx_sample_dispatch_date ON sample_dispatch(dispatch_date);
```

### 4.6 Supporting Tables

#### Sample Types
```sql
CREATE TABLE sample_types (
    sample_type_id BIGSERIAL PRIMARY KEY,
    type_code VARCHAR(20) UNIQUE NOT NULL,
    type_name VARCHAR(100) NOT NULL,
    description TEXT,
    is_active BOOLEAN DEFAULT TRUE
);
```

#### Storage Locations
```sql
CREATE TABLE storage_locations (
    location_id BIGSERIAL PRIMARY KEY,
    location_code VARCHAR(50) UNIQUE NOT NULL,
    location_name VARCHAR(200) NOT NULL,
    location_type VARCHAR(50),
    parent_location_id BIGINT REFERENCES storage_locations(location_id),
    temperature_min DECIMAL(5,2),
    temperature_max DECIMAL(5,2),
    capacity INTEGER,
    current_occupancy INTEGER DEFAULT 0,
    status VARCHAR(20) DEFAULT 'Active',
    is_active BOOLEAN DEFAULT TRUE
);
```

#### Units
```sql
CREATE TABLE units (
    unit_id BIGSERIAL PRIMARY KEY,
    unit_code VARCHAR(20) UNIQUE NOT NULL,
    unit_name VARCHAR(50) NOT NULL,
    unit_symbol VARCHAR(10),
    is_active BOOLEAN DEFAULT TRUE
);
```

---

## 5. User Interface Requirements

### 5.1 Sample Registration Screen

**Layout:**
- Form with sections:
  - Basic Information (Sample details)
  - Party Information (Auto-populated from selection)
  - Storage Information
  - Additional Information

**Fields:**
- Sample Number: Text input (auto-generated, editable)
- Sample Name: Text input (required)
- Party: Searchable dropdown (required)
- Sample Type: Dropdown (required)
- Quantity: Number input (required)
- Unit: Dropdown (required)
- Received Date: Date-time picker (default: current)
- Condition: Text area
- Storage Location: Dropdown with hierarchy
- Expected Completion: Date picker
- Special Instructions: Text area
- Upload Documents: File upload button

**Actions:**
- Save: Save and stay on page
- Save & New: Save and clear form
- Cancel: Discard changes
- Print Barcode: Print sample barcode label

### 5.2 Sample List Screen

**Filters:**
- Date range (Received Date)
- Party
- Sample Type
- Status
- Sample Number (search)

**Columns:**
- Sample Number
- Sample Name
- Party Name
- Sample Type
- Received Date
- Status
- Expected Completion
- Actions (View, Edit, Print Barcode)

**Actions:**
- New Sample: Navigate to registration
- Bulk Import: Open import dialog
- Export: Export filtered list to Excel
- Print: Print selected samples

### 5.3 Sample Detail Screen

**Tabs:**
1. **Overview**: Basic information, status, location
2. **Tests**: Assigned tests and their status
3. **Documents**: Uploaded documents
4. **History**: Complete audit trail
5. **Storage**: Storage history
6. **Dispatch**: Dispatch information

**Actions:**
- Edit: Edit sample details (if allowed)
- Change Status: Change sample status
- Transfer: Transfer to another location
- Assign Tests: Assign tests to sample
- Dispatch: Prepare for dispatch
- Print: Print sample details

### 5.4 Bulk Import Screen

**Layout:**
- Upload section: File upload button
- Template download: Link to download Excel template
- Preview section: Show imported data preview
- Validation results: Show errors/warnings
- Import button: Process import

**Features:**
- Drag and drop file upload
- Progress indicator
- Error highlighting
- Success message with count

---

## 6. Business Rules

### BR-SM-001: Sample Number Generation
- Format: SMP-YYYY-XXXXX
- YYYY: Current year
- XXXXX: Sequential number (reset each year)
- Auto-increment with zero padding

### BR-SM-002: Status Transitions
Allowed transitions:
- Received → In Progress, On Hold, Rejected, Cancelled
- In Progress → Completed, On Hold, Rejected
- Completed → Approved, Rejected
- Approved → Dispatched
- On Hold → In Progress, Rejected, Cancelled
- Rejected → (No further transitions)
- Dispatched → (No further transitions)
- Cancelled → (No further transitions)

### BR-SM-003: Dispatch Validation
- All assigned tests must be completed
- All test results must be approved
- Sample status must be "Approved"
- E-Way Bill must be generated (if required)

### BR-SM-004: Storage Capacity
- System shall check storage location capacity
- Alert when location is 80% full
- Prevent assignment when location is full

### BR-SM-005: Sample Retention
- Samples cannot be deleted, only marked as inactive
- Sample data must be retained for minimum 7 years (regulatory requirement)

---

## 7. Workflows

### 7.1 Sample Registration Workflow
```
1. User clicks "New Sample"
2. System displays registration form
3. User enters sample details
4. User selects party (validates party exists)
5. User selects sample type
6. System validates all mandatory fields
7. User clicks "Save"
8. System generates Sample ID
9. System generates barcode/QR code
10. System sets status to "Received"
11. System creates audit log entry
12. System displays success message
13. User can print barcode label
```

### 7.2 Sample Dispatch Workflow
```
1. User selects sample for dispatch
2. System validates:
   - All tests completed
   - All results approved
   - Status is "Approved"
3. If validation fails, show error message
4. If validation passes:
   - User enters dispatch details
   - System generates dispatch documents
   - System calls E-Way Bill API (if required)
   - System updates sample status to "Dispatched"
   - System creates dispatch record
   - System creates audit log entry
   - System sends notification to party
5. User prints dispatch documents
```

### 7.3 Bulk Import Workflow
```
1. User clicks "Bulk Import"
2. User downloads Excel template (if needed)
3. User fills template with sample data
4. User uploads Excel file
5. System validates file format
6. System validates each row:
   - Required fields present
   - Party exists
   - Sample type valid
   - Date format correct
   - No duplicate sample numbers
7. System displays validation results
8. If errors exist, user corrects and re-uploads
9. If no errors, user confirms import
10. System creates samples in batch
11. System generates barcodes for all samples
12. System displays success message with count
```

---

## 8. Integration Points

### 8.1 Party Management Module
- Fetch party list for dropdown
- Validate party exists
- Get party details (address, GSTIN, etc.)

### 8.2 Test Management Module
- Assign tests to sample
- Get test status for sample
- Validate all tests completed before dispatch

### 8.3 E-Way Bill Module
- Generate E-Way Bill on dispatch
- Get E-Way Bill status
- Print E-Way Bill

### 8.4 Report Generation Module
- Generate sample reports
- Generate dispatch documents
- Print barcode labels

### 8.5 Barcode Scanner Integration
- Receive barcode scan input
- Lookup sample by barcode
- Update sample status via barcode scan

---

## 9. Reports

### 9.1 Sample Status Report
**Purpose**: Track samples by status  
**Filters**: Date range, Status, Party, Sample Type  
**Columns**: Sample Number, Sample Name, Party, Status, Received Date, Expected Completion  
**Export**: Excel, PDF

### 9.2 Sample Receipt Register
**Purpose**: Daily sample receipt log  
**Filters**: Date range  
**Columns**: Sample Number, Sample Name, Party, Received Date, Received By  
**Export**: Excel, PDF

### 9.3 Pending Samples Report
**Purpose**: Samples pending completion  
**Filters**: Party, Sample Type, Days Pending  
**Columns**: Sample Number, Sample Name, Party, Received Date, Days Pending, Status  
**Export**: Excel, PDF

### 9.4 Sample Dispatch Register
**Purpose**: Dispatch history  
**Filters**: Date range, Party, Courier  
**Columns**: Sample Number, Dispatch Date, Courier, Tracking Number, E-Way Bill Number  
**Export**: Excel, PDF

### 9.5 Storage Location Report
**Purpose**: Storage utilization  
**Filters**: Location, Location Type  
**Columns**: Location Code, Location Name, Capacity, Occupied, Available, Utilization %  
**Export**: Excel, PDF

---

## 10. Error Handling

### 10.1 Validation Errors
- Display field-level errors
- Highlight invalid fields
- Show error messages clearly
- Prevent submission until errors resolved

### 10.2 System Errors
- Log all errors
- Display user-friendly error messages
- Provide error reference number for support
- Allow retry for transient errors

---

## 11. Security Requirements

### 11.1 Access Control
- Only authorized users can register samples
- Only authorized users can change sample status
- Only authorized users can dispatch samples
- Audit trail for all actions

### 11.2 Data Protection
- Sample data encrypted at rest
- Secure file upload validation
- File size limits enforced
- Virus scanning for uploaded files (if available)

---

## 12. Performance Requirements

### 12.1 Response Time
- Sample registration: < 2 seconds
- Sample list load: < 3 seconds (for 1000 records)
- Bulk import: < 30 seconds (for 1000 samples)
- Sample detail view: < 1 second

### 12.2 Scalability
- Support 10,000+ active samples
- Support 1000+ samples per day
- Efficient database queries with indexing

---

## Appendix A: Sample Status Flow Diagram

```
[Received] → [In Progress] → [Completed] → [Approved] → [Dispatched]
     ↓            ↓              ↓
  [On Hold]   [On Hold]     [Rejected]
     ↓            ↓
  [Rejected]  [Rejected]
     ↓
  [Cancelled]
```

---

## Appendix B: Sample Number Format Examples

- SMP-2024-00001
- SMP-2024-00002
- SMP-2024-00123
- SMP-2025-00001 (resets in new year)

---

**End of Document**

