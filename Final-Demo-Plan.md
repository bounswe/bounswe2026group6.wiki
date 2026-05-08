# Final Demo Plan — NEPH

## 1. Demo Goal

The goal of this demo is to present **NEPH — Neighborhood Emergency Preparedness Hub** as a deployed, live, cross-platform emergency preparedness and mutual-aid system through a realistic crisis story.

The demo will focus on a short earthquake scenario instead of presenting features one by one. We will show how NEPH supports:

- citizens requesting help during a crisis,
- guest users requesting help without logging in,
- mobile-first and offline-first emergency usage,
- volunteers becoming available and seeing nearby needs,
- responders viewing assigned requests,
- admins/coordinators monitoring the crisis from the web,
- users accessing preparedness features such as gathering areas and emergency information.

The demo will be performed on the deployed application through a secure public HTTPS URL.

## 2. Demo Assumptions

For the final demo, we assume that the following are working:

- Web application is deployed and accessible via HTTPS.
- Mobile app is connected to the deployed backend.
- Authentication works on both platforms.
- Demo accounts and realistic data are already prepared before the presentation.
- Help request creation, guest request creation, request tracking, volunteer availability, assigned request, help request map, gathering areas, and admin dashboard are functional enough for the demo.
- At least one active request, one guest request, one assigned request, and one resolved/closed request exist in the demo data.
- Backup screenshots or a short backup video are prepared in case live submission, location, or map services fail.

## 3. Core Demo Story

The demo follows a neighborhood earthquake scenario.

An earthquake affects a neighborhood. A registered resident who had prepared their NEPH profile requests help quickly from the mobile app. Another person cannot log in, but still creates a guest help request. A volunteer marks themselves available and checks the live help request map to understand where help is needed. A coordinator monitors the situation from the web admin dashboard. A responder opens their assigned request on mobile and sees the requester’s details, location, urgency, risks, and contact information.

The main message is:

> NEPH connects people who need help, people who can help, and coordinators who need to understand the whole crisis.

## 4. Demo Structure

Total target duration: **8 minutes**

| Time | Speaker | Platform | Section | Purpose |
|---|---|---|---|---|
| 0:00–0:30 | Kağan Can | Verbal / Web landing | Introduction | Briefly explain NEPH’s vision and the earthquake scenario. |
| 0:30–1:30 | Ethem Erinç Cengiz | Mobile | Registered citizen request flow | Show a prepared user creating or opening a help request quickly. |
| 1:30–2:20 | Gülce Tahtasız | Mobile | Guest request flow | Show that urgent help is not blocked behind authentication. |
| 2:20–3:05 | Mehmet Can Gürbüz | Mobile | Offline-first request tracking | Show My Help Requests and explain local save / sync behavior. |
| 3:05–4:00 | Rojhat Delibaş | Mobile | Volunteer availability and help request map | Show becoming available and viewing active needs on the map. |
| 4:00–5:10 | Berat Sayın | Web | Admin emergency overview | Show coordinator dashboard, status, urgency, and active operational data. |
| 5:10–6:15 | Alper Kartkaya | Mobile | Responder assigned request flow | Show assigned request details, contact info, location, and directions. |
| 6:15–7:15 | Mehmet Can Gürbüz | Mobile | Gathering areas and preparedness | Show nearby gathering areas and explain preparedness value. |
| 7:15–8:00 | Kağan Can | Verbal | Closing | Summarize the full deployed cross-platform emergency workflow. |

## 5. User Scenarios

### Scenario 1 — Registered Citizen Requests Help During the Earthquake

**User role:** Registered resident  
**Example user:** Ayşe Demir  
**Platform:** Mobile  
**Purpose:** Show the main crisis flow for a prepared NEPH user.

**Flow:**

1. Open the mobile app as a logged-in resident.
2. Show the home screen.
3. Tap the emergency help action.
4. Open Request Help.
5. Show that profile-related fields are already filled or reused.
6. Select emergency-specific information such as help type, risk flags, vulnerable groups, and description.
7. Submit the request or show a prepared successful request state.
8. Navigate to My Help Requests and show that the request is trackable.

**What this proves:**

- Prepared users can request help faster.
- Mobile is suitable for crisis usage.
- Profile data becomes useful during emergencies.
- Help requests are structured and trackable.

