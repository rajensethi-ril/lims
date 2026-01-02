# Pricing & Discount Management Module
## Detailed Requirements Document

**Version:** 1.0  
**Module:** Pricing & Discount Management  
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
The Pricing & Discount Management Module manages test rates, party-wise pricing, and discount rules. It ensures accurate pricing application during billing and supports flexible pricing strategies for different customers.

### 1.2 Scope
This module covers:
- Standard rate card management
- Party-wise rate card management
- Discount rule configuration
- Discount application logic
- Rate history and versioning
- Rate approval workflow
- Package pricing

### 1.3 Key Features
- Standard and custom rate cards
- Multiple rate cards per party
- Flexible discount rules
- Automatic discount application
- Rate approval workflow
- Rate history tracking
- Package/test group pricing

---

## 2. Functional Requirements

### 2.1 Standard Rate Card

#### 2.1.1 Rate Master
**FR-PR-001**: System shall maintain standard rate card:
- **Rate ID**: Auto-generated unique identifier
- **Test**: Link to test master (mandatory)
- **Standard Rate**: Base rate for the test (mandatory)
- **Currency**: Currency code (default: INR)
- **Effective From**: Date from which rate is effective
- **Effective To**: Date until which rate is effective (optional, NULL for current)
- **Status**: Active, Inactive
- **Created By**: User who created
- **Created Date**: Creation timestamp
- **Approved By**: User who approved (if approval required)
- **Approved Date**: Approval timestamp

#### 2.1.2 Rate Versioning
**FR-PR-002**: System shall support rate versioning:
- Maintain rate history
- Track rate changes over time
- Compare rates across versions
- Rollback to previous rate (if needed)

### 2.2 Party-wise Rate Card

#### 2.2.1 Custom Rate Configuration
**FR-PR-003**: System shall support party-wise rate cards:
- **Rate Card ID**: Auto-generated unique identifier
- **Party**: Link to party master (mandatory)
- **Rate Card Name**: Name for the rate card (e.g., "Contract Rate 2024")
- **Test**: Link to test master
- **Custom Rate**: Party-specific rate
- **Effective From**: Date from which rate is effective
- **Effective To**: Date until which rate is effective
- **Priority**: Priority if multiple rate cards exist
- **Status**: Active, Inactive

#### 2.2.2 Multiple Rate Cards
**FR-PR-004**: System shall support multiple rate cards per party:
- Different rate cards for different test categories
- Different rate cards for different periods
- Priority-based selection when multiple cards exist
- Category-based rate cards (e.g., Food Testing, Chemical Testing)

#### 2.2.3 Rate Card Categories
**FR-PR-005**: System shall support rate card categories:
- **Test Category Based**: Different rates for different test categories
- **Test Group Based**: Different rates for test groups
- **Volume Based**: Different rates based on volume
- **Contract Based**: Contract-specific rates

### 2.3 Discount Management

#### 2.3.1 Discount Types
**FR-PR-006**: System shall support multiple discount types:

**Percentage Discount:**
- Discount percentage (e.g., 10%)
- Applied to subtotal or specific items
- Maximum discount amount (optional)

**Fixed Amount Discount:**
- Fixed discount amount
- Applied to subtotal or specific items

**Volume-based Discount:**
- Discount based on quantity/volume
- Tiered discounts (e.g., 5% for 10-50 tests, 10% for 50+ tests)
- Slab-based discounts

**Package Discount:**
- Discount for test packages
- Discount for test groups
- Bundle pricing

**Contract Discount:**
- Annual contract discount
- Commitment-based discount
- Minimum volume discount

#### 2.3.2 Discount Configuration
**FR-PR-007**: System shall configure discounts with:

**Basic Information:**
- **Discount ID**: Auto-generated unique identifier
- **Discount Name**: Name/description
- **Discount Type**: Percentage, Fixed, Volume, Package, Contract
- **Discount Value**: Discount amount or percentage
- **Applicable To**: Party, Test, Test Category, Invoice, Global

**Applicability:**
- **Party**: Specific party or all parties
- **Test**: Specific test or all tests
- **Test Category**: Specific category
- **Minimum Amount**: Minimum invoice amount for discount
- **Minimum Quantity**: Minimum test quantity for discount

