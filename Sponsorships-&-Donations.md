
This page describes the Sponsorships and Donations feature in HealthPal.  
The feature enables patients to request medical sponsorship cases, allows donors to contribute financially, and ensures transparency through expense receipts.

---

## Feature Overview
The sponsorship module is built around the concept of **verified medical cases** that require financial support.

The workflow consists of:
- Patients requesting new sponsorship cases.
- Public viewing of verified cases.
- Donors contributing to specific cases.
- Public transparency through expense receipts.

---

## Roles Involved
This feature enforces role-based access strictly through permissions:

- **Patient**
  - Can request the creation of a new sponsorship case.

- **Donor**
  - Can donate to existing verified cases.

- **Public Users**
  - Can view verified cases and their transparency data.

---

## Data Models (Used by this Feature)
The feature relies on the following models:

- **SponsorshipCase**
  - Represents a medical case that requires funding.
  - Only cases marked as `is_verified=True` are visible to the public.

- **ExpenseReceipt**
  - Represents financial receipts linked to a sponsorship case.
  - Used to ensure transparency in fund usage.

(Donation data is handled via the donation serializer and linked to both the donor and the case.)

---

## Security & Permissions
The following permission rules are enforced in the code:

- **POST sponsorship case**
  - Restricted to patients only (`IsPatientUser`).

- **POST donation**
  - Restricted to donors only (`IsDonorUser`).

- **GET requests**
  - Public access is allowed for viewing verified cases and transparency data.

This ensures clear separation of responsibilities and prevents unauthorized actions.

---

## API Endpoints (As Implemented)

### (3.1) List Verified Sponsorship Cases
**GET** `/api/v1/sponsorship/cases/`

Purpose:
- Returns all sponsorship cases that are marked as verified.
- Accessible to everyone.

Implementation details:
- Filters cases using `is_verified=True`.

---

### (3.2) Create a New Sponsorship Case (Patient Only)
**POST** `/api/v1/sponsorship/cases/`

Purpose:
- Allows a patient to request the creation of a new sponsorship case.

Security:
- Patient-only (`IsPatientUser`).

Implementation detail:
- The case is automatically linked to the authenticated patient using:
  - `patient=self.request.user.patient_profile`

---

### (3.3) Retrieve Sponsorship Case Details
**GET** `/api/v1/sponsorship/cases/{id}/`

Purpose:
- Returns detailed information about a single verified case.
- Includes aggregated donation-related data via the serializer.

Security:
- Public access allowed.

---

### (3.4) Donate to a Sponsorship Case (Donor Only)
**POST** `/api/v1/sponsorship/cases/{id}/donate/`

Purpose:
- Allows a donor to donate to a specific sponsorship case.

Security:
- Donor-only (`IsDonorUser`).

Important implementation detail:
- The case ID is extracted from the URL and injected into the request data.
- This prevents donors from manually tampering with the case ID in the request body.

---

### (3.5) View Transparency Receipts
**GET** `/api/v1/sponsorship/cases/{id}/transparency/`

Purpose:
- Displays all expense receipts related to a specific sponsorship case.
- Ensures financial transparency.

Security:
- Public access allowed.

---

## Implementation Notes & Design Decisions
Several important design choices are reflected directly in the code:

- Only **verified cases** are publicly visible.
- Case ownership is enforced automatically on creation.
- Donations are strictly donor-only actions.
- Financial transparency is treated as a public concern.
- URL-based case identification simplifies donation requests and reduces user errors.

---

## Swagger Documentation
All endpoints related to sponsorships and donations are documented in Swagger.


---
