# User & Role Management Module
## Detailed Requirements Document

**Version:** 1.0  
**Module:** User & Role Management  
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
The User & Role Management Module manages user accounts, roles, permissions, and access control. It ensures proper authentication, authorization, and security in the LIMS.

### 1.2 Scope
This module covers:
- User account management
- Role management
- Permission management
- Authentication
- Session management
- Password management
- Access control

### 1.3 Key Features
- User registration and management
- Role-based access control (RBAC)
- Permission management
- Password policy enforcement
- Session management
- Audit trail

---

## 2. Functional Requirements

### 2.1 User Management

#### 2.1.1 User Account
**FR-UR-001**: System shall maintain user accounts:
- **User ID**: Auto-generated unique identifier
- **Username**: Unique username
- **Password**: Encrypted password
- **Full Name**: User's full name
- **Email**: Email address (unique)
- **Phone**: Phone number
- **Department**: Department
- **Designation**: Job title
- **Status**: Active, Inactive, Locked
- **Last Login**: Last login date/time
- **Created Date**: Account creation date

#### 2.1.2 User Roles
**FR-UR-002**: System shall assign roles to users:
- **Multiple Roles**: User can have multiple roles
- **Role Assignment**: Assign/remove roles
- **Role Hierarchy**: Role priority/hierarchy
- **Default Role**: Default role for new users

#### 2.1.3 User Status
**FR-UR-003**: System shall manage user status:
- **Active**: User can login and access system
- **Inactive**: User cannot login
- **Locked**: Account locked (failed login attempts)
- **Suspended**: Temporarily suspended
- **Status Change**: Change status with reason

### 2.2 Role Management

#### 2.2.1 Role Definition
**FR-UR-004**: System shall maintain roles:
- **Role ID**: Auto-generated
- **Role Name**: Unique role name
- **Role Description**: Role description
- **Status**: Active, Inactive
- **Permissions**: Assigned permissions

#### 2.2.2 Predefined Roles
**FR-UR-005**: System shall have predefined roles:
- **Administrator**: Full system access
- **Lab Manager**: Lab operations management
- **Quality Manager**: Quality control and compliance
- **Technician**: Test execution and result entry
- **Reviewer**: Result review and approval
- **Billing Staff**: Billing and invoicing
- **Customer**: Limited access (if portal)

#### 2.2.3 Custom Roles
**FR-UR-006**: System shall support custom roles:
- **Create Custom Role**: Create new role
- **Assign Permissions**: Assign permissions to role
- **Role Copy**: Copy existing role
- **Role Edit**: Edit role permissions

### 2.3 Permission Management

#### 2.3.1 Permission Types
**FR-UR-007**: System shall support permission types:
- **Module Access**: Access to modules
- **Feature Access**: Access to features
- **Action Permissions**: Create, Read, Update, Delete
- **Data Access**: Access to specific data
- **Report Access**: Access to reports

#### 2.3.2 Permission Assignment
**FR-UR-008**: System shall assign permissions:
- **To Roles**: Permissions assigned to roles
- **To Users**: Direct permissions to users (override)
- **Permission Inheritance**: Inherit from roles
- **Permission Override**: Override role permissions

### 2.4 Authentication

#### 2.4.1 Login
**FR-UR-009**: System shall provide login:
- **Username/Email**: Login identifier
- **Password**: Password input
- **Remember Me**: Remember login (optional)
- **Captcha**: Captcha for security (if configured)
- **Two-Factor Authentication**: 2FA support (if configured)

#### 2.4.2 Session Management
**FR-UR-010**: System shall manage sessions:
- **Session Creation**: Create session on login
- **Session Timeout**: Auto-logout after inactivity
- **Session Tracking**: Track active sessions
- **Session Termination**: Logout and session termination
- **Multiple Sessions**: Support multiple sessions (if allowed)

### 2.5 Password Management

#### 2.5.1 Password Policy
**FR-UR-011**: System shall enforce password policy:
- **Minimum Length**: Minimum password length (e.g., 8)
- **Complexity**: Require uppercase, lowercase, numbers, special characters
- **Password History**: Prevent reuse of last N passwords
- **Password Expiry**: Password expiry period
- **Password Strength**: Password strength indicator

