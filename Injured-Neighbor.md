# User Profile

|  |  |
|---|---|
| <img width="150" height="150" alt="Screenshot 2026-02-19 at 14 58 14" src="https://github.com/user-attachments/assets/9176e7ff-7806-49f6-88c4-c14569ea68a1" /> | **Ayşe Yılmaz**  <br> **Resident / Community Member** <br> **Female** <br> Lives in the neighborhood <br> Wants to get help fast during an emergency <br> Has limited internet access during disasters |

---

## Goals

- Wants to request urgent help (medical / supplies / transport / shelter)
- Wants to see nearby verified/available helpers
- Wants to communicate with matched helpers even with intermittent connectivity
- Wants to track the status of her request (pending / matched / resolved)
- Wants to share critical info with helpers during emergency

---

## Pre-Conditions

- The PWA is installed and has been opened at least once before (offline cache is ready)
- The user has a basic profile stored locally
- The device has no internet connection
- There are helpers registered in the system (locally cached list or server-side when online)

---

## Scenario

- Ayşe Opens the app and taps **Request Help**
- Help request draft is created and saved locally since her connection is offline.
- She chooses her help request draft and starts filling the information.
- Selects a **Need Type** (e.g., *Medical*)
- Enters a short description (e.g., *“Bleeding, needs first aid”*)
- Since GPS is not available at the moment, the system appoints her last known location as the request location.
- Taps **Submit**
- The system saves the request locally and shows **“Saved offline. Will sync when connection returns.”**
- When connectivity returns, the system syncs the request automatically
- The system matches her request with available helpers based on:
  - need type / skills
  - proximity
  - availability
- Ayşe receives a match notification and can view helper details
- Ayşe marks the request as **Resolved** once help is received

---

## Criteria

- **1.1** Users shall be able to create a help request while offline.
- **1.2** Users shall be able to choose a need type for their help request.
- **1.3** Users shall be able to enter a short description for their help request.
- **1.4** The system shall store help requests locally until connectivity is available.
- **1.5** The system shall synchronize pending help requests automatically when connectivity returns.
- **1.6** The system shall display the request status (Pending Sync / Synced / Matched / Resolved).
- **1.7** The system shall match help requests to helpers using need type and proximity when data is available.
- **1.8** The system shall warn users when critical request info is missing (e.g., location or need type).

---

## Mock-up

<table>
  <tr>
    <td>
      <img width="243" height="471" alt="Screenshot 2026-02-19 at 14 38 11" src="https://github.com/user-attachments/assets/509f9d92-2b31-43ba-a65f-e67489b3787e" />
    </td>
    <td>
      <img width="243" height="471" alt="Screenshot 2026-02-19 at 14 38 19" src="https://github.com/user-attachments/assets/1d0b3f9d-4f69-4539-86a3-2ac0e949c842" />
    </td>
  </tr>
  <tr>
    <td>
      <img width="243" height="471" alt="Screenshot 2026-02-19 at 14 38 29" src="https://github.com/user-attachments/assets/8b975e78-f590-4b7d-9965-8d817e7932a4" />
    </td>
    <td>
      <img width="243" height="471" alt="Screenshot 2026-02-19 at 14 38 40" src="https://github.com/user-attachments/assets/49a7deeb-51c2-45f1-8efe-2701fa13f144" />
    </td>
  </tr>
</table>

