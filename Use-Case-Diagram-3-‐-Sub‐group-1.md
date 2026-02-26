
<img width="878" height="662" alt="lab3 (1)" src="https://github.com/user-attachments/assets/f4a1fa75-c342-46aa-8d77-69bb6989397f" />

# Notes

## Assumptions
- **Registration requires connectivity:** We assumed initial sign-up and email verification require internet connectivity, as stated in the pre-conditions.
- **Minimum required fields:** We assumed email + password + name + phone are required to create an account; other profile fields may be completed during onboarding or later.
- **Location model:** We assumed *country/city* can be stored without enabling live location sharing, and live GPS sharing is optional.
- **Email verification actor:** We assumed email verification is handled via an external **Email Service** actor.

## Ambiguities
- **Mandatory vs optional profile fields:** The scenario lists physical and medical details in profile setup, but it is unclear which are mandatory at registration versus optional later (e.g., medical history).
- **Privacy configuration timing:** It’s unclear whether privacy settings must be configured during onboarding or can be skipped and set later.
- **Emergency-only visibility rule:** “Visible only during emergencies” is not precisely defined (who triggers an emergency state, when it starts/ends, and who is authorized to view the data).
- **Update permissions:** “Control who can see her information” could mean role-based access (helpers/admin) or user-to-user sharing; the target audience of “public” visibility isn’t explicitly specified.