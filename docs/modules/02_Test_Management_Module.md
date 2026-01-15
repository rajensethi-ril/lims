# Test Management Module
## Detailed Requirements Document

**Version:** 1.0  
**Module:** Test Management  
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
The Test Management Module manages test methods, test assignment to samples, test execution, result entry, and result approval. It ensures proper test execution following standard methods and maintains data integrity for NABL compliance.

### 1.2 Scope
This module covers:
- Test master data management
- Test assignment to samples
- Test execution and result entry
- Result validation and approval
- Test method documentation
- NABL accreditation linkage
- Measurement uncertainty calculation

### 1.3 Key Features
- Test master with multi-language support
- HSN code mapping for billing
- NABL accreditation status tracking
- Result entry with validation (via Dynamic Rules Engine)
- Multi-level approval workflow (via Dynamic Rules Engine)
- OOS (Out of Specification) handling (via Dynamic Rules Engine)
- Retest functionality
- Measurement uncertainty calculation
- Dynamic rule-based validation and calculations
- Runtime rule configuration for different test methods

---

## 2. Functional Requirements

### 2.1 Test Master Management

#### 2.1.1 Test Master Data
**FR-TM-001**: System shall maintain test master with following fields:

**Basic Information:**
- **Test ID**: Auto-generated unique identifier
- **Test Code**: Unique code (e.g., TST-001)
- **Test Name**: Primary name (English, mandatory)
- **Test Name (Hindi)**: Hindi translation (optional)
- **Test Name (Other Languages)**: Additional language translations
- **Test Category**: Dropdown (Chemical, Physical, Microbiological, etc.)
- **Test Group**: Grouping for similar tests
- **Description**: Detailed test description
- **Status**: Active, Inactive, Discontinued

**Method & Standards:**
- **Test Method**: Reference to test method document
- **Standard/Specification**: Reference standard (ISO, IS, ASTM, etc.)
- **Method Document**: Uploaded PDF/document link
- **SOP Reference**: Standard Operating Procedure reference

**Pricing & Billing:**
- **Default Rate**: Standard rate for the test
- **HSN/SAC Code**: Tax code for billing (mandatory)
- **Tax Rate**: Applicable GST rate
- **Estimated Turnaround Time (TAT)**: In hours/days

**Equipment & Resources:**
- **Required Equipment**: Multi-select from equipment master
- **Required Reagents**: List of reagents/consumables
- **Required Personnel**: Minimum qualification required

**NABL Accreditation:**
- **NABL Accredited**: Yes/No flag
- **NABL Scope Reference**: Link to NABL certificate scope
- **Accreditation Number**: NABL accreditation number (if applicable)
- **Accreditation Valid From**: Date
- **Accreditation Valid To**: Date

**Quality Parameters:**
- **Measurement Uncertainty Required**: Yes/No
- **Default Uncertainty**: Default uncertainty value
- **QC Required**: Quality control sample required
- **OOS Handling**: Automatic OOS flagging

#### 2.1.2 Test Parameters
**FR-TM-002**: System shall maintain test parameters for each test:
- **Parameter ID**: Unique identifier
- **Parameter Name**: Name of the parameter
- **Parameter Unit**: Unit of measurement
- **Data Type**: Numeric, Text, Boolean, etc.
- **Decimal Places**: For numeric parameters
- **Specification Limit Type**: None, Min, Max, Range, Pass/Fail
- **Minimum Value**: If applicable
- **Maximum Value**: If applicable
- **Target Value**: If applicable
- **Tolerance**: If applicable
- **Display Order**: Order in which parameter appears

#### 2.1.3 Test Categories
**FR-TM-003**: System shall support test categorization:
- Chemical Analysis
- Physical Testing
- Microbiological Testing
- Environmental Testing
- Food Testing
- Pharmaceutical Testing
- Custom categories

#### 2.1.4 Test Groups
**FR-TM-004**: System shall support test grouping:
- Group tests for package pricing
- Group tests for reporting
- Group tests for assignment

### 2.2 Test Assignment

#### 2.2.1 Single Test Assignment
**FR-TM-005**: System shall allow assignment of single test to sample:
- Select sample
- Select test from test master
- Assign to technician (optional, can be auto-assigned)
- Set priority (Normal, High, Urgent)
- Set expected completion date
- Add special instructions
- Create test assignment record
- Update sample status to "In Progress"

