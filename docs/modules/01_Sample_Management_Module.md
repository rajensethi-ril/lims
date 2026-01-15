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
- Sample preparation and processing
- Chain of custody maintenance
- Sample dispatch and logistics
- Sample disposal and archiving
- Sample history and audit trail

### 1.3 Key Features
- Barcode/QR code generation and scanning
- Bulk sample registration
- Real-time status tracking
- Storage location management
- Sample preparation and processing tracking
- Preparation workflow with SOP integration
- Sample disposal workflow with authorization
- Sample archiving with retention management
- Auto-archival based on retention rules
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
- **Prepared**: Sample preparation completed
- **In Progress**: Testing in progress
- **Completed**: All tests completed
- **Approved**: Results approved
- **Dispatched**: Sample dispatched to customer
- **Archived**: Sample archived for retention
- **Disposed**: Sample disposed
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

### 2.8 Sample Preparation and Processing

#### 2.8.1 Preparation Workflow
**FR-SM-022**: System shall support sample preparation tracking:
- **Preparation Required**: Flag indicating if preparation is needed
- **Preparation SOP**: Reference to Standard Operating Procedure
- **Preparation Steps**: Checklist of preparation steps
- **Preparation Date/Time**: When preparation was performed
- **Prepared By**: User who performed preparation
- **Preparation Status**: Not Started, In Progress, Completed, Failed

#### 2.8.2 Preparation Steps Management
**FR-SM-023**: System shall track preparation steps:
- **Step Sequence**: Order of preparation steps
- **Step Description**: Description of each step
- **Step Status**: Completed, Pending, Skipped
- **Step Duration**: Time taken for each step
- **Step Validation**: Validation checkpoints
- **Step Remarks**: Notes for each step

#### 2.8.3 Preparation Equipment and Reagents
**FR-SM-024**: System shall track preparation resources:
- **Equipment Used**: Equipment used in preparation
- **Reagents/Consumables**: Reagents and consumables used
- **Batch Numbers**: Batch numbers of reagents (if applicable)
- **Expiry Dates**: Expiry dates of reagents
- **Quantities Used**: Quantities of reagents/consumables used

#### 2.8.4 Preparation Conditions
**FR-SM-025**: System shall record preparation conditions:
- **Temperature**: Temperature during preparation
- **Humidity**: Humidity during preparation (if applicable)
- **Time**: Preparation time/duration
- **Other Conditions**: Any other relevant conditions
- **Condition Monitoring**: Continuous monitoring (if sensors available)

#### 2.8.5 Preparation Validation
**FR-SM-026**: System shall validate preparation:
- **Preparation Checklist**: Verify all steps completed
- **Quality Checks**: Quality validation checks
- **Preparation Approval**: Approval before proceeding to testing
- **Preparation Failure Handling**: Handle preparation failures
- **Re-preparation**: Allow re-preparation if needed

#### 2.8.6 Preparation-to-Test Linkage
**FR-SM-027**: System shall link preparation to tests:
- **Prepared Sample Batch ID**: Batch identifier for prepared samples
- **Preparation-to-Test Link**: Link prepared sample to test assignments
- **Preparation History**: Complete preparation history per sample
- **Preparation Traceability**: Full traceability from preparation to results

### 2.9 Sample Disposal and Archiving

#### 2.9.1 Disposal Workflow
**FR-SM-028**: System shall support sample disposal:
- **Disposal Request**: Create disposal request
- **Disposal Authorization**: Authorization workflow for disposal
- **Disposal Method**: Select disposal method (Incinerate, Autoclave, Chemical Treatment, Return to Customer, Other)
- **Disposal Date/Time**: When disposal was performed
- **Disposed By**: User who performed disposal
- **Disposal Certificate**: Generate disposal certificate/documentation
- **Disposal Documentation**: Upload disposal documentation
- **Update Status**: Update sample status to "Disposed"

