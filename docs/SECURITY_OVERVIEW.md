# Security and access overview

[Documentation home](../README.md)

This page describes application controls at a high level. It is not a certification,
penetration-test report or description of a particular organisation's infrastructure.
Detailed evidence and deployment-specific reviews are maintained privately.

## Authentication and sessions

FileStore2 uses application-managed accounts, hashed sign-in passwords and authenticated
sessions. Configurable controls include password policy, lockout, session expiry and MFA.
MFA can include authenticator challenges, recovery codes and managed trusted state.
Account sign-in passwords cannot be recovered from their hashes.

Background status polling is not intended to keep an otherwise idle session active.
Observed online activity is an indicator of recent browser activity, not proof that a
person is present. Deployment configuration and operational verification remain important.

## Document authorisation

Document access is enforced on the server using the current account, role, permitted
organisation/folder roots and Restricted Folder policy. Navigation, previews, downloads
and direct links remain subject to those checks. Additional folder access does not
remove Restricted Folder requirements or widen an administrator's management scope.

General Administrator status does not automatically grant ordinary Restricted Folder
content access. Protected recovery workflows have their own authorisation and audit
controls; they do not make all accounts unrestricted.

## File and folder passwords

File/folder access passwords add protection to an item and, for a folder, its descendants.
All users, including administrators, must satisfy applicable unlock requirements. Unlocks
are session-bound and do not replace ordinary authorisation.

Verification hashes and protected recoverable values have separate purposes. A privileged
Superuser recovery workflow is explicit and audited; revealing a password does not unlock
content. Account passwords, access locks and PDF/ZIP file encryption are different controls.
Application access locks do not govern independent provider access or previously downloaded
copies. New/changed access passwords follow administrator-configured policy.

## Previews and PDF editing

Persistent thumbnail previews are encrypted derived data with restricted local access.
They are tied to document identity/version, and every disclosure still requires current
permissions and password checks. Administrators can clear cached previews through an
audited action. The cache is not a second store of original documents or an access grant.

Optional existing-PDF editing requires deployment enablement, a configured sandboxed
worker, a master switch and an individual administrator-granted permission. Processing
has resource and format limits. Current account/policy/document access and source-version
checks apply before saving; unsupported documents are not silently treated as editable.

## Audit and administration

Security-sensitive account, policy and document operations contribute to an audit trail.
Administrative settings and destructive operations require appropriate server-side
permissions. Audit records are application evidence and do not replace independent
monitoring, investigation or organisational governance.

Operational controls may warn users, pause tracked bulk work and perform a configured
application restart. Pausing bulk work is not the same as stopping the server. Cancelled
work does not undo changes already completed. Additional device-management capabilities
are not promised by these public pages.

## Shared information and external access

In-app problem and feature reports are shared across signed-in users and organisations,
including descriptions and official responses. Do not treat them as confidential tickets.
Only General Administrators change status or publish official administrator responses.

Microsoft 365 access, Office editing links, email delivery and downloaded copies have
separate controls. FileStore2 application permissions do not automatically restrict an
independently granted provider access path. Backup, recovery, monitoring and retention
must be assessed for the actual deployment.

## Sensitive reports

Contact your deployment administrator privately for confidential security concerns.
Do not include credentials, MFA material, documents, user records, unredacted screenshots,
configuration or application logs in public issues or documentation contributions.