#### 2.2.2 Bulk Test Assignment
**FR-TM-006**: System shall support bulk test assignment:
- Select multiple samples
- Select multiple tests
- Assign to technician(s)
- Set common priority
- Set common expected completion date
- Create multiple assignments in batch

#### 2.2.3 Test Package Assignment
**FR-TM-007**: System shall support test package assignment:
- Define test packages (group of tests)
- Assign entire package to sample
- All tests in package assigned automatically
- Package pricing (if applicable)

#### 2.2.4 Auto-Assignment Rules
**FR-TM-008**: System shall support automatic test assignment:
- Based on test type
- Based on technician workload
- Based on technician expertise
- Round-robin assignment
- Load balancing

#### 2.2.5 Assignment Validation
**FR-TM-009**: System shall validate test assignment:
- Sample must exist and be in valid status
- Test must be active
- Required equipment must be available and calibrated
- Technician must have required qualification
- No duplicate assignment

### 2.3 Test Execution

#### 2.3.1 Test Status Tracking
**FR-TM-010**: System shall track test status:
- **Pending**: Assigned but not started
- **In Progress**: Testing in progress
- **Completed**: Testing completed, results entered
- **Under Review**: Results submitted for review
- **Approved**: Results approved
- **Rejected**: Results rejected
- **On Hold**: Testing on hold
- **Cancelled**: Test cancelled

#### 2.3.2 Test Workbench
**FR-TM-011**: System shall provide test workbench for technicians:
- List of assigned tests
- Filter by status, priority, date
- Quick access to test details
- Start test execution
- Enter results
- Submit for review

#### 2.3.3 Result Entry

**FR-TM-012**: System shall allow result entry with:
- **Parameter Selection**: Select parameter from test definition
- **Observed Value**: Enter observed/tested value
- **Unit**: Auto-populated from parameter definition
- **Uncertainty**: Measurement uncertainty (if applicable)
- **Specification Check**: Auto-check against limits
- **Pass/Fail Status**: Auto-determined or manual
- **Remarks**: Additional notes
- **Date and Time**: Test execution date/time
- **Technician**: Auto-populated (logged-in user)
- **Equipment Used**: Select equipment used
- **Reagents Used**: Select reagents/consumables used
- **Test Conditions**: Temperature, humidity, etc. (if applicable)

**FR-TM-013**: System shall support different result types:
- **Numeric**: Decimal numbers
- **Text**: Textual results
- **Boolean**: Yes/No, Pass/Fail
- **Date/Time**: Date and time values
- **File**: Upload result file/image

**FR-TM-014**: System shall validate results:
- Data type validation
- Range validation (via Dynamic Rules Engine - if limits defined)
- Decimal places validation
- Required field validation
- Format validation
- Custom validation rules (via Dynamic Rules Engine)
- Cross-parameter validation (via Dynamic Rules Engine)

#### 2.3.4 Instrument Integration
**FR-TM-015**: System shall support instrument integration (if available):
- Direct data import from instruments
- File import (CSV, Excel, etc.)
- API integration
- Data mapping and transformation
- Validation of imported data

**FR-TM-015A**: System shall maintain instrument master for integration:
- **Instrument Type**: Type of instrument (HPLC, GC, Spectrophotometer, etc.)
- **Instrument Model**: Model and manufacturer
- **Communication Protocol**: RS232, USB, Ethernet, TCP/IP, etc.
- **Data Format**: Instrument-specific data format
- **Connection Settings**: Connection parameters (port, baud rate, IP address, etc.)
- **Data Mapping**: Map instrument output to test parameters
- **Calibration Linkage**: Link instrument calibration to data validity

**FR-TM-015B**: System shall support real-time data capture:
- **Live Data Streaming**: Real-time data capture from instruments
- **Data Validation on Capture**: Validate data as it's captured
- **Automatic Result Entry**: Auto-populate results from instrument data
- **Instrument Status Monitoring**: Monitor instrument status (online/offline, error states)
- **Data Quality Checks**: Perform quality checks on captured data

