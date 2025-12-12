
This page explains the architectural structure of the HealthPal system and the key design decisions made during development.  
The goal is to clarify *how* and *why* the system was designed in this way, beyond simply listing implemented features.

---

## Overall System Architecture
HealthPal is designed as a **backend-only RESTful API system**.  
The system is client-independent, meaning it can be consumed by web applications, mobile applications, or external services without modification.

The backend is structured as a collection of **modular Django applications**, where each core feature is implemented as a separate app.  
This approach improves maintainability, scalability, and parallel development among team members.

---

## Layered Architecture
HealthPal follows a **Layered Architecture** pattern with a clear separation of responsibilities.

The system is structured into the following logical layers:

- **Presentation Layer**  
  Implemented using Django REST Framework views.  
  Responsible for handling HTTP requests, routing, and returning API responses.

- **Business Logic Layer**  
  Implemented primarily in serializers and application logic.  
  Handles validation, workflows, and feature-specific rules.

- **Data Access Layer**  
  Implemented using Django ORM.  
  Responsible for interacting with the relational database and abstracting raw SQL queries.

- **Security (Cross-Cutting Layer)**  
  Security is implemented as a cross-cutting concern across all layers using:
  - Role-Based Access Control (RBAC)
  - Custom permission classes  
  This ensures that access rules are consistently enforced throughout the system.

The database itself is accessed only through the Data Access Layer and is not directly exposed to higher layers.

---

## Key Design Decisions
Several important design decisions were made to improve security, scalability, and clarity:

- **Django & DRF** were chosen for their robustness, security features, and rapid API development capabilities.
- **MySQL** was selected as a reliable relational database suitable for structured healthcare data.
- **Feature-based Django apps** were used instead of a monolithic structure to support modular growth.
- **UUIDs** were used for anonymous chat sessions to prevent session enumeration and enhance privacy.
- **Docker & Docker Compose** were used to ensure environment consistency and simplify deployment.

Each decision was made to align with real-world backend engineering practices.

---

## Modular Feature-Based Design
Each core functionality in HealthPal is implemented as an independent Django application.

Examples include:
- `users`
- `consultations`
- `sponsorships`
- `inventory`
- `ngo`
- `education`
- `support`

This design enables:
- Clear separation of concerns
- Easier testing and debugging
- Future feature expansion without affecting existing modules

---

## Security & Access Control
HealthPal implements **Role-Based Access Control (RBAC)** to manage user permissions.

Security mechanisms include:
- Custom user roles (Patient, Doctor, Donor, NGO, Admin)
- Feature-level permission classes (e.g., patient-only or doctor-only actions)
- Authentication enforced using Django REST Framework permissions

Sensitive features such as medical consultations and anonymous chats are protected by strict access rules.

---

## API Design Principles
HealthPal APIs are designed following RESTful best practices:

- Resource-based URI naming
- Proper use of HTTP methods (GET, POST, PUT, DELETE)
- Clear separation between read and write operations
- Meaningful HTTP status codes
- Filtering and searching where applicable

All endpoints are documented and tested using Swagger (OpenAPI).

---

## Scalability & Future Extensions
The current architecture allows the system to scale and evolve.

Possible future extensions include:
- Real-time chat using WebSockets
- Advanced doctor matching algorithms
- External payment gateway integration
- Mobile application integration
- Analytics and reporting dashboards

The modular architecture ensures that such extensions can be added with minimal refactoring.

---
