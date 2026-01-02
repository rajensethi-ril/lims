# Dynamic Rules Engine Module
## Detailed Requirements Document

**Version:** 1.0  
**Module:** Dynamic Rules Engine  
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
9. [Rule Examples](#9-rule-examples)
10. [Technical Architecture](#10-technical-architecture)

---

## 1. Overview

### 1.1 Purpose
The Dynamic Rules Engine Module provides a configurable, runtime rules system for testing methods. It allows business users to define, modify, and manage validation rules, calculation rules, workflow rules, and business logic without code changes. This enables flexibility and adaptability for different testing methods and changing requirements.

### 1.2 Scope
This module covers:
- Rule definition and configuration
- Rule execution engine
- Rule versioning and testing
- Rule assignment to tests
- Conditional rule execution
- Rule templates and libraries
- Rule performance monitoring

### 1.3 Key Features
- **No-Code Rule Configuration**: Define rules through UI without programming
- **Rule Types**: Validation, Calculation, Workflow, Business Logic
- **Conditional Logic**: IF-THEN-ELSE, AND/OR conditions
- **Rule Versioning**: Version control for rules
- **Rule Testing**: Test rules before activation
- **Rule Templates**: Reusable rule templates
- **Performance Monitoring**: Track rule execution performance

### 1.4 Why Dynamic Rules?

**Current Limitations:**
- Validation rules are hardcoded (min/max/range)
- Business rules require code changes
- Different test methods need different rules
- Rules cannot be modified at runtime
- No flexibility for custom validation logic

**Benefits of Dynamic Rules:**
- ✅ Configure rules without developer intervention
- ✅ Adapt to different testing methods
- ✅ Change rules as standards evolve
- ✅ Test rules before deployment
- ✅ Version control for rule changes
- ✅ Reuse rules across tests

---

## 2. Functional Requirements

### 2.1 Rule Definition

#### 2.1.1 Rule Types
**FR-RULE-001**: System shall support multiple rule types:

**Validation Rules:**
- **Range Validation**: Min/max value checks
- **Format Validation**: Pattern matching, data format
- **Cross-Parameter Validation**: Validate against other parameters
- **Reference Validation**: Validate against reference values
- **Custom Validation**: User-defined validation logic

**Calculation Rules:**
- **Formula-Based**: Mathematical formulas
- **Conditional Calculation**: IF-THEN calculations
- **Aggregation**: Sum, average, count, etc.
- **Derived Values**: Calculate from other parameters
- **Uncertainty Calculation**: Measurement uncertainty formulas

**Workflow Rules:**
- **Approval Rules**: Who can approve based on conditions
- **Routing Rules**: Route to different reviewers
- **Status Rules**: Auto-change status based on conditions
- **Notification Rules**: Send notifications based on conditions

**Business Logic Rules:**
- **OOS Rules**: Define OOS conditions
- **Retest Rules**: When to require retest
- **QC Rules**: QC sample requirements
- **Compliance Rules**: Compliance checks

#### 2.1.2 Rule Structure
**FR-RULE-002**: System shall define rules with:
- **Rule ID**: Auto-generated unique identifier
- **Rule Name**: Descriptive name
- **Rule Type**: Validation, Calculation, Workflow, Business Logic
- **Rule Category**: Category for organization
- **Description**: Rule description
- **Priority**: Rule execution priority
- **Status**: Draft, Active, Inactive, Deprecated

**Rule Conditions:**
- **Trigger**: When to execute rule (on result entry, on approval, etc.)
- **Conditions**: IF conditions (AND/OR logic)
- **Actions**: THEN actions (validate, calculate, route, etc.)
- **Else Actions**: ELSE actions (if conditions not met)

#### 2.1.3 Rule Conditions
**FR-RULE-003**: System shall support condition types:

**Value Conditions:**
- **Equals**: Value equals X
- **Not Equals**: Value not equals X
- **Greater Than**: Value > X
- **Less Than**: Value < X
- **Between**: Value between X and Y
- **In List**: Value in list [X, Y, Z]
- **Contains**: Text contains substring
- **Matches Pattern**: Regex pattern matching

**Parameter Conditions:**
- **Parameter Exists**: Parameter has value
- **Parameter Is Null**: Parameter is empty
- **Compare Parameters**: Compare two parameters
- **Parameter Count**: Count of parameters

**Context Conditions:**
- **Test Type**: Based on test category
- **Sample Type**: Based on sample type
- **Party Type**: Based on party type
- **Date Range**: Based on date
- **User Role**: Based on user role

**Combined Conditions:**
- **AND Logic**: All conditions must be true
- **OR Logic**: Any condition can be true
- **NOT Logic**: Negate condition
- **Nested Conditions**: Conditions within conditions

#### 2.1.4 Rule Actions
**FR-RULE-004**: System shall support action types:

**Validation Actions:**
- **Pass**: Mark as valid
- **Fail**: Mark as invalid with error message
- **Warning**: Show warning message
- **Require Field**: Make field mandatory
- **Set Value**: Set default/calculated value

**Calculation Actions:**
- **Calculate**: Execute formula
- **Set Result**: Set calculated result
- **Update Parameter**: Update parameter value
- **Derive Value**: Derive from other values

**Workflow Actions:**
- **Route To**: Route to specific user/role
- **Change Status**: Change test/sample status
- **Require Approval**: Require additional approval
- **Skip Step**: Skip workflow step

**Business Actions:**
- **Flag OOS**: Mark as Out of Specification
- **Require Retest**: Trigger retest requirement
- **Require QC**: Require QC sample
- **Send Notification**: Send alert/notification

### 2.2 Rule Assignment

#### 2.2.1 Test-Level Rules
**FR-RULE-005**: System shall assign rules to tests:
- **Test-Specific Rules**: Rules for specific test
- **Rule Priority**: Execution order
- **Rule Activation**: Active/inactive per test
- **Rule Override**: Override default rules

#### 2.2.2 Category-Level Rules
**FR-RULE-006**: System shall assign rules to test categories:
- **Category Rules**: Rules for all tests in category
- **Inheritance**: Tests inherit category rules
- **Override**: Test-specific rules override category rules

#### 2.2.3 Global Rules
**FR-RULE-007**: System shall support global rules:
- **System-Wide Rules**: Apply to all tests
- **Default Rules**: Default validation/calculation rules
- **Override Hierarchy**: Test > Category > Global

### 2.3 Rule Execution

#### 2.3.1 Execution Engine
**FR-RULE-008**: System shall execute rules:
- **Rule Evaluation**: Evaluate conditions
- **Action Execution**: Execute actions if conditions met
- **Error Handling**: Handle rule execution errors
- **Performance**: Efficient rule execution

#### 2.3.2 Execution Context
**FR-RULE-009**: System shall provide execution context:
- **Test Data**: Test information
- **Sample Data**: Sample information
- **Result Data**: Current result values
- **Historical Data**: Previous results
- **User Context**: Current user information
- **System Context**: System date/time, etc.

#### 2.3.3 Execution Order
**FR-RULE-010**: System shall execute rules in order:
- **Priority-Based**: Execute by priority
- **Dependency-Based**: Execute dependent rules first
- **Type-Based**: Validation → Calculation → Workflow → Business Logic
- **Stop on Failure**: Option to stop on validation failure

### 2.4 Rule Versioning

#### 2.4.1 Version Management
**FR-RULE-011**: System shall version rules:
- **Version Number**: Semantic versioning (1.0, 1.1, 2.0)
- **Version History**: Complete version history
- **Version Comparison**: Compare rule versions
- **Rollback**: Rollback to previous version

#### 2.4.2 Change Tracking
**FR-RULE-012**: System shall track changes:
- **Who Changed**: User who modified rule
- **When Changed**: Timestamp of change
- **What Changed**: Diff of changes
- **Why Changed**: Change reason/comment

### 2.5 Rule Testing

#### 2.5.1 Test Mode
**FR-RULE-013**: System shall support rule testing:
- **Test Environment**: Test rules without affecting production
- **Test Data**: Use sample/test data
- **Test Execution**: Execute rule with test data
- **Test Results**: Show rule execution results
- **Validation**: Validate rule logic before activation

#### 2.5.2 Rule Validation
**FR-RULE-014**: System shall validate rules:
- **Syntax Validation**: Validate rule syntax
- **Logic Validation**: Validate rule logic
- **Dependency Check**: Check rule dependencies
- **Performance Check**: Check rule performance
- **Conflict Detection**: Detect conflicting rules

### 2.6 Rule Templates

#### 2.6.1 Template Library
**FR-RULE-015**: System shall provide rule templates:
- **Common Templates**: Common validation/calculation templates
- **Industry Templates**: Industry-specific templates
- **Custom Templates**: User-created templates
- **Template Sharing**: Share templates across users

#### 2.6.2 Template Usage
**FR-RULE-016**: System shall support template usage:
- **Template Selection**: Select from template library
- **Template Customization**: Customize template for specific use
- **Template Import**: Import templates
- **Template Export**: Export templates

---

## 3. User Stories

### US-RULE-001: Create Validation Rule
**As a** Lab Manager  
**I want to** create a validation rule for a test method  
**So that** results are validated according to the method requirements

**Acceptance Criteria:**
- Rule is created through UI
- Conditions are defined
- Actions are configured
- Rule is tested before activation
- Rule is assigned to test

### US-RULE-002: Create Calculation Rule
**As a** Lab Manager  
**I want to** create a calculation rule  
**So that** results are calculated automatically

**Acceptance Criteria:**
- Formula is defined
- Input parameters are selected
- Output parameter is set
- Rule is tested
- Rule executes on result entry

### US-RULE-003: Modify Rule
**As a** Lab Manager  
**I want to** modify an existing rule  
**So that** I can adapt to changing requirements

**Acceptance Criteria:**
- Rule is modified
- New version is created
- Old version is preserved
- Rule is tested
- Rule is activated

---

## 4. Data Model

### 4.1 Rules Master Table
```sql
CREATE TABLE rules (
    rule_id BIGSERIAL PRIMARY KEY,
    rule_code VARCHAR(50) UNIQUE NOT NULL,
    rule_name VARCHAR(200) NOT NULL,
    rule_type VARCHAR(50) NOT NULL,
    rule_category VARCHAR(100),
    description TEXT,
    priority INTEGER DEFAULT 0,
    status VARCHAR(20) DEFAULT 'Draft',
    version VARCHAR(20) DEFAULT '1.0',
    trigger_event VARCHAR(50),
    execution_order INTEGER DEFAULT 0,
    stop_on_failure BOOLEAN DEFAULT FALSE,
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by BIGINT REFERENCES users(user_id),
    modified_date TIMESTAMP,
    modified_by BIGINT REFERENCES users(user_id),
    is_active BOOLEAN DEFAULT TRUE
);

CREATE INDEX idx_rules_code ON rules(rule_code);
CREATE INDEX idx_rules_type ON rules(rule_type);
CREATE INDEX idx_rules_status ON rules(status);
```

### 4.2 Rule Conditions Table
```sql
CREATE TABLE rule_conditions (
    condition_id BIGSERIAL PRIMARY KEY,
    rule_id BIGINT REFERENCES rules(rule_id) ON DELETE CASCADE,
    condition_type VARCHAR(50) NOT NULL,
    condition_operator VARCHAR(20) NOT NULL,
    left_operand VARCHAR(200),
    right_operand TEXT,
    logical_operator VARCHAR(10),
    parent_condition_id BIGINT REFERENCES rule_conditions(condition_id),
    display_order INTEGER DEFAULT 0,
    is_active BOOLEAN DEFAULT TRUE
);

CREATE INDEX idx_rule_conditions_rule ON rule_conditions(rule_id);
CREATE INDEX idx_rule_conditions_parent ON rule_conditions(parent_condition_id);
```

### 4.3 Rule Actions Table
```sql
CREATE TABLE rule_actions (
    action_id BIGSERIAL PRIMARY KEY,
    rule_id BIGINT REFERENCES rules(rule_id) ON DELETE CASCADE,
    action_type VARCHAR(50) NOT NULL,
    action_name VARCHAR(200),
    action_parameters JSON,
    execution_order INTEGER DEFAULT 0,
    is_active BOOLEAN DEFAULT TRUE
);

CREATE INDEX idx_rule_actions_rule ON rule_actions(rule_id);
```

### 4.4 Rule Assignments Table
```sql
CREATE TABLE rule_assignments (
    assignment_id BIGSERIAL PRIMARY KEY,
    rule_id BIGINT REFERENCES rules(rule_id) ON DELETE CASCADE,
    assignment_type VARCHAR(20) NOT NULL,
    test_id BIGINT REFERENCES tests(test_id),
    test_category_id BIGINT REFERENCES test_categories(category_id),
    priority INTEGER DEFAULT 0,
    is_active BOOLEAN DEFAULT TRUE,
    assigned_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    assigned_by BIGINT REFERENCES users(user_id)
);

CREATE INDEX idx_rule_assignments_rule ON rule_assignments(rule_id);
CREATE INDEX idx_rule_assignments_test ON rule_assignments(test_id);
CREATE INDEX idx_rule_assignments_category ON rule_assignments(test_category_id);
```

### 4.5 Rule Versions Table
```sql
CREATE TABLE rule_versions (
    version_id BIGSERIAL PRIMARY KEY,
    rule_id BIGINT REFERENCES rules(rule_id) ON DELETE CASCADE,
    version_number VARCHAR(20) NOT NULL,
    version_data JSON,
    change_summary TEXT,
    changed_by BIGINT REFERENCES users(user_id),
    changed_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    is_current BOOLEAN DEFAULT FALSE
);

CREATE UNIQUE INDEX idx_rule_versions_unique ON rule_versions(rule_id, version_number);
```

### 4.6 Rule Execution Log Table
```sql
CREATE TABLE rule_execution_log (
    log_id BIGSERIAL PRIMARY KEY,
    rule_id BIGINT REFERENCES rules(rule_id),
    execution_context VARCHAR(50),
    context_id BIGINT,
    execution_status VARCHAR(20),
    execution_time_ms INTEGER,
    error_message TEXT,
    execution_result JSON,
    executed_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    executed_by BIGINT REFERENCES users(user_id)
);

CREATE INDEX idx_rule_exec_log_rule ON rule_execution_log(rule_id);
CREATE INDEX idx_rule_exec_log_date ON rule_execution_log(executed_date);
```

### 4.7 Rule Templates Table
```sql
CREATE TABLE rule_templates (
    template_id BIGSERIAL PRIMARY KEY,
    template_code VARCHAR(50) UNIQUE NOT NULL,
    template_name VARCHAR(200) NOT NULL,
    template_type VARCHAR(50),
    template_data JSON,
    description TEXT,
    is_system_template BOOLEAN DEFAULT FALSE,
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by BIGINT REFERENCES users(user_id),
    is_active BOOLEAN DEFAULT TRUE
);

CREATE INDEX idx_rule_templates_code ON rule_templates(template_code);
```

---

## 5. User Interface Requirements

### 5.1 Rule Builder Screen

**Layout:**
- Rule basic information
- Rule type selection
- Condition builder (visual builder)
- Action builder
- Test mode
- Preview

**Condition Builder:**
- Drag-and-drop interface
- Visual condition tree
- Parameter selection
- Operator selection
- Value input
- Logical operators (AND/OR)

**Action Builder:**
- Action type selection
- Action parameters
- Action configuration

**Actions:**
- Save Draft: Save as draft
- Test Rule: Test rule with sample data
- Activate: Activate rule
- Save & New: Save and create new

### 5.2 Rule List Screen

**Filters:**
- Rule type
- Status
- Category
- Test
- Search by name/code

**Columns:**
- Rule Code
- Rule Name
- Type
- Status
- Version
- Assigned To
- Actions

**Actions:**
- New Rule: Create new rule
- Edit: Edit rule
- Copy: Copy rule
- Test: Test rule
- Activate/Deactivate: Change status
- View History: View version history

### 5.3 Rule Assignment Screen

**Layout:**
- Rule selection
- Assignment type (Test/Category/Global)
- Target selection
- Priority
- Activation

**Actions:**
- Assign: Assign rule
- Remove: Remove assignment
- Bulk Assign: Assign to multiple tests

---

## 6. Business Rules

### BR-RULE-001: Rule Execution
- Rules execute in priority order
- Validation rules execute before calculation rules
- Stop on failure if configured
- All active rules for test execute

### BR-RULE-002: Rule Versioning
- New version created on modification
- Old version preserved
- Only one active version per rule
- Version cannot be deleted if used

### BR-RULE-003: Rule Testing
- Rule must be tested before activation
- Test data must be provided
- Test results must be reviewed
- Invalid rules cannot be activated

---

## 7. Workflows

### 7.1 Rule Creation Workflow
```
1. User clicks "New Rule"
2. User enters rule basic information
3. User selects rule type
4. User builds conditions:
   - Add condition
   - Select parameter
   - Select operator
   - Enter value
   - Add logical operator
5. User builds actions:
   - Add action
   - Configure action
6. User tests rule:
   - Enter test data
   - Execute rule
   - Review results
7. If test passes:
   - User activates rule
   - System creates rule version
   - System assigns rule (if configured)
8. If test fails:
   - User modifies rule
   - Re-tests
```

### 7.2 Rule Execution Workflow
```
1. System receives trigger event (e.g., result entry)
2. System identifies applicable rules:
   - Get rules for test
   - Get category rules
   - Get global rules
   - Filter by status (Active)
3. System sorts rules by priority
4. For each rule:
   - Evaluate conditions
   - If conditions met:
     - Execute actions
     - Log execution
     - If stop on failure and action failed:
       - Stop execution
5. System returns execution results
```

---

## 8. Integration Points

### 8.1 Test Management Module
- Execute rules on result entry
- Execute rules on approval
- Get test data for rule execution
- Update results based on rule actions

### 8.2 Sample Management Module
- Execute rules based on sample type
- Update sample status based on rules

### 8.3 Quality Control Module
- Execute QC rules
- Flag OOS based on rules
- Trigger CAPA based on rules

### 8.4 Workflow Module
- Execute workflow rules
- Route based on rules
- Change status based on rules

---

## 9. Rule Examples

### 9.1 Validation Rule Example

**Rule Name:** pH Range Validation  
**Rule Type:** Validation  
**Trigger:** On Result Entry

**Conditions:**
```
IF parameter_name = "pH"
AND observed_value < 6.5
OR observed_value > 8.5
```

**Actions:**
```
THEN
  - Fail validation
  - Show error: "pH value out of acceptable range (6.5-8.5)"
  - Flag as OOS
  - Require remarks
```

### 9.2 Calculation Rule Example

**Rule Name:** Total Solids Calculation  
**Rule Type:** Calculation  
**Trigger:** On Result Entry

**Conditions:**
```
IF all parameters entered:
  - Total Dissolved Solids (TDS)
  - Total Suspended Solids (TSS)
```

**Actions:**
```
THEN
  - Calculate: Total Solids = TDS + TSS
  - Set parameter "Total Solids" = calculated value
  - Set unit = "mg/L"
```

### 9.3 Workflow Rule Example

**Rule Name:** High Value Approval  
**Rule Type:** Workflow  
**Trigger:** On Approval Request

**Conditions:**
```
IF test_category = "Chemical Analysis"
AND invoice_amount > 50000
```

**Actions:**
```
THEN
  - Require additional approval from Lab Manager
  - Route to Lab Manager
  - Send notification
```

### 9.4 Business Logic Rule Example

**Rule Name:** Microbiological Retest  
**Rule Type:** Business Logic  
**Trigger:** On Result Entry

**Conditions:**
```
IF test_category = "Microbiological"
AND result_value > specification_max
AND retest_count < 2
```

**Actions:**
```
THEN
  - Flag as OOS
  - Require retest
  - Create retest assignment
  - Send notification to Quality Manager
```

---

## 10. Technical Architecture

### 10.1 Rule Engine Architecture

**Components:**
1. **Rule Repository**: Store and manage rules
2. **Rule Parser**: Parse rule definitions
3. **Rule Evaluator**: Evaluate conditions
4. **Action Executor**: Execute actions
5. **Rule Scheduler**: Schedule rule execution
6. **Rule Monitor**: Monitor rule performance

### 10.2 Rule Execution Flow

```
Trigger Event
    ↓
Rule Selector (Get applicable rules)
    ↓
Rule Parser (Parse rule definition)
    ↓
Condition Evaluator (Evaluate conditions)
    ↓
Action Executor (Execute actions if conditions met)
    ↓
Result Logger (Log execution results)
    ↓
Response (Return execution results)
```

### 10.3 Technology Recommendations

**Rule Engine Options:**
1. **Custom Rule Engine**: Build custom engine
2. **Drools**: Business rules management system
3. **Easy Rules**: Simple Java rules engine
4. **JSON Logic**: JSON-based rule engine
5. **Custom DSL**: Domain-specific language

**Recommended Approach:**
- **Phase 1**: Custom rule engine with JSON-based rules
- **Phase 2**: Integrate Drools for complex rules
- **Phase 3**: Build visual rule builder

### 10.4 Rule Definition Format (JSON Example)

```json
{
  "ruleId": "RULE-001",
  "ruleName": "pH Range Validation",
  "ruleType": "Validation",
  "trigger": "on_result_entry",
  "priority": 1,
  "conditions": {
    "operator": "AND",
    "conditions": [
      {
        "type": "parameter",
        "parameter": "pH",
        "operator": "less_than",
        "value": 6.5
      },
      {
        "operator": "OR",
        "conditions": [
          {
            "type": "parameter",
            "parameter": "pH",
            "operator": "greater_than",
            "value": 8.5
          }
        ]
      }
    ]
  },
  "actions": [
    {
      "type": "validation_fail",
      "message": "pH value out of acceptable range (6.5-8.5)"
    },
    {
      "type": "flag_oos",
      "reason": "Out of specification"
    },
    {
      "type": "require_field",
      "field": "remarks"
    }
  ]
}
```

---

## 11. Implementation Phases

### Phase 1: Basic Rule Engine (Months 1-2)
- Rule definition and storage
- Simple condition evaluation
- Basic action execution
- Rule assignment to tests

### Phase 2: Advanced Features (Months 3-4)
- Complex conditions (nested, AND/OR)
- Multiple action types
- Rule versioning
- Rule testing

### Phase 3: Visual Builder (Months 5-6)
- Visual rule builder UI
- Drag-and-drop interface
- Rule templates
- Rule library

### Phase 4: Performance & Monitoring (Months 7-8)
- Rule performance optimization
- Execution monitoring
- Rule analytics
- Performance dashboards

---

## 12. Benefits Summary

### For Business Users
- ✅ Configure rules without IT support
- ✅ Adapt to changing requirements quickly
- ✅ Test rules before deployment
- ✅ Reuse rules across tests

### For Developers
- ✅ Reduce code changes for rule updates
- ✅ Centralized rule management
- ✅ Easier maintenance
- ✅ Better testability

### For Organization
- ✅ Faster time to market
- ✅ Reduced development costs
- ✅ Better compliance
- ✅ Improved flexibility

---

**End of Document**

