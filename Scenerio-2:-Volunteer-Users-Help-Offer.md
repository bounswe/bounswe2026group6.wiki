# User Profile

|  |  |
|---|---|
| <img width="150" height="150" alt="Gemini_Generated_Image_fufkhsfufkhsfufk" src="https://github.com/user-attachments/assets/72b206ba-36bb-4b47-a139-1fea6c87495c" /> | **Ferhat Yılmaz**  <br> **Doctor** <br> **Male** <br> Lives in the neighborhood <br> Wants to offer help fast during an emergency <br> Has limited internet access during disasters |

---

## Goals

- Wants to declare himself available to help
- Wants the system to automatically assign urgent medical cases to him
- Wants to receive notification when assigned
- Wants to update status after providing help
- Wants limited but necessary contact information

---

## Pre-Conditions

- The application has been accessed at least once before
- Ferhat has a registered user profile
- Ferhat has declared and verified “Doctor” as a skill in his profile

---

## Scenario

- Ferhat opens the application
- Ferhat activates the **“I am Available to Help”** status
- The system records his availability locally if offline
- When connectivity is available, the system synchronizes availability status
- The system evaluates active help requests based on:
  - urgency level
  - required skill (medical)
  - proximity
  - vulnerability indicators
- The system automatically assigns a suitable request to Ferhat

---

## Criteria
- **REQ-1.2.1.1 (SHALL):** A user shall be able to declare availability to provide help.
- **REQ-1.2.2.1 (SHALL):** The system shall store availability status locally when offline.
- **REQ-1.2.2.2 (SHALL):** The system shall synchronize availability status when connectivity is restored.
- **REQ-1.2.3.1 (SHALL):** The system shall be able to evaluate active help requests.
- **REQ-1.2.3.2 (SHALL):** The system shall automatically assign help requests to available users based on skill match and urgency.

<img width="250" height="500" alt="mockup" src="https://github.com/user-attachments/assets/db464aad-6ecb-4a0d-be5e-8e10fee934f6" />
<img width="250" height="500" alt="Ekran Resmi 2026-02-25 12 54 41" src="https://github.com/user-attachments/assets/684b0c31-5f6b-4bfb-b194-8bd5db4bbd3a" />
<img width="250" height="500" alt="Ekran Resmi 2026-02-25 12 58 40" src="https://github.com/user-attachments/assets/61263fa2-b822-4254-8ab1-8998db172e10" />