**FR-TM-015C**: System shall support instrument-specific features:
- **Instrument Drivers**: Support for various instrument drivers
- **Data Parsing**: Parse instrument-specific data formats
- **Multi-parameter Capture**: Capture multiple parameters from single instrument run
- **Batch Data Import**: Import batch data from instruments
- **Data Transformation**: Transform instrument data to standard format
- **Error Handling**: Handle instrument communication errors gracefully

**FR-TM-015D**: System shall validate instrument data:
- **Data Format Validation**: Validate data format matches expected format
- **Range Validation**: Validate data within acceptable ranges
- **Completeness Check**: Ensure all required data is captured
- **Calibration Status Check**: Verify instrument is calibrated before accepting data
- **Data Integrity Check**: Verify data integrity and consistency

#### 2.3.5 Result Calculation
**FR-TM-016**: System shall support calculated results:
- Formula-based calculations (via Dynamic Rules Engine)
- Multiple parameter calculations (via Dynamic Rules Engine)
- Average, sum, difference calculations
- Custom formula support (via Dynamic Rules Engine)
- Conditional calculations (via Dynamic Rules Engine)
- Derived parameter calculations (via Dynamic Rules Engine)

### 2.4 Result Validation

#### 2.4.1 Specification Validation
**FR-TM-017**: System shall validate results against specifications (via Dynamic Rules Engine):
- Execute validation rules from Dynamic Rules Engine
- Check minimum value (via rules)
- Check maximum value (via rules)
- Check range (via rules)
- Auto-determine Pass/Fail (via rules)
- Flag OOS (Out of Specification) results (via rules)
- Method-specific validation rules
- Category-specific validation rules

#### 2.4.2 OOS Handling
**FR-TM-018**: System shall handle OOS results (via Dynamic Rules Engine):
- Auto-flag OOS results (via business logic rules)
- Require mandatory remarks for OOS (via validation rules)
- Initiate OOS investigation workflow (via workflow rules)
- Link to CAPA (if applicable) (via business logic rules)
- Prevent approval without OOS resolution (via workflow rules)
- Method-specific OOS handling rules

#### 2.4.3 Quality Control Validation
**FR-TM-019**: System shall validate against QC samples:
- Compare with control sample results
- Check control chart limits
- Flag QC failures
- Require investigation for QC failures

### 2.5 Result Approval

#### 2.5.1 Approval Workflow
**FR-TM-020**: System shall support multi-level approval:
- **Level 1**: Technician submits for review
- **Level 2**: Reviewer reviews and approves/rejects
- **Level 3**: Approver gives final approval (if required)

**FR-TM-021**: System shall maintain approval history:
- Who approved/rejected
- When approved/rejected
- Comments/remarks
- Approval level

#### 2.5.2 Review Process
**FR-TM-022**: System shall allow reviewers to:
- View test details
- View entered results
- View test method
- View equipment calibration status
- Approve results
- Reject results with comments
- Request retest
- Request additional information

#### 2.5.3 Approval Rules
**FR-TM-023**: System shall enforce approval rules (via Dynamic Rules Engine):
- OOS results require special approval (via workflow rules)
- QC failures require investigation (via workflow rules)
- Results cannot be modified after final approval
- Only authorized users can approve
- Approval cannot be done by same person who entered results
- Method-specific approval routing (via workflow rules)
- Conditional approval requirements (via workflow rules)

### 2.6 Retest Management

#### 2.6.1 Retest Request
**FR-TM-024**: System shall support retest functionality:
- Request retest with reason
- Link to original test
- Create new test assignment
- Track retest history
- Compare original and retest results

#### 2.6.2 Retest Scenarios
**FR-TM-025**: System shall handle retest scenarios:
- OOS result retest
- Customer requested retest
- Quality issue retest
- Equipment failure retest

### 2.7 Measurement Uncertainty

#### 2.7.1 Uncertainty Calculation
**FR-TM-026**: System shall calculate measurement uncertainty:
- Type A uncertainty (statistical)
- Type B uncertainty (other sources)
- Combined uncertainty
- Expanded uncertainty (coverage factor)
- Display uncertainty with result

#### 2.7.2 Uncertainty Sources
**FR-TM-027**: System shall track uncertainty sources:
- Equipment uncertainty
- Method uncertainty
- Operator uncertainty
- Environmental uncertainty
- Sample preparation uncertainty