#### 2.9.2 Disposal Methods
**FR-SM-029**: System shall support multiple disposal methods:
- **Incinerate**: High-temperature incineration
- **Autoclave**: Steam sterilization
- **Chemical Treatment**: Chemical decontamination
- **Return to Customer**: Return sample to customer
- **Hazardous Waste Disposal**: Special handling for hazardous samples
- **Other**: Custom disposal method with description

#### 2.9.3 Disposal Authorization
**FR-SM-030**: System shall require disposal authorization:
- **Authorization Levels**: Different authorization levels based on sample type
- **Authorized By**: User who authorized disposal
- **Authorization Date**: Date of authorization
- **Authorization Reason**: Reason for disposal
- **Authorization Workflow**: Multi-level approval if required

#### 2.9.4 Archiving Workflow
**FR-SM-031**: System shall support sample archiving:
- **Archive Criteria**: Criteria for archiving (retention period, regulatory requirements)
- **Archive Request**: Create archive request
- **Archive Location**: Physical or digital archive location
- **Archive Date**: Date when sample was archived
- **Archived By**: User who archived the sample
- **Archive Status**: Track archive status
- **Update Status**: Update sample status to "Archived"

#### 2.9.5 Retention Management
**FR-SM-032**: System shall manage retention periods:
- **Retention Period**: Retention period by sample type
- **Regulatory Requirements**: Regulatory retention requirements
- **Retention Start Date**: When retention period starts
- **Retention Expiry Date**: Calculated expiry date
- **Retention Alerts**: Alerts before retention expiry
- **Auto-Archival**: Automatic archival on retention expiry
- **Retention Extension**: Allow extension of retention period if needed

#### 2.9.6 Archive Retrieval
**FR-SM-033**: System shall support archive retrieval:
- **Retrieval Request**: Request to retrieve archived sample
- **Retrieval Authorization**: Authorization for retrieval
- **Retrieval Date**: Date when sample was retrieved
- **Retrieved By**: User who retrieved the sample
- **Retrieval Reason**: Reason for retrieval
- **Retrieval Tracking**: Track retrieved samples
- **Re-archive**: Re-archive after retrieval if needed

#### 2.9.7 Disposal and Archive Documentation
**FR-SM-034**: System shall maintain disposal and archive documentation:
- **Disposal Certificate**: Generate disposal certificate
- **Archive Certificate**: Generate archive certificate
- **Document Upload**: Upload disposal/archive documents
- **Document Storage**: Store documents with sample record
- **Document Retrieval**: Retrieve disposal/archive documents
- **Compliance Reporting**: Generate compliance reports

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

### US-SM-005: Sample Preparation
**As a** Lab Technician  
**I want to** track sample preparation steps  
**So that** preparation is properly documented and validated

**Acceptance Criteria:**
- Preparation steps are tracked
- Preparation SOP is referenced
- Equipment and reagents are recorded
- Preparation conditions are logged
- Preparation validation is performed
- Sample status is updated to "Prepared"

### US-SM-006: Sample Disposal
**As a** Lab Manager  
**I want to** dispose of samples with proper authorization  
**So that** samples are disposed according to regulations

**Acceptance Criteria:**
- Disposal request is created
- Disposal is authorized
- Disposal method is selected
- Disposal certificate is generated
- Sample status is updated to "Disposed"
- Disposal is documented

### US-SM-007: Sample Archiving
**As a** Lab Manager  
**I want to** archive samples based on retention requirements  
**So that** samples are retained for regulatory compliance

**Acceptance Criteria:**
- Archive criteria are met
- Archive location is recorded
- Retention period is tracked
- Auto-archival alerts are generated
- Sample status is updated to "Archived"
- Archive retrieval is supported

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

