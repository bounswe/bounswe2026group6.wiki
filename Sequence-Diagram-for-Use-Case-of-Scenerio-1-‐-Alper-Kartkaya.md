## Sequence Diagram for Use Case of Scenerio 1

### This sequence diagram illustrates how user creates a medical help request while offline.

User starts a HelpRequest draft, fills in the need type and description, and the system tries to fetch GPS via DeviceLocationService. 

If GPS is unavailable, it falls back to the last known location and stores it in RequestLocation.

On Submit, the request is validated; if critical info is missing, user gets a warning, otherwise the request is saved locally, the RequestTracker marks it PENDING (Pending Sync), and the UI shows “Saved offline. Will sync when connection returns.”

<img width="1024" height="680" alt="Medical Help Request Flow-2026-03-05-105755" src="https://github.com/user-attachments/assets/b5b3c1c5-4360-4d16-8029-e8de0d2d7520" />