---

## 3. User Stories

### US-TM-001: Test Master Creation
**As a** Lab Manager  
**I want to** create a new test in the system  
**So that** it can be assigned to samples

**Acceptance Criteria:**
- All mandatory fields are filled
- Test code is unique
- HSN code is entered
- Test method document is uploaded
- Test is linked to NABL scope (if applicable)

### US-TM-002: Test Assignment
**As a** Lab Manager  
**I want to** assign tests to samples  
**So that** testing can begin

**Acceptance Criteria:**
- Tests are assigned successfully
- Equipment availability is checked
- Sample status is updated
- Technician is notified

### US-TM-003: Result Entry
**As a** Technician  
**I want to** enter test results  
**So that** results can be reviewed and approved

**Acceptance Criteria:**
- Results are entered correctly
- Specifications are validated
- OOS results are flagged
- Results are submitted for review

### US-TM-004: Result Approval
**As a** Reviewer  
**I want to** review and approve test results  
**So that** reports can be generated

**Acceptance Criteria:**
- Results are reviewed
- OOS results are investigated
- Results are approved or rejected
- Approval history is maintained

---

## 4. Data Model

### 4.1 Test Master Table
```sql
CREATE TABLE tests (
    test_id BIGSERIAL PRIMARY KEY,
    test_code VARCHAR(50) UNIQUE NOT NULL,
    test_name VARCHAR(200) NOT NULL,
    test_name_hindi VARCHAR(200),
    test_category_id BIGINT REFERENCES test_categories(category_id),
    test_group_id BIGINT REFERENCES test_groups(group_id),
    description TEXT,
    test_method VARCHAR(200),
    standard_reference VARCHAR(200),
    method_document_path VARCHAR(500),
    sop_reference VARCHAR(100),
    default_rate DECIMAL(10,2),
    hsn_code VARCHAR(10) NOT NULL,
    tax_rate DECIMAL(5,2),
    estimated_tat_hours INTEGER,
    nabl_accredited BOOLEAN DEFAULT FALSE,
    nabl_scope_reference VARCHAR(100),
    nabl_accreditation_number VARCHAR(50),
    nabl_valid_from DATE,
    nabl_valid_to DATE,
    uncertainty_required BOOLEAN DEFAULT FALSE,
    default_uncertainty DECIMAL(10,4),
    qc_required BOOLEAN DEFAULT FALSE,
    oos_handling VARCHAR(20),
    status VARCHAR(20) DEFAULT 'Active',
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    modified_date TIMESTAMP,
    created_by BIGINT REFERENCES users(user_id),
    modified_by BIGINT REFERENCES users(user_id),
    is_active BOOLEAN DEFAULT TRUE
);

CREATE INDEX idx_tests_code ON tests(test_code);
CREATE INDEX idx_tests_category ON tests(test_category_id);
CREATE INDEX idx_tests_nabl ON tests(nabl_accredited);
```

### 4.2 Test Parameters Table
```sql
CREATE TABLE test_parameters (
    parameter_id BIGSERIAL PRIMARY KEY,
    test_id BIGINT REFERENCES tests(test_id) ON DELETE CASCADE,
    parameter_name VARCHAR(200) NOT NULL,
    parameter_unit VARCHAR(20),
    data_type VARCHAR(20) NOT NULL,
    decimal_places INTEGER DEFAULT 2,
    specification_type VARCHAR(20),
    min_value DECIMAL(10,4),
    max_value DECIMAL(10,4),
    target_value DECIMAL(10,4),
    tolerance DECIMAL(10,4),
    display_order INTEGER DEFAULT 0,
    is_mandatory BOOLEAN DEFAULT TRUE,
    is_active BOOLEAN DEFAULT TRUE
);

CREATE INDEX idx_test_parameters_test ON test_parameters(test_id);
```