#### 2.5.2 Password Reset
**FR-UR-012**: System shall support password reset:
- **Forgot Password**: Password reset via email
- **Reset Link**: Secure reset link
- **Reset Expiry**: Reset link expiry
- **Password Change**: Change password after reset
- **Admin Reset**: Admin can reset user password

### 2.6 Access Control

#### 2.6.1 Module Access
**FR-UR-013**: System shall control module access:
- **Check Permission**: Check user permission
- **Hide Modules**: Hide unauthorized modules
- **Disable Features**: Disable unauthorized features
- **Access Denied**: Show access denied message

#### 2.6.2 Data Access
**FR-UR-014**: System shall control data access:
- **Row-Level Security**: Filter data by user
- **Department Filter**: Filter by department
- **Data Ownership**: Access own data only
- **Shared Data**: Access shared data

---

## 3. User Stories

### US-UR-001: User Registration
**As an** Administrator  
**I want to** create user accounts  
**So that** users can access the system

**Acceptance Criteria:**
- User account is created
- Username is unique
- Email is unique
- Password meets policy
- Default role is assigned

### US-UR-002: Role Assignment
**As an** Administrator  
**I want to** assign roles to users  
**So that** users have appropriate access

**Acceptance Criteria:**
- Roles are assigned
- Permissions are inherited
- Access is granted based on roles

### US-UR-003: Password Reset
**As a** User  
**I want to** reset my password  
**So that** I can login if I forget password

**Acceptance Criteria:**
- Reset link is sent to email
- Link is valid for limited time
- Password can be changed
- New password meets policy

---

## 4. Data Model

### 4.1 Users Table
```sql
CREATE TABLE users (
    user_id BIGSERIAL PRIMARY KEY,
    username VARCHAR(50) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    full_name VARCHAR(200) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    phone VARCHAR(20),
    department VARCHAR(100),
    designation VARCHAR(100),
    status VARCHAR(20) DEFAULT 'Active',
    last_login_date TIMESTAMP,
    last_login_ip VARCHAR(50),
    password_changed_date TIMESTAMP,
    password_expiry_date DATE,
    failed_login_attempts INTEGER DEFAULT 0,
    account_locked_until TIMESTAMP,
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by BIGINT REFERENCES users(user_id),
    modified_date TIMESTAMP,
    modified_by BIGINT REFERENCES users(user_id),
    is_active BOOLEAN DEFAULT TRUE
);

CREATE INDEX idx_users_username ON users(username);
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_status ON users(status);
```

### 4.2 Roles Table
```sql
CREATE TABLE roles (
    role_id BIGSERIAL PRIMARY KEY,
    role_name VARCHAR(100) UNIQUE NOT NULL,
    role_description TEXT,
    is_system_role BOOLEAN DEFAULT FALSE,
    status VARCHAR(20) DEFAULT 'Active',
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by BIGINT REFERENCES users(user_id),
    is_active BOOLEAN DEFAULT TRUE
);

CREATE INDEX idx_roles_name ON roles(role_name);
```

### 4.3 Permissions Table
```sql
CREATE TABLE permissions (
    permission_id BIGSERIAL PRIMARY KEY,
    permission_name VARCHAR(100) UNIQUE NOT NULL,
    permission_description TEXT,
    module VARCHAR(50),
    resource VARCHAR(100),
    action VARCHAR(50),
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_permissions_name ON permissions(permission_name);
CREATE INDEX idx_permissions_module ON permissions(module);
```

### 4.4 Role Permissions Table
```sql
CREATE TABLE role_permissions (
    role_id BIGINT REFERENCES roles(role_id) ON DELETE CASCADE,
    permission_id BIGINT REFERENCES permissions(permission_id) ON DELETE CASCADE,
    granted BOOLEAN DEFAULT TRUE,
    PRIMARY KEY (role_id, permission_id)
);

CREATE INDEX idx_role_permissions_role ON role_permissions(role_id);
CREATE INDEX idx_role_permissions_permission ON role_permissions(permission_id);
```

### 4.5 User Roles Table
```sql
CREATE TABLE user_roles (
    user_id BIGINT REFERENCES users(user_id) ON DELETE CASCADE,
    role_id BIGINT REFERENCES roles(role_id) ON DELETE CASCADE,
    is_primary BOOLEAN DEFAULT FALSE,
    assigned_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    assigned_by BIGINT REFERENCES users(user_id),
    PRIMARY KEY (user_id, role_id)
);

CREATE INDEX idx_user_roles_user ON user_roles(user_id);
CREATE INDEX idx_user_roles_role ON user_roles(role_id);
```

