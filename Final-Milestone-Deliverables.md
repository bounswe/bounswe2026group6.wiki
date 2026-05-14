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

#### Completed

- 1.1.1: The system supports standard users and volunteer/admin coordination flows.
- 1.1.2.1: Users can register with unique email addresses.
- 1.1.2.2: Users can log in using email and password.
- 1.1.2.3: Token-based authentication is implemented.
- 1.1.2.4: Users can securely log out.
- 1.1.2.5: Authentication is integrated across web and mobile clients.
- 1.1.3.1: Users can create and view announcements/posts.
- 1.1.3.2: Users can interact with emergency-related content.
- 1.1.4.1: Users can create emergency help requests.
- 1.1.4.2: Help requests support category, urgency, and location information.
- 1.1.4.3: Users can browse and track help requests.
- 1.1.4.4: Help request details include requester and status information.
- 1.1.4.5: Help requests can be visualized on the map.
- 1.1.4.6: Help requests support lifecycle/status tracking.
- 1.1.5.1: Users can update availability status.
- 1.1.5.2: Users can manage emergency-related profile information.
- 1.1.5.3: Users can manage privacy and visibility settings.
- 1.1.6.1: Safety circle functionality is implemented.
- 1.1.7.1: The mobile application supports gathering area visibility and emergency information.
- 1.1.7.2: Offline-oriented emergency information is partially supported.
- 1.2.1: User data is protected using backend authentication and authorization.
- 2.3.1: Offline/local persistence support exists for selected mobile flows.
- 2.5.1: Role-based access control is implemented for admins and standard users.
- 2.7.1: Multi-language support infrastructure exists for mobile/web interfaces.

#### In Progress

- 2.1.1: Performance optimization and startup-time validation are still under evaluation.
- 2.2.1: Full degraded/offline mode coverage requires additional testing.
- 2.2.2: Synchronization edge cases and retry behavior require additional validation.
- 2.3.2: Conflict-resolution behavior for offline synchronization needs further refinement.
- 2.5.2: Additional privacy/security hardening and deployment verification are ongoing.
- 2.6.1: Background resource and battery consumption measurements are not finalized.
- 2.8.1: Emergency-flow usability testing under degraded conditions requires more validation.
- 2.9.1: Low-end Android device compatibility testing is still ongoing.

#### Not Started

- 2.4.1: Large-scale load testing for high concurrent-user counts has not been completed.
- 2.4.2: Stress testing under burst traffic conditions has not been finalized.
- 2.5.5: Dedicated crisis/privacy mode is not fully implemented as a separate feature.
- 2.6.2: Dedicated low-power mode behavior is not finalized.

Completed = implemented + tested + documented + deployed.

---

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