### 4.3 Test Assignment Table
```sql
CREATE TABLE test_assignments (
    assignment_id BIGSERIAL PRIMARY KEY,
    sample_id BIGINT REFERENCES samples(sample_id) ON DELETE CASCADE,
    test_id BIGINT REFERENCES tests(test_id),
    assigned_to BIGINT REFERENCES users(user_id),
    assigned_by BIGINT REFERENCES users(user_id),
    assigned_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    priority VARCHAR(20) DEFAULT 'Normal',
    expected_completion_date TIMESTAMP,
    actual_start_date TIMESTAMP,
    actual_completion_date TIMESTAMP,
    status VARCHAR(20) DEFAULT 'Pending',
    special_instructions TEXT,
    equipment_id BIGINT REFERENCES equipment(equipment_id),
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    modified_date TIMESTAMP
);

CREATE INDEX idx_test_assignments_sample ON test_assignments(sample_id);
CREATE INDEX idx_test_assignments_test ON test_assignments(test_id);
CREATE INDEX idx_test_assignments_status ON test_assignments(status);
CREATE INDEX idx_test_assignments_assigned_to ON test_assignments(assigned_to);
```

### 4.4 Test Results Table
```sql
CREATE TABLE test_results (
    result_id BIGSERIAL PRIMARY KEY,
    assignment_id BIGINT REFERENCES test_assignments(assignment_id) ON DELETE CASCADE,
    parameter_id BIGINT REFERENCES test_parameters(parameter_id),
    parameter_name VARCHAR(200),
    observed_value TEXT NOT NULL,
    numeric_value DECIMAL(15,6),
    unit VARCHAR(20),
    uncertainty DECIMAL(10,6),
    specification_min DECIMAL(10,4),
    specification_max DECIMAL(10,4),
    pass_fail_status VARCHAR(20),
    is_oos BOOLEAN DEFAULT FALSE,
    remarks TEXT,
    test_date TIMESTAMP,
    entered_by BIGINT REFERENCES users(user_id),
    entered_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    reviewed_by BIGINT REFERENCES users(user_id),
    reviewed_date TIMESTAMP,
    approved_by BIGINT REFERENCES users(user_id),
    approved_date TIMESTAMP,
    approval_level INTEGER,
    approval_status VARCHAR(20) DEFAULT 'Pending',
    rejection_reason TEXT,
    equipment_used BIGINT REFERENCES equipment(equipment_id),
    retest_of_result_id BIGINT REFERENCES test_results(result_id),
    is_active BOOLEAN DEFAULT TRUE
);

CREATE INDEX idx_test_results_assignment ON test_results(assignment_id);
CREATE INDEX idx_test_results_status ON test_results(approval_status);
CREATE INDEX idx_test_results_oos ON test_results(is_oos);
```

### 4.5 Test Equipment Mapping
```sql
CREATE TABLE test_equipment_mapping (
    mapping_id BIGSERIAL PRIMARY KEY,
    test_id BIGINT REFERENCES tests(test_id) ON DELETE CASCADE,
    equipment_id BIGINT REFERENCES equipment(equipment_id) ON DELETE CASCADE,
    is_mandatory BOOLEAN DEFAULT FALSE,
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE UNIQUE INDEX idx_test_equipment_unique ON test_equipment_mapping(test_id, equipment_id);
```

### 4.6 Supporting Tables

#### Test Categories
```sql
CREATE TABLE test_categories (
    category_id BIGSERIAL PRIMARY KEY,
    category_code VARCHAR(20) UNIQUE NOT NULL,
    category_name VARCHAR(100) NOT NULL,
    description TEXT,
    is_active BOOLEAN DEFAULT TRUE
);
```

#### Test Groups
```sql
CREATE TABLE test_groups (
    group_id BIGSERIAL PRIMARY KEY,
    group_code VARCHAR(20) UNIQUE NOT NULL,
    group_name VARCHAR(100) NOT NULL,
    description TEXT,
    is_active BOOLEAN DEFAULT TRUE
);
```

#### Test Packages
```sql
CREATE TABLE test_packages (
    package_id BIGSERIAL PRIMARY KEY,
    package_code VARCHAR(20) UNIQUE NOT NULL,
    package_name VARCHAR(100) NOT NULL,
    description TEXT,
    package_rate DECIMAL(10,2),
    is_active BOOLEAN DEFAULT TRUE
);

CREATE TABLE test_package_items (
    item_id BIGSERIAL PRIMARY KEY,
    package_id BIGINT REFERENCES test_packages(package_id) ON DELETE CASCADE,
    test_id BIGINT REFERENCES tests(test_id) ON DELETE CASCADE,
    display_order INTEGER
);
```

