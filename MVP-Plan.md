# MVP Plan

## 1. MVP Goal

The goal of the NEPH (Neighborhood Emergency Preparedness Hub) MVP is to deliver a working first version that supports basic community coordination before and during disasters. In this version, the priority is enabling users to sign up, create and manage their profiles, submit help requests, mark themselves as available to help, and use the system’s basic assignment and coordination flow.

By the end of the MVP, the team aims to deliver a functional product that works on both mobile and web, supports the main end-to-end scenarios, and is ready for demonstration.

---

## 2. MVP Scope

The MVP scope is built around two main clients and one shared backend:

- **Android application:** the primary client focused on disaster-time use
- **Web application:** focused on information access, preparedness content, and administration
- **Backend + database + deployment:** shared data and service layer

Within this scope, only the core user flows will be completed. Advanced social features, more intelligent map capabilities, detailed analytics, extensive moderation, and expanded notification infrastructure will be left for the final milestone.

---

## 3. Core MVP User Scenarios

By the end of the MVP, the following core scenarios should be working:

1. A user can create an account and log in.
2. A user can view and update profile information.
3. A user in need can create a help request.
4. A volunteer can toggle their availability status.
5. The system can display open help requests and basic assignment behavior.
6. Users can view their active requests and assigned tasks.
7. The application can support basic usage under limited connectivity.
8. On the web side, users can access preparedness content such as emergency numbers, gathering area maps, and news.
9. An admin user can perform basic management actions.

---

## 4. Concrete MVP Deliverables

### 4.1 Backend Deliverables
- User authentication system
- Profile management APIs
- Help request creation and listing APIs
- Volunteer availability status API
- Basic assignment and reassignment logic
- Foundational service structure for notifications and synchronization
- Basic admin management endpoints
- PostgreSQL-based persistent data model
- Deployed backend environment accessible by client applications

### 4.2 Android Deliverables
- Authentication screens (sign up, login, session handling)
- Profile viewing and editing screens
- Help request creation flow
- Volunteer availability control
- Active requests / assignments screen
- Basic notification display
- Offline-first support through local cache / queued action logic
- Demo-ready working debug/release build

### 4.3 Web Deliverables
- Landing page
- Authentication pages
- Profile page
- Emergency numbers page
- Gathering areas map page
- News / announcements section
- Basic version of the admin panel
- Core data flows connected to the backend
- Deployed web version

### 4.4 DevOps / Quality Deliverables
- Well-organized monorepo structure
- Environment variable and configuration setup
- Basic CI/CD pipeline
- Basic testing and smoke-check flows
- README / setup / deployment instructions
- Stabilization and bug fixing before demo

---

## 5. Feature Breakdown

## 5.1 Authentication
**Goal:** Allow users to access the system securely.

**Scope:**
- Sign up
- Login
- Logout
- Token/session handling
- Basic role-based access infrastructure

**Done criteria:**
- A new user can register
- A registered user can log in
- Unauthorized users cannot access protected pages

## 5.2 Profile Management
**Goal:** Allow users to define the information needed for disaster preparedness and volunteering.

**Scope:**
- Name and basic contact information
- Location / neighborhood information
- Volunteer skills and areas of support
- Necessary personal preparedness information

**Done criteria:**
- Profile data can be viewed
- Profile data can be updated
- Profile data is shown consistently across clients

## 5.3 Help Request Flow
**Goal:** Allow users in need to create help requests quickly.

**Scope:**
- Request category
- Urgency level
- Description
- Location information
- Request status tracking

**Done criteria:**
- A user can create a request
- The request is stored on the backend
- The request status is visible to the user

## 5.4 Volunteer Availability and Assignment
**Goal:** Make available volunteers visible and support basic matching.

**Scope:**
- “Ready to help” status
- Listing suitable volunteers
- Basic assignment logic
- Reopening tasks when needed

**Done criteria:**
- A volunteer can change availability status
- The system can match open requests
- Assignment information is visible on relevant user screens

## 5.5 Offline-First Foundation
**Goal:** Support basic use even when connectivity is weak.

**Scope:**
- Local data caching
- Queueing pending actions
- Synchronization when the connection returns

**Done criteria:**
- Most recently available core data can be viewed offline
- At least some user actions can be queued
- Data consistency is preserved after synchronization

## 5.6 Information Access on Web
**Goal:** Make preparedness and informational content accessible on the web.

**Scope:**
- Emergency numbers
- Gathering areas map
- News / announcements
- Simple navigation and accessible UI

**Done criteria:**
- Users can access this information on the web
- Map and information pages are functional
- Content is presented clearly and in an organized way

## 5.7 Admin Basics
**Goal:** Enable basic management of system data.

**Scope:**
- Viewing users and requests
- Basic editing / management actions
- Initial-level content management

**Done criteria:**
- Only authorized users can access the admin panel
- Basic management actions work
- The admin flow can be demonstrated during the demo

---

## 6. MVP Timeline

| Week | Focus | Planned Output |
|---|---|---|
| Week 1 | Project foundation and authentication | Repo structure, environment setup, backend skeleton, auth endpoints, Android/web auth screens |
| Week 2 | Profile and help request flow | Profile APIs and UI, request creation flow, request data model, basic request listing |
| Week 3 | Offline-first architecture and sync foundation | Local storage strategy, queued actions, sync logic prototype, Android offline behavior baseline |
| Week 4 | Assignment logic and admin basics | Volunteer readiness flow, assignment endpoints, active task screens, basic admin panel |
| Week 5 | Integration, testing, stabilization, and demo preparation | Bug fixing, deployment checks, smoke tests, documentation cleanup, final MVP demo scenario |

---

## 7. Task Groups

### Backend
- Data model design
- Authentication implementation
- Profile endpoints
- Request endpoints
- Volunteer / assignment logic
- Admin endpoints
- Deployment and API reliability checks

### Android
- Navigation and screen setup
- Authentication screens
- Profile screens
- Help request screen
- Volunteer / assignment screens
- Offline cache and sync client logic
- Notification UI integration

### Web
- Landing page
- Authentication pages
- Profile page
- Emergency numbers page
- Gathering areas map page
- News page
- Admin panel UI
- API integration and form handling

### DevOps / QA
- Environment configuration
- CI/CD setup
- Test flows
- Deployment verification
- Demo scenario validation
- Documentation updates

---

## 8. Definition of MVP Completion

The MVP will be considered complete when the following conditions are met:

- The Android and web applications are deployed or in a demo-ready state
- The backend is accessible in a live environment
- The authentication, profile, help request, volunteer readiness, and basic assignment flows work end to end
- The emergency numbers, gathering areas map, and news sections on the web are functional
- The basic version of the admin panel is accessible
- At least one offline/sync scenario can be demonstrated
- The team can present a realistic end-to-end usage scenario during the demo

---

## 9. Known Constraints and MVP Priorities

In this MVP, the priority is not depth of features but **working core scenarios**. Therefore:

- Functionality will be prioritized over visual perfection
- Basic assignment logic will be implemented instead of advanced recommendation/matching systems
- Extensive moderation and advanced analytics will be left for the final milestone
- Offline support will not be fully comprehensive, but will be developed to support core usage scenarios

With this approach, the team aims to deliver an MVP that is both technically feasible and clearly demonstrates the project idea.