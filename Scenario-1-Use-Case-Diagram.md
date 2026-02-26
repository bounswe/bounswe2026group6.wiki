# Use Case Diagram 1 (Initial) – [Sub-group 2]

<img width="1731" height="1098" alt="scenario1_use_case_diagram" src="https://github.com/user-attachments/assets/4b3a4329-dff7-44b6-856c-f7a49cc86b5e" />

## Note on Ambiguities and Assumptions

The following ambiguities were identified in the scenario description. The diagram was constructed based on the assumptions listed below:

### 1. Assignment Mechanism
**Ambiguity:** It was not explicitly stated whether helpers manually accept or reject assignments.  
**Assumption:** Assignment is fully automatic. Helpers do not accept or decline requests. The system assigns requests to available helpers based on predefined criteria.

### 2. Helper Availability
**Ambiguity:** The nature of availability control was not specified.  
**Assumption:** Availability is binary (Available / Not Available). Only helpers marked as “Available” are considered for automatic assignment.

### 3. Cancellation of Assignment
**Ambiguity:** The scenario did not clearly describe exception handling after assignment.  
**Assumption:** A helper can cancel an assignment if they become unable to help. This is modeled as an extension of viewing assigned requests.

### 4. Offline Behavior
**Ambiguity:** It was not explicitly stated how the system behaves without internet connectivity.  
**Assumption:** The system follows an offline-first approach. Requests are saved locally and synchronized when connectivity is restored.

### 5. Location Handling
**Ambiguity:** The frequency and mechanism of location updates were not defined.  
**Assumption:** The system periodically updates the user’s last known location (e.g., every few hours) if location permission is granted.

### 6. Status Lifecycle Modeling
**Ambiguity:** The request state transitions were not formally described.  
**Assumption:** Status changes (Pending, Assigned, Resolved, Cancelled) are internal system states and are not modeled as separate modifying use cases.

### 7. Notification Logic
**Ambiguity:** The delivery mechanism for assignment notifications was not detailed.  
**Assumption:** Notifications are automatically triggered after successful assignment and are handled internally by the system.