---

## 5. User Interface Requirements

### 5.1 Test Master Screen

**Tabs:**
1. **Basic Information**: Test code, name, category, description
2. **Method & Standards**: Test method, standards, documents
3. **Pricing**: Rates, HSN code, tax
4. **Parameters**: Test parameters definition
5. **Equipment**: Required equipment
6. **NABL**: Accreditation details
7. **Settings**: Uncertainty, QC, OOS handling

**Actions:**
- Save: Save test master
- Save & New: Save and create new
- Cancel: Discard changes
- Activate/Deactivate: Change status
- Copy: Duplicate test

### 5.2 Test Assignment Screen

**Layout:**
- Sample selection (search/select)
- Test selection (multi-select with search)
- Assignment details (technician, priority, date)
- Bulk assignment option

**Actions:**
- Assign: Create assignments
- Bulk Assign: Assign to multiple samples
- Cancel: Close dialog

### 5.3 Test Workbench Screen

**Filters:**
- Status (Pending, In Progress, Completed)
- Priority
- Assigned to (self/others)
- Date range

**List View:**
- Sample number
- Test name
- Priority
- Expected completion
- Status
- Actions (Start, Enter Results, View)

**Actions:**
- Start Test: Begin test execution
- Enter Results: Open result entry form
- View Details: View test assignment details
- Hold: Put test on hold
- Cancel: Cancel test

### 5.4 Result Entry Screen

**Layout:**
- Test information (read-only)
- Sample information (read-only)
- Parameter list with result fields
- Equipment selection
- Remarks section
- Uncertainty section (if applicable)

**Actions:**
- Save Draft: Save without submission
- Submit for Review: Submit results
- Cancel: Discard changes

### 5.5 Result Review Screen

**Layout:**
- Test and sample information
- Entered results with specifications
- Pass/Fail indicators
- OOS flags
- Approval actions

**Actions:**
- Approve: Approve results
- Reject: Reject with reason
- Request Retest: Request retest
- Request Info: Request additional information
- View History: View approval history

---

## 6. Business Rules

### BR-TM-001: Test Code Format
- Format: TST-XXX or custom format
- Must be unique
- Auto-generated or manual

### BR-TM-002: Test Assignment Rules
- Sample must be in "Received" or "In Progress" status
- Test must be active
- Required equipment must be calibrated
- Cannot assign duplicate test to same sample

### BR-TM-003: Result Entry Rules
- Only assigned technician can enter results (unless override)
- Results cannot be modified after approval
- OOS results require mandatory remarks (enforced via Dynamic Rules Engine)
- All mandatory parameters must have values
- Validation rules from Dynamic Rules Engine must pass before submission
- Calculation rules from Dynamic Rules Engine execute automatically

### BR-TM-004: Approval Rules
- Reviewer cannot approve own entered results
- OOS results require special approval (enforced via Dynamic Rules Engine workflow rules)
- Final approval locks results
- Approval workflow: Technician → Reviewer → Approver (configurable via Dynamic Rules Engine workflow rules)
- Workflow routing determined by Dynamic Rules Engine based on test type, result values, and other conditions

### BR-TM-005: Retest Rules
- Retest creates new assignment
- Original result is preserved
- Retest reason is mandatory
- Retest can be linked to original

---

## 7. Workflows

### 7.1 Test Assignment Workflow
```
1. User selects sample(s)
2. User selects test(s)
3. System validates:
   - Sample status
   - Test availability
   - Equipment availability
4. User selects technician (or auto-assign)
5. User sets priority and expected date
6. System creates assignment(s)
7. System updates sample status
8. System notifies technician
9. System creates audit log
```

### 7.2 Result Entry Workflow
```
1. Technician opens test workbench
2. Technician selects test assignment
3. Technician clicks "Enter Results"
4. System displays result entry form
5. Technician enters parameter values
6. System executes Dynamic Rules Engine:
   - Get applicable rules for test (test-level, category-level, global)
   - Execute validation rules
   - Execute calculation rules (if applicable)
   - Execute business logic rules
7. System validates:
   - Data types
   - Specification limits (via validation rules)
   - Required fields
   - Custom validation rules
8. System checks for OOS (via business logic rules)
9. If OOS: System flags and requires remarks (via validation rules)
10. System executes calculation rules for derived parameters
11. Technician saves/submits results
12. System updates test status
13. System executes workflow rules for approval routing
14. System notifies reviewer
15. System creates audit log
```

