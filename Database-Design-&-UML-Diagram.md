

This page describes the database design used in the HealthPal system and explains how data is structured and related across different modules.

The system uses a **relational database** to ensure data consistency, integrity, and clear relationships between entities.

---

## Database Technology

HealthPal uses **MySQL** as the primary relational database.

Reasons for choosing MySQL:
- Strong support for relational data.
- Reliability and consistency for healthcare-related information.
- Full compatibility with Django ORM.
- Support for foreign keys and transactional integrity.

All database interactions are handled through **Django ORM**, ensuring abstraction from raw SQL queries.

---

## Database Design Approach

The database design follows these principles:

- **Separation of concerns:**  
  Each feature has its own set of models.

- **Normalized structure:**  
  Data is organized to avoid redundancy.

- **Clear relationships:**  
  Explicit one-to-one and one-to-many relations are used where appropriate.

- **Security and privacy:**  
  Sensitive data is not duplicated and is accessed only through authorized layers.

---

## Core Entities Overview

The database schema includes the following core entities across the system:

- User  
- PatientProfile  
- DoctorProfile  
- Consultation  
- DoctorAvailabilitySlot  
- SponsorshipCase  
- ExpenseReceipt  
- InventoryItem  
- InventoryRequest  
- NGO  
- HealthGuide  
- HealthAlert  
- Webinar  
- SupportGroup  
- AnonymousChatSession  
- AnonymousChatMessage  

Each entity is represented as a Django model and mapped to a relational table.

---

## Key Relationships (From the Code)

### User ↔ Profiles

- A **User** can be linked to:
  - One `PatientProfile`
  - One `DoctorProfile`
- Profiles store role-specific data and are separated from authentication data.

---

### Doctor ↔ Availability Slots

- A **DoctorProfile** can have multiple availability slots.
- Each slot belongs to exactly one doctor.
- Slots are uniquely identified by `(doctor, start_time, end_time)`.

---

### Consultation ↔ Availability Slot

- Each **Consultation** is linked to exactly one availability slot.
- A **One-to-One** relationship ensures that a slot cannot be booked more than once.

---

### SponsorshipCase ↔ ExpenseReceipt

- A **SponsorshipCase** can have multiple expense receipts.
- Each **ExpenseReceipt** belongs to one sponsorship case.
- This relationship supports financial transparency.

---

### InventoryItem ↔ InventoryRequest

- An **InventoryItem** can be requested multiple times.
- Each **InventoryRequest** is linked to:
  - One inventory item
  - One patient

---

### Anonymous Chat Relationships

- An **AnonymousChatSession** links:
  - One patient
  - One doctor
- An **AnonymousChatSession** can have multiple messages.
- Messages are ordered chronologically by timestamp.

---

## UUID Usage for Privacy

For anonymous chat sessions, **UUIDs** are used as primary keys instead of incremental numeric IDs.

Benefits:
- Prevents guessing or enumerating session identifiers.
- Enhances privacy for sensitive psychological support interactions.

---

## UML Diagram

The UML diagram provides a visual representation of the database schema and entity relationships.

It illustrates:
- Core entities
- Foreign key relationships
- One-to-one and one-to-many mappings
- Separation between authentication data and domain data

📌 **UML Diagram:**  
![Healthcare Platform Entity-2025-12-12-211522](https://github.com/user-attachments/assets/e453e832-3fe3-4a4b-abb9-3aed031297c6)


---

## Design Notes

- All relationships are explicitly defined at the model level.
- Referential integrity is enforced by the database.
- The schema is designed to support future extensions without breaking existing data.