**Validity:**
- **Effective From**: Start date
- **Effective To**: End date
- **Status**: Active, Inactive

**Approval:**
- **Approval Required**: Yes/No
- **Approved By**: User who approved
- **Approved Date**: Approval date

#### 2.3.3 Discount Rules
**FR-PR-008**: System shall support discount rules:
- **Priority**: Discount priority when multiple discounts apply
- **Cumulative**: Whether discounts can be combined
- **Maximum Discount**: Maximum discount percentage/amount
- **Exclusions**: Tests/categories excluded from discount

### 2.4 Discount Application

#### 2.4.1 Automatic Application
**FR-PR-009**: System shall automatically apply discounts:
- Based on party configuration
- Based on discount rules
- Based on invoice amount/quantity
- Apply best applicable discount

#### 2.4.2 Manual Application
**FR-PR-010**: System shall allow manual discount application:
- Override automatic discount
- Apply additional discount (with approval)
- Apply discount to specific items
- Remove discount

#### 2.4.3 Discount Calculation
**FR-PR-011**: System shall calculate discounts:
- Calculate discount amount
- Apply discount to subtotal
- Calculate net amount after discount
- Show discount breakdown in invoice

### 2.5 Rate Approval Workflow

#### 2.5.1 Approval Process
**FR-PR-012**: System shall support rate approval workflow:
- **Draft**: Rate created but not approved
- **Pending Approval**: Submitted for approval
- **Approved**: Rate approved and active
- **Rejected**: Rate rejected with reason

#### 2.5.2 Approval Rules
**FR-PR-013**: System shall enforce approval rules:
- Rate changes require approval (if configured)
- Discounts above threshold require approval
- Only authorized users can approve
- Approval history maintained

### 2.6 Package Pricing

#### 2.6.1 Test Packages
**FR-PR-014**: System shall support test packages:
- **Package ID**: Auto-generated unique identifier
- **Package Code**: Unique code
- **Package Name**: Name of package
- **Tests**: Tests included in package
- **Package Rate**: Total package rate
- **Discount**: Discount on package (if applicable)
- **Validity**: Package validity period

#### 2.6.2 Package Benefits
**FR-PR-015**: System shall calculate package benefits:
- Individual test rates vs package rate
- Savings amount
- Savings percentage
- Display in invoice

---

## 3. User Stories

### US-PR-001: Standard Rate Setup
**As a** Lab Manager  
**I want to** set standard rates for tests  
**So that** they can be used as default rates

**Acceptance Criteria:**
- Standard rates are set for all tests
- Rates have effective dates
- Rates are approved
- Rates are active

### US-PR-002: Party-wise Rate Setup
**As a** Billing Staff  
**I want to** set custom rates for a specific party  
**So that** party gets preferential pricing

**Acceptance Criteria:**
- Custom rate card is created
- Rates are set for required tests
- Rate card is linked to party
- Rates are effective from specified date

### US-PR-003: Discount Configuration
**As a** Lab Manager  
**I want to** configure discount rules  
**So that** discounts are applied automatically

**Acceptance Criteria:**
- Discount type is selected
- Discount value is set
- Applicability rules are defined
- Discount is approved and active

### US-PR-004: Rate Application
**As a** System  
**I want to** apply correct rate and discount  
**So that** invoices are generated with accurate pricing

**Acceptance Criteria:**
- Party-wise rate is checked first
- If not found, standard rate is used
- Applicable discounts are applied
- Final amount is calculated correctly

---

## 4. Data Model

