

This page describes the Medical Consultations feature in HealthPal.  
It allows patients to book consultations with verified doctors using a slot-based scheduling system.

---

## Feature Overview
The consultations module is built around two main concepts:
- **Verified Doctors Listing** (public doctor directory).
- **Slot-Based Booking** (patients book a specific available time slot).

The system also supports **low-bandwidth consultation modes** (Audio-only and Messaging) in addition to Video.

---

## Data Model (What we store)
The module relies on two main models:

### DoctorAvailabilitySlot
Represents an available time window created for a doctor.

Key rules implemented in the model:
- **No duplicate slots for the same doctor/time** using `unique_together (doctor, start_time, end_time)`.
- Slots are always ordered by `start_time`.
- Only **unbooked** slots are visible to users when fetching availability.

### Consultation
Represents the actual booking between a patient and a doctor.

Key implementation details:
- A consultation links to a slot using a **OneToOne relationship**:
  - This guarantees the same slot can be booked **only once**.
- Consultation has a **status** with choices:
  - `BOOKED`, `COMPLETED`, `CANCELLED`
- Consultation has a **type** (low bandwidth design):
  - `VIDEO` (default), `AUDIO_ONLY`, `MESSAGING`

---

## Security & Permissions (Enforced by code)
The module uses custom DRF permissions:

- **IsPatientUser**
  - Allows only authenticated users who have `patient_profile`.
  - Used to restrict booking to patients only.

- **IsDoctorUser**
  - Allows only authenticated users who have `doctor_profile`.
  - (Defined in this module, ready for use when doctor-only actions exist.)

Important behavior:
- **GET availability requires authentication** (`IsAuthenticated`)
- **GET consultations (“my appointments”) requires authentication**
- **POST consultation (booking) is patient-only** (`IsPatientUser`)

---

## API Endpoints (As implemented)

### (2.1) List Verified Doctors
**GET** `/api/v1/doctors/`

Purpose:
- Returns a public list of **verified doctors only** (`is_verified=True`).
- Accessible to everyone (`AllowAny`).

Output details:
- Uses a safe nested serializer for user info:
  - Only public fields (first/last name).
- Includes doctor fields:
  - `specialty`, `is_international`, `is_verified`, and `languages`.

---

### (2.2) List Available Slots for a Doctor
**GET** `/api/v1/doctors/<doctor_id>/availability/`

Purpose:
- Returns only **available slots** for a specific doctor:
  - Filters by `doctor_id`
  - Returns only `is_booked=False`

Security:
- Requires authentication (`IsAuthenticated`).

---

### (2.3) List My Consultations (Patient or Doctor)
**GET** `/api/v1/consultations/`

Purpose:
- Returns only the consultations of the logged-in user:
  - If user is a **patient** → returns consultations where `patient=user.patient_profile`
  - If user is a **doctor** → returns consultations where `doctor=user.doctor_profile`
  - Otherwise → empty list

Security:
- Requires authentication (`IsAuthenticated`).

---

### (2.4) Book a New Consultation (Patient Only)
**POST** `/api/v1/consultations/`

Purpose:
- Patient books a consultation by sending:
  - `availability_slot_id` (required)
  - `consultation_type` (optional; default VIDEO)

Security:
- Patient-only (`IsPatientUser`).

---

## Booking Validation “Tricks” (Important Implementation Details)
The booking flow includes multiple safeguards:

- The serializer **validates slot existence**:
  - If slot id does not exist → validation error.
- The serializer **validates slot availability**:
  - If `is_booked=True` → validation error (“slot was booked”).
- The serializer stores the validated slot temporarily in:
  - `data['slot_object']`
  - to reuse it in `create()` cleanly.
- The database design also prevents double booking:
  - The `Consultation.availability_slot` is **OneToOne**.

These mechanisms ensure booking integrity and prevent race-condition style double booking in normal usage.

---

## Swagger Documentation
All endpoints are available in Swagger after running the project:

**Swagger UI:**  
http://localhost:8001/swagger/

---