### 4.6 User Sessions Table
```sql
CREATE TABLE user_sessions (
    session_id VARCHAR(255) PRIMARY KEY,
    user_id BIGINT REFERENCES users(user_id) ON DELETE CASCADE,
    login_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    last_activity TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    ip_address VARCHAR(50),
    user_agent TEXT,
    is_active BOOLEAN DEFAULT TRUE
);

CREATE INDEX idx_user_sessions_user ON user_sessions(user_id);
CREATE INDEX idx_user_sessions_active ON user_sessions(is_active);
```

---

## 5. User Interface Requirements

### 5.1 User Management Screen

**Layout:**
- User list with filters
- User details form
- Role assignment
- Status management

**Actions:**
- New User: Create user
- Edit: Edit user
- Delete: Delete user
- Reset Password: Reset password
- Activate/Deactivate: Change status
- Assign Roles: Assign roles

### 5.2 Role Management Screen

**Layout:**
- Role list
- Role details
- Permission assignment
- User assignment

**Actions:**
- New Role: Create role
- Edit: Edit role
- Delete: Delete role
- Assign Permissions: Assign permissions
- Copy Role: Copy role

### 5.3 Login Screen

**Layout:**
- Username/Email field
- Password field
- Remember me checkbox
- Login button
- Forgot password link

**Features:**
- Validation
- Error messages
- Captcha (if configured)
- 2FA (if configured)

---

## 6. Business Rules

### BR-UR-001: Username
- Username must be unique
- Username cannot be changed
- Username format validation

### BR-UR-002: Password
- Password must meet policy
- Password must be changed on first login
- Password cannot be reused
- Password expires after N days

### BR-UR-003: Account Lock
- Account locked after N failed attempts
- Lock duration: X minutes
- Admin can unlock account

### BR-UR-004: Role Assignment
- User must have at least one role
- System roles cannot be deleted
- Role permissions inherited by users

---

## 7. Workflows

### 7.1 User Registration Workflow
```
1. Admin creates user account
2. System validates:
   - Username unique
   - Email unique
   - Password meets policy
3. System creates user
4. System assigns default role
5. System sends welcome email (if configured)
6. System creates audit log
```

### 7.2 Login Workflow
```
1. User enters username and password
2. System validates credentials
3. If invalid:
   - Increment failed attempts
   - Lock account if threshold reached
4. If valid:
   - Create session
   - Update last login
   - Reset failed attempts
   - Redirect to dashboard
```

---

## 8. Integration Points

### 8.1 All Modules
- Check user permissions
- Filter data by user
- Log user actions

### 8.2 Email Module
- Send password reset emails
- Send welcome emails
- Send account notifications

### 8.3 Audit Module
- Log user actions
- Track access
- Maintain audit trail

---

## 9. Reports

### 9.1 User List Report
**Purpose**: List all users  
**Filters**: Status, Department, Role  
**Columns**: Username, Name, Email, Department, Roles, Status  
**Export**: Excel, PDF

### 9.2 User Activity Report
**Purpose**: User activity log  
**Filters**: User, Date range  
**Columns**: User, Action, Module, Date, IP Address  
**Export**: Excel, PDF

### 9.3 Permission Report
**Purpose**: Role permissions  
**Filters**: Role  
**Columns**: Role, Permission, Module, Resource, Action  
**Export**: Excel, PDF

---

## 10. Error Handling

### 10.1 Validation Errors
- Username already exists
- Email already exists
- Password doesn't meet policy
- Invalid credentials

---

## 11. Security Requirements

### 11.1 Password Security
- Passwords encrypted (hashed with salt)
- Password never stored in plain text
- Secure password reset

### 11.2 Session Security
- Secure session tokens
- Session timeout
- Session hijacking protection

### 11.3 Access Control
- Role-based access control
- Permission checks
- Data filtering

---

## 12. Performance Requirements

### 12.1 Response Time
- Login: < 2 seconds
- User creation: < 2 seconds
- Permission check: < 0.1 second

---

**End of Document**