### 4.8 Sample Preparation Table
```sql
CREATE TABLE sample_preparations (
    preparation_id BIGSERIAL PRIMARY KEY,
    sample_id BIGINT REFERENCES samples(sample_id) ON DELETE CASCADE,
    sop_reference VARCHAR(100),
    preparation_date TIMESTAMP,
    prepared_by BIGINT REFERENCES users(user_id),
    preparation_status VARCHAR(20) DEFAULT 'Not Started',
    preparation_batch_id VARCHAR(50),
    temperature DECIMAL(5,2),
    humidity DECIMAL(5,2),
    preparation_duration_minutes INTEGER,
    validation_status VARCHAR(20),
    validated_by BIGINT REFERENCES users(user_id),
    validated_date TIMESTAMP,
    remarks TEXT,
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    modified_date TIMESTAMP
);

CREATE INDEX idx_sample_preparations_sample ON sample_preparations(sample_id);
CREATE INDEX idx_sample_preparations_status ON sample_preparations(preparation_status);
```

### 4.9 Sample Preparation Steps Table
```sql
CREATE TABLE sample_preparation_steps (
    step_id BIGSERIAL PRIMARY KEY,
    preparation_id BIGINT REFERENCES sample_preparations(preparation_id) ON DELETE CASCADE,
    step_sequence INTEGER NOT NULL,
    step_description TEXT NOT NULL,
    step_status VARCHAR(20) DEFAULT 'Pending',
    step_duration_minutes INTEGER,
    step_validation BOOLEAN DEFAULT FALSE,
    step_remarks TEXT,
    completed_date TIMESTAMP,
    completed_by BIGINT REFERENCES users(user_id)
);

CREATE INDEX idx_prep_steps_preparation ON sample_preparation_steps(preparation_id);
```

### 4.10 Sample Preparation Equipment Table
```sql
CREATE TABLE sample_preparation_equipment (
    id BIGSERIAL PRIMARY KEY,
    preparation_id BIGINT REFERENCES sample_preparations(preparation_id) ON DELETE CASCADE,
    equipment_id BIGINT REFERENCES equipment(equipment_id),
    equipment_name VARCHAR(200),
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_prep_equipment_preparation ON sample_preparation_equipment(preparation_id);
```

### 4.11 Sample Preparation Reagents Table
```sql
CREATE TABLE sample_preparation_reagents (
    id BIGSERIAL PRIMARY KEY,
    preparation_id BIGINT REFERENCES sample_preparations(preparation_id) ON DELETE CASCADE,
    reagent_name VARCHAR(200) NOT NULL,
    batch_number VARCHAR(50),
    expiry_date DATE,
    quantity_used DECIMAL(10,3),
    unit VARCHAR(20),
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_prep_reagents_preparation ON sample_preparation_reagents(preparation_id);
```

### 4.12 Sample Disposal Table
```sql
CREATE TABLE sample_disposals (
    disposal_id BIGSERIAL PRIMARY KEY,
    sample_id BIGINT REFERENCES samples(sample_id) ON DELETE CASCADE,
    disposal_method VARCHAR(50) NOT NULL,
    disposal_date TIMESTAMP NOT NULL,
    disposed_by BIGINT REFERENCES users(user_id),
    authorized_by BIGINT REFERENCES users(user_id),
    authorization_date TIMESTAMP,
    disposal_reason TEXT,
    disposal_certificate_path VARCHAR(500),
    disposal_document_path VARCHAR(500),
    remarks TEXT,
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_sample_disposals_sample ON sample_disposals(sample_id);
CREATE INDEX idx_sample_disposals_date ON sample_disposals(disposal_date);
```

### 4.13 Sample Archiving Table
```sql
CREATE TABLE sample_archives (
    archive_id BIGSERIAL PRIMARY KEY,
    sample_id BIGINT REFERENCES samples(sample_id) ON DELETE CASCADE,
    archive_location VARCHAR(200) NOT NULL,
    archive_type VARCHAR(20) DEFAULT 'Physical',
    archive_date TIMESTAMP NOT NULL,
    archived_by BIGINT REFERENCES users(user_id),
    retention_period_days INTEGER,
    retention_start_date DATE,
    retention_expiry_date DATE,
    auto_archived BOOLEAN DEFAULT FALSE,
    archive_certificate_path VARCHAR(500),
    remarks TEXT,
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_sample_archives_sample ON sample_archives(sample_id);
CREATE INDEX idx_sample_archives_expiry ON sample_archives(retention_expiry_date);
```

