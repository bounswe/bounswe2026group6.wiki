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

## 3.1 Executive Summary

## Project Review

### Executive Summary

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
   The team could have started integration and cross-platform testing earlier, especially between backend APIs and Android flows. More frequent synchronization between backend, web, and mobile subgroups would have reduced last-minute compatibility checks. In addition, demo data preparation could have been planned earlier so that scenario-specific users, locations, statuses, and assignments were ready before the final presentation week.


---

# 4. Progress Based on Teamwork

## 4.1 Team Member Contributions

| Member (Surname, Name) | Core Contributions | Related PRs | Related Issues |
|---|---|---|---|
|  |  |  |  |

## 4.2 Status of Requirements

| Requirement ID | Description | Status |
|---|---|---|
|  |  |  |

Completed = implemented + tested + documented + deployed.

---

## 4.3 API Endpoints

### 4.3.1 API Documentation

- [Swagger UI / OpenAPI Documentation]()

---

### 4.3.2 Sample Usage Scenarios

At least four scenarios should be provided.  
At least three scenarios must demonstrate new functionality.

---

### Scenario 1

#### Endpoint

```http
POST /api/communities/{id}/posts