---

### Scenario 2 — Guest User Can Still Request Help

**User role:** Guest requester  
**Example user:** Mehmet Kaya  
**Platform:** Mobile  
**Purpose:** Show that emergency help is not blocked behind login.

**Flow:**

1. Start from guest mode or continue as guest.
2. Open Request Help.
3. Show that guest users manually enter identity, contact, and location fields.
4. Select request type and urgency-related details.
5. Submit the request or show prepared success state.
6. Open My Help Requests and show the guest request tracked on the device.

**What this proves:**

- NEPH supports people who cannot log in during a crisis.
- Guest and registered users share the same core request concept.
- Emergency access is inclusive.

---

### Scenario 3 — Offline-First Request Tracking

**User role:** Citizen / requester  
**Platform:** Mobile  
**Purpose:** Show that NEPH considers unstable disaster connectivity.

**Flow:**

1. Open My Help Requests.
2. Show the current active request.
3. Point out local/sync-related behavior if visible, such as saved locally, pending sync, retry sync, or last synced.
4. Explain that requests are saved locally first and queued for synchronization.
5. Mention that the app keeps the best local state when connection is unstable.

**What this proves:**

- NEPH is designed for disaster conditions.
- Requests do not disappear after submission.
- Mobile app supports local persistence and synchronization.
- Users can still see request state under unstable connectivity.

---

### Scenario 4 — Volunteer Becomes Available and Uses Help Request Map

**User role:** Volunteer neighbor  
**Example user:** Can Yılmaz  
**Platform:** Mobile  
**Purpose:** Show the response side before assignment.

**Flow:**

1. Open the mobile app as a volunteer.
2. Show the home screen.
3. Show or enable Available to Help.
4. Navigate to Help Request Map.
5. Show active/waiting requests on the map.
6. Filter or select one request marker.
7. Show request type, priority, location, and opened time.
8. Mention or tap directions if safe.

**What this proves:**

- Volunteers have an active role in NEPH.
- Help requests become visible on a crisis map.
- The map gives situational awareness.
- Location-based coordination is part of the system.

---

### Scenario 5 — Admin / Coordinator Monitors the Crisis from Web

**User role:** Admin / coordinator  
**Platform:** Web  
**Purpose:** Show that NEPH supports coordination, not only request submission.

**Flow:**

1. Open the deployed web application through HTTPS.
2. Start from an already-authenticated admin/coordinator account.
3. Open the admin dashboard.
4. Show Emergency Overview.
5. Show headline metrics such as total, active, resolved, and closed emergencies.
6. Show status breakdown such as pending, in progress, resolved, and cancelled.
7. Show urgency breakdown.
8. Show active operational snapshot with request type, urgency, priority, and region.
9. If time allows, briefly load or mention region summary.

**What this proves:**

- The web platform supports coordination and oversight.
- Admins can understand the current emergency situation.
- Multiple active requests, statuses, urgency levels, and regions are visible.

---

### Scenario 6 — Responder Views Assigned Request

**User role:** Volunteer / responder  
**Example user:** Can Yılmaz  
**Platform:** Mobile  
**Purpose:** Show the final response step after a request is assigned.

**Flow:**

1. Open the mobile app as a responder or assigned user.
2. Navigate to Assigned Request.
3. Show requester details, location, need type, urgency, and priority.
4. Show situation details such as description, affected people count, risk flags, vulnerable groups, and blood type if available.
5. Show contact information.
6. Show directions or route information if available.
7. Mention the Release Assignment action without using it unless safe.

**What this proves:**

- NEPH supports both requesters and responders.
- Assignments become actionable on mobile.
- Responders can see the key details needed in the field.

---

### Scenario 7 — Gathering Areas and Preparedness

**User role:** Citizen / resident  
**Platform:** Mobile  
**Purpose:** Show that NEPH is also useful before and during emergencies, not only after a help request.

**Flow:**

1. Open Gathering Areas.
2. Use current location or show a prepared nearby result.
3. Show nearby gathering areas on the map.
4. Show categories such as assembly point, shelter, hospital, police, fire station, or pharmacy.
5. Select one gathering area.
6. Show distance, address/coordinates, and directions if available.

**What this proves:**

- NEPH also supports preparedness.
- Users can find safe nearby locations.
- Map and location infrastructure is reused across important crisis flows.