### 4.14 Sample Archive Retrieval Table
```sql
CREATE TABLE sample_archive_retrievals (
    retrieval_id BIGSERIAL PRIMARY KEY,
    archive_id BIGINT REFERENCES sample_archives(archive_id) ON DELETE CASCADE,
    sample_id BIGINT REFERENCES samples(sample_id),
    retrieval_date TIMESTAMP NOT NULL,
    retrieved_by BIGINT REFERENCES users(user_id),
    authorized_by BIGINT REFERENCES users(user_id),
    retrieval_reason TEXT NOT NULL,
    re_archived BOOLEAN DEFAULT FALSE,
    re_archive_date TIMESTAMP,
    remarks TEXT,
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_retrievals_archive ON sample_archive_retrievals(archive_id);
CREATE INDEX idx_retrievals_sample ON sample_archive_retrievals(sample_id);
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
2. **Preparation**: Preparation steps and details
3. **Tests**: Assigned tests and their status
4. **Documents**: Uploaded documents
5. **Storage**: Storage history
6. **Dispatch**: Dispatch information
7. **Archive/Disposal**: Archive and disposal information
8. **History**: Complete audit trail

**Actions:**
- Edit: Edit sample details (if allowed)
- Change Status: Change sample status
- Transfer: Transfer to another location
- Prepare: Start sample preparation
- Assign Tests: Assign tests to sample
- Dispatch: Prepare for dispatch
- Archive: Archive sample
- Dispose: Dispose sample
- Print: Print sample details

### 5.4 Sample Preparation Screen

**Layout:**
- Sample information (read-only)
- Preparation SOP selection
- Preparation steps checklist
- Equipment and reagents section
- Preparation conditions
- Validation section

**Fields:**
- SOP Reference: Dropdown selection
- Preparation Date/Time: Date-time picker
- Preparation Steps: Checklist with status
- Equipment Used: Multi-select from equipment master
- Reagents Used: Table with batch numbers, expiry dates
- Temperature: Number input
- Humidity: Number input
- Preparation Duration: Number input (minutes)
- Validation: Checkbox with validation checklist

**Actions:**
- Save Draft: Save preparation without validation
- Validate: Validate preparation
- Complete: Mark preparation as complete
- Cancel: Cancel preparation

### 5.5 Sample Disposal Screen

**Layout:**
- Sample information (read-only)
- Disposal request form
- Authorization section
- Disposal execution section
- Documentation section

**Fields:**
- Disposal Method: Dropdown (Incinerate, Autoclave, Chemical, Return to Customer, Other)
- Disposal Reason: Text area (required)
- Disposal Date/Time: Date-time picker
- Disposal Certificate: File upload
- Disposal Documentation: File upload
- Remarks: Text area

**Actions:**
- Request Disposal: Create disposal request
- Authorize: Authorize disposal (if authorized user)
- Execute Disposal: Record disposal execution
- Generate Certificate: Generate disposal certificate
- Cancel: Cancel disposal request

### 5.6 Sample Archiving Screen

**Layout:**
- Sample information (read-only)
- Archive criteria display
- Archive form
- Retention information
- Archive retrieval section

**Fields:**
- Archive Location: Text input (required)
- Archive Type: Dropdown (Physical, Digital)
- Archive Date: Date picker
- Retention Period: Number input (days)
- Retention Start Date: Date picker
- Retention Expiry Date: Date picker (auto-calculated)
- Archive Certificate: File upload
- Remarks: Text area

**Actions:**
- Archive: Archive sample
- Retrieve: Retrieve archived sample
- Generate Certificate: Generate archive certificate
- Extend Retention: Extend retention period
- Cancel: Cancel archive request

### 5.7 Bulk Import Screen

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
- Received → Prepared, On Hold, Rejected, Cancelled
- Prepared → In Progress, On Hold, Rejected, Cancelled
- In Progress → Completed, On Hold, Rejected
- Completed → Approved, Rejected
- Approved → Dispatched, Archived
- Dispatched → Archived, Disposed
- On Hold → Prepared, In Progress, Rejected, Cancelled
- Archived → Retrieved (for testing), Disposed
- Rejected → Disposed, Cancelled
- Disposed → (No further transitions)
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
- Retention period varies by sample type and regulatory requirements
- Auto-archival alerts generated 30 days before retention expiry
- Archived samples can be retrieved for testing if needed

### BR-SM-006: Sample Preparation
- Preparation must be completed before test assignment (if required)
- Preparation steps must follow SOP
- Preparation validation required before proceeding to testing
- Preparation equipment must be calibrated
- Preparation reagents must be within expiry date

### BR-SM-007: Sample Disposal
- Disposal requires authorization based on sample type
- Disposal method must be appropriate for sample type
- Disposal certificate must be generated
- Disposal must be documented
- Disposed samples cannot be retrieved

### BR-SM-008: Sample Archiving
- Archiving based on retention period or regulatory requirements
- Archive location must be recorded
- Archived samples can be retrieved with authorization
- Auto-archival on retention expiry (if configured)
- Archive retrieval must be tracked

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

### 7.4 Sample Preparation Workflow
```
1. User selects sample for preparation
2. System checks if preparation is required
3. User selects preparation SOP
4. System displays preparation steps checklist
5. User performs preparation steps:
   - Mark steps as completed
   - Record equipment used
   - Record reagents/consumables used
   - Record preparation conditions
