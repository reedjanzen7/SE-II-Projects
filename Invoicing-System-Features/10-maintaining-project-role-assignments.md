# Feature: maintaining project role assignments

**Feature ID:** 10
**Branch pattern:** `feature/10-mainaining-project-role-assignments`  
**Status:** Draft  
**Created:** 11/29/2026 
**Input:** This feature is for maintaining the project role assignments, so what employee has which project role.
**Depends on:** [6-maintaining-project-roles](6-maintaining-project-roles.md), [2-maintaining-employees](2-maintaining-employees.md)

---

## User Stories

### US-10.1: Adding a project role assignment
**As a** clerk or higher level employee  
**I want to** be able to add a project role assignment
**So that** the company has may assign a project role to a employee.

**Priority:** P1  
**Independent test:** project roles will need to be assigned to employees so they know there job for the project
**Acceptance scenarios:** see US-10.1 under Acceptance Criteria

### US-10.2: Editing a project role assignment
**As a** clerk or higher level employee  
**I want to** be able to edit a project role assignment
**So that** the company has may change a project role assignment.

**Priority:** P1  
**Independent test:** project roles will need to a way to be changed, if project roles aren't working
**Acceptance scenarios:** see US-10.2 under Acceptance Criteria

### US-10.3: Archiving a project role assignment
**As a** clerk or higher level employee  
**I want to** be able to archive a project role assignment
**So that** the company will need a way to archive a assignment after a project is completed

**Priority:** P1  
**Independent test:** projects will be completed and need a way to be able to be archived
**Acceptance scenarios:** see US-10.3 under Acceptance Criteria

---

## Requirements

### Functional Requirements

- **FR-001**: System MUST be able to maintain the project role assignments
- **FR-002**: All users MUST NOT be able to maintain project role assignments

---

## Assumptions

- The invoicing company has a way to manage paying employees
- The project roles assignments need to be able to be maintained becuase there maybe changed for different projects

---

## Edge Cases

- Empty required field → alerts user and requires the empty field
- Cross-user access → they aren't able to access the maintaining project role assignments page
- Duplicate / invalid input → prompt info to be re-written

---

## Success Criteria

- **SC-001**: Every Gherkin scenario has at least one automated test before merge
- **SC-002**: Everyone can see their own project role assignment
- **SC-003**: Only higher level eployees, like project leads can maintain the project role assignments

---

## Key Entities

- **projectRoleId**: The role that is getting assigned
- **employeeId**: The employee that is getting assigned the role

---

## Data Model Requirements

### `project_role_assignment` table
| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `projectRoleId` | int | added manually |
| `employeeId` | int | added manually |


### Associations
- project-roles : The role that the employee is getting
- employee : The people who are employeed by the company, getting assigned a project role

---

## Acceptance Criteria

### US-10.1: Adding a project role assignment

#### Scenario: A clerk or high level employee tries to add a project role assignment
*   **Given** the employee logs onto the data base
*   **When** they go to maintaince screen
*   **Then** they can add a project role assignment

#### Scenario: Lower level employee tries to add a project role assignment
*   **Given** the employee logs onto the data base
*   **When** they go to maintaince screen
*   **Then** they can't access the mainaince screen for project role assignments

### US-10.2: Editing a project role assignment
 
#### Scenario: A clerk or high level employee tries to edit a project role assignment
*   **Given** the employee logs onto the data base
*   **When** they go to maintaince screen
*   **Then** they can edit a project role assignment

#### Scenario: Lower level employee tries to edit a project role assignment
*   **Given** the employee logs onto the data base
*   **When** they go to maintaince screen
*   **Then** they can't access the mainaince screen for project role assignments

### US-10.3: Archiving a project role assignment

#### Scenario: A clerk or high level employee tries to archive a project role assignment
*   **Given** the employee logs onto the data base
*   **When** they go to maintaince screen
*   **Then** they can edit a project role assignment

#### Scenario: Lower level employee tries to archive a project role assignment
*   **Given** the employee logs onto the data base
*   **When** they go to maintaince screen
*   **Then** they can't access the mainaince screen for project role assignments

---

## Data Ownership

- The project manager manages the different project role assignments for the project

---

## API Requirements

- The system MUST support information to be added
- The system MUST support information to be edited
- The system MUST support information to be archived
- The system MUST limit only to a clerk or high level to be able to maintain the project role assignments

---

## Screen Requirements

- maintaining project role assignments screen has a create project role assignment
- maintaining project role assignments screen has a edit project role assignment button
- maintaining project role assignments screen has a archive project role assignment
- maintaining project role assignments screen has a list of all project role assignments in a project
- maintaining project role assignments screen allows for the maintaince of each project role assignment

---

## Definition of Done

- All users stories are completed
- All the information in the table can be maintained
- Only the clerks and high level employees can edit the information

---

## Out of Scope

- Managing information not listed in the table
- Managing payment
- Managing invoices
- Managing employees
- Managing the company

---