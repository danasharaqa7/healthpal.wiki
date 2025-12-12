

This page describes the Inventory Management feature in HealthPal.  
The feature enables managing medical items, tracking available quantities, and handling patient requests through NGOs.

---

## Feature Overview
The inventory module is designed to support a **centralized medical inventory** that can be accessed and managed by authorized users.

The main goals of this feature are:
- Tracking available medical items.
- Allowing patients to request items they need.
- Enabling NGOs to manage and fulfill those requests.

---

## Data Models (Used by this Feature)
The inventory feature is implemented using the following core models:

- **InventoryItem**
  - Represents a medical item available in the system.
  - Stores item name, description, and quantity information.

- **InventoryRequest**
  - Represents a patient request for a specific inventory item.
  - Links the request to both the patient and the requested item.
  - Tracks the request status.

These models allow clear separation between item availability and patient demand.

---

## Roles Involved
The following roles interact with the inventory system:

- **Patient**
  - Can create inventory requests for needed medical items.
  - Can view their own requests.

- **NGO**
  - Can view inventory requests.
  - Responsible for fulfilling and managing requests.

- **Public / Authenticated Users**
  - Can view available inventory items (read-only access).

---

## Security & Permissions
Access control is enforced using custom permission classes:

- Patients are restricted to creating requests for themselves.
- NGOs are authorized to manage and process inventory requests.
- Unauthorized users are prevented from modifying inventory data.

These rules ensure that inventory data is protected and used correctly.

---

## API Endpoints (As Implemented)

### (4.1) List Inventory Items
**GET** `/api/v1/inventory/items/`

Purpose:
- Returns a list of all available inventory items.
- Intended for viewing item availability.

---

### (4.2) Create Inventory Request (Patient Only)
**POST** `/api/v1/inventory/requests/`

Purpose:
- Allows a patient to request a specific inventory item.
- The request is automatically linked to the authenticated patient.

Security:
- Restricted to patient users via permissions.

---

### (4.3) View Inventory Requests
**GET** `/api/v1/inventory/requests/`

Purpose:
- Returns inventory requests based on user role:
  - Patients see their own requests.
  - NGOs see requests assigned to them or available for fulfillment.

---

## Implementation Notes & Design Decisions
Important design considerations reflected in the code:

- Inventory items and requests are modeled as separate entities.
- Patient identity is automatically derived from the authenticated user.
- Request handling is role-restricted to prevent misuse.
- The feature is designed to support future extensions such as:
  - Request status tracking
  - Partial fulfillment
  - Inventory analytics

---

## Feature Integration
The Inventory Management feature integrates with:
- User Management (for role identification).
- NGO Module (for fulfillment and coordination).

This ensures smooth interaction between patients, NGOs, and available resources.

---
