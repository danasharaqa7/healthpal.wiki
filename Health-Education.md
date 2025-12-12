

This page describes the Health Education feature in HealthPal.  
The feature provides public educational health content, alerts, and online awareness sessions to support patients and the community.

---

## Feature Overview
The education module is designed as a **read-only, public-facing feature** that focuses on awareness rather than interaction.

It delivers three types of content:
- Health guides and articles.
- Active health alerts.
- Online webinars and awareness sessions.

All content is accessible without authentication.

---

## Data Models (Used by this Feature)

### HealthGuide
Represents educational health content.

Key characteristics:
- Each guide includes a title and category.
- Designed to support searching and filtering.
- Used for general health awareness and education.

---

### HealthAlert
Represents important health-related alerts.

Key characteristics:
- Alerts include an `is_active` flag.
- Only alerts marked as active are visible through the API.
- Used for urgent or time-sensitive health information.

---

### Webinar
Represents online health webinars or awareness sessions.

Key characteristics:
- Each webinar has a scheduled date and time.
- Webinars are returned ordered by their scheduled time.
- Used to promote upcoming educational sessions.

---

## Access Control
All endpoints in this feature are **publicly accessible**.

Access behavior enforced in the code:
- No authentication is required.
- No role-based permissions are applied.
- All endpoints are read-only (GET only).

This design ensures maximum reach and accessibility.

---

## API Endpoints (As Implemented)

### (6.1) List Health Guides
**GET** `/api/v1/education/guides/`

Purpose:
- Returns a list of health guides.
- Supports searching by:
  - Title
  - Category

Implementation detail:
- Uses `SearchFilter` to enable keyword-based search.

---

### (6.2) List Active Health Alerts
**GET** `/api/v1/education/alerts/`

Purpose:
- Returns only health alerts where `is_active=True`.
- Filters inactive or expired alerts automatically.

---

### (6.3) List Webinars
**GET** `/api/v1/education/webinars/`

Purpose:
- Returns all available webinars.
- Results are ordered by date and time (upcoming first).

---

## Implementation Notes & Design Decisions
Important decisions reflected directly in the code:

- The feature is intentionally **read-only**.
- Public access is enabled to maximize community benefit.
- Active filtering is handled at the queryset level for efficiency.
- Search functionality is limited to relevant text fields only.

---

## Feature Integration
The Health Education feature:
- Operates independently from other modules.
- Does not require authentication or user profiles.
- Complements medical services by promoting awareness and prevention.

---
