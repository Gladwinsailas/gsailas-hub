# GSAILAS Hub V2.0
Preserve existing home screen and navigation. No production activation until tested.

## Backend requirements
- Authentication: verified email, password reset, server-managed sessions, roles for job seekers, employers, agents, dealers, buyers and administrators.
- Database: listings, applications, appointments, saved listings, profiles, reports, verification requests, conversations and messages; enforce ownership and role authorization server-side.
- Private file storage: signed upload/download URLs, size/type validation, malware scanning, private CV access with applicant consent; strip image location metadata.
- Messaging: authenticated participants only, blocking, reporting, rate limits and opt-in push notifications.
- Location: optional foreground permission, manual city search fallback, approximate public location, never expose private GPS coordinates.
- Administration: role-restricted moderation, audit logs, verification review, appeals and deletion requests; no automatic verified badges.
- Advertising: labeled sponsored listings, test-only payments until explicitly approved, server-side payment verification, no job application fees.

## Release gates
POPIA privacy review, retention and deletion policies, access-control tests, upload tests, notification consent, abuse controls, Android installation tests. No credentials in GitHub or APK. Backend provider and deployment pending. All existing V1.2 local flows retained.
