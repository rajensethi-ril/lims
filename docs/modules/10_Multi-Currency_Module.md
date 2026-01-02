# Multi-Currency Module
## Detailed Requirements Document

**Version:** 1.0  
**Module:** Multi-Currency Support  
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
The Multi-Currency Module provides support for multiple currencies in the LIMS. It handles currency master, exchange rate management, currency conversion, and multi-currency invoicing and reporting.

### 1.2 Scope
This module covers:
- Currency master management
- Exchange rate management
- Currency conversion
- Multi-currency invoicing
- Multi-currency reporting
- Historical exchange rates

### 1.3 Key Features
- Support for multiple currencies
- Exchange rate management
- Automatic currency conversion
- Historical rate tracking
- Multi-currency invoices
- Currency-wise reports

---

## 2. Functional Requirements

### 2.1 Currency Master

#### 2.1.1 Currency Configuration
**FR-MC-001**: System shall maintain currency master:
- **Currency Code**: ISO currency code (USD, EUR, INR, etc.)
- **Currency Name**: Full name (US Dollar, Euro, Indian Rupee)
- **Currency Symbol**: Symbol ($, €, ₹)
- **Decimal Places**: Number of decimal places (default: 2)
- **Base Currency**: Flag to mark base currency (typically INR)
- **Status**: Active, Inactive
- **Display Format**: Format for display

#### 2.1.2 Base Currency
**FR-MC-002**: System shall support base currency:
- One currency marked as base currency
- All rates stored in base currency
- Conversion to/from base currency
- Base currency cannot be changed easily (requires approval)

### 2.2 Exchange Rate Management

#### 2.2.1 Exchange Rate Entry
**FR-MC-003**: System shall maintain exchange rates:
- **Rate ID**: Auto-generated
- **From Currency**: Source currency (typically base currency)
- **To Currency**: Target currency
- **Buy Rate**: Buy rate (for conversion from base)
- **Sell Rate**: Sell rate (for conversion to base)
- **Middle Rate**: Average rate (for display)
- **Effective Date**: Date from which rate is effective
- **Rate Source**: Manual, API, Bank
- **Status**: Active, Inactive

#### 2.2.2 Rate History
**FR-MC-004**: System shall maintain rate history:
- Historical exchange rates
- Rate changes over time
- Rate comparison
- Rate trends

#### 2.2.3 Automatic Rate Updates
**FR-MC-005**: System shall support automatic rate updates:
- **API Integration**: Integration with exchange rate APIs
- **Scheduled Updates**: Daily/hourly rate updates
- **Manual Override**: Manual rate entry/update
- **Rate Validation**: Validate rates before activation

### 2.3 Currency Conversion

#### 2.3.1 Conversion Logic
**FR-MC-006**: System shall convert amounts:
- **From Base to Foreign**: Use buy rate
- **From Foreign to Base**: Use sell rate
- **Between Foreign Currencies**: Convert via base currency
- **Round to Decimal Places**: Round as per currency settings

#### 2.3.2 Conversion at Invoice
**FR-MC-007**: System shall convert at invoice generation:
- Get party currency preference
- Get exchange rate at invoice date
- Convert all amounts to invoice currency
- Store base currency equivalent
- Display in invoice currency

#### 2.3.3 Conversion at Payment
**FR-MC-008**: System shall convert at payment:
- Get payment currency
- Get exchange rate at payment date
- Convert payment amount to base currency
- Allocate to invoices
- Update outstanding in base currency

### 2.4 Multi-Currency Invoicing

#### 2.4.1 Invoice Currency
**FR-MC-009**: System shall support invoice currency:
- Select currency at invoice generation
- Convert rates to invoice currency
- Display amounts in invoice currency
- Show base currency equivalent (optional)

#### 2.4.2 Invoice Display
**FR-MC-010**: System shall display in invoice:
- All amounts in invoice currency
- Currency symbol
- Exchange rate used
- Base currency equivalent (if configured)
- Conversion date

