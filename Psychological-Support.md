

This page describes the Psychological Support feature in HealthPal.  
The feature provides structured support groups and secure anonymous communication between patients and doctors, with a strong focus on privacy.

---

## Feature Overview
The support module offers two complementary services:

- **Doctor-moderated support groups** for psychological and emotional assistance.
- **Anonymous one-to-one chat sessions** between patients and doctors.

The feature is designed to protect patient identity while still enabling professional medical support.

---

## Data Models (Used by this Feature)

### SupportGroup
Represents a psychological support group moderated by a doctor.

Key characteristics:
- Each group has a name and description.
- Groups are moderated by a verified doctor.
- An optional online meeting link can be provided.
- Used to organize group-based psychological support.

---

### AnonymousChatSession
Represents a private chat session between a patient and a doctor.

Key characteristics:
- Uses a **UUID as the primary key** instead of numeric IDs.
- UUID usage prevents session enumeration and improves privacy.
- Each session links exactly one patient and one doctor.
- Session status is tracked (`ACTIVE` or `ENDED`).

---

### AnonymousChatMessage
Represents individual messages within a chat session.

Key characteristics:
- Messages are linked to a specific session.
- Each message records the sender and timestamp.
- Messages are ordered chronologically by time.
- Sender identity is stored internally but not exposed publicly.

---

## Roles Involved
The Psychological Support feature involves the following roles:

- **Patient**
  - Can start anonymous chat sessions.
  - Can send and receive messages within their own sessions.

- **Doctor**
  - Can moderate support groups.
  - Can participate in anonymous chat sessions assigned to them.

---

## Security & Access Control
Strict access control rules are enforced in this feature:

- **Starting anonymous chats**
  - Restricted to patients only (`IsPatientUser`).

- **Sending and viewing chat messages**
  - Allowed only if the authenticated user is a participant in the session
    (either the session’s patient or doctor).

- **Support groups**
  - Visible only to authenticated users.

These checks ensure that no user can access or interfere with sessions they are not part of.

---

## API Endpoints (As Implemented)

### (7.1) List Support Groups
**GET** `/api/v1/support/groups/`

Purpose:
- Returns all available support groups.
- Requires authentication.

---

### (7.2) Start Anonymous Chat Session (Patient Only)
**POST** `/api/v1/support/chat/start/`

Purpose:
- Allows a patient to start a new anonymous chat session.

Implementation detail:
- The system automatically assigns the **first available verified doctor**.
- The patient does not select the doctor manually.

Security:
- Patient-only access enforced by permissions.

---

### (7.3) View and Send Chat Messages
**GET / POST** `/api/v1/support/chat/{session_id}/messages/`

Purpose:
- GET: Retrieve all messages for a specific chat session.
- POST: Send a new message within the session.

Important security check:
- The system verifies that the authenticated user is
  either the session’s patient or the session’s doctor.
- Unauthorized users are explicitly denied access.

---

## Privacy & Design Decisions
Several critical privacy-focused decisions are reflected in the code:

- UUIDs are used instead of numeric IDs to prevent guessing session identifiers.
- Patient identity is hidden in public API responses.
- Chat participation is strictly limited to session members.
- Message ordering is enforced at the database level.

These measures ensure safe and confidential psychological support.

---

## Feature Integration
The Psychological Support feature integrates with:
- User Management (for role identification).
- Consultations (shared doctor and patient profiles).

Despite integration, the module remains logically independent to protect sensitive data.

---
