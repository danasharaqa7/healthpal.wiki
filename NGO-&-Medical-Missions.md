

This page describes the NGO feature in HealthPal.  
It focuses on managing NGOs and their role in coordinating medical-related activities within the system.

---

## Feature Overview
The NGO module provides a structured way to represent non-governmental organizations involved in healthcare support.

NGOs act as trusted entities that:
- Are registered and managed within the system.
- Participate in coordinating medical missions and services.
- Integrate with other features such as inventory and sponsorships.

---

## Data Models (Used by this Feature)

### NGO
Represents a non-governmental organization in the system.

Key characteristics:
- Each NGO has identifying information such as name and description.
- NGOs are stored as a dedicated model rather than being embedded into users.
- This allows clear separation between individuals and organizations.

---

## Roles Involved
The NGO feature interacts with the following roles:

- **NGO Users**
  - Represent organizations participating in healthcare activities.
  - Access NGO-related data through authenticated endpoints.

- **Public Users**
  - Can view NGO-related information where allowed.

---

## Security & Access Control
Access control for this feature is handled using Django REST Framework permissions.

Key behaviors enforced by the code:
- Read operations are controlled through API-level permissions.
- Modification operations are restricted to authenticated users where applicable.
- NGO data integrity is preserved by preventing unauthorized modifications.

---

## API Endpoints (As Implemented)

### (5.1) List NGOs
**GET** `/api/v1/ngos/`

Purpose:
- Returns a list of NGOs registered in the system.
- Used to display participating organizations.

---

### (5.2) Retrieve NGO Details
**GET** `/api/v1/ngos/{id}/`

Purpose:
- Returns detailed information about a specific NGO.
- Useful for viewing organization-level data.

---

## Implementation Notes & Design Decisions
Important design choices reflected in the implementation:

- NGOs are modeled as first-class entities, not as user roles.
- This allows one NGO to coordinate multiple activities across the system.
- The design supports future expansion such as:
  - Linking NGOs to inventory fulfillment.
  - Associating NGOs with sponsorship cases.
  - Managing NGO-led medical missions.

---

## Feature Integration
The NGO feature integrates with:
- **Inventory Management** for fulfilling patient requests.
- **Sponsorships** for managing and utilizing donated funds.

This modular design keeps NGO logic centralized and reusable across the system.

---