### 7.3 Result Approval Workflow
```
1. Reviewer opens review queue
2. Reviewer selects test result
3. System executes Dynamic Rules Engine workflow rules:
   - Check approval routing rules
   - Determine required approval levels
   - Check conditional approval requirements
4. Reviewer reviews:
   - Test method
   - Equipment calibration
   - Results
   - Specifications
   - OOS status
   - Rule execution results
5. If OOS: Reviewer investigates (triggered by business logic rules)
6. Reviewer approves or rejects
7. System executes Dynamic Rules Engine:
   - Execute post-approval workflow rules
   - Execute status change rules
   - Execute notification rules
8. If approved: System updates status (via workflow rules)
9. If rejected: System notifies technician (via workflow rules)
10. System creates approval history
11. If final approval: System locks results
12. System creates audit log
```

---

## 8. Integration Points

### 8.1 Dynamic Rules Engine Module
- Execute validation rules on result entry
- Execute calculation rules for derived parameters
- Execute workflow rules for approval routing
- Execute business logic rules for OOS handling
- Get rule assignments for tests (test-level, category-level, global)
- Update results based on rule actions
- Validate results against dynamic rule conditions
- Calculate derived values using rule-based formulas
- Route approvals based on workflow rules
- Flag OOS based on business logic rules

### 8.2 Sample Management Module
- Get sample details
- Update sample status
- Validate sample for test assignment

### 8.3 Equipment Management Module
- Check equipment availability
- Check equipment calibration status
- Link equipment to test results

### 8.4 Billing Module
- Get test rates
- Get HSN codes
- Calculate test charges

### 8.5 Report Generation Module
- Generate test reports
- Include test results in COA
- Display NABL accreditation

### 8.6 Quality Control Module
- Link QC samples
- Validate against QC results
- Flag QC failures

---

## 9. Reports

### 9.1 Test Master Report
**Purpose**: List all tests  
**Filters**: Category, Status, NABL Accredited  
**Columns**: Test Code, Test Name, Category, HSN Code, Rate, NABL Status  
**Export**: Excel, PDF

### 9.2 Test Assignment Report
**Purpose**: Track test assignments  
**Filters**: Date range, Status, Technician, Test  
**Columns**: Sample, Test, Assigned To, Assigned Date, Status, Completion Date  
**Export**: Excel, PDF

### 9.3 Test Completion Report
**Purpose**: Test completion statistics  
**Filters**: Date range, Test, Technician  
**Columns**: Test, Assigned, Completed, Pending, Completion %  
**Export**: Excel, PDF

### 9.4 OOS Report
**Purpose**: Out of specification results  
**Filters**: Date range, Test, Sample  
**Columns**: Sample, Test, Parameter, Result, Specification, Status  
**Export**: Excel, PDF

### 9.5 Test Performance Report
**Purpose**: Test turnaround time analysis  
**Filters**: Date range, Test  
**Columns**: Test, Average TAT, Min TAT, Max TAT, On-time %  
**Export**: Excel, PDF

---

## 10. Error Handling

### 10.1 Validation Errors
- Field-level error messages
- Highlight invalid fields
- Prevent submission until resolved

### 10.2 Business Rule Violations
- Clear error messages
- Suggest corrective actions
- Log violations for audit

---

## 11. Security Requirements

### 11.1 Access Control
- Only assigned technician can enter results (configurable)
- Only reviewers can approve results
- Test master changes require authorization
- Audit trail for all actions

### 11.2 Data Integrity
- Results cannot be modified after approval
- Approval history cannot be deleted
- Test assignments cannot be deleted (only cancelled)

---

## 12. Performance Requirements

### 12.1 Response Time
- Test assignment: < 2 seconds
- Result entry: < 1 second per parameter
- Result approval: < 2 seconds
- Test list load: < 3 seconds (1000 records)

### 12.2 Scalability
- Support 10,000+ test assignments
- Support 1000+ results per day
- Efficient queries with proper indexing

---

**End of Document**

