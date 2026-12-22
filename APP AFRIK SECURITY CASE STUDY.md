# AppAfrik Security Engineering Case Study

## 1. Project Overview

**Project:** AppAfrik
**Category:** Social media and live-streaming platform
**Role:** Application Developer and Security Implementation Lead
**Technology:** Flutter, Firebase Authentication, Cloud Firestore, Firebase Cloud Functions, Firebase Storage, and LiveKit.

### Objective

Design and implement application-security controls for a cross-platform social platform handling user accounts, private contact information, user-generated content, live interactions, virtual currency, and creator earnings.

The security work focused on data protection, authorization, backend security, and financial record integrity.

## 2. User Data Protection and Privacy

### Security challenge

Public profile information must remain separate from private user contact information.

### Implementation

- Separated public user profiles from private contact records.
- Stored email addresses and phone numbers in private Firestore documents.
- Restricted private contact access to the authenticated account owner.
- Prevented sensitive contact fields from being written into public profile documents.
- Introduced account-status checks for relevant protected operations.

### Migration and verification

An existing-data migration moved email and phone information from public user documents into private contact documents.

Recorded verification results:

- 13 public user documents scanned.
- 12 records migrated.
- 12 private contact documents verified.
- Zero public user documents retaining email or phone fields.
- Zero missing or invalid migrated records.

**Result:** Production data verification passed.

## 3. Firestore Security Rules

### Security challenge

Client-side checks alone cannot enforce reliable access control. Sensitive operations require server-enforced authorization.

### Implementation

- Added ownership-based access restrictions.
- Enforced authentication for protected operations.
- Restricted private contact document access.
- Prevented unauthorized changes to protected public profile fields.
- Kept creator withdrawal records server-managed and owner-readable.

### Security testing

A Firestore security test suite covered private contact access, profile access, and attempts to expose sensitive contact fields.

**Result:** The broader Firestore emulator test suite completed with 66 of 66 tests passing.

## 4. Backend Service Protection

### Security challenge

Privileged backend operations and diagnostic endpoints must not expose sensitive service information to unauthorized callers.

### Finding and remediation

A security review identified a temporary diagnostic callable that allowed authenticated callers to query privileged LiveKit egress information.

The callable was removed from the active application and backend code, then deleted from the deployed Firebase environment.

The updated backend JavaScript passed a Node.js syntax check.

**Result:** The temporary diagnostic endpoint was removed from the deployed environment.

## 5. Financial Data Integrity

### Security objective

Protect virtual currency transactions and creator earnings through server-managed financial records.

### Implementation

The creator earnings architecture includes:

- Deterministic ledger entries for gift beneficiaries.
- Integer-cent USD accounting.
- A defined conversion rate of 100 earnings coins per USD.
- Separate recipient and eligible host earnings calculations.
- Server-managed withdrawal records.
- Owner-readable withdrawal information.

Financial operations are designed to be validated by trusted backend services rather than relying on client-provided balances.

## 6. Account Lifecycle Security

Account lifecycle work includes authentication, account status handling, and account deletion requirements.

The deletion policy specifies:

- Immediate permanent deletion after user confirmation.
- Clear disclosure of forfeited unused purchased coins and unwithdrawn earnings.
- No requirement to withdraw creator earnings before deletion.
- Separate handling of Apple subscriptions, since deleting an AppAfrik account does not cancel an Apple subscription.

## 7. Cross-Platform Verification

AppAfrik version 1.0.0, build 11, was tested on physical Android and iOS devices.

Verified activities included:

- Application installation and launch.
- New account registration.
- Firebase Authentication.
- Public profile creation.
- Private contact document creation.
- Sign-out and subsequent sign-in.

The tests confirmed that both platforms created the intended public and private Firestore records.

## 8. Security Engineering Skills Demonstrated

This project demonstrates practical experience with:

- Identity and access management.
- Least-privilege authorization.
- Database security rules.
- Public and private data separation.
- Data migration and verification.
- Backend endpoint security.
- Financial ledger integrity.
- Emulator-based security testing.
- Cross-platform application verification.

## 9. Conclusion

AppAfrik provided a practical environment for implementing and validating application-security controls across a real-world mobile and cloud application.

The work demonstrates hands-on experience with Firebase security architecture, authorization, privacy controls, backend protection, and financial data integrity.

**Portfolio qualification:** This case study documents selected implementation and verification work. It is not a claim of independent penetration testing, formal compliance certification, or a complete security audit.
