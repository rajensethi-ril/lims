# Quality Control Module
## Detailed Requirements Document

**Version:** 1.0  
**Module:** Quality Control  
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
The Quality Control Module manages quality control samples, OOS (Out of Specification) handling, CAPA (Corrective and Preventive Actions), and quality metrics. It ensures quality compliance and maintains quality standards.

### 1.2 Scope
This module covers:
- QC sample management
- Control charts
- OOS investigation
- CAPA management
- Quality metrics
- Non-conformance tracking

### 1.3 Key Features
- QC sample tracking
- Control charts
- OOS workflow
- CAPA tracking
- Quality metrics
- Compliance reporting

---

## 2. Functional Requirements

### 2.1 QC Sample Management

#### 2.1.1 QC Sample Types
**FR-QC-001**: System shall support QC sample types:
- **Control Sample**: Known value control sample
- **Blank Sample**: Blank/zero sample
- **Spike Sample**: Spiked sample
- **Duplicate Sample**: Duplicate analysis
- **Reference Material**: Certified reference material

#### 2.1.2 QC Sample Tracking
**FR-QC-002**: System shall track QC samples:
- **QC Sample ID**: Unique identifier
- **QC Sample Type**: Type of QC sample
- **Expected Value**: Expected/known value
- **Observed Value**: Tested value
- **Acceptance Range**: Acceptance criteria
- **Pass/Fail Status**: QC result status
- **Test Date**: Date of testing
- **Tested By**: Technician

#### 2.1.3 QC Frequency
**FR-QC-003**: System shall track QC frequency:
- **QC Frequency**: How often QC is performed
- **QC Schedule**: Scheduled QC tests
- **QC Compliance**: QC compliance tracking

### 2.2 Control Charts

#### 2.2.1 Control Chart Generation
**FR-QC-004**: System shall generate control charts:
- **Parameter**: Parameter being monitored
- **Data Points**: Historical QC results
- **Mean**: Mean value
- **Upper Control Limit (UCL)**: UCL
- **Lower Control Limit (LCL)**: LCL
- **Warning Limits**: Warning limits
- **Trend Analysis**: Trend detection

#### 2.2.2 Control Chart Types
**FR-QC-005**: System shall support chart types:
- **X-Bar Chart**: Mean chart
- **R Chart**: Range chart
- **S Chart**: Standard deviation chart
- **Individual Chart**: Individual values chart

### 2.3 OOS Management

#### 2.3.1 OOS Detection
**FR-QC-006**: System shall detect OOS results:
- **Automatic Detection**: Auto-flag OOS results
- **Specification Check**: Check against specifications
- **OOS Flag**: Mark result as OOS
- **OOS Alert**: Alert relevant users

#### 2.3.2 OOS Investigation
**FR-QC-007**: System shall manage OOS investigation:
- **Investigation ID**: Unique identifier
- **OOS Result**: Link to OOS result
- **Investigation Type**: Phase 1, Phase 2
- **Investigation Steps**: Investigation workflow
- **Root Cause**: Root cause analysis
- **Corrective Action**: Corrective actions taken
- **Investigation Status**: Status tracking
- **Investigation Report**: Investigation report

#### 2.3.3 OOS Workflow
**FR-QC-008**: System shall support OOS workflow:
- **Detection**: OOS detected
- **Initial Review**: Initial review by supervisor
- **Investigation**: Investigation initiated
- **Root Cause Analysis**: Root cause identified
- **Corrective Action**: Corrective action taken
- **Preventive Action**: Preventive action taken
- **Closure**: OOS closed

### 2.4 CAPA Management

#### 2.4.1 CAPA Record
**FR-QC-009**: System shall maintain CAPA records:
- **CAPA ID**: Unique identifier
- **CAPA Type**: Corrective, Preventive
- **Source**: OOS, Audit, Complaint, etc.
- **Description**: CAPA description
- **Root Cause**: Root cause
- **Action Plan**: Action plan
- **Responsible Person**: Assigned to
- **Due Date**: Due date
- **Status**: Open, In Progress, Closed
- **Effectiveness Check**: Effectiveness verification

