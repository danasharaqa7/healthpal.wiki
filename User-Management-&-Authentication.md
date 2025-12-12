
This page describes the user management and authentication feature in the HealthPal system.  
This feature represents the foundation of the platform, as all other functionalities depend on user roles and permissions.

---

## Feature Overview
HealthPal implements a **custom user management system** that supports multiple roles per user and enforces strict access control using Role-Based Access Control (RBAC).

Instead of relying on Django’s default username-based authentication, the system uses **email-based authentication** and separates user identity from domain-specific profiles.

---

## User Model Design
A custom user model is implemented to allow flexibility and extensibility.

Key characteristics:
- Email is used as the unique identifier for authentication.
- Role-Based Access Control (RBAC) is enforced using role-specific profiles.
- Core authentication data is separated from domain-specific information.

Each user interacts with the system through a clearly defined role, such as Patient or Doctor, enforced via dedicated profiles and custom permission classes.  
This design ensures clarity, security, and prevents role conflicts during system usage.


---

## User Roles
The system supports the following roles:
- **Patient**
- **Doctor**
- **Donor**
- **NGO**
- **Admin**

Roles determine what actions a user can perform and which APIs they can access.

---

## Profile Separation
Instead of storing all user-related data in a single table, HealthPal uses **role-specific profiles**:

- `PatientProfile`
- `DoctorProfile`

Each profile contains fields relevant only to its role (e.g., medical data for patients, verification status for doctors).

This approach:
- Improves data organization
- Reduces model complexity
- Aligns with real-world domain modeling

---

## Authentication Flow
The authentication process follows these steps:

1. User registers using email and password.
2. Roles are assigned to the user.
3. Role-specific profiles are created as needed.
4. Access to APIs is granted based on assigned roles.

Authentication and authorization are enforced using Django REST Framework permissions.

---

## Role-Based Access Control (RBAC)
HealthPal uses RBAC to control access at the API level.

Examples include:
- Only patients can start anonymous chat sessions.
- Only doctors can moderate support groups.
- Only authenticated users can access protected endpoints.

Custom permission classes are implemented to enforce these rules consistently.

---

## Security Considerations
Several security measures are applied in this feature:
- Email-based authentication instead of usernames.
- Separation of authentication data and domain data.
- Role-based permissions enforced at the API level.
- Restricted access to sensitive medical operations.

These measures ensure data privacy and prevent unauthorized access.

---

## Related API Endpoints
The following endpoints are associated with this feature:

1. User registration
2. User authentication
3. Role assignment
4. Profile retrieval (Patient / Doctor)

All endpoints are documented in Swagger and mapped to this feature using consistent numbering.

🔗 **Swagger UI:**  
http://localhost:8001/swagger/

---