## 6. Detailed 8-Minute Script

### 0:00–0:30 — Introduction

**Kağan Can:**

“Today we will demonstrate NEPH, our Neighborhood Emergency Preparedness Hub. NEPH helps neighborhoods prepare before disasters and coordinate help during crisis situations.”

“In this demo, we will follow one earthquake scenario. A resident requests help, a guest user also requests help, volunteers become available, coordinators monitor the crisis, and responders act on assigned requests.”

**Action:**

- Show the deployed web application.
- Make sure the HTTPS URL is visible.
- Keep this section short.

---

### 0:30–1:30 — Mobile Registered Citizen Request Flow

**Ethem Erinç Cengiz:**

“I am Ayşe, a registered resident. I had already completed my NEPH profile before the earthquake, so now I can request help quickly.”

**Action:**

1. Open the mobile app as a registered resident.
2. Show the home screen.
3. Tap “I need help now” or open Request Help.
4. Show profile-based fields reused or prefilled.
5. Select emergency help type and risk/vulnerability details.
6. Show a short description.
7. Submit the request or show prepared success state.
8. Open My Help Requests briefly.

**Ethem Erinç Cengiz:**

“Because the profile was prepared earlier, the user does not need to re-enter everything during a stressful moment. NEPH turns preparedness data into faster emergency action.”

---

### 1:30–2:20 — Mobile Guest Request Flow

**Gülce Tahtasız:**

“Now we switch to someone who cannot log in. During a disaster, a person may forget their password, use someone else’s phone, or not have an account yet.”

**Action:**

1. Show guest mode or continue as guest.
2. Open Request Help.
3. Show manual guest fields such as name, phone, location, request type, and description.
4. Submit the request or show prepared guest request state.
5. Open My Help Requests as guest.

**Gülce Tahtasız:**

“The guest flow makes sure urgent help is not blocked behind authentication. Registered users are faster, but guests are still able to request help.”

---

### 2:20–3:05 — Offline-First Request Tracking

**Mehmet Can Gürbüz:**

“In a real earthquake, internet connection may be unstable. NEPH’s mobile crisis flows are designed with offline-first behavior.”

**Action:**

1. Open My Help Requests.
2. Show the current active request.
3. Point out local/sync-related state if visible.
4. Mention that requests are saved locally and queued for synchronization.
5. Show that the user can still view the request state.

**Mehmet Can Gürbüz:**

“The important point is that the mobile app does not depend on perfect connectivity at every second. It keeps local request data and synchronizes when the network is available.”

---

### 3:05–4:00 — Volunteer Availability and Help Request Map

**Rojhat Delibaş:**

“Now I am a nearby volunteer. After checking that I am safe, I want to help people around me.”

**Action:**

1. Open mobile app as a volunteer.
2. Show Available to Help card or already-enabled availability state.
3. Navigate to Help Request Map.
4. Show active/waiting requests on the map.
5. Select one marker.
6. Show request type, priority, location, and opened time.
7. Mention directions/open map action.

**Rojhat Delibaş:**

“The help request map turns separate emergency requests into a neighborhood-level crisis view. Volunteers can see where help is needed and what type of help is urgent.”

---

### 4:00–5:10 — Web Admin Emergency Overview

**Berat Sayın:**

“While residents and volunteers use the mobile app, coordinators use the web dashboard to monitor the whole crisis.”

**Action:**

1. Switch to the deployed web app.
2. Open the already-authenticated admin session.
3. Navigate to Admin Dashboard.
4. Show Emergency Overview.
5. Show headline metrics.
6. Show status breakdown.
7. Show urgency breakdown.
8. Show active operational snapshot.
9. If time allows, briefly show region summary.

**Berat Sayın:**

“This gives coordinators a central view of the emergency: how many requests are active, how urgent they are, and where they are concentrated.”

---

### 5:10–6:15 — Mobile Responder Assigned Request Flow

**Alper Kartkaya:**

“Now we move from coordination to action. I am the responder assigned to a request.”

**Action:**

1. Open the mobile app as a responder.
2. Navigate to Assigned Request.
3. Show request summary, status, urgency, and priority.
4. Show situation details.
5. Show risk flags, vulnerable groups, and blood type if available.
6. Show location and directions.
7. Show contact information.
8. Mention Release Assignment without using it unless safe.

