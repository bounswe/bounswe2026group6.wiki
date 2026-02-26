# Use Case Diagram 2 - Sub-group 3

![PHOTO-2026-02-26-14-22-51](https://github.com/user-attachments/assets/7127e7f4-4eb6-428e-b351-ed160186dea2)

## Note on Ambiguities and Assumptions

The following ambiguities were identified in the scenario description. The diagram was constructed based on the assumptions listed below:

### 1. Assignment Notification Trigger

**Ambiguity:** The scenario did not clearly specify whether assignment notifications are always triggered automatically after matching.  

**Assumption:** Assignment notifications are automatically triggered after a successful automatic match. This behavior is modeled as an included system action within the matching process.

---

### 2. Availability Synchronization

**Ambiguity:** It was not explicitly stated how the system handles availability declaration when the volunteer is offline.  

**Assumption:** Availability synchronization occurs only when internet connectivity is available. Therefore, “Sync Availability (when online)” is modeled as an extension of declaring availability.

---

### 3. Accept / Reject Interaction Flow

**Ambiguity:** The scenario did not clearly define how volunteers proceed after viewing an assigned request.  

**Assumption:** After viewing an assigned request, a volunteer may either accept or reject it. These actions are modeled as conditional extensions of viewing the assigned request.

---

### 4. Request Status Lifecycle

**Ambiguity:** The request state transitions were not formally described in detail.  

**Assumption:** Accepting a request updates its status to “In Progress,” and completing the task updates it to “Resolved.” Rejecting a request results in a separate status update reflecting rejection.

---

### 5. Automatic Matching Logic

**Ambiguity:** The detailed criteria and internal logic of the automatic matching process were not explicitly defined.  

**Assumption:** The system performs automatic matching based on predefined conditions such as availability and request compatibility. The internal evaluation logic is abstracted and represented as a single use case in the diagram.
