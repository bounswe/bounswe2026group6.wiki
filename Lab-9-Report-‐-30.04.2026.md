# Lab 9 Report

## Requirements Review

_fill here_

## Acceptance Testing Strategy

The purpose of acceptance testing is to verify that the Neighborhood Emergency Preparedness Hub satisfies user and stakeholder expectations before it is considered ready for release. Unit, integration, and system tests check whether the system is technically correct. Acceptance testing checks whether we are building the right product from the user and stakeholder perspective.

Acceptance testing will focus on realistic user scenarios involving residents who need help, helpers who provide resources or skills, and administrators who manage announcements and emergency-related information.

### Acceptance Testing Approach

Our acceptance testing strategy will be both **scenario-based** and **requirements-based**. Each major user scenario will be converted into one or more acceptance test cases. These test cases will verify whether the implemented system supports the intended user goals under realistic conditions.

The strategy includes:

- **Requirement-based testing:** Each acceptance test will be linked to one or more functional or non-functional requirements.
- **Scenario-based testing:** Tests will follow realistic emergency preparedness and help-request flows.
- **Role-based testing:** Tests will be executed from the perspective of different roles such as requester, helper, and admin.
- **End-to-end testing:** Critical workflows will be tested from mobile/web clients through backend, database, and notification behavior.
- **Offline-first testing:** Selected tests will verify behavior under unavailable or unstable network conditions.
- **Usability-oriented testing:** Tests will check whether users can complete critical tasks without confusion.

### Test Structure

Each acceptance test case will follow a consistent structure so that the tests are easy to understand, execute, and trace.

| Field | Description |
|---|---|
| Test Case ID | Unique identifier, such as `AT-REQ-001` |
| Test Title | Short name of the tested behavior |
| Related Requirement(s) | Requirement IDs covered by the test |
| User Role | Requester, helper, admin, or guest |
| Priority | High, Medium, or Low |
| Preconditions | Conditions that must be true before execution |
| Test Data | Specific data used during the test |
| Test Steps | Ordered steps followed by the tester |
| Expected Result | What the system should do |
| Actual Result | What actually happened during execution |
| Status | Pass or Fail |
| Defect Link | Link to GitHub issue if the test fails |
| Notes | Extra observations or questions |

### Acceptance Criteria

The system will be considered acceptable if the following conditions are met:

- High-priority user flows can be completed successfully.
- Critical emergency workflows work on the mobile application.
- Help requests can be created, matched, updated, and resolved.
- Important notifications are delivered or shown through the correct channel.
- Offline-supported features behave as documented.
- Users receive clear feedback after important actions.
- Failed tests are documented with reproducible steps and linked defect reports.

### Main Acceptance Test Areas

#### 1. User Registration and Authentication

Acceptance tests will verify that users can create accounts, log in, log out, and access only the features allowed for their role.

Example criteria:

- A registered user shall be able to log in with valid credentials.
- A user shall not be able to log in with an incorrect password.
- A logged-in user shall be able to view and edit their profile.
- Unauthorized users shall not access protected pages or API endpoints.

#### 2. User Profile and Preparedness Information

Acceptance tests will verify that users can maintain useful profile information, including skills, resources, contact information, and preparedness details.

Example criteria:

- A user shall be able to update profile information.
- A helper shall be able to specify available skills or resources.
- Updated profile information shall be shown correctly after saving.
- Sensitive user information shall not be shown to unauthorized users.

#### 3. Helper Availability

Acceptance tests will verify that users who are willing to help can mark themselves as available or unavailable.

Example criteria:

- A helper shall be able to turn availability on.
- A helper shall be able to turn availability off.
- The system shall not match unavailable helpers with new help requests.
- The system should remind helpers if they remain available for a long time.

#### 4. Help Request Creation

Acceptance tests will verify that users can create help requests with the required information.

Example criteria:

- A requester shall be able to create a request with category, description, location, and urgency.
- The system shall reject a request if required fields are missing.
- The requester shall see confirmation after the request is created.
- The created request shall appear in the relevant request list.

#### 5. Help Request Matching

Acceptance tests will verify that the system connects users who need help with suitable helpers.

Example criteria:

- The system shall match requests with helpers based on location, availability, and relevant skills/resources.
- The system shall not match helpers who are unavailable.
- The requester shall be able to see responses from helpers.
- The helper shall be able to accept or respond to a request.

#### 6. Notifications

Acceptance tests will verify both push notifications and in-app notifications.

Push notifications should be used for urgent or externally relevant events:

- Emergency announcements near the user.
- Help request matched with a possible helper.
- Someone responds to the user's help request.
- Important request status changes.

In-app notifications should be used for lower-priority events:

- Helper availability reminders.
- Resource or request expiration reminders.
- General request status changes.

#### 7. Offline and Synchronization Behavior

Acceptance tests will verify that the mobile application behaves reasonably during network problems.

Example criteria:

- The user shall be able to view cached emergency announcements while offline.
- The user shall receive clear feedback when trying to perform an action that requires network access.
- Locally stored changes shall synchronize when connectivity returns, where supported.
- Synchronization conflicts shall not silently overwrite important user data.

#### 8. Admin Announcements

Acceptance tests will verify that admins can create and manage emergency announcements.

Example criteria:

- An admin shall be able to create an emergency announcement.
- The announcement shall be visible to relevant users.
- Users in the affected area shall receive appropriate notification.
- Non-admin users shall not create official announcements.

## Data Strategy

_fill here_

## Example Acceptance Tests

_fill here_

## Individual Contributions

_fill here_


