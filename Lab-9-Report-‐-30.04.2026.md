# Lab 9 Report

## Requirements Review

[Requirements Review](https://github.com/bounswe/bounswe2026group6/wiki/Requirement-Review)

## Acceptance Testing Strategy

[Acceptance Testing Strategy](https://github.com/bounswe/bounswe2026group6/wiki/Acceptance-Testing-Strategy)

## Data Strategy

[Data Strategy](https://github.com/bounswe/bounswe2026group6/wiki/Data-Strategy)

## Example Acceptance Tests

### **Acceptance Test 1: User Registration & Profile Setup**
**Feature:** User Management & Preparedness Profile  
**Author:** Rojhat Delibaş  
**Related Issues:** N/A  
**Description:** Verifies that a new resident can create an account, verify their email, and complete their emergency profile with medical and location details.

**Prerequisites:**
- Deployment URL is accessible.
- Clean database state.

| # | Instruction | Expectation | Result | Note |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Navigate to `/signup` and fill in email and password. | User is redirected to the verification pending page. | | |
| 2 | Apply the verification token received via email (simulated). | User is redirected to the "Complete Your Profile" page. | | |
| 3 | Fill in full name, phone, age, gender, and blood type. | Form validation passes and next section is enabled. | | |
| 4 | Select Country, City, District, and Neighborhood from dropdowns. | Dropdowns populate correctly based on geographical hierarchy. | | |
| 5 | Click "Save" button. | User is redirected to `/profile` showing their saved information. | | |

---

### **Acceptance Test 2: Emergency Help Request Submission**
**Feature:** Help Request Creation  
**Author:** Mehmet Can Gürbüz  
**Related Issues:** N/A  
**Description:** Verifies that a resident in need can successfully create and submit a help request for mutual aid.

**Prerequisites:**
- User is registered, verified, and logged in.
- User is on the Home page.

| # | Instruction | Expectation | Result | Note |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Click on "Need Help" or navigate to `/help-requests/new`. | The help request form is displayed. | | |
| 2 | Select "Medical" as the help category. | Relevant fields for medical requests appear. | | |
| 3 | Enter description: "Sprained ankle, need help to safe zone." | Character count updates and validation remains valid. | | |
| 4 | Enter "1" for affected people and check the consent box. | Submission button becomes active. | | |
| 5 | Click "Submit Request". | Success message "Request submitted successfully" is displayed. | | |

---

### **Acceptance Test 3: Helper Availability and Matching**
**Feature:** Matching & Assignment  
**Author:**  Ethem Erinç Cengiz
**Related Issues:** N/A  
**Description:** Verifies that a helper toggling their availability is immediately matched with a pending request based on skills and location.

**Prerequisites:**
- An active "Medical" help request exists in the same city.
- A user with "First Aid" skills is logged in.

| # | Instruction | Expectation | Result | Note |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Navigate to the Profile page. | Current availability status is shown (Default: Unavailable). | | |
| 2 | Toggle the "Available" checkbox to ON. | System saves status and initiates the matching algorithm. | | |
| 3 | Wait for the matching notification/view. | An assignment card appears showing "Emergency first aid needed". | | |
| 4 | Click on the assignment details. | User sees the requester's location and request description. | | |

---

### **Acceptance Test 4: Discovery of Gathering Areas**
**Feature:** Gathering Areas & Location Features  
**Author:** Kağan Can  
**Related Issues:** N/A  
**Description:** Verifies that users can locate nearby gathering areas (parks, assembly points) using geolocation.

**Prerequisites:**
- Geolocation permissions are granted in the browser.
- Mock location set to Istanbul (41.0082, 28.9784).

| # | Instruction | Expectation | Result | Note |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Navigate to `/gathering-areas`. | The map and list of nearby gathering areas load. | | |
| 2 | Observe the list of results. | Multiple points (parks, shelters) are visible with distance info. | | |
| 3 | Click on the first gathering area in the list. | The area is highlighted on the map and a detail panel opens. | | |
| 4 | Review area details (category, capacity, address). | Accurate information from the database is displayed. | | |

---

### **Acceptance Test 5: Admin Emergency Dashboard Monitoring**
**Feature:** Admin Dashboard  
**Author:** Berat Sayın  
**Related Issues:** N/A  
**Description:** Verifies that administrators can monitor community-wide emergency metrics and trends.

**Prerequisites:**
- User with "COORDINATOR" admin role is logged in.
- Multiple help requests (Pending and Resolved) exist in the system.

| # | Instruction | Expectation | Result | Note |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Navigate to `/admin`. | The Admin Dashboard shell loads. | | |
| 2 | Observe the "Active Requests" metric tile. | The count matches the number of pending/in-progress requests. | | |
| 3 | Observe the "Resolved Requests" metric tile. | The count matches the number of resolved requests. | | |
| 4 | Toggle between "Overview" and "History" tabs. | The view switches without a full page reload. | | |

---

### **Acceptance Test 6: Authorization and Access Control**
**Feature:** System Security  
**Author:** Alper Kartkaya  
**Related Issues:** N/A  
**Description:** Verifies that unauthorized users (guests or residents) cannot access administrative features or protected routes.

**Prerequisites:**
- One guest (not logged in).
- One regular resident user logged in.

| # | Instruction | Expectation | Result | Note |
| :--- | :--- | :--- | :--- | :--- |
| 1 | As a Guest, attempt to navigate directly to `/admin`. | User is redirected to the login page with a `returnTo` param. | | |
| 2 | Login as a regular Resident user. | User is redirected to the Home page. | | |
| 3 | As a Resident, attempt to navigate directly to `/admin`. | User is redirected to `/home` (Access Denied). | | |
| 4 | Check for "Admin" links in the main navigation. | Admin navigation elements are hidden for regular users. | | |

## Individual Contributions

**Kağan Can**
- Conducted the requirements review by analyzing the current state of the system and identifying completed and missing requirements
- Evaluated how the system aligns with initial project goals and defined priorities for final delivery
- Created and contributed an example acceptance test for discovering gathering areas using geolocation

**Alper Kartkaya**
- Contributed to defining the acceptance testing strategy
- Helped structure acceptance tests and determine evaluation criteria from a user perspective
- Created and contributed an example acceptance test for authorization and access control

**Berat Sayın**
- Worked on the acceptance testing strategy alongside Alper
- Defined test scenarios and ensured alignment with stakeholder expectations
- Created and contributed an example acceptance test for admin dashboard monitoring

**Mehmet Can Gürbüz**
- Contributed to defining the data strategy for the system
- Focused on generating and structuring test data for realistic testing scenarios
- Created and contributed an example acceptance test for emergency help request submission

**Ethem Erinç Cengiz**
- Worked on the data strategy alongside Mehmet Can
- Helped define validation approaches to ensure test data reflects real-world usage
- Created and contributed an example acceptance test for helper availability and matching

**Rojhat Delibaş**
- Compiled and finalized the report by integrating all sections
- Ensured consistency and clarity across the document
- Created and contributed an example acceptance test for user registration and profile setup