### 2.5 Multi-Currency Reporting

#### 2.5.1 Report Currency
**FR-MC-011**: System shall support report currency:
- Select currency for report
- Convert all amounts to report currency
- Use exchange rate at report date or transaction date
- Show currency in report header

#### 2.5.2 Currency Conversion in Reports
**FR-MC-012**: System shall convert in reports:
- Revenue reports
- Outstanding reports
- Payment reports
- Party-wise reports
- Test-wise reports

---

## 3. User Stories

### US-MC-001: Exchange Rate Entry
**As a** Accounts Staff  
**I want to** enter exchange rates  
**So that** invoices can be generated in different currencies

**Acceptance Criteria:**
- Exchange rates are entered
- Rates have effective dates
- Rates are active
- Historical rates are maintained

### US-MC-002: Currency Conversion
**As a** System  
**I want to** convert amounts to invoice currency  
**So that** invoices are in party's preferred currency

**Acceptance Criteria:**
- Amounts are converted correctly
- Exchange rate at invoice date is used
- Conversion is rounded properly
- Base currency equivalent is stored

### US-MC-003: Multi-Currency Invoice
**As a** Party  
**I want to** receive invoice in my preferred currency  
**So that** I can pay in my currency

**Acceptance Criteria:**
- Invoice is in party's currency
- Exchange rate is shown
- Amounts are converted correctly
- Currency symbol is displayed

---

## 4. Data Model

### 4.1 Currency Master Table
```sql
CREATE TABLE currencies (
    currency_id BIGSERIAL PRIMARY KEY,
    currency_code VARCHAR(10) UNIQUE NOT NULL,
    currency_name VARCHAR(100) NOT NULL,
    currency_symbol VARCHAR(10),
    decimal_places INTEGER DEFAULT 2,
    is_base_currency BOOLEAN DEFAULT FALSE,
    display_format VARCHAR(50),
    status VARCHAR(20) DEFAULT 'Active',
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    is_active BOOLEAN DEFAULT TRUE
);

CREATE INDEX idx_currencies_code ON currencies(currency_code);
```

### 4.2 Exchange Rates Table
```sql
CREATE TABLE exchange_rates (
    rate_id BIGSERIAL PRIMARY KEY,
    from_currency_code VARCHAR(10) REFERENCES currencies(currency_code),
    to_currency_code VARCHAR(10) REFERENCES currencies(currency_code),
    buy_rate DECIMAL(10,4) NOT NULL,
    sell_rate DECIMAL(10,4) NOT NULL,
    middle_rate DECIMAL(10,4),
    effective_date DATE NOT NULL,
    rate_source VARCHAR(20) DEFAULT 'Manual',
    status VARCHAR(20) DEFAULT 'Active',
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by BIGINT REFERENCES users(user_id),
    is_active BOOLEAN DEFAULT TRUE
);

CREATE INDEX idx_exchange_rates_currencies ON exchange_rates(from_currency_code, to_currency_code);
CREATE INDEX idx_exchange_rates_date ON exchange_rates(effective_date);
```

### 4.3 Currency Conversion Log Table
```sql
CREATE TABLE currency_conversions (
    conversion_id BIGSERIAL PRIMARY KEY,
    transaction_type VARCHAR(50),
    transaction_id BIGINT,
    from_currency_code VARCHAR(10),
    to_currency_code VARCHAR(10),
    from_amount DECIMAL(15,4),
    to_amount DECIMAL(15,4),
    exchange_rate DECIMAL(10,4),
    conversion_date DATE,
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_currency_conversions_transaction ON currency_conversions(transaction_type, transaction_id);
CREATE INDEX idx_currency_conversions_date ON currency_conversions(conversion_date);
```

---

## 5. User Interface Requirements

### 5.1 Currency Master Screen

**Layout:**
- Currency code
- Currency name
- Currency symbol
- Decimal places
- Base currency checkbox
- Status

