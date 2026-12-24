# GIFT_Smart_Campus
# Smart Campus Management & Intelligent Operations Platform

> A unified, AI-powered platform for managing campus infrastructure, maintenance requests, institutional assets, and facility utilisation.

**Problem Statement:** PS-01 | **Theme:** Smart Campus and Digital Transformation
**Category:** Software Development | Artificial Intelligence | Machine Learning


## Overview

Educational institutions manage many kinds of infrastructure, including academic buildings, classrooms, laboratories, libraries, hostels, and seminar halls. Manual or disconnected systems slow down issue resolution and make resources harder to use well. This platform connects students, faculty, administrators, and maintenance teams through role-based interfaces, and uses AI/ML to classify complaints, prioritise work, predict maintenance needs, and recommend better use of space.


## Architecture

- **Frontend:** React single-page app with role-based routes
- **Backend:** FastAPI with modular routers, one per module
- **ML service layer:** Models are loaded once and exposed as internal endpoints
- **Database:** PostgreSQL for infrastructure, assets, complaints, bookings, and logs
- **File storage:** Complaint photos, work photos, and reports

---

## Feature Modules

### Module 1: Authentication and Role Management
- Login, registration, and password reset
- Four core roles: Student, Faculty, Admin, Maintenance Staff, plus an optional Super Admin
- Permission matrix controlling which pages, actions, and data each role can access
- Department and team mapping for maintenance staff

### Module 2: Infrastructure Directory and Campus Map
- Inventory of buildings, floors, classrooms, labs, libraries, hostels, and seminar halls
- Attributes: location coordinates, capacity, current condition (Good, Fair, Poor, Under Repair), availability status
- Interactive campus map with clickable markers and colour-coded condition
- Searchable and filterable directory
- Admin CRUD for facility records and condition updates

### Module 3: Complaint Reporting
- Complaint form with category hint, description, multiple photo uploads, and location selection on the map or by building and room
- Urgency selection by the reporter, which the AI can later override
- Duplicate detection: warns the user if a similar open complaint exists at the same location
- Reporter's view of their own complaints with live status

### Module 4: AI Complaint Classification (ML Feature 1)
- Automatic categorisation into: Electrical, Plumbing and Water, Furniture, HVAC and Ventilation, Civil and Structural, Cleaning and Hygiene, IT and Network, Safety Hazard, Other
- Model: TF-IDF with Linear SVM (baseline), then fine-tuned DistilBERT or sentence embeddings with logistic regression
- Confidence score shown to admins; low-confidence cases routed to manual review
- Feedback loop: admin corrections are stored and used for retraining
- Evaluation page: accuracy, macro-F1, per-class precision and recall, and confusion matrix

### Module 5: Intelligent Prioritisation and Routing (ML Feature 2)
- Priority score (Critical, High, Medium, Low) computed from category, safety keywords, facility type (labs and hostels raise impact), number of duplicate reports, and time open
- Rule-based safety override: hazards such as exposed wires or gas smells are always escalated
- Auto-assignment to the right team based on category and current workload
- SLA target per priority level, with automatic escalation as deadlines approach

### Module 6: Maintenance Workflow Management
- Status lifecycle: Submitted → Triaged → Assigned → In Progress → On Hold → Resolved → Closed (or Reopened)
- Assignment and reassignment with reasons recorded
- Work notes, comments, and before and after photos
- Resolution proof and reporter confirmation
- Pending request queue and overdue tracking
- First-response time and resolution time recorded for every ticket

### Module 7: Predictive Maintenance (ML Feature 3)
- Time-series forecast of complaint volume per building and category for the next 30 to 90 days
- Risk score per facility showing which buildings are likely to need maintenance soon
- Asset-level failure risk based on age, service history, and complaint frequency
- Suggested preventive maintenance schedule
- Model evaluation: MAE, RMSE, and a backtest chart comparing forecast to actual

### Module 8: Recurring Issue Detection and Anomaly Analysis (ML Feature 4)
- Clustering of complaint text embeddings with location data (DBSCAN or K-Means) to find recurring problems, such as "leaking tap in Hostel B, third time this month"
- Anomaly detection with Isolation Forest on daily complaint volume per building, flagging unusual spikes
- Hotspot heatmap on the campus map
- Automatic insight cards, for example "Lab 3 has had 5 electrical complaints in 2 weeks"

