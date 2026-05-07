# Final Demo Plan — NEPH

## 1. Demo Goal

The goal of this demo is to present **NEPH — Neighborhood Emergency Preparedness Hub** as a deployed, live, cross-platform emergency preparedness and mutual-aid system.

The demo will focus on a realistic crisis story instead of presenting features one by one. We will show how NEPH supports:

- citizens preparing before a disaster,
- citizens requesting help during a crisis,
- admins/coordinators monitoring requests on the web,
- responders using the mobile app to view and act on assigned requests,
- users accessing emergency information and gathering areas.

The demo will be performed on the deployed application through a secure public HTTPS URL.

## 2. Demo Assumptions

For the final demo, we assume that the following are working:

- Web application is deployed and accessible via HTTPS.
- Mobile app is connected to the deployed backend.
- Authentication works on both platforms.
- Profile, help request, request tracking, assigned request, emergency information, gathering areas, and admin pages are functional.
- Demo accounts and realistic data are already prepared before the presentation.

## 3. Core Demo Story

The demo follows a neighborhood emergency scenario.

A resident has already prepared their NEPH profile before a crisis. During the crisis, people start creating help requests. Some users are registered and can submit requests faster because their profile data is reused. Some users are guests and can still request help without logging in. On the web side, admins/coordinators monitor incoming requests and emergency data. On the mobile side, citizens and responders use the app during the crisis to request help, track status, and view assigned requests.

The main message is:

> NEPH connects preparedness and crisis response in one deployed cross-platform system.

## 4. Demo Structure

Total target duration: **8 minutes**

| Time | Speaker | Platform | Section | Purpose |
|---|---|---|---|---|
| 0:00–0:45 | Speaker 1 | Verbal / Web landing | Introduction | Explain NEPH’s vision and the demo scenario. |
| 0:45–1:45 | Speaker 2 | Web | Admin overview | Show deployed web app and admin/coordinator perspective. |
| 1:45–2:45 | Speaker 3 | Web | Admin request monitoring | Show realistic help requests and request statuses. |
| 2:45–3:30 | Speaker 4 | Web | Admin preparedness data | Show emergency info, gathering areas, or user/profile-related admin visibility. |
| 3:30–4:30 | Speaker 5 | Mobile | Registered citizen flow | Show profile-based mobile usage and logged-in request flow. |
| 4:30–5:30 | Speaker 6 | Mobile | Guest/request tracking flow | Show guest request or My Help Requests flow. |
| 5:30–6:45 | Speaker 7 | Mobile | Responder/assigned request flow | Show assigned request and responder-side coordination. |
| 6:45–7:30 | Speaker 1 | Web + Mobile | Cross-platform summary | Connect web admin and mobile citizen/responder flows. |
| 7:30–8:00 | Speaker 1 / All | Verbal | Closing and backup buffer | Summarize value and handle small delays/questions. |

## 5. User Scenarios

### Scenario 1 — Admin Monitors the Crisis from Web

**User role:** Admin / coordinator  
**Platform:** Web  
**Purpose:** Show that NEPH is not only a citizen-facing request form, but also supports coordination.

**Flow:**

1. Open the deployed web application through HTTPS.
2. Start from an already-authenticated admin/coordinator account.
3. Open the admin dashboard or admin panel.
4. Show a list of active help requests.
5. Highlight different request states such as pending, assigned, or resolved if available.
6. Explain that admins can use this view to understand the current neighborhood situation.

**What this proves:**

- The web platform supports coordination and oversight.
- Realistic crisis data is visible from the admin side.
- The system can support multiple active help requests at the same time.

---

### Scenario 2 — Admin Reviews Help Request Details

**User role:** Admin / coordinator  
**Platform:** Web  
**Purpose:** Show how emergency requests contain actionable information.

**Flow:**

1. Select a realistic help request from the admin list.
2. Open request details.
3. Show requester name or guest information.
4. Show location, urgency, request type, and description.
5. Show health or physical information if available and appropriate.
6. Explain how these details help coordinators make better decisions.

**What this proves:**

- Help requests are structured.
- Requests contain enough information for coordination.
- NEPH supports realistic emergency response workflows.

---

### Scenario 3 — Admin Shows Emergency Preparedness Features

**User role:** Admin / coordinator  
**Platform:** Web  
**Purpose:** Show that NEPH also supports preparedness before emergencies.

**Flow:**

1. Open emergency information, emergency numbers, or gathering areas from the web app.
2. Show prepared data such as emergency contacts, gathering points, or map markers.
3. If admin management is available, briefly show that this information can be maintained from the admin side.
4. Keep this section short and avoid turning it into a technical tutorial.

**What this proves:**