6. User validates preparation:
   - Complete all required steps
   - Verify equipment calibration
   - Verify reagent expiry dates
   - Perform quality checks
7. User submits preparation for validation
8. System validates preparation:
   - All steps completed
   - Equipment calibrated
   - Reagents within expiry
9. If validation passes:
   - System updates sample status to "Prepared"
   - System creates preparation record
   - System creates audit log
10. If validation fails:
   - System shows validation errors
   - User corrects and re-submits
```

### 7.5 Sample Disposal Workflow
```
1. User selects sample for disposal
2. System validates sample can be disposed:
   - Sample is not in active testing
   - All tests completed (if applicable)
3. User creates disposal request:
   - Select disposal method
   - Enter disposal reason
   - Upload disposal documentation (if required)
4. System routes for authorization:
   - Check authorization level required
   - Route to authorized user
5. Authorized user reviews and approves/rejects
6. If approved:
   - System generates disposal certificate
   - User performs disposal
   - User records disposal date/time
   - User uploads disposal documentation
   - System updates sample status to "Disposed"
   - System creates disposal record
   - System creates audit log
7. If rejected:
   - System notifies requester
   - Disposal request is cancelled
```

### 7.6 Sample Archiving Workflow
```
1. System checks retention criteria:
   - Retention period expired
   - Regulatory requirement met
   - Manual archive request
2. If auto-archival:
   - System generates archive alert (30 days before)
   - System creates archive request
3. If manual archival:
   - User creates archive request
   - User selects archive location
4. User/System archives sample:
   - Record archive location
   - Record archive date
   - Calculate retention expiry date
   - Generate archive certificate
5. System updates sample status to "Archived"
6. System creates archive record
7. System creates audit log
8. System schedules retention expiry alerts
```

### 7.7 Archive Retrieval Workflow
```
1. User requests archive retrieval
2. User enters retrieval reason
3. System routes for authorization (if required)
4. Authorized user approves/rejects
5. If approved:
   - User retrieves sample from archive
   - User records retrieval date/time
   - System creates retrieval record
   - System updates archive status
   - System creates audit log
6. After use, user can re-archive sample:
   - System creates new archive record
   - System updates sample status back to "Archived"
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