### 4.1 Standard Rate Card Table
```sql
CREATE TABLE standard_rates (
    rate_id BIGSERIAL PRIMARY KEY,
    test_id BIGINT REFERENCES tests(test_id) ON DELETE CASCADE,
    rate DECIMAL(10,2) NOT NULL,
    currency_code VARCHAR(10) DEFAULT 'INR',
    effective_from DATE NOT NULL,
    effective_to DATE,
    status VARCHAR(20) DEFAULT 'Active',
    approval_required BOOLEAN DEFAULT FALSE,
    approval_status VARCHAR(20) DEFAULT 'Approved',
    approved_by BIGINT REFERENCES users(user_id),
    approved_date TIMESTAMP,
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by BIGINT REFERENCES users(user_id),
    modified_date TIMESTAMP,
    modified_by BIGINT REFERENCES users(user_id),
    is_active BOOLEAN DEFAULT TRUE
);

CREATE INDEX idx_standard_rates_test ON standard_rates(test_id);
CREATE INDEX idx_standard_rates_effective ON standard_rates(effective_from, effective_to);
CREATE INDEX idx_standard_rates_status ON standard_rates(status);
```

### 4.2 Party Rate Card Table
```sql
CREATE TABLE party_rate_cards (
    ratecard_id BIGSERIAL PRIMARY KEY,
    party_id BIGINT REFERENCES parties(party_id) ON DELETE CASCADE,
    ratecard_name VARCHAR(200),
    test_id BIGINT REFERENCES tests(test_id) ON DELETE CASCADE,
    custom_rate DECIMAL(10,2) NOT NULL,
    currency_code VARCHAR(10) DEFAULT 'INR',
    effective_from DATE NOT NULL,
    effective_to DATE,
    priority INTEGER DEFAULT 0,
    test_category_id BIGINT REFERENCES test_categories(category_id),
    test_group_id BIGINT REFERENCES test_groups(group_id),
    status VARCHAR(20) DEFAULT 'Active',
    approval_required BOOLEAN DEFAULT FALSE,
    approval_status VARCHAR(20) DEFAULT 'Approved',
    approved_by BIGINT REFERENCES users(user_id),
    approved_date TIMESTAMP,
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by BIGINT REFERENCES users(user_id),
    modified_date TIMESTAMP,
    modified_by BIGINT REFERENCES users(user_id),
    is_active BOOLEAN DEFAULT TRUE
);

CREATE INDEX idx_party_ratecards_party ON party_rate_cards(party_id);
CREATE INDEX idx_party_ratecards_test ON party_rate_cards(test_id);
CREATE INDEX idx_party_ratecards_effective ON party_rate_cards(effective_from, effective_to);
```

### 4.3 Discount Master Table
```sql
CREATE TABLE discounts (
    discount_id BIGSERIAL PRIMARY KEY,
    discount_code VARCHAR(50) UNIQUE,
    discount_name VARCHAR(200) NOT NULL,
    discount_type VARCHAR(20) NOT NULL,
    discount_value DECIMAL(10,2),
    discount_percentage DECIMAL(5,2),
    applicable_to VARCHAR(20),
    party_id BIGINT REFERENCES parties(party_id),
    test_id BIGINT REFERENCES tests(test_id),
    test_category_id BIGINT REFERENCES test_categories(category_id),
    minimum_amount DECIMAL(12,2),
    minimum_quantity INTEGER,
    maximum_discount_amount DECIMAL(10,2),
    maximum_discount_percentage DECIMAL(5,2),
    priority INTEGER DEFAULT 0,
    is_cumulative BOOLEAN DEFAULT FALSE,
    effective_from DATE NOT NULL,
    effective_to DATE,
    status VARCHAR(20) DEFAULT 'Active',
    approval_required BOOLEAN DEFAULT FALSE,
    approval_status VARCHAR(20) DEFAULT 'Approved',
    approved_by BIGINT REFERENCES users(user_id),
    approved_date TIMESTAMP,
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by BIGINT REFERENCES users(user_id),
    modified_date TIMESTAMP,
    modified_by BIGINT REFERENCES users(user_id),
    is_active BOOLEAN DEFAULT TRUE
);

CREATE INDEX idx_discounts_party ON discounts(party_id);
CREATE INDEX idx_discounts_test ON discounts(test_id);
CREATE INDEX idx_discounts_effective ON discounts(effective_from, effective_to);
CREATE INDEX idx_discounts_status ON discounts(status);
```