### Module 9: Image-Based Issue Identification (ML Feature 5)
- Photo analysed by a fine-tuned MobileNetV2 to suggest the issue type (for example, cracked wall, water stain, broken chair, damaged wiring)
- Suggested category shown to the reporter for confirmation
- Severity hint from visual cues, with human review for safety-related images
- Evaluation: per-class accuracy and a gallery of correct and incorrect predictions

### Module 10: Asset Management
- Digital inventory of equipment, furniture, and institutional assets
- Each asset has an ID, QR code label, category, location, assigned department or person, purchase date, warranty expiry, and current status
- Asset assignment and transfer history
- Service history and maintenance records linked to each asset
- Upcoming service and warranty alerts
- QR scan page showing asset details via phone camera

### Module 11: Space Booking and Utilisation Monitoring
- Booking calendar for classrooms, labs, seminar halls, and shared facilities
- Conflict detection and approval workflow
- Occupancy logs and check-in records
- Utilisation metrics: hours used vs. available, peak-hour usage, booking-to-attendance ratio
- Flags for underutilised and overutilised spaces

### Module 12: Utilisation Forecasting and Smart Allocation (ML Feature 6)
- Demand prediction per room by day and hour using historical bookings (Prophet or gradient boosting)
- Allocation recommender: given capacity, equipment needs, and time slot, suggests the best-fitting rooms
- Integer linear programming (PuLP) to resolve competing requests and minimise wasted capacity
- Consolidation suggestions, for example moving a small class from a large hall to a smaller room

### Module 13: Analytics Dashboard and Reports
- Role-specific dashboards:
  - **Admin:** open complaints, SLA compliance, average resolution time, category breakdown, building heatmap, asset health, space utilisation
  - **Maintenance staff:** my tasks, overdue items, today's schedule
  - **Student and faculty:** my complaints and their status
- Trend charts over selectable date ranges
- Recommendations panel combining outputs from the ML modules
- Export to PDF and CSV: monthly summaries, department-wise performance, and asset status

### Module 14: Notifications
- Triggers: new complaint, complaint assigned, status changed, SLA approaching, overdue task, booking approved or rejected, asset warranty expiring
- Channels: in-app bell with unread count, email, and optional push
- User notification preferences
- Notification history page

### Module 15: Activity Logs and Audit Trail
- Every create, update, assign, and delete action logged with user, timestamp, and before and after values
- Searchable audit log viewer for admins
- Accountability reports showing who handled each complaint and how quickly

### Module 16: Admin Console and System Settings
- Master data management for buildings, categories, teams, and departments
- User management: create, deactivate, assign roles
- SLA configuration per priority level
- Model management: retrain triggers, model version, last training date, metrics
- System settings: notification defaults, file upload limits, working hours

### Module 17: Maintenance Staff Workspace
- Kanban task board with drag-and-drop status changes
- Mobile-friendly view for field staff
- Offline-tolerant status updates that sync when the connection returns
- Daily work summary

### Module 18: Student and Faculty Portal
- Report an issue, track status, and see the expected resolution time
- Rate the resolution and reopen if unsatisfied
- Browse facility availability and request bookings
- Personal history of reports

### Module 19: Feedback and Quality Control
- Post-resolution satisfaction rating
- Reopen rate tracked per team as a quality metric
- Feedback used to improve the classification and priority models

---

## Data and Testing Plan

**Synthetic dataset:**
- About 150 facilities
- 300 assets
- 3,000+ historical complaints across two years
- 10,000+ booking records
- Realistic seasonal and building-level patterns

**Testing:**
- Unit tests for the API
- Integration tests for the complete workflow
- A demo script that runs the full scenario end to end
- Model evaluation reports saved with each training run

---

## Documentation Checklist

- [ ] System architecture diagram and component description
- [ ] Database schema diagram with table definitions and relationships
- [ ] ML pipeline: data sources, preprocessing, models, hyperparameters, and evaluation metrics
- [ ] API reference
- [ ] User manual for each role
- [ ] Deployment guide
- [ ] Limitations section

---

## Demo Script

1. Log in as a student and report a leaking tap with a photo. The image model suggests "Plumbing," and the NLP model confirms it.
2. Show the AI priority score and automatic assignment to the plumbing team.
3. Log in as maintenance staff, accept the task, add a note, and mark it resolved.
4. Log in as admin and show the dashboard: SLA compliance, hotspot map, recurring-issue alert, and forecast.
5. Show the space allocation recommender and the model evaluation page.
6. Export a monthly report and show the audit log.

---

## Getting Started

> Setup instructions will be added as the project is built.
