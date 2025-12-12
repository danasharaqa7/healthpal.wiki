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
- **Authentication & Security:** Custom RBAC permissions
- **Version Control:** Git & GitHub

---

## API Documentation
All backend APIs are fully documented using **Swagger (OpenAPI)**.

🔗 **Swagger UI:**  
http://localhost:8001/swagger/  
*(Available after running the project)*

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