**Alper Kartkaya:**

“This screen gives the responder the information needed in the field: who needs help, where to go, what risks exist, and how to contact the requester.”

---

### 6:15–7:15 — Gathering Areas and Preparedness

**Mehmet Can Gürbüz:**

“NEPH is not only about requesting help. It also supports preparedness and safe movement during a crisis.”

**Action:**

1. Open Gathering Areas.
2. Use current location or show prepared nearby result.
3. Show gathering area markers on the map.
4. Show category filters.
5. Select one gathering area.
6. Show distance, address/coordinates, and directions.

**Mehmet Can Gürbüz:**

“Gathering areas show that NEPH is useful before and during emergencies. Users can find nearby safe locations from the same mobile app.”

---

### 7:15–8:00 — Closing

**Kağan Can:**

“To summarize, NEPH is a deployed, cross-platform emergency preparedness and mutual-aid platform.”

“In this scenario, a registered resident requested help quickly, a guest user was still able to request help, the mobile app preserved request state with offline-first behavior, volunteers saw active requests on the map, coordinators monitored the crisis from the web dashboard, and responders used assigned request details to act.”

“We could not show every feature in eight minutes, but the deployed system also includes emergency information, notifications, safety circles, privacy settings, nearby users, admin history, insights, announcements, and user management.”

**Action:**

- End on Admin Emergency Overview, Help Request Map, or Assigned Request screen.
- Do not open a new feature at the last second.

## 7. Demo Data Strategy

### 7.1 User Roles

| Role | Example User | Platform | Purpose |
|---|---|---|
| Admin / coordinator | Admin User | Web | Monitors requests and emergency data. |
| Registered resident | Ayşe Demir | Mobile | Shows prepared citizen and logged-in request flow. |
| Guest requester | Mehmet Kaya | Mobile | Shows help request without login. |
| Volunteer / responder | Can Yılmaz | Mobile | Shows availability, map usage, and assigned request flow. |
| Preparedness user | Any demo user | Mobile | Shows gathering areas and emergency information. |

### 7.2 Pre-Populated Users

#### Admin User

Should have access to:

- admin dashboard,
- emergency overview,
- active operational snapshot,
- emergency history or insights if needed,
- user/request visibility.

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
- availability flow ready,
- assigned request,
- visible requester details,
- visible location and urgency information.

### 7.3 Help Request Data

Prepare at least the following help requests before the demo:

| Request | Status | Purpose |
|---|---|---|
| Request 1 | Pending / active | Shows newly submitted registered request. |
| Request 2 | Pending / active | Shows guest-created request. |
| Request 3 | Assigned / in progress | Shows responder assigned request flow. |
| Request 4 | Waiting / active with coordinates | Shows Help Request Map. |
| Request 5 | Resolved / completed if available | Shows lifecycle progression and admin metrics. |
| Request 6 | High urgency | Makes admin dashboard and map more realistic. |

### 7.4 Emergency Information Data

Prepare realistic emergency information such as:

- emergency phone numbers,
- nearby gathering areas,
- gathering area categories,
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

- “Elderly neighbor cannot leave the building after the earthquake.”
- “Family needs temporary shelter after building damage.”
- “Guest requester reports a blocked street and needs water for two people.”
- “Person with chronic illness needs urgent medicine and first aid support.”
- “Resident needs evacuation support due to blocked apartment entrance.”

## 8. Role Assignments

There are 7 team members, and each member will present one part.

| Team Member | Responsibility |
|---|---|
| Kağan Can | Introduction, scenario framing, transitions, closing |
| Ethem Erinç Cengiz | Registered resident mobile request flow |
| Gülce Tahtasız | Guest request flow |
| Mehmet Can Gürbüz | Offline-first explanation and gathering areas |
| Rojhat Delibaş | Volunteer availability and Help Request Map |
| Berat Sayın | Web admin emergency overview |
| Alper Kartkaya | Mobile assigned responder flow |

Additional operational roles:

| Responsibility | Assigned To |
|---|---|
| Web demo operator | Berat Sayın |
| Mobile demo operator | Ethem Erinç Cengiz / Gülce Tahtasız / Rojhat Delibaş / Alper Kartkaya |
| Timekeeper | Kağan Can or a non-active speaker |
| Backup operator | Mehmet Can Gürbüz |
| Note taker | One teammate observing TA/customer reactions |
| Technical recovery lead | Mehmet Can Gürbüz or Berat Sayın |

