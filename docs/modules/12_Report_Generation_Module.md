# Report Generation Module
## Detailed Requirements Document

**Version:** 1.0  
**Module:** Report Generation  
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
The Report Generation Module handles generation of various reports including test reports (COA), invoices, operational reports, financial reports, and compliance reports. It supports multi-language, multi-currency, and NABL certificate display.

### 1.2 Scope
This module covers:
- Test report (COA) generation
- Invoice generation
- Operational reports
- Financial reports
- Compliance reports
- Custom reports
- Report templates
- PDF generation

### 1.3 Key Features
- Multi-language report generation
- NABL certificate display
- Customizable templates
- PDF and Excel export
- Scheduled reports
- Email delivery

---

## 2. Functional Requirements

### 2.1 Test Report (COA) Generation

#### 2.1.1 Report Content
**FR-RG-001**: System shall generate test reports with:
- **Lab Details**: Name, address, contact, NABL accreditation
- **Sample Details**: Sample number, name, received date
- **Party Details**: Name, address
- **Test Results**: All test results with:
  - Parameter name
  - Observed value
  - Unit
  - Specification limits
  - Pass/Fail status
  - Uncertainty (if applicable)
- **NABL Certificate**: Logo/watermark if test is accredited
- **Authorized Signatory**: Name and signature
- **Report Date**: Date of report generation
- **Report Number**: Unique report number

#### 2.1.2 NABL Certificate Display
**FR-RG-002**: System shall display NABL certificate:
- **For Accredited Tests**: Show NABL logo/watermark
- **Accreditation Number**: Display accreditation number
- **Scope Reference**: Reference to scope of accreditation
- **Disclaimer**: Disclaimer for non-accredited tests
- **Conditional Display**: Only for accredited tests

#### 2.1.3 Report Templates
**FR-RG-003**: System shall support report templates:
- **Default Template**: Standard template
- **Custom Templates**: Party-specific templates
- **Multi-Language Templates**: Language-specific templates
- **Template Customization**: Logo, layout, fields

### 2.2 Invoice Generation

#### 2.2.1 Invoice Content
**FR-RG-004**: System shall generate invoices (see Billing Module):
- Invoice details
- Party details
- Item details
- Tax breakdown
- Payment terms
- Multi-currency support
- Multi-language support

### 2.3 Operational Reports

#### 2.3.1 Sample Status Report
**FR-RG-005**: System shall generate sample status report:
- Sample list with status
- Date range filter
- Status filter
- Party filter
- Export to Excel/PDF

#### 2.3.2 Test Completion Report
**FR-RG-006**: System shall generate test completion report:
- Test assignments
- Completion status
- Turnaround time
- Technician performance
- Export options

#### 2.3.3 Equipment Calibration Report
**FR-RG-007**: System shall generate calibration report:
- Equipment list
- Calibration due dates
- Calibration history
- Compliance status
- Export options

### 2.4 Financial Reports

#### 2.4.1 Revenue Report
**FR-RG-008**: System shall generate revenue report:
- Revenue by period
- Revenue by party
- Revenue by test
- Tax summary
- Multi-currency support

#### 2.4.2 Outstanding Report
**FR-RG-009**: System shall generate outstanding report:
- Party-wise outstanding
- Invoice-wise outstanding
- Aging analysis
- Payment reminders

#### 2.4.3 Payment Report
**FR-RG-010**: System shall generate payment report:
- Payment history
- Payment by mode
- Payment by party
- Collection analysis

### 2.5 Compliance Reports

#### 2.5.1 GST Reports
**FR-RG-011**: System shall generate GST reports:
- Tax summary
- HSN-wise summary
- GSTR-1 export
- Tax compliance

#### 2.5.2 TDS Reports
**FR-RG-012**: System shall generate TDS reports:
- TDS deduction summary
- TDS certificate register
- TDS return data
- TDS compliance

#### 2.5.3 NABL Compliance Report
**FR-RG-013**: System shall generate NABL compliance report:
- Accredited tests
- Scope of accreditation
- Calibration compliance
- Quality metrics

### 2.6 Report Export

#### 2.6.1 Export Formats
**FR-RG-014**: System shall support export formats:
- **PDF**: Printable PDF format
- **Excel**: Excel format for data analysis
- **CSV**: CSV format for data import
- **Print**: Direct printing

#### 2.6.2 Export Options
**FR-RG-015**: System shall provide export options:
- **Date Range**: Select date range
- **Filters**: Apply filters
- **Columns**: Select columns to include
- **Sorting**: Sort data
- **Grouping**: Group data

### 2.7 Scheduled Reports

#### 2.7.1 Report Scheduling
**FR-RG-016**: System shall support scheduled reports:
- **Schedule Type**: Daily, Weekly, Monthly
- **Recipients**: Email recipients
- **Format**: PDF, Excel
- **Filters**: Predefined filters
- **Auto Generation**: Automatic generation

---

## 3. User Stories

### US-RG-001: Test Report Generation
**As a** Lab Manager  
**I want to** generate test report  
**So that** customer receives results

