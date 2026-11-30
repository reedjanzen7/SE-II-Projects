# Feature: maintaining project time

**Feature ID:** 7
**Branch pattern:** `feature/7-mainaining-project-time`  
**Status:** Draft  
**Created:** 11/25/2026 
**Input:** This feature is for maintaining the time spent on a project.
**Depends on:** [3-maintaining-projects](3-maintaining-projects.md), [10-maintaining-project-role-assignments](10-maintaining-project-role-assignments.md)

---

## User Stories

### US-7.1: Adding project time
**As a** employee
**I want to** be able to add project time
**So that** the company can accurately keep track of work spent and done on a project

**Priority:** P1  
**Independent test:** The company needs accurately know how much time was spent on a project to charge cost correctly
**Acceptance scenarios:** see US-7.1 under Acceptance Criteria

### US-7.2: Editing project time
**As a** employee
**I want to** be able to edit project time
**So that** the company can accurately keep track of work spent and done on a project

**Priority:** P1  
**Independent test:** The company needs accurately know how much time was spent on a project to charge cost correctly
**Acceptance scenarios:** see US-7.2 under Acceptance Criteria

### US-7.3: Removing project time 
**As a** employee
**I want to** be able to remove project time
**So that** the company can accurately keep track of work spent and done on a project

**Priority:** P1  
**Independent test:** The company needs accurately know how much time was spent on a project to charge cost correctly
**Acceptance scenarios:** see US-7.3 under Acceptance Criteria

### US-7.4: Approving or denying project time
**As a** project manager
**I want to** be able to approve or deny an employees project time
**So that** the employees can have a accurate tract of project time so that invoices look correct

**Priority:** P1  
**Independent test:** The company needs accurately know how much time was spent on a project to charge cost correctly in invoice
**Acceptance scenarios:** see US-7.4 under Acceptance Criteria

---

## Requirements

### Functional Requirements

- **FR-001**: System MUST be able to maintain the project times 
- **FR-002**: All users MUST be able to maintain their project time
- **FR-003**: If time is not submited, system MUST send an email to the employee to remind them.

---

## Assumptions

- The invoicing company has a way to manage paying employees
- Employees won't forget the work they have done
- Project manager must be able to approve their time

---

## Edge Cases

- Empty required field → Alerts the user and requests new input
- Cross-user access → they aren't able to access the maintaining that users project time
- Duplicate / invalid input → prompt info to be re-written

---

## Success Criteria

- **SC-001**: Every Gherkin scenario has at least one automated test before merge
- **SC-002**: Everyone can see their own project role
- **SC-003**: Employees or managers can only edit their own time or people under them

---

## Key Entities

- **hours**: The time they have worked on the project

---

## Data Model Requirements

### `project_time` table
| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `projectId` | int | added manually | 
| `date` | date | added manually | 
| `hours` | int | added manually | 
| `project_role_assignmentId` | int | added manually | 
| `inv_Line_itemId` | int | added manually | 
| `status` | statuc type | set to entered, approved or denayed | 


### Associations
- project_role_assignment :This has the employee and project role information in it
- project : The project this project time is for

---

## Acceptance Criteria

### US-7.1: Adding project time

#### Scenario: A employee logs on to add their time
*   **Given** the employee logs onto the data base
*   **When** they go to add their time
*   **Then** they can add it and submit it to get approved

#### Scenario: A employee tries to add someone elses time
*   **Given** the employee logs onto the data base
*   **When** they go to to the screen to add someones elses time
*   **Then** they can only add their own time

### US-7.2: Editing project time

#### Scenario: A employee logs on to edit their time
*   **Given** the employee logs onto the data base
*   **When** they go to edit their time
*   **Then** they can edit it and re-submit it to get approved

#### Scenario: A employee tries to edit someone elses time
*   **Given** the employee logs onto the data base
*   **When** they go to to the screen to edit someones elses time
*   **Then** they can only edit their own time

### US-7.3: Removing project time

#### Scenario: A employee logs on to remove their time after making a mistake
*   **Given** the employee logs onto the data base
*   **When** they go to delete their time
*   **Then** they can remove it and make a new one

#### Scenario: A employee tries to remove someone elses time
*   **Given** the employee logs onto the data base
*   **When** they go to to the screen to delete someones elses time
*   **Then** they can only delete their own time

### US-7.4: Approving or denying project time

#### Scenario: Project manager tries to approve/deny project time
*   **Given** the project manager logs onto the data base
*   **When** they go to go through and approve or deny employees project times
*   **Then** it will notify the employees if they need to redo it

#### Scenario: Non project manager tries to approve/deny project time
*   **Given** the employee logs onto the data base
*   **When** they go to to the screen to approve/deny someones project time
*   **Then** they can only see the status of their own project time
---

## Data Ownership

- The employees own their own project time
- Project managers own submitted project times so they can approve them

---

## API Requirements

- The system MUST support information to be added
- The system MUST support information to be edited
- The system MUST support information to be removed
- The system MUST limit only to editing their own time, or if they are a project manager, only employees under them

---

## Screen Requirements

#### For all employees
- employee project time screen has a add project time button
- employee project time screen has a edit button for denyed or entered project times
- employee project time screen has a list of all the project times for that the employee has submitted

#### For project managers
- maintaining project time screen has a add project time button for all project times in that project
- maintaining project time screen has a edit button for all project times in that project
- maintaining project time screen has a archive project time button for each project time in that project
- maintaining project time screen has a list of all the project times for that project
- maintaining project time screen allows for the maintaince of each project time

---

## Definition of Done

- All users stories are completed
- All the information in the table can be maintained
- The correct people can maintain the correct information
- Project managers can approve or deny submitted project times

---

## Out of Scope

- Managing information not listed in the table
- Managing payment
- Managing invoices
- Managing employees
- Managing the company

---