### 4.4 Discount Rules Table
```sql
CREATE TABLE discount_rules (
    rule_id BIGSERIAL PRIMARY KEY,
    discount_id BIGINT REFERENCES discounts(discount_id) ON DELETE CASCADE,
    rule_type VARCHAR(50),
    rule_condition TEXT,
    rule_value TEXT,
    display_order INTEGER DEFAULT 0,
    is_active BOOLEAN DEFAULT TRUE
);

CREATE INDEX idx_discount_rules_discount ON discount_rules(discount_id);
```

### 4.5 Rate History Table
```sql
CREATE TABLE rate_history (
    history_id BIGSERIAL PRIMARY KEY,
    rate_id BIGINT,
    rate_type VARCHAR(20),
    test_id BIGINT REFERENCES tests(test_id),
    party_id BIGINT REFERENCES parties(party_id),
    old_rate DECIMAL(10,2),
    new_rate DECIMAL(10,2),
    effective_from DATE,
    effective_to DATE,
    changed_by BIGINT REFERENCES users(user_id),
    changed_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    reason TEXT
);

CREATE INDEX idx_rate_history_test ON rate_history(test_id);
CREATE INDEX idx_rate_history_party ON rate_history(party_id);
CREATE INDEX idx_rate_history_date ON rate_history(changed_date);
```

### 4.6 Test Packages Table
```sql
CREATE TABLE test_packages (
    package_id BIGSERIAL PRIMARY KEY,
    package_code VARCHAR(50) UNIQUE NOT NULL,
    package_name VARCHAR(200) NOT NULL,
    description TEXT,
    package_rate DECIMAL(10,2) NOT NULL,
    discount_percentage DECIMAL(5,2),
    discount_amount DECIMAL(10,2),
    effective_from DATE,
    effective_to DATE,
    status VARCHAR(20) DEFAULT 'Active',
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by BIGINT REFERENCES users(user_id),
    is_active BOOLEAN DEFAULT TRUE
);

CREATE TABLE test_package_items (
    item_id BIGSERIAL PRIMARY KEY,
    package_id BIGINT REFERENCES test_packages(package_id) ON DELETE CASCADE,
    test_id BIGINT REFERENCES tests(test_id) ON DELETE CASCADE,
    display_order INTEGER DEFAULT 0
);

CREATE INDEX idx_test_packages_code ON test_packages(package_code);
```

---

## 5. User Interface Requirements

### 5.1 Standard Rate Card Screen

**Layout:**
- Test selection (searchable dropdown)
- Rate input
- Currency selection
- Effective dates
- Status
- Approval section

**Actions:**
- Save: Save rate
- Save & New: Save and create new
- Approve: Approve rate (if pending)
- Reject: Reject rate
- View History: View rate history
- Cancel: Discard changes

### 5.2 Party Rate Card Screen

**Layout:**
- Party selection
- Rate card name
- Test selection (multi-select)
- Rate entry (bulk or individual)
- Effective dates
- Priority
- Category/Group filters

**Actions:**
- Save: Save rate card
- Bulk Update: Update multiple rates
- Copy: Copy from another rate card
- Approve: Approve rate card
- View History: View changes
- Cancel: Discard changes

### 5.3 Discount Configuration Screen

**Tabs:**
1. **Basic Information**: Name, type, value
2. **Applicability**: Party, test, category, conditions
3. **Validity**: Effective dates, status
4. **Rules**: Discount rules, priority, cumulative
5. **Approval**: Approval status

**Actions:**
- Save: Save discount
- Test: Test discount calculation
- Approve: Approve discount
- Activate/Deactivate: Change status
- Cancel: Discard changes

### 5.4 Rate Comparison Screen

**Layout:**
- Test selection
- Party selection (optional)
- Display:
  - Standard rate
  - Party rate (if exists)
  - Applied discount
  - Final rate
  - Rate history chart

---

## 6. Business Rules

### BR-PR-001: Rate Priority
1. Party-specific rate (highest priority)
2. Party category-based rate
3. Standard rate (lowest priority)

### BR-PR-002: Discount Application
- Discounts are applied after rate selection
- Multiple discounts can be applied if cumulative
- Maximum discount limit is enforced
- Discounts are applied in priority order

### BR-PR-003: Rate Validity
- Only active rates with valid effective dates are used
- If multiple rates exist, use rate with latest effective_from date
- Expired rates are not used