**Actions:**
- Save: Save currency
- Set Base: Set as base currency (with confirmation)
- Activate/Deactivate: Change status

### 5.2 Exchange Rate Screen

**Layout:**
- From currency (default: base)
- To currency
- Buy rate
- Sell rate
- Middle rate (auto-calculated)
- Effective date
- Rate source

**Actions:**
- Save: Save rate
- View History: View historical rates
- Import: Import rates from API/file
- Cancel: Discard changes

### 5.3 Currency Conversion Display

**In Invoice Screen:**
- Currency selector
- Exchange rate display
- Amounts in selected currency
- Base currency equivalent (toggle)

---

## 6. Business Rules

### BR-MC-001: Base Currency
- Only one base currency allowed
- Base currency change requires approval
- All rates relative to base currency

### BR-MC-002: Exchange Rate
- Rate must be > 0
- Effective date must be valid
- Only one active rate per currency pair per date

### BR-MC-003: Currency Conversion
- Use rate at transaction date
- Round to currency decimal places
- Store base currency equivalent
- Conversion is one-way (invoice currency)

### BR-MC-004: Invoice Currency
- Invoice currency cannot be changed after generation
- Payment can be in different currency
- Outstanding always in base currency

---

## 7. Workflows

### 7.1 Exchange Rate Entry Workflow
```
1. User selects from currency (default: base)
2. User selects to currency
3. User enters buy rate
4. User enters sell rate
5. System calculates middle rate
6. User sets effective date
7. System validates:
   - Rate > 0
   - Date is valid
   - No duplicate active rate
8. User saves rate
9. System creates rate record
10. System creates rate history
```

### 7.2 Currency Conversion Workflow
```
1. System receives amount in base currency
2. System gets target currency
3. System gets exchange rate at transaction date
4. System converts:
   - If to foreign: Amount × Buy Rate
   - If to base: Amount / Sell Rate
5. System rounds to decimal places
6. System stores conversion
7. System returns converted amount
```

---

## 8. Integration Points

### 8.1 Billing Module
- Get currency preference
- Convert invoice amounts
- Display in invoice currency

### 8.2 Party Module
- Get party currency preference
- Set currency preference

### 8.3 Exchange Rate API
- Fetch latest rates
- Update rates automatically
- Validate rates

### 8.4 Report Module
- Convert report amounts
- Display in report currency

---

## 9. Reports

### 9.1 Exchange Rate Report
**Purpose**: Exchange rate history  
**Filters**: Currency, Date range  
**Columns**: Date, From Currency, To Currency, Buy Rate, Sell Rate, Middle Rate  
**Export**: Excel, PDF

### 9.2 Currency Conversion Report
**Purpose**: Currency conversion log  
**Filters**: Currency, Date range  
**Columns**: Date, Transaction, From Currency, To Currency, Amount, Rate, Converted Amount  
**Export**: Excel, PDF

### 9.3 Multi-Currency Revenue Report
**Purpose**: Revenue by currency  
**Filters**: Date range, Currency  
**Columns**: Currency, Invoice Count, Revenue, Base Currency Equivalent  
**Export**: Excel, PDF

---

## 10. Error Handling

### 10.1 Validation Errors
- Invalid currency code
- Exchange rate must be > 0
- Missing exchange rate for date
- Invalid currency conversion

### 10.2 Business Rule Violations
- Cannot change base currency without approval
- Cannot delete active currency
- Cannot use inactive currency

---

## 11. Security Requirements

### 11.1 Access Control
- Only authorized users can manage currencies
- Only authorized users can update rates
- Rate changes require approval (if configured)

### 11.2 Data Protection
- Exchange rate data secured
- Conversion logs maintained

---

## 12. Performance Requirements

### 12.1 Response Time
- Currency conversion: < 1 second
- Exchange rate lookup: < 1 second
- Rate import: < 10 seconds (100 rates)

---

**End of Document**

