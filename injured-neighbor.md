# Lab: Requirements → Scenarios → Mockups (Example)

## 1) Essential Requirements (SHALL / SHOULD)

- **REQ-01 (SHALL):** The system shall allow a user to create a help request while offline.
- **REQ-02 (SHALL):** The system shall store the help request locally until connectivity is available.
- **REQ-03 (SHALL):** When connectivity returns, the system shall synchronize pending help requests to the server without user re-entry.
- **REQ-04 (SHOULD):** The system should warn the user if the request is missing critical info (e.g., location or need type).

---

## 2) Scenario

### Scenario Title
**Create and submit a help request offline**

### Persona
**Ayşe** (resident, no mobile data after an earthquake)

### User Goal
Ask for first-aid help for an injured neighbor.

### Preconditions
- The app is installed (PWA) and has been opened at least once before.
- The device has no internet connection.
- The user has basic profile info saved (e.g., name and contact preference).

### Main Flow (Steps)
1. Ayşe opens the app and taps **Request Help**.
2. She selects **Need type: Medical**.
3. She enters a short description: *“Bleeding, needs first aid.”*
4. She adds location:
   - GPS if available, **or**
   - chooses **Approximate location** / selects on an offline map.
5. She chooses a contact method: **In-app messages when available**.
6. She taps **Submit**.
7. The app shows: **“Saved offline. Will send when connection returns.”**

### Success / Acceptance Criteria
- The request is saved locally and visible in **My Requests** with status **Pending Sync**.
- Closing and reopening the app does not delete the request.
- When the connection returns, the status changes to **Synced** automatically.
- The synced request becomes visible to helpers (server-side).

### Risks / Edge Cases
- GPS unavailable → the user can still submit with approximate location.
- App closed mid-form → draft is saved (optional).
- The same request is edited before sync → resolve via a rule (e.g., last edit wins or versioned update).

---

## 3) Mockups (Low-Fidelity)

> Keep mockups simple: boxes, labels, and main components. No visual polish.

### Screen 1: Home
- Buttons:
  - **Request Help**
  - **Offer Help**
  - **Neighborhood Feed**
  - **Emergency Info**

### Screen 2: Request Help Form
- **Need Type** (dropdown)
- **Description** (text area)
- **Location** (map pin / manual entry / approximate)
- **Submit** button

### Screen 3: My Requests
- List of requests with status chips:
  - **Pending Sync**
  - **Synced**

### Screen 4: Connectivity Banner
- Banner text:
  - **“Offline mode: changes will sync later.”**