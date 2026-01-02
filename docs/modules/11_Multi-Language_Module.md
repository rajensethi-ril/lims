# Multi-Language Module
## Detailed Requirements Document

**Version:** 1.0  
**Module:** Multi-Language Support  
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
The Multi-Language Module provides support for multiple languages in the LIMS. It enables UI translation, multi-language content for tests, reports, and invoices, and supports regional language requirements.

### 1.2 Scope
This module covers:
- Language master management
- UI translation management
- Content translation (tests, reports, invoices)
- User language preference
- Language-specific templates
- PDF generation in multiple languages

### 1.3 Key Features
- Support for multiple languages (English, Hindi, regional languages)
- UI translation
- Content translation
- Language-specific fonts
- Multi-language PDF generation
- User language preference

---

## 2. Functional Requirements

### 2.1 Language Master

#### 2.1.1 Language Configuration
**FR-ML-001**: System shall maintain language master:
- **Language Code**: ISO language code (en, hi, mr, gu, etc.)
- **Language Name**: Full name (English, Hindi, Marathi, Gujarati)
- **Native Name**: Name in native script
- **Font Family**: Default font for language
- **Text Direction**: LTR (Left-to-Right) or RTL (Right-to-Left)
- **Status**: Active, Inactive
- **Default Language**: Flag for default language (typically English)

#### 2.1.2 Supported Languages
**FR-ML-002**: System shall support languages:
- **English**: Default language
- **Hindi**: Devanagari script
- **Regional Languages**: As per requirements (Marathi, Gujarati, Tamil, Telugu, etc.)

### 2.2 UI Translation

#### 2.2.1 Translation Keys
**FR-ML-003**: System shall maintain translation keys:
- **Key**: Unique translation key (e.g., "label.sample.name")
- **Category**: Category (Labels, Messages, Errors, etc.)
- **Translations**: Translation for each language
- **Context**: Usage context

#### 2.2.2 UI Elements Translation
**FR-ML-004**: System shall translate UI elements:
- **Labels**: Form labels, button labels
- **Messages**: Success, error, warning messages
- **Menu Items**: Navigation menu
- **Tooltips**: Help tooltips
- **Placeholders**: Input placeholders

#### 2.2.3 Dynamic Language Switching
**FR-ML-005**: System shall support language switching:
- Language selector in UI
- Switch language without page reload (if possible)
- Persist language preference
- Apply to all UI elements

### 2.3 Content Translation

#### 2.3.1 Test Name Translation
**FR-ML-006**: System shall translate test names:
- **Test Master**: Store translations in test master
- **Test Name (English)**: Primary name
- **Test Name (Hindi)**: Hindi translation
- **Test Name (Other Languages)**: Additional translations
- **Display**: Display in selected language

#### 2.3.2 Report Translation
**FR-ML-007**: System shall generate reports in selected language:
- **Report Templates**: Language-specific templates
- **Content Translation**: All report content
- **Labels**: Report labels and headers
- **Font Support**: Language-specific fonts in PDF

#### 2.3.3 Invoice Translation
**FR-ML-008**: System shall generate invoices in selected language:
- **Invoice Templates**: Language-specific templates
- **Content Translation**: Invoice content
- **Labels**: Invoice labels
- **Party Preference**: Use party language preference

### 2.4 User Language Preference

#### 2.4.1 Preference Setting
**FR-ML-009**: System shall store user language preference:
- **User Preference**: Language selected by user
- **Default Language**: System default if not set
- **Party Preference**: Party language preference for invoices/reports
- **Session Language**: Language for current session

#### 2.4.2 Preference Application
**FR-ML-010**: System shall apply language preference:
- **UI Language**: User's preferred language for UI
- **Report Language**: Party's preferred language for reports
- **Invoice Language**: Party's preferred language for invoices
- **Email Language**: Language for email communications

### 2.5 PDF Generation

#### 2.5.1 Multi-Language PDF
**FR-ML-011**: System shall generate PDFs in multiple languages:
- **Font Embedding**: Embed language-specific fonts
- **Text Rendering**: Proper text rendering
- **RTL Support**: Right-to-left text support (if needed)
- **Character Encoding**: Proper character encoding (UTF-8)

#### 2.5.2 PDF Templates
**FR-ML-012**: System shall support language-specific templates:
- **Template per Language**: Separate templates for each language
- **Template Variables**: Language-aware variables
- **Layout Adaptation**: Layout adaptation for RTL languages

---

## 3. User Stories

### US-ML-001: Language Selection
**As a** User  
**I want to** select my preferred language  
**So that** I can use the system in my language

**Acceptance Criteria:**
- Language selector is available
- UI changes to selected language
- Preference is saved
- Preference persists across sessions

### US-ML-002: Multi-Language Report
**As a** Customer  
**I want to** receive reports in my preferred language  
**So that** I can understand the content

**Acceptance Criteria:**
- Report is generated in party's language
- All content is translated
- Fonts are properly rendered
- PDF is readable

### US-ML-003: Test Name Translation
**As a** Lab Manager  
**I want to** enter test names in multiple languages  
**So that** tests are displayed in user's language