#### 2.4.2 CAPA Workflow
**FR-QC-010**: System shall support CAPA workflow:
- **Initiation**: CAPA initiated
- **Investigation**: Investigation phase
- **Action Plan**: Action plan developed
- **Implementation**: Actions implemented
- **Verification**: Effectiveness verified
- **Closure**: CAPA closed

### 2.5 Quality Metrics

#### 2.5.1 Metrics Tracking
**FR-QC-011**: System shall track quality metrics:
- **QC Pass Rate**: QC pass percentage
- **OOS Rate**: OOS occurrence rate
- **Retest Rate**: Retest percentage
- **Turnaround Time**: Test turnaround time
- **On-Time Delivery**: On-time delivery percentage
- **Customer Complaints**: Complaint count
- **CAPA Closure Time**: Average CAPA closure time

#### 2.5.2 Metrics Dashboard
**FR-QC-012**: System shall provide metrics dashboard:
- **Key Metrics**: Display key quality metrics
- **Trends**: Show trends over time
- **Charts**: Visual representation
- **Alerts**: Alert on metric thresholds

---

## 3. User Stories

### US-QC-001: QC Sample Entry
**As a** Technician  
**I want to** enter QC sample results  
**So that** quality is monitored

**Acceptance Criteria:**
- QC sample result is entered
- Pass/Fail is determined
- Control chart is updated
- Alert if QC fails

### US-QC-002: OOS Investigation
**As a** Quality Manager  
**I want to** investigate OOS results  
**So that** root cause is identified

**Acceptance Criteria:**
- OOS investigation is initiated
- Investigation steps are documented
- Root cause is identified
- Corrective action is taken

### US-QC-003: CAPA Management
**As a** Quality Manager  
**I want to** track CAPA actions  
**So that** quality issues are resolved

**Acceptance Criteria:**
- CAPA is created
- Action plan is developed
- Actions are implemented
- Effectiveness is verified

---

## 4. Data Model

### 4.1 QC Samples Table
```sql
CREATE TABLE qc_samples (
    qc_sample_id BIGSERIAL PRIMARY KEY,
    qc_type VARCHAR(50) NOT NULL,
    test_id BIGINT REFERENCES tests(test_id),
    expected_value DECIMAL(15,6),
    observed_value DECIMAL(15,6),
    acceptance_min DECIMAL(15,6),
    acceptance_max DECIMAL(15,6),
    pass_fail_status VARCHAR(20),
    test_date DATE,
    tested_by BIGINT REFERENCES users(user_id),
    remarks TEXT,
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_qc_samples_test ON qc_samples(test_id);
CREATE INDEX idx_qc_samples_date ON qc_samples(test_date);
```

### 4.2 OOS Investigations Table
```sql
CREATE TABLE oos_investigations (
    investigation_id BIGSERIAL PRIMARY KEY,
    result_id BIGINT REFERENCES test_results(result_id),
    investigation_type VARCHAR(20),
    investigation_status VARCHAR(20) DEFAULT 'Open',
    root_cause TEXT,
    corrective_action TEXT,
    preventive_action TEXT,
    investigation_report TEXT,
    initiated_by BIGINT REFERENCES users(user_id),
    initiated_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    closed_by BIGINT REFERENCES users(user_id),
    closed_date TIMESTAMP
);

CREATE INDEX idx_oos_investigations_result ON oos_investigations(result_id);
CREATE INDEX idx_oos_investigations_status ON oos_investigations(investigation_status);
```

