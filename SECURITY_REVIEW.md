# Mama-Track — Initial Security Review

**Review date:** 24 December 2026  
**Scope:** Static review of selected files in the public repository. This is not a penetration test, legal assessment, or clinical validation.

## Executive Summary

The current repository should be treated as a prototype. It is not ready to store real patient records or support clinical decisions.

The highest-priority issue is the Firestore rules: several patient-related collections allow every authenticated user to read and write records. The Express AI assessment endpoint also lacks visible authentication and authorization checks.

## Findings

### High — Patient records are not sufficiently restricted

**Location:** `firestore.rules`

The rules for patients, patient visits, children, appointments, and reminders allow access based only on whether `request.auth` is present. Signing in is therefore enough to access records across those collections; the rules do not limit access to the patient who owns a record or to a care worker assigned to that patient.

**Required action:** Design and test collection-specific rules using verified ownership and care-team assignments. Use server-controlled role claims or another trusted authorization source. Do not rely on a role value supplied by the client.

### High — AI assessment endpoint has no visible server-side authentication

**Location:** `src/server.ts`

The `/api/assess-risk` endpoint accepts a request body and calls the Gemini API. The route does not visibly verify a Firebase ID token or check whether the caller is authorized to access the patient information.

**Required action:** Verify the caller's Firebase ID token on the server, enforce role and record-level permissions, validate the request schema, limit request size, and add rate limiting. Avoid sending identifiable health information to an external AI service until the privacy and governance requirements have been reviewed.

### High — AI output is not clinically validated

**Locations:** `src/server.ts`, `src/pages/RiskAssessment.tsx`

The assessment is generated through a language-model prompt. The client code also supplies placeholder history values, including a fixed visit count and blood-pressure value. The generated result is written back to the patient record.

**Required action:** Keep this feature demonstrative only. Do not use it for diagnosis, triage, or treatment decisions. Remove mock inputs from any real workflow, validate model output, document limitations, and require qualified clinical review before any result is considered.

### Medium — Privileged role is tied to a hard-coded email

**Locations:** `firestore.rules`, `src/hooks/useAuth.tsx`

The administrator role is associated with a hard-coded email address. A client-visible email comparison is not a robust way to grant privileged access.

**Required action:** Use trusted, server-managed role assignment such as Firebase custom claims. Ensure users cannot assign themselves administrator or healthcare-worker privileges.

### Medium — Client-side route protection is not a security boundary

**Location:** `src/App.tsx`

The `PrivateRoute` component checks whether a user is signed in before displaying application pages. This is useful for navigation, but it does not protect Firestore data or server endpoints.

**Required action:** Enforce authorization independently in Firestore rules and every protected server route.

## Configuration Notes

- Keep the Gemini API key on the server in an untracked environment file or secret manager.
- The Firebase web API key in client configuration is normally a public application identifier, not an administrator credential. Restrict its use where supported and rely on strong Authentication, Firestore rules, and App Check for data protection.
- Keep real environment files, service-account files, passwords, and patient data out of Git.
- Use synthetic records for development and demonstrations.

## Recommended Remediation Order

1. Do not enter real patient information into the current application.
2. Design patient ownership and care-worker assignment rules.
3. Replace broad Firestore permissions and test them using the Firebase Emulator Suite.
4. Add server-side Firebase token verification, role checks, input validation, and rate limits.
5. Remove placeholder clinical values and prevent unreviewed AI output from being treated as a clinical result.
6. Add automated tests, privacy review, audit logging, and deployment checks.

## Review Limitations

This review is based on the files inspected in the repository at the time of review. It does not establish that the application is secure or insecure in every deployment configuration. Re-run the review after security changes and before any pilot involving real users or health information.