**Acceptance Criteria:**
- Test names can be entered in multiple languages
- Test names are displayed in selected language
- Translations are stored in database

---

## 4. Data Model

### 4.1 Languages Table
```sql
CREATE TABLE languages (
    language_id BIGSERIAL PRIMARY KEY,
    language_code VARCHAR(10) UNIQUE NOT NULL,
    language_name VARCHAR(100) NOT NULL,
    native_name VARCHAR(100),
    font_family VARCHAR(100),
    text_direction VARCHAR(3) DEFAULT 'LTR',
    is_default BOOLEAN DEFAULT FALSE,
    status VARCHAR(20) DEFAULT 'Active',
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    is_active BOOLEAN DEFAULT TRUE
);

CREATE INDEX idx_languages_code ON languages(language_code);
```

### 4.2 Translation Keys Table
```sql
CREATE TABLE translation_keys (
    key_id BIGSERIAL PRIMARY KEY,
    translation_key VARCHAR(200) UNIQUE NOT NULL,
    category VARCHAR(50),
    context TEXT,
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_translation_keys_key ON translation_keys(translation_key);
CREATE INDEX idx_translation_keys_category ON translation_keys(category);
```

### 4.3 Translations Table
```sql
CREATE TABLE translations (
    translation_id BIGSERIAL PRIMARY KEY,
    key_id BIGINT REFERENCES translation_keys(key_id) ON DELETE CASCADE,
    language_code VARCHAR(10) REFERENCES languages(language_code),
    translation_text TEXT NOT NULL,
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    modified_date TIMESTAMP
);

CREATE UNIQUE INDEX idx_translations_unique ON translations(key_id, language_code);
```

### 4.4 User Language Preferences Table
```sql
CREATE TABLE user_language_preferences (
    preference_id BIGSERIAL PRIMARY KEY,
    user_id BIGINT REFERENCES users(user_id) ON DELETE CASCADE,
    language_code VARCHAR(10) REFERENCES languages(language_code),
    preference_type VARCHAR(20),
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    modified_date TIMESTAMP
);

CREATE UNIQUE INDEX idx_user_lang_pref_unique ON user_language_preferences(user_id, preference_type);
```

---

## 5. User Interface Requirements

### 5.1 Language Selector

**Location:**
- Header/navigation bar
- User profile/settings

**Features:**
- Dropdown with language names
- Flag icons (optional)
- Current language indicator
- Apply immediately

### 5.2 Translation Management Screen

**Layout:**
- Translation key list
- Language columns
- Translation input fields
- Search/filter

**Actions:**
- Add Key: Add new translation key
- Edit Translation: Edit translation
- Import: Import translations from file
- Export: Export translations
- Save: Save translations

### 5.3 Multi-Language Content Entry

**In Test Master:**
- Test name fields for each language
- Language tabs
- Copy from default language
- Preview in selected language

---

## 6. Business Rules

### BR-ML-001: Default Language
- English is default language
- Default language cannot be deleted
- All keys must have default language translation

### BR-ML-002: Translation Completeness
- Missing translations fall back to default language
- Warning for incomplete translations
- Translation required for active languages

### BR-ML-003: Language Preference
- User preference overrides system default
- Party preference for reports/invoices
- Session language for temporary override

---

## 7. Workflows

### 7.1 Language Selection Workflow
```
1. User clicks language selector
2. User selects language
3. System saves preference
4. System reloads UI translations
5. System updates all UI elements
6. System persists preference
```

### 7.2 Report Generation Workflow
```
1. System gets party language preference
2. System gets report template for language
3. System translates all content
4. System embeds language fonts
5. System generates PDF
6. System returns report in selected language
```

---

## 8. Integration Points

### 8.1 All Modules
- Get translations for UI
- Display content in selected language
- Generate documents in party language

### 8.2 Party Module
- Get party language preference
- Set party language preference

### 8.3 Report Module
- Generate reports in selected language
- Use language-specific templates

### 8.4 PDF Generation
- Embed language fonts
- Render text properly
- Support RTL languages

---

## 9. Reports

### 9.1 Translation Coverage Report
**Purpose**: Translation completeness  
**Filters**: Language, Category  
**Columns**: Language, Total Keys, Translated, Missing, Coverage %  
**Export**: Excel, PDF

### 9.2 Missing Translations Report
**Purpose**: Missing translations  
**Filters**: Language  
**Columns**: Translation Key, Category, Default Translation  
**Export**: Excel, PDF

---

## 10. Error Handling

### 10.1 Missing Translations
- Fall back to default language
- Log missing translations
- Show warning in UI

### 10.2 Font Issues
- Use fallback fonts
- Embed fonts in PDF
- Validate font availability

---

## 11. Security Requirements

### 11.1 Access Control
- Only authorized users can manage translations
- Translation changes require approval (if configured)

---

## 12. Performance Requirements

### 12.1 Response Time
- Language switch: < 1 second
- Translation lookup: < 0.1 second
- Multi-language PDF generation: < 5 seconds

---

**End of Document**