- NEPH is both a preparedness and crisis-response platform.
- Emergency information is accessible from the deployed system.
- The project has value before, during, and after a disaster.

---

### Scenario 4 — Registered Citizen Uses Mobile During Crisis

**User role:** Registered resident  
**Example user:** Ayşe Demir  
**Platform:** Mobile  
**Purpose:** Show the main citizen journey on mobile.

**Flow:**

1. Open the mobile app as a logged-in user.
2. Show the home screen.
3. Open the profile or briefly mention that the user has already completed their profile.
4. Open Request Help.
5. Show that profile-related fields are already filled or reused.
6. Select emergency-specific information such as request type, urgency, and description.
7. Submit the request or show a pre-created successful request state.

**What this proves:**

- Mobile is suitable for crisis usage.
- Prepared users can request help faster.
- Profile data reduces friction during emergencies.

---

### Scenario 5 — Guest User Can Still Request Help

**User role:** Guest requester  
**Example user:** Mehmet Kaya  
**Platform:** Mobile  
**Purpose:** Show that urgent help is not blocked behind authentication.

**Flow:**

1. Switch to guest mode or a prepared guest flow.
2. Open Request Help.
3. Show that the guest manually enters required identity/contact/location fields.
4. Select request type and urgency.
5. Submit the request or show prepared success state.

**What this proves:**

- NEPH supports people who cannot log in during a crisis.
- The system prioritizes accessibility in emergency conditions.
- Guest and registered users share the same core request concept.

---

### Scenario 6 — Citizen Tracks Their Help Requests

**User role:** Registered resident  
**Platform:** Mobile  
**Purpose:** Show that users receive feedback after creating requests.

**Flow:**

1. Open My Help Requests.
2. Show at least one pending request.
3. Show at least one assigned request if available.
4. Open request details.
5. Explain what the status means for the user.

**What this proves:**

- Users can track request status.
- Requests do not disappear after submission.
- NEPH gives users visibility during stressful situations.

---

### Scenario 7 — Responder Views Assigned Request

**User role:** Volunteer / responder  
**Example user:** Can Yılmaz  
**Platform:** Mobile  
**Purpose:** Show the response side of NEPH.

**Flow:**

1. Open the mobile app as a responder or assigned user.
2. Navigate to Assigned Request.
3. Show requester details, location, need type, urgency, and description.
4. Show any relevant medical or physical information if available.
5. Explain how the responder can use this information to act quickly.

**What this proves:**

- NEPH supports both requesters and responders.
- Assignments can be surfaced to the right user.
- Mobile is useful for on-the-ground coordination.

## 6. Detailed 8-Minute Script

### 0:00–0:45 — Introduction

**Speaker 1:**

“Today we will demonstrate NEPH, our Neighborhood Emergency Preparedness Hub. NEPH is designed for two moments: before a disaster, when residents prepare their emergency information, and during a disaster, when people need to request and coordinate help quickly.”

“Our demo follows a realistic neighborhood crisis scenario. We will first show the web admin/coordinator side, then switch to the mobile app to show the citizen and responder experience.”

**Action:**

- Show the deployed web application landing page or home page.
- Make sure the HTTPS URL is visible.

---

### 0:45–1:45 — Web Admin Overview

**Speaker 2:**

“We start with the web application, which is deployed and accessible through a secure public URL. In our demo story, this web side is mainly used by an admin or coordinator who needs situational awareness during a crisis.”

**Action:**

1. Open the already-authenticated admin session.
2. Navigate to the admin dashboard or admin panel.
3. Show the main admin overview.

**Speaker 2:**

“From here, the coordinator can monitor the state of the neighborhood and access the main management areas of the system.”

---

### 1:45–2:45 — Web Admin Help Request Monitoring

**Speaker 3:**

“During an emergency, multiple residents may request help at the same time. The admin side helps coordinators review these requests with realistic information such as urgency, location, request type, and status.”

**Action:**

1. Open the help requests list in the admin panel.
2. Show multiple pre-populated requests.
3. Point out different statuses such as pending and assigned.
4. Open one request detail page.

**Speaker 3:**

“This request has enough information for coordination: who needs help, where they are, what kind of help they need, and how urgent the situation is. This allows the system to support real emergency decision-making rather than just collecting form submissions.”

---

### 2:45–3:30 — Web Preparedness and Emergency Information

**Speaker 4:**

“NEPH is not only useful after a disaster happens. It also helps residents and coordinators prepare before a crisis.”

**Action:**

1. Open emergency information, emergency numbers, or gathering areas.
2. Show gathering areas or map markers if available.
3. Briefly show admin-managed emergency data if available.

**Speaker 4:**

“These pages make essential information easy to access. In a real crisis, users should not have to search across different sources to find emergency numbers or gathering locations.”