## 9. Rehearsal Plan

The team should rehearse the full demo at least once before the final presentation.

### Rehearsal Goals

- Keep the full demo under 8 minutes.
- Make transitions between speakers smooth.
- Present the demo as one earthquake story, not as separate feature descriptions.
- Avoid long technical explanations.
- Avoid unnecessary live typing.
- Make sure web-to-mobile transition is fast.
- Make sure each speaker knows exactly when to start and stop.
- Confirm that all prepared accounts and data are working.

### Rehearsal Checklist

- [ ] Web app opens from HTTPS URL.
- [ ] Admin account is already logged in.
- [ ] Admin dashboard loads correctly.
- [ ] Emergency overview has meaningful data.
- [ ] Help request map has active requests.
- [ ] Mobile app is installed and connected to production backend.
- [ ] Mobile registered user is already logged in.
- [ ] Guest request flow is ready.
- [ ] My Help Requests has meaningful request statuses.
- [ ] Offline/local/sync behavior can be explained clearly.
- [ ] Volunteer availability flow is ready.
- [ ] Assigned Request has realistic responder data.
- [ ] Gathering Areas page works or has prepared state.
- [ ] Screen sharing for mobile is tested.
- [ ] All speakers practiced their section.
- [ ] Backup screenshots and video are ready.

## 10. Backup Plan

### Risk 1 — Internet Connection Fails

**Backup:**

- Use a pre-recorded demo video.
- Keep screenshots of each major screen.
- Continue narration using the backup material.
- Emphasize that offline-first behavior is part of NEPH’s crisis design.

### Risk 2 — Deployed Web App Fails

**Backup:**

- Use already-open browser tabs if they are still loaded.
- Use screenshots of the admin dashboard, emergency overview, and operational snapshot.
- Continue with mobile demo if mobile still works.

### Risk 3 — Backend/API Fails During Live Submission

**Backup:**

- Do not depend only on live request creation.
- Use pre-populated help requests.
- Show the final expected state from My Help Requests, Help Request Map, or admin overview.

### Risk 4 — Mobile App Connection Fails

**Backup:**

- Use a pre-recorded mobile walkthrough.
- Use screenshots from the mobile app.
- Show local request state if available.
- Continue explaining the intended user flow.

### Risk 5 — Login Fails

**Backup:**

- Start from already-authenticated sessions.
- Keep multiple accounts prepared.
- Keep browser tabs and mobile screens open before the demo starts.

### Risk 6 — Location or Map Service Fails

**Backup:**

- Use prepared coordinates or manually entered location.
- Use already-loaded map state.
- Use screenshots of Help Request Map and Gathering Areas.
- Explain that users can continue with manual location entry.

### Risk 7 — Time Runs Short

**Backup:**

Prioritize these sections:

1. Mobile registered request flow.
2. Mobile guest request flow.
3. Offline-first request tracking.
4. Web admin emergency overview.
5. Mobile assigned request flow.

Skip or shorten:

- detailed profile explanation,
- long guest form typing,
- gathering area filters,
- admin history/insights,
- notifications,
- safety circles,
- privacy settings.

## 11. Lessons From Previous Demo

In the previous demo, the presentation was weaker because the flow was not structured enough and the team focused too much on separate screens instead of one clear story.

For the final milestone, we will improve by:

- presenting a realistic earthquake scenario,
- giving each speaker a clear role,
- making the demo feel like one connected crisis workflow,
- using prepared accounts and data,
- reducing live typing,
- emphasizing deployed functionality,
- showing both web and mobile clearly,
- showing the most important product value instead of every feature,
- preparing backup screenshots and video,
- rehearsing the full 8-minute flow before the demo.

## 12. Final Message

The final message of the demo is:

> NEPH is a deployed, cross-platform emergency preparedness and mutual-aid system. It helps neighborhoods prepare before disasters, request help during crises, coordinate volunteers and responders, and monitor emergency activity through a live web dashboard.

A shorter version for the closing:

> NEPH connects people who need help, people who can help, and coordinators who need to understand the whole crisis.