### 4.3 CAPA Table
```sql
CREATE TABLE capa (
    capa_id BIGSERIAL PRIMARY KEY,
    capa_number VARCHAR(50) UNIQUE NOT NULL,
    capa_type VARCHAR(20) NOT NULL,
    source VARCHAR(50),
    source_reference_id BIGINT,
    description TEXT NOT NULL,
    root_cause TEXT,
    action_plan TEXT,
    responsible_person BIGINT REFERENCES users(user_id),
    due_date DATE,
    status VARCHAR(20) DEFAULT 'Open',
    effectiveness_check TEXT,
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by BIGINT REFERENCES users(user_id),
    closed_date TIMESTAMP,
    closed_by BIGINT REFERENCES users(user_id)
);

CREATE INDEX idx_capa_number ON capa(capa_number);
CREATE INDEX idx_capa_status ON capa(status);
CREATE INDEX idx_capa_due_date ON capa(due_date);
```

---

## 5. User Interface Requirements

### 5.1 QC Sample Entry Screen

**Layout:**
- QC sample type selection
- Test selection
- Expected value
- Observed value
- Acceptance range
- Pass/Fail status
- Remarks

**Actions:**
- Save: Save QC result
- View Chart: View control chart
- Cancel: Discard changes

### 5.2 OOS Investigation Screen

**Layout:**
- OOS result details
- Investigation steps
- Root cause analysis
- Corrective actions
- Preventive actions
- Investigation report

**Actions:**
- Save: Save investigation
- Close: Close investigation
- Create CAPA: Create CAPA from OOS

### 5.3 CAPA Management Screen

**Layout:**
- CAPA list with filters
- CAPA details
- Action plan
- Status tracking
- Effectiveness check

**Actions:**
- New CAPA: Create new CAPA
- Edit: Edit CAPA
- Close: Close CAPA
- View History: View CAPA history

---

## 6. Business Rules

### BR-QC-001: QC Frequency
- QC must be performed as per schedule
- QC failure requires investigation
- QC results tracked in control charts

### BR-QC-002: OOS Handling
- OOS results cannot be approved without investigation
- OOS investigation must be documented
- OOS may lead to CAPA

### BR-QC-003: CAPA
- CAPA must have action plan
- CAPA must have due date
- CAPA effectiveness must be verified
- CAPA cannot be closed without verification

---

## 7. Workflows

### 7.1 OOS Investigation Workflow
```
1. System detects OOS result
2. System flags result as OOS
3. System alerts quality manager
4. Quality manager initiates investigation
5. Investigation steps are documented
6. Root cause is identified
7. Corrective action is taken
8. Preventive action is taken
9. Investigation is closed
10. CAPA may be created
```

---

## 8. Integration Points

### 8.1 Test Management Module
- Get test results
- Flag OOS results
- Link to test results

### 8.2 User Module
- Assign CAPA to users
- Track responsible persons

### 8.3 Report Module
- Generate QC reports
- Generate OOS reports
- Generate CAPA reports

---

## 9. Reports

### 9.1 QC Report
**Purpose**: QC sample results  
**Filters**: Date range, Test, QC Type  
**Columns**: QC Type, Test, Expected, Observed, Status, Date  
**Export**: Excel, PDF

### 9.2 OOS Report
**Purpose**: OOS investigations  
**Filters**: Date range, Status  
**Columns**: OOS Result, Investigation, Root Cause, Status  
**Export**: Excel, PDF

### 9.3 CAPA Report
**Purpose**: CAPA status  
**Filters**: Date range, Status, Type  
**Columns**: CAPA Number, Type, Description, Status, Due Date  
**Export**: Excel, PDF

### 9.4 Quality Metrics Report
**Purpose**: Quality metrics  
**Filters**: Date range  
**Columns**: Metric, Value, Target, Status  
**Export**: Excel, PDF

---

## 10. Error Handling

### 10.1 Validation Errors
- QC result must be within acceptance range
- OOS investigation must be completed
- CAPA must have action plan

---

## 11. Security Requirements

### 11.1 Access Control
- Only authorized users can manage QC
- Only authorized users can close OOS investigations
- Only authorized users can close CAPA

---

## 12. Performance Requirements

### 12.1 Response Time
- QC entry: < 2 seconds
- Control chart generation: < 3 seconds
- OOS investigation: < 2 seconds

---

**End of Document**

