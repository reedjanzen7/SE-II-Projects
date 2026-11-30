# Feature: maintaining invoice line items

**Feature ID:** 9
**Branch pattern:** `feature/9-mainaining-invoice-line-items`  
**Status:** Draft  
**Created:** 11/29/2026 
**Input:** This feature is for maintaining invoice line items, which are are the parts of the invoice that explain what was done.
**Depends on:** [8-maintaining-invoices](8-maintaining-invoices.md)

---

## User Stories

### US-9.1: Creating a invoice line item
**As a** project manager
**I want to** be able to creating a invoice line item using the approved project time
**So that** the company can send a invoice create a invoice for the customer

**Priority:** P1  
**Independent test:** The customer needs to know what was done and what they are paying for based off project time
**Acceptance scenarios:** see US-9.1 under Acceptance Criteria

### US-9.2: Editing a invoice line item
**As a** clerk or project manager
**I want to** be able to edit a invoice line item
**So that** the company can send a accurate invoice for the customer

**Priority:** P1  
**Independent test:** The customer needs to know what was done and what they are paying for based off project time
**Acceptance scenarios:** see US-9.2 under Acceptance Criteria

### US-9.3: Archiving invoice line items from invoice
**As a** project manager, clerk or higher level employee  
**I want to** be able to archive invoice line items from a invoice
**So that** the company can create a accurate invoice for the customer

**Priority:** P1  
**Independent test:** The customer needs to know what was done and what they are paying for based off project time
**Acceptance scenarios:** see US-9.3 under Acceptance Criteria

---

## Requirements

### Functional Requirements

- **FR-001**: System MUST be able to maintain the invoice line items
- **FR-002**: All users MUST NOT be able to maintain invoice line items
- **FR-003**: System MUST be able to generate a starting invoice line item based off approved project time
- **FR-004**: Project Managers and clerks MUST be able to maintain these invoice line items

---

## Assumptions

- The invoicing company has a way to manage paying employees
- The invoice line items should be patially generated off approved project time
- Invoice line items need to be double checked to when whole invoice is being approved

---

## Edge Cases

- Empty required field → Alerts the user and requests a new input
- Cross-user access → they aren't able to access the page
- Duplicate / invalid input → prompt info to be re-written

---

## Success Criteria

- **SC-001**: Every Gherkin scenario has at least one automated test before merge
- **SC-002**: Generated invoice line items follows the correct format.
- **SC-003**: The correct roles can maintain invoice line items in the correct ways

---

## Key Entities

- **description**: What was done in this invoice line item

---

## Data Model Requirements

### `invoiceLineItem` table
| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `invoiceId` | int | generated automatically |
| `type` | service, expense | generated automatically |
| `date` | date | generated automatically |
| `description` | string | must be added |
| `quantity` | int | generated automatically |
| `rate` | cost | generated automatically (may need to be updated) |
| `total` | cost | updated as invoice is maintained (may need to be updated) |


### Associations
- invoice : The whole invoice where multiple invoice line items are stored

---

## Acceptance Criteria

### US-9.1: Creating a invoice line item

#### Scenario: Project manager creates a invoice line item
*   **Given** the project manager logs onto the data base
*   **When** they go to generate the invoice
*   **Then** they can create one

#### Scenario: Lower level employee tries to create a invoice line item
*   **Given** the employee logs onto the data base
*   **When** they go to create the invoice line item
*   **Then** they can't go to create one

### US-9.2: Editing a invoice line item

#### Scenario: Project manager or clerk edits a invoice line item
*   **Given** they log onto the data base
*   **When** they go to edit the invoice line item
*   **Then** they can go the edit the information for the invoice line item

#### Scenario: Lower level employee tries to edit a invoice line item
*   **Given** they log onto the data base
*   **When** they go to edit the invoice line item
*   **Then** they can't edit it

### US-9.3: Archiving invoice line items from invoice

#### Scenario: Clerk archives a invoice line item
*   **Given** the clerk is needs to remove a in acurrate invoice line item
*   **When** they go to archive a invoice line item
*   **Then** they can archive it

#### Scenario: Lower level employee tries to archives a invoice line item
*   **Given** the employee is trying to archive a invoice line item
*   **When** they go to archive it
*   **Then** they can't they can't archive it

---

## Data Ownership

- The project managers owns invoice line items that are in a pending invoices
- The company owns invoice line items that are in approved and invoiced invoices

---

## API Requirements

- The system MUST support invoice line items information to be created
- The system MUST support invoice line items information to be edited
- The system MUST support invoice line items information to be archived
- The system MUST limit creating invoices to only project managers and higher level employees

---

## Screen Requirements

#### For project managers
- maintaining invoice line items screen has a create invoice line item button
- maintaining invoice line items screen has a edit invoice line item button for all invoice line item in that invoice
- maintaining invoice line items screen has a list of all the invoice line items for that invoice

#### For clerks and higher level employees
- maintaining invoice line items screen has a create invoice line item button
- maintaining invoice line items screen has a edit invoice line item for all invoice line item in that invoice
- maintaining invoice line items screen has a archive invoice line item button for all the invoice line item in that invoice
- maintaining invoice line items screen has a list of all the invoice  line items in that invoice
- maintaining invoice line items screen allows for the maintaince of each invoice line items

---

## Definition of Done

- All users stories are completed
- All the information in the table can be maintained
- Invoice line items can be created in the correct format

---

## Out of Scope

- Managing information not listed in the table
- Managing payment
- Managing customers
- Managing employees
- Managing the company

---