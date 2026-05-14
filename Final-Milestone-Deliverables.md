# Final Milestone Deliverables

Software release due date: 12.05.2026, 22:00  
Other deliverables due date: 16.05.2026, 22:00

---

# 1. Meeting Notes

## Weekly Meetings

- [Weekly Meeting 1 (16.02.2026)](https://github.com/bounswe/bounswe2026group6/wiki/Meeting-Report-1-%E2%80%90-16.02.2026)
- [Weekly Meeting 2 (25.02.2026)](https://github.com/bounswe/bounswe2026group6/wiki/Meeting-Report-2-%E2%80%90-25.02.2026)
- [Weekly Meeting 3 (04.03.2026)](https://github.com/bounswe/bounswe2026group6/wiki/Meeting-Report-3-%E2%80%90-04.03.2026)
- [Weekly Meeting 4 (11.03.2026)](https://github.com/bounswe/bounswe2026group6/wiki/Meeting-Report-3-%E2%80%90-04.03.2026)
- [Weekly Meeting 5 (18.03.2026)](https://github.com/bounswe/bounswe2026group6/wiki/Meeting-Report-5-%E2%80%90-18.03.2026)
- [Weekly Meeting 6 (25.03.2026)](https://github.com/bounswe/bounswe2026group6/wiki/Meeting-Report-6-%E2%80%90-25.03.2026)
- [Weekly Meeting 7 (01.04.2026)](https://github.com/bounswe/bounswe2026group6/wiki/Meeting-Report-7-%E2%80%90-01.04.2026)
- [Weekly Meeting 8 (08.04.2026)](https://github.com/bounswe/bounswe2026group6/wiki/Meeting-Report-8-%E2%80%90-08.04.2026)
- [Weekly Meeting 9 (15.04.2026)](https://github.com/bounswe/bounswe2026group6/wiki/Meeting-Report-9-%E2%80%90-15.04.2026)
- [Weekly Meeting 10 (29.04.2026)](https://github.com/bounswe/bounswe2026group6/wiki/Meeting-Report-10-%E2%80%90-29.04.2026)
- [Weekly Meeting 11 (06.05.2026)](https://github.com/bounswe/bounswe2026group6/wiki/Meeting-Report-11-%E2%80%90-06.05.2026)
- [Weekly Meeting 12 (13.05.2026)](https://github.com/bounswe/bounswe2026group6/wiki/Meeting-Report-12-%E2%80%90-13.05.2026)

---

# 2. Finalized Project Documentation

## 2.1 Final SRS

[Software Requirements Specification](https://github.com/bounswe/bounswe2026group6/wiki/Requirements)

## 2.2 Final Design

- [UML Class Diagrams](https://github.com/bounswe/bounswe2026group6/wiki/Class-Diagram)
- [Use Case Diagrams](https://github.com/bounswe/bounswe2026group6/wiki/Use-Case-Diagram-(Final))
- [Sequence Diagrams]() : link required

---

# 3. Project Review

## Executive Summary

1. **Project Status Summary:**  
   The project reached its final milestone with the main backend, web, and Android mobile components implemented. NEPH provides an emergency coordination platform focused on disaster preparedness and response, including user authentication, profile and privacy management, emergency help requests, volunteer availability, safety circles, nearby visible users, gathering areas, notifications, and admin monitoring flows.

2. **Deliverable Status:**  
   The final deliverables include the deployed web application, deployed backend API, Android APK release, final demo data, release notes, setup documentation, and project documentation. The system is available through the production web and backend deployments, while the Android application is delivered as a signed APK.

3. **Final Release Notes:**  
   The final release includes the web admin/dashboard experience, backend API routes, Android mobile application, Docker-based local deployment setup, PostgreSQL migration flow, and final Boğaziçi demo seed data. The release supports emergency help request creation, volunteer assignment visibility, assigned request tracking, safety status updates, safety circles, nearby user awareness, gathering area discovery, announcements, and notification-related flows.

4. **Process Improvements:**  
   Throughout the project, the team improved its Git workflow, issue and pull request management, subgroup coordination, API-contract discipline, documentation quality, and testing practices. Backend, web, and mobile subgroups became more aligned over time through shared data contracts, integration testing, and release-focused verification.

5. **Final Milestone Demo Reflections:**  
   The final milestone demo showed that the main user journeys work across the project components. The demo scenarios connected mobile emergency flows, volunteer response, safety circle awareness, nearby residential-area users, gathering areas, admin coordination, announcements, and live help request visibility. Preparing the demo also helped the team identify final data needs, UI polish points, and the importance of having reliable demo seed data.

6. **What Could Have Been Done Differently:**  
      At the beginning of the project, the team was divided mainly into backend and frontend subgroups. Later, we moved toward a more full-stack working style, where team members became more involved across backend, web, and mobile responsibilities. If we had adopted this approach earlier, integration problems could have been noticed sooner and team members would have had a better understanding of the whole system. 


---

## 4. Progress Based on Teamwork

### 4.1 Team Contribution Summary

| Team Member | Contributions (Summary) | Major PRs/Issues |
|---|---|---|
| [Member Name] | [Summary of contributions] | [PR/Issue links] |

---

### 4.2 Status of Requirements

# Requirements Implementation Status

_Statuses are based on the current repository implementation: backend modules, web app, Android app, migrations, and release documentation._

## Completed

| Requirement | Status | Notes |
| --- | --- | --- |
| 1.1.1.1 | Completed | Users can specify profession. |
| 1.1.1.2 | Completed | Users can specify expertise areas. |
| 1.1.1.5 | Completed | Expertise/profession fields can be updated after registration. |
| 1.1.2.1 | Completed | Email/password sign-up exists. |
| 1.1.2.2 | Completed | Email verification flow exists. |
| 1.1.2.5 | Completed | Terms acceptance is required. |
| 1.1.3.1 | Completed | Height/weight are supported in profile/physical info. |
| 1.1.3.2 | Completed | Date of birth is supported. |
| 1.1.3.3 | Completed | Gender is supported as optional profile data. |
| 1.1.3.4 | Completed | Physical information can be updated. |
| 1.1.4.1 | Completed | Medical history/conditions are supported. |
| 1.1.4.2 | Completed | Chronic diseases are supported. |
| 1.1.4.3 | Completed | Allergies are supported. |
| 1.1.4.4 | Completed | Medications are supported. |
| 1.1.4.5 | Completed | Blood type is supported. |
| 1.1.4.6 | Completed | Health information can be updated. |
| 1.1.5.1 | Completed | Country/city and administrative location fields are supported. |
| 1.1.5.2 | Completed | Optional current location sharing is supported. |
| 1.1.5.3 | Completed | Location information can be updated. |
| 1.1.6.1 | Completed | Privacy settings control visible profile/location/health data. |
| 1.1.6.4 | Completed | Account deletion / soft deletion flow exists. |
| 1.1.6.5 | Completed | Location visibility controls exist. |
| 1.1.6.6 | Completed | Health information visibility controls exist. |
| 1.1.7.2 | Completed | Notification system supports assignments, announcements, and emergency-related updates. |
| 1.2.1.1 | Completed | Volunteers can activate Available to Help status. |
| 1.2.1.2 | Completed | Volunteers can deactivate availability. |
| 1.2.2.1 | Completed | Availability changes are stored locally while offline. |
| 1.2.2.2 | Completed | Availability changes sync after reconnect. |
| 1.2.2.3 | Completed | Help requests can be created offline. |
| 1.2.2.4 | Completed | Help request need type is supported. |
| 1.2.2.5 | Completed | Help request description is supported. |
| 1.2.2.6 | Completed | Low-context/default handling exists for missing request details. |
| 1.2.2.7 | Completed | Help requests are stored locally until connectivity returns. |
| 1.2.2.8 | Completed | Pending help requests synchronize automatically. |
| 1.2.2.9 | Completed | Matching can occur after synced requests reach the backend. |
| 1.2.2.10 | Completed | Mobile UI displays local/sync status. |
| 1.2.2.11 | Completed | Offline sync worker handles automatic synchronization. |
| 1.2.2.12 | Completed | Manual refresh/sync-like actions exist in relevant screens. |
| 1.2.3.1 | Completed | Active help requests are evaluated for assignment. |
| 1.2.3.2 | Completed | Assignment considers availability, distance, urgency, and expertise signals. |
| 1.2.3.4 | Completed | Request status lifecycle is displayed. |
| 1.2.3.5 | Completed | Assigned helper can cancel assignment. |
| 1.2.3.6 | Completed | Requester/helper flows support resolving requests. |
| 1.2.4.1 | Completed | Help request details and urgency are visible. |
| 1.2.4.2 | Completed | Help requests have map/location views. |
| 1.2.4.4 | Completed | Assigned helper information is visible to requester. |
| 1.2.4.5 | Completed | Users can view and track their own help requests. |
| 1.2.5.1 | Completed | Matched users can access contact information. |
| 1.2.5.2 | Completed | Contact access is limited through assignment/request ownership flows. |
| 1.3.1.1 | Completed | Web landing/home page exists. |
| 1.3.1.2 | Completed | Emergency numbers page exists. |
| 1.3.1.3 | Completed | Gathering areas map exists. |
| 1.3.1.4 | Completed | News and announcements are available. |
| 1.3.2.1 | Completed | Web login and profile update flows exist. |
| 1.3.2.2 | Completed | Operational emergency actions are mainly mobile-focused. |
| 1.3.3.1 | Completed | Admins can view registered users. |
| 1.3.3.2 | Completed | Admins can view help requests/statuses. |
| 1.3.3.3 | Completed | Admins can ban/suspend users. |
| 1.3.3.6 | Completed | Admins can create/update/delete announcements. |
| 1.3.3.7 | Completed | Admin stats and emergency overview endpoints exist. |
| 1.4.1.1 | Completed | In-app notifications and notification list exist. |
| 1.4.1.2 | Completed | Request and assignment statuses are displayed. |
| 2.1.1 | Completed | Background sync is handled without blocking main UI flows. |
| 2.2.1 | Completed | Mobile app supports cached/offline critical flows. |
| 2.2.2 | Completed | Sync retry/backoff behavior exists through WorkManager policies. |
| 2.2.3 | Completed | Room persistence restores local state after restart. |
| 2.2.4 | Completed | Critical offline writes are persisted before sync. |
| 2.3.1 | Completed | Offline local storage and later sync are implemented. |
| 2.3.2 | Completed | Deterministic conflict/recovery policies exist. |
| 2.3.3 | Completed | Local/server consistency is restored after synchronization. |
| 2.4.1 | Completed | Production deployment uses HTTPS endpoints. |
| 2.4.2 | Completed | Admin capabilities are protected by role-based middleware. |
| 2.4.3 | Completed | Privacy controls and optional location sharing reduce unnecessary exposure. |
| 2.5.1 | Completed | Offline/sync states are shown in mobile flows. |
| 2.6.1 | Completed | Emergency events use consistent timestamps in backend/offline records. |
| 2.7.1 | Completed | Core mobile flows are implemented with native Android/Compose and local persistence. |
| 2.7.2 | Completed | Offline-first flows support poor connectivity conditions. |

## In Progress / Partially Completed

| Requirement | Status | Notes |
| --- | --- | --- |
| 1.1.1.3 | In Progress | Users can declare skills/expertise and volunteer categories, but a full “resources/supplies offered” workflow is limited. |
| 1.1.1.4 | In Progress | Expertise has verification fields, but a complete verification workflow is not fully visible. |
| 1.1.1.6 | In Progress | Verified/unverified expertise is represented in data, but end-to-end UX appears partial. |
| 1.1.2.3 | In Progress | Full name is supported in profile completion, not necessarily in the initial sign-up step. |
| 1.1.2.4 | In Progress | Phone number is supported in profile completion, not necessarily in the initial sign-up step. |
| 1.1.6.2 | In Progress | Sensitive data is stored with access controls, but full secure-storage guarantees are not fully documented. |
| 1.1.6.3 | In Progress | Passwords are hashed and HTTPS is used, but field-level encryption for personal/health data is not clearly implemented. |
| 1.2.3.3 | In Progress | Matching considers expertise/availability, but strict matching against every skill/resource category is partial. |
| 1.2.4.3 | In Progress | Users can become available and be assigned, but a separate “offer to help” submission flow is not fully implemented. |
| 1.3.3.5 | In Progress | Help requests can be resolved through request/assignment flows, but a dedicated admin resolve action is not clearly exposed. |
| 2.4.4 | In Progress | Mobile uses local persistence/session storage, but platform-backed encryption for all sensitive local data is not fully clear. |

## Not Started / Not Evident

| Requirement | Status | Notes |
| --- | --- | --- |
| 1.1.7.1 | Not Started | A full user-facing report/flag mechanism is not evident in current routes/UI. |
| 1.3.3.4 | Not Started | Dedicated admin assignment override functionality is not evident. |


### 4.3 API Endpoints

#### 4.3.1 API Documentation

- [Swagger UI / OpenAPI Documentation]()

---

#### 4.3.2 Sample Usage Scenarios

##### Scenario 1 — Emergency Help Request Creation

```bash
# Endpoint
POST /api/help-requests

# Scenario Description
A user creates a new emergency help request including urgency level, category, and location information.

# Request
curl -X POST "https://your-api-url/api/help-requests" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Need Medical Assistance",
    "description": "An injured person requires urgent help.",
    "category": "medical",
    "urgency": "high",
    "latitude": 41.084,
    "longitude": 29.050
  }'

# Response
{
  "message": "Help request created successfully",
  "requestId": 15
}
```

##### Scenario 2 — Nearby Users Visibility

```bash
# Endpoint
GET /api/users/nearby

# Scenario Description
A user retrieves nearby visible users in the same residential/emergency area.

# Request
curl -X GET "https://your-api-url/api/users/nearby" \
  -H "Authorization: Bearer <token>"

# Response
{
  "users": [
    {
      "id": 8,
      "name": "Sample User",
      "distance": 120
    }
  ]
}
```

##### Scenario 3 — Safety Circle Status Update

```bash
# Endpoint
PATCH /api/safety-circle/status

# Scenario Description
A user updates their safety status so that connected safety-circle members can monitor their condition.

# Request
curl -X PATCH "https://your-api-url/api/safety-circle/status" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "status": "safe"
  }'

# Response
{
  "message": "Safety status updated successfully"
}
```

##### Scenario 4 — Gathering Area Discovery

```bash
# Endpoint
GET /api/gathering-areas

# Scenario Description
A user retrieves nearby emergency gathering areas from the mobile application.

# Request
curl -X GET "https://your-api-url/api/gathering-areas" \
  -H "Authorization: Bearer <token>"

# Response
{
  "areas": [
    {
      "name": "Beşiktaş Gathering Area",
      "capacity": 500
    }
  ]
}
```

---

## 5. Individual Contributions

### 5.1 [Team Member Name]

#### Responsibilities

- [Responsibility 1]
- [Responsibility 2]
- [Responsibility 3]

#### Main Contributions

- [Contribution 1]
- [Contribution 2]
- [Contribution 3]

#### Significant Issues

##### Code-Related Issues

- Issue #[ID]: [Issue Title] — [Brief explanation]
- Issue #[ID]: [Issue Title] — [Brief explanation]
- Issue #[ID]: [Issue Title] — [Brief explanation]

##### Non-Code-Related Issues

- Issue #[ID]: [Issue Title] — [Brief explanation]
- Issue #[ID]: [Issue Title] — [Brief explanation]
- Issue #[ID]: [Issue Title] — [Brief explanation]

#### Pull Requests

- PR #[ID]: [PR Title] — [Brief explanation]  
  Conflict Resolution: [No conflict occurred / Explain resolution]

- PR #[ID]: [PR Title] — [Brief explanation]  
  Conflict Resolution: [No conflict occurred / Explain resolution]

- PR #[ID]: [PR Title] — [Brief explanation]  
  Conflict Resolution: [No conflict occurred / Explain resolution]

#### AI Transparency & Documentation

##### Tool Summary

- [Tool Name]&#58; [How the tool was used]
- [Tool Name]&#58; [How the tool was used]
- [Tool Name]&#58; [How the tool was used]

##### Prompts

- [Link to prompts stored in GitHub Wiki]

#### Individual Testing Efforts

- [Test Name / Commit #ID] — [Brief explanation]
- [Test Name / Commit #ID] — [Brief explanation]
- [Test Name / Commit #ID] — [Brief explanation]

#### Additional Information

- [Additional notes]

---

## 6. Final Software Release & Setup

### Release Information

- Release Tag: `final-milestone`
- Release Link: [Link to GitHub Release]
- Live Deployment: [Link to deployed web application]
- Mobile APK: [Link to APK file / GitHub Release asset]