---

### 3:30–4:30 — Mobile Registered Citizen Flow

**Speaker 5:**

“Now we switch to the mobile app. Mobile is especially important because during a crisis, people are more likely to have their phones than access to a computer.”

**Action:**

1. Open the mobile app as a registered resident.
2. Show the home screen.
3. Open the user profile briefly or mention that it has already been completed.
4. Navigate to Request Help.
5. Show prefilled or profile-based information.
6. Select request type, urgency, and description.

**Speaker 5:**

“This user prepared their profile before the crisis. Because of that, NEPH can reuse their information and make the request process faster. The user only needs to focus on the emergency-specific details.”

---

### 4:30–5:30 — Mobile Guest Request and Request Tracking

**Speaker 6:**

“However, NEPH should also work for people who cannot log in. During a disaster, someone may forget their password, use another person’s device, or not have an account at all.”

**Action:**

1. Show guest request flow if available.
2. Show manual fields such as name, contact, and location.
3. Submit or show prepared success state.
4. Then open My Help Requests for a registered user.

**Speaker 6:**

“The guest flow makes sure that urgent help is not blocked behind authentication. For registered users, the My Help Requests page gives visibility after submission, so they can track whether their request is still pending or already assigned.”

---

### 5:30–6:45 — Mobile Responder Assigned Request

**Speaker 7:**

“The final part of the crisis flow is the responder side. NEPH should not only collect help requests; it should also help responders understand what they need to do.”

**Action:**

1. Switch to a prepared responder account if needed.
2. Open Assigned Request.
3. Show requester details, location, urgency, and need type.
4. Show relevant health or physical details if available.
5. Explain how this supports response coordination.

**Speaker 7:**

“This view gives the responder the important information in one place. Instead of relying on scattered communication, the responder can see who needs help, where they are, and what kind of support is needed.”

---

### 6:45–7:30 — Cross-Platform Validation

**Speaker 1:**

“What we showed is one connected emergency workflow across platforms. The web app gives admins and coordinators visibility. The mobile app supports citizens and responders during the crisis. Both platforms are connected to the same deployed system and support the same emergency story.”

**Action:**

- Briefly show web admin request list again.
- Briefly show mobile request or assigned request screen again.
- Emphasize that the data represents a shared crisis workflow.

---

### 7:30–8:00 — Closing

**Speaker 1:**

“To summarize, NEPH is a deployed, cross-platform emergency preparedness and mutual-aid platform. It helps residents prepare before disasters, request help quickly during crises, track their requests, and coordinate response through admin and responder workflows.”

“Our final milestone demo focuses on realistic user scenarios, live deployed functionality, and meaningful emergency data.”

**Action:**

- End on NEPH home page, admin dashboard, or a clean summary slide.

## 7. Demo Data Strategy

### 7.1 User Roles

| Role | Example User | Platform | Purpose |
|---|---|---|---|
| Admin / coordinator | Admin User | Web | Monitors requests and emergency data. |
| Registered resident | Ayşe Demir | Mobile | Shows prepared citizen and logged-in request flow. |
| Guest requester | Mehmet Kaya | Mobile | Shows help request without login. |
| Volunteer / responder | Can Yılmaz | Mobile | Shows assigned request and response coordination. |

### 7.2 Pre-Populated Users

#### Admin User

Should have access to:

- admin dashboard,
- help request management,
- user/request visibility,
- emergency information or gathering area management if available.

#### Registered Resident: Ayşe Demir

Should have a completed profile:

- full name,
- phone number,
- country/city/district/neighborhood,
- extra address,
- age or date of birth,
- gender,
- height and weight,
- blood type,
- allergies,
- chronic diseases,
- profession or expertise area if available.

#### Guest Requester: Mehmet Kaya

Should be used for a manually entered guest request:

- full name,
- phone number,
- location,
- emergency need type,
- short request description.

#### Volunteer / Responder: Can Yılmaz

Should have:

- active account,
- assigned request,
- visible requester details,
- visible location and urgency information.

### 7.3 Help Request Data

Prepare at least the following help requests before the demo:

| Request | Status | Purpose |
|---|---|---|
| Request 1 | Pending | Shows newly submitted request waiting for coordination. |
| Request 2 | Assigned | Shows that a responder has been assigned. |
| Request 3 | Resolved / completed if available | Shows lifecycle progression. |
| Request 4 | Guest-created request | Shows non-authenticated emergency access. |
| Request 5 | High-urgency request | Makes admin dashboard more realistic. |

### 7.4 Emergency Information Data

Prepare realistic emergency information such as:

- emergency phone numbers,
- nearby gathering areas,
- short safety instructions,
- map markers if gathering areas are map-based,
- realistic neighborhood names and district data.

