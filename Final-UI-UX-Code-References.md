# User Interface / User Experience

This section provides links to the implemented web and Android user interface code, and lists the new or significantly modified screens that should be shown with screenshots for the final milestone.

## What This Section Covers

The final milestone asks for:

1. Links to the code in the project repository for each user interface design.
2. Screenshots of only the new or significantly modified web and mobile interfaces developed in this milestone.

The UX design of NEPH focuses on emergency preparedness, help requests, volunteer coordination, safety awareness, privacy, and admin monitoring. Since users may interact with the system under stress, the interface prioritizes speed, clarity, trust, and privacy.

## UX Design Focus

| Domain Need | UX Response |
| --- | --- |
| Request help quickly | Structured emergency help request forms with clear required fields |
| Coordinate volunteers | Availability toggle, assigned request detail, resolve/cancel actions |
| Support emergency awareness | Safety status, safety circles, nearby visible users, notifications |
| Find trusted resources | Emergency information, news, gathering areas, crisis map |
| Protect sensitive data | Privacy settings for profile, health, location, and visibility |
| Support admins | Dashboard views for users, help requests, announcements, and emergency monitoring |
| Maintain consistency | Shared red-white visual language across web and Android |

## Web UI Code Links

| Interface Area | Code Links |
| --- | --- |
| Web app layout and navigation | [Root layout](https://github.com/bounswe/bounswe2026group6/blob/main/web/src/app/layout.tsx), [App shell](https://github.com/bounswe/bounswe2026group6/blob/main/web/src/components/layout/AppShell.tsx), [Top navbar](https://github.com/bounswe/bounswe2026group6/blob/main/web/src/components/layout/TopNavbar.tsx) |
| Authentication screens | [Welcome](https://github.com/bounswe/bounswe2026group6/blob/main/web/src/app/%28auth%29/page.tsx), [Login](https://github.com/bounswe/bounswe2026group6/blob/main/web/src/app/%28auth%29/login/page.tsx), [Signup](https://github.com/bounswe/bounswe2026group6/blob/main/web/src/app/%28auth%29/signup/page.tsx), [Verify email](https://github.com/bounswe/bounswe2026group6/blob/main/web/src/app/%28auth%29/verify-email/page.tsx), [Complete profile](https://github.com/bounswe/bounswe2026group6/blob/main/web/src/app/%28auth%29/complete-profile/page.tsx) |
| Home page | [Home page](https://github.com/bounswe/bounswe2026group6/blob/main/web/src/app/home/page.tsx) |
| Profile and privacy | [Profile page](https://github.com/bounswe/bounswe2026group6/blob/main/web/src/app/profile/page.tsx), [Profile view](https://github.com/bounswe/bounswe2026group6/blob/main/web/src/components/feature/profile/ProfileView.tsx), [Privacy security page](https://github.com/bounswe/bounswe2026group6/blob/main/web/src/app/privacy-security/page.tsx), [Privacy security view](https://github.com/bounswe/bounswe2026group6/blob/main/web/src/components/feature/settings/PrivacySecurityView.tsx) |
| Gathering areas and crisis map | [Gathering areas page](https://github.com/bounswe/bounswe2026group6/blob/main/web/src/app/gathering-areas/page.tsx), [Gathering areas map](https://github.com/bounswe/bounswe2026group6/blob/main/web/src/components/feature/location/GatheringAreasMap.tsx), [Crisis map page](https://github.com/bounswe/bounswe2026group6/blob/main/web/src/app/crisis-map/page.tsx), [Crisis map component](https://github.com/bounswe/bounswe2026group6/blob/main/web/src/components/feature/location/CrisisMap.tsx) |
| News and announcements | [News list](https://github.com/bounswe/bounswe2026group6/blob/main/web/src/app/news/page.tsx), [News detail](https://github.com/bounswe/bounswe2026group6/blob/main/web/src/app/news/%5BannouncementId%5D/page.tsx) |
| Notifications | [Notifications page](https://github.com/bounswe/bounswe2026group6/blob/main/web/src/app/notifications/page.tsx) |
| Admin dashboard | [Admin page](https://github.com/bounswe/bounswe2026group6/blob/main/web/src/app/admin/page.tsx), [Dashboard switcher](https://github.com/bounswe/bounswe2026group6/blob/main/web/src/components/feature/admin/AdminDashboardSwitcher.tsx), [Users view](https://github.com/bounswe/bounswe2026group6/blob/main/web/src/components/feature/admin/AdminUsersView.tsx), [Announcements view](https://github.com/bounswe/bounswe2026group6/blob/main/web/src/components/feature/admin/AdminAnnouncementsView.tsx), [Emergency overview](https://github.com/bounswe/bounswe2026group6/blob/main/web/src/components/feature/admin/AdminEmergencyOverviewView.tsx), [Emergency history](https://github.com/bounswe/bounswe2026group6/blob/main/web/src/components/feature/admin/AdminEmergencyHistoryView.tsx), [Emergency insights](https://github.com/bounswe/bounswe2026group6/blob/main/web/src/components/feature/admin/AdminEmergencyInsightsView.tsx), [Deployment monitoring](https://github.com/bounswe/bounswe2026group6/blob/main/web/src/components/feature/admin/AdminDeploymentMonitoringView.tsx) |
| Shared UI components | [Buttons](https://github.com/bounswe/bounswe2026group6/tree/main/web/src/components/ui/buttons), [Inputs](https://github.com/bounswe/bounswe2026group6/tree/main/web/src/components/ui/inputs), [Display components](https://github.com/bounswe/bounswe2026group6/tree/main/web/src/components/ui/display), [Selection components](https://github.com/bounswe/bounswe2026group6/tree/main/web/src/components/ui/selection) |

## Android UI Code Links

| Interface Area | Code Links |
| --- | --- |
| App entry and navigation | [MainActivity](https://github.com/bounswe/bounswe2026group6/blob/main/android/app/src/main/java/com/neph/MainActivity.kt), [AppNavGraph](https://github.com/bounswe/bounswe2026group6/blob/main/android/app/src/main/java/com/neph/navigation/AppNavGraph.kt) |
| Authentication screens | [Welcome](https://github.com/bounswe/bounswe2026group6/blob/main/android/app/src/main/java/com/neph/features/auth/presentation/WelcomeScreen.kt), [Login](https://github.com/bounswe/bounswe2026group6/blob/main/android/app/src/main/java/com/neph/features/auth/presentation/LoginScreen.kt), [Signup](https://github.com/bounswe/bounswe2026group6/blob/main/android/app/src/main/java/com/neph/features/auth/presentation/SignupScreen.kt), [Verify email](https://github.com/bounswe/bounswe2026group6/blob/main/android/app/src/main/java/com/neph/features/auth/presentation/VerifyEmailScreen.kt), [Complete profile](https://github.com/bounswe/bounswe2026group6/blob/main/android/app/src/main/java/com/neph/features/auth/presentation/CompleteProfileScreen.kt) |
| Home and emergency actions | [Home screen](https://github.com/bounswe/bounswe2026group6/blob/main/android/app/src/main/java/com/neph/features/home/presentation/HomeScreen.kt), [Available to help card](https://github.com/bounswe/bounswe2026group6/blob/main/android/app/src/main/java/com/neph/features/availability/presentation/AvailableToHelpCard.kt) |
| Request help flow | [Request help screen](https://github.com/bounswe/bounswe2026group6/blob/main/android/app/src/main/java/com/neph/features/requesthelp/presentation/RequestHelpScreen.kt), [My help requests](https://github.com/bounswe/bounswe2026group6/blob/main/android/app/src/main/java/com/neph/features/myhelprequests/presentation/MyHelpRequestsScreen.kt), [Help request map](https://github.com/bounswe/bounswe2026group6/blob/main/android/app/src/main/java/com/neph/features/helprequestmap/presentation/HelpRequestMapScreen.kt) |
| Volunteer assignment | [Assigned request screen](https://github.com/bounswe/bounswe2026group6/blob/main/android/app/src/main/java/com/neph/features/assignedrequest/presentation/AssignedRequestScreen.kt) |
| Safety status and circles | [Safety circles screen](https://github.com/bounswe/bounswe2026group6/blob/main/android/app/src/main/java/com/neph/features/safetycircles/presentation/SafetyCirclesScreen.kt), [Circle status card](https://github.com/bounswe/bounswe2026group6/blob/main/android/app/src/main/java/com/neph/features/safetycircles/presentation/CircleStatusCard.kt), [Nearby visible users](https://github.com/bounswe/bounswe2026group6/blob/main/android/app/src/main/java/com/neph/features/nearbyusers/presentation/NearbyVisibleUsersScreen.kt) |
| Profile and privacy | [Profile screen](https://github.com/bounswe/bounswe2026group6/blob/main/android/app/src/main/java/com/neph/features/profile/presentation/ProfileScreen.kt), [Edit profile screen](https://github.com/bounswe/bounswe2026group6/blob/main/android/app/src/main/java/com/neph/features/profile/presentation/EditProfileScreen.kt), [Privacy security screen](https://github.com/bounswe/bounswe2026group6/blob/main/android/app/src/main/java/com/neph/features/privacysecurity/presentation/PrivacySecurityScreen.kt), [Settings screen](https://github.com/bounswe/bounswe2026group6/blob/main/android/app/src/main/java/com/neph/features/settings/presentation/SettingsScreen.kt) |
| Emergency information and maps | [Emergency info](https://github.com/bounswe/bounswe2026group6/blob/main/android/app/src/main/java/com/neph/features/emergencyinfo/presentation/EmergencyInfoScreen.kt), [Gathering areas](https://github.com/bounswe/bounswe2026group6/blob/main/android/app/src/main/java/com/neph/features/gatheringareas/presentation/GatheringAreasScreen.kt), [Map integration](https://github.com/bounswe/bounswe2026group6/blob/main/android/app/src/main/java/com/neph/ui/map/NephMapIntegration.kt) |
| News and notifications | [News screen](https://github.com/bounswe/bounswe2026group6/blob/main/android/app/src/main/java/com/neph/features/news/presentation/NewsScreen.kt), [Announcement detail](https://github.com/bounswe/bounswe2026group6/blob/main/android/app/src/main/java/com/neph/features/news/presentation/AnnouncementDetailScreen.kt), [Notifications screen](https://github.com/bounswe/bounswe2026group6/blob/main/android/app/src/main/java/com/neph/features/notifications/presentation/NotificationsScreen.kt) |
| Shared UI components | [Layout components](https://github.com/bounswe/bounswe2026group6/tree/main/android/app/src/main/java/com/neph/ui/layout), [Buttons](https://github.com/bounswe/bounswe2026group6/tree/main/android/app/src/main/java/com/neph/ui/components/buttons), [Inputs](https://github.com/bounswe/bounswe2026group6/tree/main/android/app/src/main/java/com/neph/ui/components/inputs), [Display components](https://github.com/bounswe/bounswe2026group6/tree/main/android/app/src/main/java/com/neph/ui/components/display), [Selection components](https://github.com/bounswe/bounswe2026group6/tree/main/android/app/src/main/java/com/neph/ui/components/selection) |

## Screenshots

Screenshots of the new or significantly modified interfaces are provided directly in the main Final Deliverables wiki page. This linked page focuses on repository code references for the implemented UI designs.

## Summary

The final UI/UX work expands the MVP experience from basic authentication, profile, help request, and availability flows into a broader emergency coordination product. The final release adds or significantly improves admin emergency monitoring, announcements, notifications, safety circles, safety status, nearby users, gathering areas, and privacy controls while keeping the emergency-focused UX principles of speed, clarity, and trust.
