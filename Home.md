# Welcome to HealthPal Project Wiki!

## Overview
HealthPal is a RESTful API backend platform designed to support patients, doctors, donors, and NGOs through a unified healthcare system.  
The system focuses on secure medical services, transparent sponsorships, distributed inventory management, health education, and psychological support.

This project is developed as part of the **Advanced Software Engineering** course.

---

## Core Features

### Feature 1: User Management & Authentication
- Custom Django user model with email-based authentication.
- Role-Based Access Control (RBAC) supporting multiple roles per user.
- Separate domain profiles for patients and doctors.

### Feature 2: Medical Consultations
- Doctor-defined availability slots.
- Secure consultation booking system.
- Multiple consultation types (video, audio-only, messaging).
- Personalized consultation history for doctors and patients.

### Feature 3: Sponsorships & Donations
- Medical sponsorship case creation and management.
- Secure donation processing.
- Automatic funding progress tracking.
- Financial transparency through expense receipts.

### Feature 4: Inventory Management
- Centralized medical items catalog.
- Distributed inventory provided by donors and distributors.
- Patient medical item requests fulfilled by NGOs.

### Feature 5: NGO & Medical Missions
- Verified NGO registry managed by administrators.
- Public medical missions and healthcare campaigns.
- NGO-led coordination of medical services.

### Feature 6: Health Education
- Health guides and educational articles.
- Health alerts and emergency warnings.
- Online medical webinars and awareness sessions.

### Feature 7: Psychological Support
- Doctor-moderated support groups.
- Anonymous patient–doctor chat sessions using UUID-based identifiers.
- Secure and privacy-focused messaging system.

---

## Technologies & Tools Used
- **Backend Framework:** Django, Django REST Framework (DRF)
- **Database:** MySQL
- **API Documentation:** Swagger (OpenAPI)
- **Containerization:** Docker & Docker Compose
- **Authentication & Security:** Custom Role-Based Access Control (RBAC)
- **Version Control:** Git & GitHub

---

## Project Architecture
HealthPal follows a **layered architecture** with clearly separated responsibilities to ensure scalability, maintainability, and security.

The main architectural layers include:

- **Presentation Layer:**  
  RESTful APIs implemented using Django REST Framework (Views).

- **Business Logic Layer:**  
  Serializers and application logic handling validation, workflows, and business rules.

- **Data Access Layer:**  
  Django ORM managing interactions with the MySQL relational database.

- **Security (Cross-Cutting Layer):**  
  Role-Based Access Control (RBAC) and custom permissions applied across all layers to enforce access rules.

This architecture ensures clear separation of concerns and supports future system expansion.

---

## Why Django & Django REST Framework?
Django and Django REST Framework (DRF) were chosen due to their suitability for building secure, scalable, and maintainable backend systems.

Key reasons include:

- **Rapid Development:**  
  Built-in features reduce boilerplate code and speed up development.

- **Security:**  
  Django provides strong built-in protection against common vulnerabilities and supports secure authentication.

- **Scalability:**  
  Modular app-based structure allows independent feature development.

- **REST API Support:**  
  DRF simplifies API creation, serialization, validation, and permission handling.

- **Admin Panel:**  
  Django Admin enables efficient system monitoring and moderation.

---

## File Structure
The HealthPal project follows a modular Django app-based structure.

### Root Directory:
- `docker-compose.yml` – Container orchestration.
- `Dockerfile` – Backend service configuration.
- `requirements.txt` – Python dependencies.
- `manage.py` – Django entry point.

### Main Applications:
- `users/` – User management and RBAC.
- `consultations/` – Medical consultations and availability.
- `sponsorships/` – Sponsorship cases and donations.
- `inventory/` – Medical inventory and patient requests.
- `ngo/` – NGOs and medical missions.
- `education/` – Health education content.
- `support/` – Psychological support and anonymous chat.

Each application contains:
- `models.py`
- `serializers.py`
- `views.py`
- `urls.py`

<img width="305" height="858" alt="image" src="https://github.com/user-attachments/assets/e7f9fb16-7b35-4425-b374-26ea4f53b65b" />


---

## UML Diagram
The UML diagram illustrates the relationships between the main system entities, including users, roles, profiles, consultations, sponsorships, inventory, NGOs, education, and support modules.

🔗 **UML Diagram:**  

![Healthcare Platform Entity-2025-12-12-211522](https://github.com/user-attachments/assets/8eefa057-c354-4617-9273-c705cb6499bf)

---

## API Documentation
HealthPal APIs are documented using **OpenAPI (Swagger)**.

The documentation is available in two formats:

- **Interactive Swagger UI:**  
  http://localhost:8001/swagger/  
  *(Available after running the project)*

- **Static OpenAPI Specification:**  
  A complete OpenAPI schema is provided in `schema.yaml`.


---

## Demo
A demo video demonstrating the main system workflows is available at the following link:

🎥 **Demo Video:**  
https://drive.google.com/drive/folders/18fRbzJmQLBays6ecs-vQwiIg_OGVRoZ1?usp=sharing

The demo showcases:
- User registration and role assignment.
- Medical consultation booking.
- Sponsorship and donation flow.
- Inventory requests and fulfillment.
- Anonymous psychological support sessions.