### 7.5 Data Quality Rules

- Use realistic but fictional Turkish names.
- Use realistic but non-sensitive addresses.
- Avoid joke names and placeholder text like “test test.”
- Keep request descriptions short and believable.
- Prepare all important data before the demo.
- Do not rely on creating every record live during the presentation.

Example request descriptions:

- “Elderly person needs mobility assistance after the earthquake.”
- “Family is trapped near the apartment entrance and needs urgent help.”
- “User needs medicine delivery due to chronic illness.”
- “Guest requester reports a blocked street near the gathering area.”

## 8. Role Assignments

There are 7 team members, and each member will present one part.

| Team Member | Responsibility |
|---|---|
| Speaker 1 | Introduction, cross-platform summary, closing |
| Speaker 2 | Web admin overview |
| Speaker 3 | Web help request monitoring |
| Speaker 4 | Web emergency information / gathering areas |
| Speaker 5 | Mobile registered citizen flow |
| Speaker 6 | Mobile guest request and request tracking |
| Speaker 7 | Mobile responder / assigned request flow |

Additional operational roles:

| Responsibility | Assigned To |
|---|---|
| Web demo operator | Speaker 2 or Speaker 3 |
| Mobile demo operator | Speaker 5, Speaker 6, or Speaker 7 |
| Timekeeper | One non-active speaker during each section |
| Backup operator | One teammate with screenshots/video ready |
| Note taker | One teammate observing TA/customer reactions |
| Technical recovery lead | One teammate responsible for switching to backup plan |

## 9. Rehearsal Plan

The team should rehearse the full demo at least once before the final presentation.

### Rehearsal Goals

- Keep the full demo under 8 minutes.
- Make transitions between speakers smooth.
- Avoid long technical explanations.
- Avoid unnecessary live typing.
- Make sure web-to-mobile transition is fast.
- Make sure each speaker knows exactly when to start and stop.
- Confirm that all prepared accounts and data are working.

### Rehearsal Checklist

- [ ] Web app opens from HTTPS URL.
- [ ] Admin account is already logged in.
- [ ] Admin dashboard loads correctly.
- [ ] Help request list has realistic data.
- [ ] Help request detail page works.
- [ ] Emergency information or gathering areas page works.
- [ ] Mobile app is installed and connected to production backend.
- [ ] Mobile registered user is already logged in.
- [ ] Guest request flow is ready.
- [ ] My Help Requests has meaningful request statuses.
- [ ] Assigned Request has realistic responder data.
- [ ] Screen sharing for mobile is tested.
- [ ] All speakers practiced their section.
- [ ] Backup screenshots and video are ready.

## 10. Backup Plan

### Risk 1 — Internet Connection Fails

**Backup:**

- Use a pre-recorded demo video.
- Keep screenshots of each major screen.
- Continue narration using the backup material.

### Risk 2 — Deployed Web App Fails

**Backup:**

- Use already-open browser tabs if they are still loaded.
- Use screenshots of the admin dashboard, request list, and emergency information pages.
- Continue with mobile demo if mobile still works.

### Risk 3 — Backend/API Fails During Live Submission

**Backup:**

- Do not depend only on live request creation.
- Use pre-populated help requests.
- Show the final expected state from My Help Requests or admin request list.

### Risk 4 — Mobile App Connection Fails

**Backup:**

- Use a pre-recorded mobile walkthrough.
- Use screenshots from the mobile app.
- Continue explaining the intended user flow.

### Risk 5 — Login Fails

**Backup:**

- Start from already-authenticated sessions.
- Keep multiple accounts prepared.
- Keep browser tabs and mobile screens open before the demo starts.

### Risk 6 — Time Runs Short

**Backup:**

Prioritize these sections:

1. Web admin request monitoring.
2. Mobile registered request flow.
3. Mobile assigned request flow.
4. Final summary.

Skip or shorten:

- detailed profile explanation,
- admin configuration details,
- long emergency information explanation.

## 11. Lessons From Previous Demo

In the previous demo, the presentation was weaker because the flow was not structured enough and the team focused too much on separate screens instead of one clear story.

For the final milestone, we will improve by:

- presenting a realistic crisis scenario,
- giving each speaker a clear section,
- using prepared accounts and data,
- reducing live typing,
- emphasizing deployed functionality,
- showing both web and mobile clearly,
- using admin features on web and crisis flows on mobile,
- preparing backup screenshots and video,
- rehearsing the full 8-minute flow before the demo.

## 12. Final Message

The final message of the demo is:

> NEPH is a deployed, cross-platform emergency preparedness and mutual-aid system. It helps neighborhoods prepare before disasters, request help during crises, and coordinate response through web admin tools and mobile citizen/responder workflows.