**Acceptance Criteria:**
- Report is generated with all test results
- NABL certificate is displayed (if applicable)
- Report is in party's preferred language
- Report PDF is generated

### US-RG-002: Revenue Report
**As a** Accounts Staff  
**I want to** generate revenue report  
**So that** I can analyze revenue

**Acceptance Criteria:**
- Report shows revenue by period
- Report can be filtered by date range
- Report can be exported to Excel
- Multi-currency support

### US-RG-003: Scheduled Reports
**As a** Manager  
**I want to** schedule daily reports  
**So that** I receive reports automatically

**Acceptance Criteria:**
- Report is scheduled
- Report is generated automatically
- Report is emailed to recipients
- Report format is correct

---

## 4. Data Model

### 4.1 Report Templates Table
```sql
CREATE TABLE report_templates (
    template_id BIGSERIAL PRIMARY KEY,
    template_name VARCHAR(200) NOT NULL,
    template_type VARCHAR(50) NOT NULL,
    template_content TEXT,
    template_file_path VARCHAR(500),
    language_code VARCHAR(10),
    party_id BIGINT REFERENCES parties(party_id),
    is_default BOOLEAN DEFAULT FALSE,
    status VARCHAR(20) DEFAULT 'Active',
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by BIGINT REFERENCES users(user_id)
);

CREATE INDEX idx_report_templates_type ON report_templates(template_type);
```

### 4.2 Scheduled Reports Table
```sql
CREATE TABLE scheduled_reports (
    schedule_id BIGSERIAL PRIMARY KEY,
    report_type VARCHAR(50) NOT NULL,
    schedule_type VARCHAR(20) NOT NULL,
    schedule_time TIME,
    schedule_day INTEGER,
    recipients TEXT,
    report_format VARCHAR(10),
    filters JSON,
    status VARCHAR(20) DEFAULT 'Active',
    last_run_date TIMESTAMP,
    next_run_date TIMESTAMP,
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by BIGINT REFERENCES users(user_id)
);

CREATE INDEX idx_scheduled_reports_next_run ON scheduled_reports(next_run_date);
```

### 4.3 Report Generation Log Table
```sql
CREATE TABLE report_generation_log (
    log_id BIGSERIAL PRIMARY KEY,
    report_type VARCHAR(50),
    report_id BIGINT,
    generated_by BIGINT REFERENCES users(user_id),
    generation_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    file_path VARCHAR(500),
    file_size BIGINT,
    status VARCHAR(20),
    error_message TEXT
);

CREATE INDEX idx_report_log_date ON report_generation_log(generation_date);
```

---

## 5. User Interface Requirements

### 5.1 Report Generation Screen

**Layout:**
- Report type selection
- Filters section
- Preview section
- Export options

**Actions:**
- Generate: Generate report
- Preview: Preview report
- Export: Export report
- Print: Print report
- Email: Email report
- Schedule: Schedule report

### 5.2 Report Template Management

**Layout:**
- Template list
- Template editor
- Preview

**Actions:**
- New Template: Create new template
- Edit: Edit template
- Copy: Copy template
- Delete: Delete template
- Set Default: Set as default

---

## 6. Business Rules

### BR-RG-001: Report Generation
- Test reports require all tests to be approved
- Reports cannot be modified after generation
- Report number is unique and sequential

### BR-RG-002: NABL Certificate
- Certificate displayed only for accredited tests
- Certificate must be valid
- Disclaimer shown for non-accredited tests

### BR-RG-003: Report Access
- Users can generate reports based on permissions
- Scheduled reports sent to authorized recipients
- Report history maintained

---

## 7. Workflows

### 7.1 Test Report Generation Workflow
```
1. User selects sample
2. System validates all tests are approved
3. System gets party language preference
4. System gets report template
5. System fetches test results
6. System checks NABL accreditation
7. System generates report content
8. System generates PDF
9. System creates report record
10. System displays/downloads report
```

---

## 8. Integration Points

### 8.1 All Modules
- Get data for reports
- Generate module-specific reports

### 8.2 Multi-Language Module
- Get translations
- Generate in selected language

### 8.3 Multi-Currency Module
- Convert amounts
- Display in selected currency

### 8.4 NABL Module
- Get accreditation details
- Display certificate

### 8.5 Email Module
- Send reports via email
- Scheduled report delivery

---

## 9. Reports

### 9.1 Report Usage Report
**Purpose**: Report generation statistics  
**Filters**: Date range, Report Type, User  
**Columns**: Report Type, Count, Generated By, Date  
**Export**: Excel, PDF

---

## 10. Error Handling

### 10.1 Generation Errors
- Template not found
- Data missing
- PDF generation failure
- Error logging

---

## 11. Security Requirements

### 11.1 Access Control
- Report access based on permissions
- Sensitive data protection
- Audit trail for report generation

---

## 12. Performance Requirements

### 12.1 Response Time
- Report generation: < 10 seconds
- PDF generation: < 5 seconds
- Excel export: < 5 seconds

---

**End of Document**

