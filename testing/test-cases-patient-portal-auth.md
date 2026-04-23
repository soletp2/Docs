# Test Cases — Patient Portal Authentication
## Example Platform

| Field | Value |
|---|---|
| **Document ID** | TC-AUTH-2026-001 |
| **Module** | Patient Portal — Authentication & Registration |
| **Requirement Refs** | FR-101 through FR-105 |
| **Author** | Pavlo Soletskyi |
| **Last Updated** | 2026-02-28 |

---

## TC-101: Successful Patient Registration

**Priority:** High | **Requirement:** FR-101 | **Type:** Functional

**Preconditions:** A matching user record exists in the source system (Sample User, DOB: 1990-05-15, Account ID: ACCT-12345). No prior portal registration.

| Step | Action | Expected Result |
|---|---|---|
| 1 | Navigate to `/register` | Registration form loads within 2 seconds |
| 2 | Enter: Sample User, DOB 05/15/1990, email sample.user@example.test, ACCT-12345 | Validation passes on all fields |
| 3 | Click "Create Account" | Loading indicator appears |
| 4 | Wait for processing | Success: "Account created. Check your email to verify." |
| 5 | Check email inbox | Confirmation email received within 30 seconds |
| 6 | Click verification link | Login page with "Email verified" banner |

**Postconditions:** Account active in IAM; linked to the source-system record.

---

## TC-102: Registration with Mismatched Data

**Priority:** High | **Requirement:** FR-102 | **Type:** Negative

**Preconditions:** No matching source-system record exists for the submitted data.

| Step | Action | Expected Result |
|---|---|---|
| 1 | Navigate to `/register` | Form loads |
| 2 | Enter: Example User, DOB 01/01/1985, ACCT-99999 | Fields accept input |
| 3 | Click "Create Account" | Error: "We could not verify your identity" within 10 seconds |
| 4 | Verify IAM | No new account created |

**Postconditions:** Manual review ticket created in admin queue.

---

## TC-103: Login with Valid Credentials + TOTP MFA

**Priority:** Critical | **Requirement:** FR-103 | **Type:** Functional

**Preconditions:** Active account with TOTP MFA configured.

| Step | Action | Expected Result |
|---|---|---|
| 1 | Navigate to `/login` | Login form loads |
| 2 | Enter valid email and password | Fields accept input |
| 3 | Click "Sign In" | MFA prompt: "Enter 6-digit code from authenticator" |
| 4 | Enter valid TOTP code | Code accepted |
| 5 | Click "Verify" | Dashboard loads within 2 seconds |

**Postconditions:** Audit log: `LOGIN_SUCCESS` with timestamp and IP.

---

## TC-104: Login with Invalid MFA Code

**Priority:** Critical | **Requirement:** FR-103 | **Type:** Negative

| Step | Action | Expected Result |
|---|---|---|
| 1 | Complete login up to MFA prompt | MFA screen appears |
| 2 | Enter invalid code: `000000` | Error: "Invalid verification code" |
| 3 | Verify session | No session token issued |

**Postconditions:** Audit log: `MFA_FAILURE`; failed attempt counter incremented.

---

## TC-105: Account Lockout After 5 Failed Attempts

**Priority:** Critical | **Requirement:** FR-104 | **Type:** Security

**Preconditions:** Active account, 0 failed attempts.

| Step | Action | Expected Result |
|---|---|---|
| 1–2 | Login with wrong password (attempts 1–2) | "Invalid email or password" |
| 3 | Wrong password (attempt 3) | Warning: "2 attempts remaining" |
| 4 | Wrong password (attempt 4) | Warning: "1 attempt remaining" |
| 5 | Wrong password (attempt 5) | "Account locked for 15 minutes" |
| 6 | Login with correct password | "Account temporarily locked" |
| 7 | Check email | Lockout notification received |
| 8 | Wait 15 min, login correctly | Login succeeds |

**Postconditions:** Audit log for all 5 failures + lockout event. Account unlocks after 15 min.

---

## TC-106: SSO via SMART on FHIR

**Priority:** Medium | **Requirement:** FR-105 | **Type:** Integration

**Preconditions:** Provider logged into EMR; patient context active.

| Step | Action | Expected Result |
|---|---|---|
| 1 | Click "Open Patient Portal" in EMR | SMART launch initiated |
| 2 | Wait for auth flow | Portal loads without manual login |
| 3 | Verify patient context | Dashboard shows correct patient data |

**Postconditions:** Audit log: `SSO_LOGIN` with SMART context ID.

---

## Traceability

| Test Case | Requirement | Priority | Type |
|---|---|---|---|
| TC-101 | FR-101 | High | Functional |
| TC-102 | FR-102 | High | Negative |
| TC-103 | FR-103 | Critical | Functional |
| TC-104 | FR-103 | Critical | Negative |
| TC-105 | FR-104 | Critical | Security |
| TC-106 | FR-105 | Medium | Integration |