### BR-PR-004: Discount Validity
- Only active discounts with valid effective dates are applied
- Discounts must meet minimum amount/quantity criteria
- Expired discounts are not applied

### BR-PR-005: Rate Approval
- Rate changes require approval (if configured)
- Only approved rates are used in billing
- Rejected rates cannot be used

---

## 7. Workflows

### 7.1 Rate Setup Workflow
```
1. User selects test
2. User enters rate
3. User sets effective dates
4. System validates:
   - Rate > 0
   - Effective dates are valid
5. If approval required:
   - Status set to "Pending Approval"
   - Submit for approval
6. If approval not required:
   - Status set to "Approved"
7. User saves rate
8. System creates rate history
9. System creates audit log
```

### 7.2 Discount Application Workflow
```
1. System identifies applicable discounts:
   - Check party-specific discounts
   - Check test-specific discounts
   - Check category discounts
   - Check global discounts
2. System filters by:
   - Effective dates
   - Minimum amount/quantity
   - Status (Active)
3. System sorts by priority
4. System applies discounts:
   - If cumulative: Apply all
   - If not cumulative: Apply highest priority
5. System checks maximum discount limit
6. System calculates final amount
```

### 7.3 Rate Selection Workflow
```
1. System receives test and party
2. System checks party-specific rate:
   - Query party_rate_cards
   - Filter by test, party, effective dates
   - Select highest priority rate
3. If party rate found: Use party rate
4. If party rate not found:
   - Query standard_rates
   - Filter by test, effective dates
   - Use standard rate
5. System applies applicable discounts
6. System returns final rate
```

---

## 8. Integration Points

### 8.1 Test Management Module
- Get test list for rate setup
- Get test details for pricing

### 8.2 Party Management Module
- Get party list for rate card setup
- Get party details for discount configuration

### 8.3 Billing Module
- Get rate for test and party
- Apply discounts to invoice
- Calculate final amount

### 8.4 Report Generation Module
- Generate rate reports
- Generate discount reports
- Generate pricing analysis

---

## 9. Reports

### 9.1 Standard Rate Report
**Purpose**: List all standard rates  
**Filters**: Test, Category, Status, Date  
**Columns**: Test, Rate, Currency, Effective From, Status  
**Export**: Excel, PDF

### 9.2 Party Rate Card Report
**Purpose**: Party-wise rate cards  
**Filters**: Party, Test, Status  
**Columns**: Party, Test, Rate, Effective From, Status  
**Export**: Excel, PDF

### 9.3 Discount Report
**Purpose**: Active discounts  
**Filters**: Discount Type, Party, Status  
**Columns**: Discount, Type, Value, Applicable To, Status  
**Export**: Excel, PDF

### 9.4 Rate Comparison Report
**Purpose**: Compare rates across parties  
**Filters**: Test, Party  
**Columns**: Test, Standard Rate, Party Rate, Difference, Discount, Final Rate  
**Export**: Excel, PDF

### 9.5 Rate History Report
**Purpose**: Rate changes over time  
**Filters**: Test, Party, Date range  
**Columns**: Test, Old Rate, New Rate, Changed Date, Changed By  
**Export**: Excel, PDF

---

## 10. Error Handling

### 10.1 Validation Errors
- Rate must be > 0
- Effective dates must be valid
- Discount value must be within limits
- Overlapping rate periods (warning)

### 10.2 Business Rule Violations
- Cannot use unapproved rate
- Cannot exceed maximum discount
- Cannot apply expired discount

---

## 11. Security Requirements

### 11.1 Access Control
- Only authorized users can set rates
- Only authorized users can approve rates
- Only authorized users can configure discounts
- Audit trail for all changes

### 11.2 Data Protection
- Rate history cannot be deleted
- Approved rates cannot be modified (only new version)

---

## 12. Performance Requirements

### 12.1 Response Time
- Rate lookup: < 1 second
- Discount calculation: < 1 second
- Rate card setup: < 2 seconds
- Discount configuration: < 2 seconds

### 12.2 Scalability
- Support 10,000+ rates
- Support 1,000+ discounts
- Efficient rate lookup with indexing

---

**End of Document**

