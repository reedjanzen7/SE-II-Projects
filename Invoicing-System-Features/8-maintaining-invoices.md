# Feature: maintaining invoices

**Feature ID:** 8
**Branch pattern:** `feature/8-mainaining-invoices`  
**Status:** Draft  
**Created:** 11/26/2026 
**Input:** This feature is for maintaining invoices, which are sent to the customers to let them know what has gotten done.
**Depends on:** [4-maintaining-projects](4-maintaining-projects.md), [3-maintaining-customers](3-maintaining-customers.md)

---

## User Stories

### US-8.1: Generating a invoice
**As a** project manager
**I want to** be able to generate a invoice using approved project time
**So that** the company can send a invoice to the customer, so they know what they need to pay for

**Priority:** P1  
**Independent test:** invoices need to be able to be generated so customers know what they need to pay for
**Acceptance scenarios:** see US-8.1 under Acceptance Criteria

### US-8.2: Editing a invoice
**As a** clerk or project manager
**I want to** be able to edit a pending invoice
**So that** the customer gets the most accurate information

**Priority:** P1  
**Independent test:** if their is a mistake an a invoice, it needs to be able to get fixed
**Acceptance scenarios:** see US-8.2 under Acceptance Criteria

### US-8.3: Archiving old invoices 
**As a** clerk or higher level employee  
**I want to** be able to archive old invoices
**So that** the company can hide older invoices that will not need to be looked at often

**Priority:** P1  
**Independent test:** After projects are done, invoices may want to be archiving, hiding them unless they are needed
**Acceptance scenarios:** see US-8.3 under Acceptance Criteria

### US-8.4: Approving invoices 
**As a** clerk or higher level employee  
**I want to** be able to approve invoices
**So that** the customer can a invoice with information on the project
**And** the approved invoice will get sent too the customer

**Priority:** P1  
**Independent test:** Invoices need to be checked that the information the customer gets is accurate.
**Acceptance scenarios:** see US-8.4 under Acceptance Criteria

---

## Requirements

### Functional Requirements

- **FR-001**: System MUST be able to maintain the invoices 
- **FR-002**: All users MUST NOT be able to maintain invoices
- **FR-003**: System MUST be able to generate a invoices based off approved project time
- **FR-004**: Project Managers and clerks MUST be able to edit non-approved invoices

---

## Assumptions

- The invoicing company has a way to manage paying employees
- The invoices should be patially generated off approved project time
- Invoices need to be double checked to get approved so customers get accurate information

---

## Edge Cases

- Empty required field → Alerts the user and requests a new input
- Cross-user access → they aren't able to access the page
- Duplicate / invalid input → prompt info to be re-written

---

## Success Criteria

- **SC-001**: Every Gherkin scenario has at least one automated test before merge
- **SC-002**: Generated invoices follows the correct format.
- **SC-003**: The correct roles can maintain invoices in the correct ways

---

## Key Entities

- **status**: Where the invoices is at in the progress

---

## Data Model Requirements

### `invoice` table
| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `number` | int | generated automatically |
| `date` | date | generated automatically |
| `term` | int | generated automatically |
| `customerId` | int | generated automatically |
| `projectId` | int | generated automatically |
| `status` | pending, approved, or invoiced | updated as invoice is maintained |


### Associations
- customer : The customer the invoice is for
- project : The project the invoice is for

---

## Acceptance Criteria

### US-8.1: Generating a invoice

#### Scenario: Project manager generates a invoice
*   **Given** the project manager logs onto the data base
*   **When** they go to generate the invoice
*   **Then** they can generate it

#### Scenario: Lower level employee tries to generate a invoice
*   **Given** the employee logs onto the data base
*   **When** they go to generate the invoice
*   **Then** they can't go to generate the invoice

### US-8.2: Editing a invoice

#### Scenario: Project manager or clerk edits a invoice a non approved or invoiced invoice
*   **Given** they log onto the data base
*   **When** they go to edit the invoice
*   **Then** they can go the edit screen

#### Scenario: Lower level employee tries to edit a invoice
*   **Given** the employee logs onto the data base
*   **When** they go to edit the invoice
*   **Then** they can't go to the page to edit the invoice

### US-8.3: Archiving old invoice

#### Scenario: Clerk archives old invoice
*   **Given** the clerk is clearing out old invoices
*   **When** they go to archive a invoice
*   **Then** they can archive it

#### Scenario: Lower level employee tries to archives old invoice
*   **Given** the employee is trying to clearing out old invoices
*   **When** they go to archive a invoice
*   **Then** they can't get to the page to archive the invoices

### US-8.4: Approving invoices 

#### Scenario: Clerk approves invoice
*   **Given** the clerk is trying to approve invoices
*   **When** they go read over the invoice to check for mistakes
*   **Then** they can approve it

#### Scenario: Lower level employee tries to approve invoice
*   **Given** the employee is trying to approve invoices
*   **When** they go to view the invoices
*   **Then** they can't submit them as approved

---

## Data Ownership

- The project managers own pending invoices
- The company owns approved and invoiced invoices

---

## API Requirements

- The system MUST support invoice information to be generated
- The system MUST support invoice information to be edited
- The system MUST support invoice information to be archived
- The system MUST limit generating invoices to only project managers and higher level employees
- The system MUST limit approving invoices to only clerks and higher level employees

---

## Screen Requirements

#### For project managers
- maintaining invoices screen has a generate invoice button
- maintaining invoices screen has a edit invoice for all invoice in that project that are pending
- maintaining invoices screen has a list of all the invoices for that project

#### For clerks and higher level employees
- maintaining invoices screen has a approve button
- maintaining invoices screen has a generate invoice button
- maintaining invoices screen has a edit invoice for all invoice in that project that are not invoiced
- maintaining invoices screen has a archive invoice button for invoice in that project
- maintaining invoices screen has a list of all the invoices for that project
- maintaining invoices screen allows for the maintaince of each invoice

---

## Definition of Done

- All users stories are completed
- All the information in the table can be maintained
- Invoices can be generated in the correct format

---

## Out of Scope

- Managing information not listed in the table
- Managing payment
- Managing customers
- Managing employees
- Managing the company

---