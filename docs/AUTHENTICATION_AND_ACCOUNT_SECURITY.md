# Authentication and account security

[Documentation home](../README.md) · [Security overview](SECURITY_OVERVIEW.md)

FileStore2 uses application-managed accounts and authenticated browser sessions.
Microsoft identity/licence validation is a separate capability; it does not replace
FileStore2 sign-in, MFA or document permissions.

## Current release checkpoint — 23 December 2026

The deployed baseline is **1.7.156**. The owner confirmed login/MFA, ordinary
access, 80 px/toolbar controls, folder Lock, No Delete badges and blocked mutations.
The enabled mutation controls and misleading move completion require **1.7.157**,
a candidate that disables protected/mixed-selection Delete, Move and Cut and rejects
redirected or unconfirmed mutation results. Copy/Rename and server checks remain intact.
No new migration is required. Candidate deployment/browser acceptance remain pending.
See [item icons and protection](ITEM_ICONS_AND_PROTECTION.md). No broad performance
or recovery acceptance is implied.


## Account credentials

Users can sign in using their username or registered email address. Account identifiers
must satisfy the application's uniqueness rules so one person's username is not confused
with another account's email address.

Sign-in passwords are stored as password hashes. They are not displayed to administrators
or recoverable from those hashes. An administrator who needs to restore account access
uses the permitted reset/change workflow rather than reading the existing password.

General Administrators manage applicable password policy. New passwords are validated
where they are set, including administrator changes, password resets and invitation
acceptance. Existing hashes cannot reveal the original length and do not automatically
change when policy changes.

File/folder passwords, PDF passwords and archive passwords are different. Some have
explicit protected recovery workflows; that does not make account passwords recoverable.

## Invitations and initial access

Where invitation onboarding is used:

1. An authorised administrator creates or invites the account.
2. A purpose-specific token is delivered through the configured email workflow.
3. The user chooses a password through the permitted token workflow.
4. Token expiry, single-use state and account eligibility are checked.
5. Acceptance and relevant delivery outcomes are recorded.

Invitation tokens are cryptographically generated and stored as hashes rather than
plaintext reusable links. An expired link does not become valid because the account
later signs in. Invitation acceptance can also be recorded following completed sign-in
after the latest invitation; this is evidence of account access, not proof of link use.

Optional invitation notes are for the current send and do not alter token or permission
rules. An email delivery record is not proof the recipient read the invitation.

## Failed sign-in and account lockout

Unsuccessful authentication is tracked. Configurable failure thresholds and lockout
periods apply, with authorised administrative unlock where supported. Public sign-in
and reset requests also have bounded client/identifier throttling.

There is no universal lockout duration for every deployment. The administrator should
check the current account status and configured policy. Waiting for a lockout to expire
does not enable a disabled account, grant document access or remove an MFA requirement.

Unmatched identifiers in requests/notifications remain unverified input. Their presence
in a record does not establish that a FileStore2 account exists or that its owner made
the request. Public reset acknowledgement does not disclose eligible-account lookup.

## Password reset

Password-reset tokens are purpose-specific, time limited and single use. The workflow
checks account eligibility and rejects expired/used tokens. New-password validation
failure does not itself change the password or consume a valid token.

Audit reasons can distinguish missing fields, mismatch and policy failure using fixed
categories, without retaining the submitted passwords or token text. Relevant trusted
MFA state is invalidated after reset.

The deployment's email configuration is part of this security boundary: protect access
to recipient mailboxes and verify actual delivery without treating an SMTP/Graph handoff
as proof of receipt.

## Multi-factor authentication

MFA supports policy choices such as administrative accounts or all users, with permitted
per-user exemption/enforcement controls. Account-level enforcement can require MFA where
global policy alone would not; an exemption is not an unconditional bypass of enforcement.

Enrolment requires verification of a newly generated authenticator code before completion.
Where MFA is required, a valid password alone is insufficient for full application access.
Authenticator-code validation includes replay protection and failed-challenge controls.

### Trusted devices

A trusted-device token may suppress a future MFA challenge where policy permits. It does
not sign the user in or replace the password. Tokens are opaque, have managed lifetime
and revocation, and their server-side representation is a hash.

A browser trusted by one policy decision must not be treated as an unrestricted device
or a reason to skip document permissions. Review trusted devices during access changes
and suspected compromise.

### Trusted locations

Administrators can configure trusted network locations where supported policy permits
an MFA exception after successful password authentication. Correct proxy/client-address
handling matters to that decision. A client-supplied header is not a reason to grant trust.

Trusted locations do not waive password authentication, lockout, organisation scope or
Restricted Folder checks. Administrative accounts have their own applicable restrictions.

### Recovery and authenticator replacement

Recovery codes are sensitive, one-time credentials. Store them privately and do not send
them through shared feedback or public support channels. Lost-device recovery and MFA
reset/re-enrolment are controlled workflows with audit and trusted-state invalidation.
Replacing an authenticator does not simply reveal the old secret.

## Sessions and idle expiry

Successful sign-in establishes a browser authentication session. Session policy includes
configurable idle expiry. Status/progress polling and automatic thumbnail requests are
not intended to renew idle authentication or presence; ordinary user activity has a
different lifecycle.

Optional one-active-session policy has explicit admission and takeover handling. A user
can cancel or confirm replacement of an existing managed session through the permitted
workflow. A failed or cancelled attempt does not revoke the existing session. An old
browser signing out must not terminate its replacement session.

Tabs in one browser normally share the same session context. A revoked managed session
is rejected on a later validation request; in-flight operations are not automatically
rolled back. An idle page is not guaranteed an immediate visible logout notification.
Observed Users online activity is not the authoritative inventory of valid credentials.

## Browser and state-changing request safeguards

The application uses protected authentication/session cookies and HttpOnly safeguards.
Production use requires correctly commissioned HTTPS; reverse-proxy trust and the
internal network path are part of the deployment review. Browser-facing HTTPS alone
is not evidence that every internal hop is encrypted.

Applicable state-changing forms require anti-forgery validation. This helps prevent a
different website from using a signed-in browser to submit an unauthorised change.
Server-side role/permission checks remain necessary alongside that protection. Encoded
plain-text presentation and isolated/sanitised supported HTML previews address different
content risks; neither turns an original download into a guaranteed safe file.

## Microsoft identity and licence validation

An eligible Microsoft identity is used for supported Office launch workflows, not to
merge FileStore2 accounts or automatically grant document access. Optional self-validation
and administrator validation have different tenant/consent requirements.

Where retained for renewal, the user's Microsoft refresh credential is protected and
bound to the relevant identity/account configuration. Access/ID tokens are not retained
as reusable account records. Disconnecting a local link is not the same as revoking
Microsoft tenant consent or removing a licence.

## What users should do

- Use a unique account password and complete required MFA enrolment.
- Keep recovery codes and authenticator material private.
- Trust devices/locations only under the organisation's policy.
- Sign out on shared devices and report unexpected account changes promptly.
- Use the private administrator-contact route for sensitive account problems.

## What administrators should verify

- Policy matches the account's role, including exemptions and per-account enforcement.
- Invitations/reset delivery, expiry and recovery work as intended.
- Lockout, session admission and trusted-state revocation are understood operationally.
- HTTPS and proxy trust are correctly commissioned for the actual deployment.
- Audit review includes failed and successful changes, not just the final login result.

See [security auditing](SECURITY_AUDITING.md) for investigation procedures and
[administrator guidance](ADMINISTRATOR_SECURITY_GUIDE.md) for lifecycle checks.
