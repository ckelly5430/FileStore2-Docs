# Security overview and control map

[Documentation home](../README.md) · [Product overview](OVERVIEW.md)

FileStore2 combines application-managed identity, scoped administration, document
permissions, additional content protection and structured auditing. The controls apply
at different points in a request; a successful sign-in does not grant unrestricted
access to the document store.

This guide describes delivered application controls through 1.7.155. Actual protection
also depends on deployment configuration, operating procedures and independent provider
permissions. It is not an independent penetration-test report or compliance certification.

## Current release checkpoint — 23 December 2026

The deployed baseline is **1.7.156**. The owner confirmed login/MFA, ordinary
access, 80 px/toolbar controls, folder Lock, No Delete badges and blocked mutations.
The enabled mutation controls and misleading move completion require **1.7.157**,
a candidate that disables protected/mixed-selection Delete, Move and Cut and rejects
redirected or unconfirmed mutation results. Copy/Rename and server checks remain intact.
No new migration is required. Candidate deployment/browser acceptance remain pending.
See [item icons and protection](ITEM_ICONS_AND_PROTECTION.md). No broad performance
or recovery acceptance is implied.


## Where the controls operate

```mermaid
flowchart TD
    A[User browser] -->|HTTPS in the deployed environment| B[FileStore2 authentication and session]
    B --> C[Role and permitted organisation or folder scope]
    C --> D[Restricted Folder and password checks]
    D --> E[Authorised document operation]
    E --> F[Configured document provider]
    E --> G[Applicable audit record]
    E --> H[Optional restricted PDF worker]
    E --> I[Permission-checked derived preview cache]
```

This is a logical control map, not a network diagram. Provider/host configuration,
audit-write failures and independent access paths need their own review.

## Security control map

| Layer | Principal controls | Meaning for the user or administrator |
| --- | --- | --- |
| Account identity | Hashed sign-in passwords, controlled invitations/reset, throttling and lockout. | Knowing a username or submitting a contact form grants no access. |
| MFA | Verified authenticator enrolment, challenges, recovery codes and managed trusted state. | Password authentication and MFA policy are evaluated separately. |
| Session | Idle expiry, session validation and optional one-active-session admission/takeover. | A background poll is not intended to keep an idle account signed in. |
| Administration | General Administrator and organisation-branch boundaries. | Authority to manage one branch does not grant authority over another. |
| Document scope | Primary organisation and explicit additional organisation/folder grants. | Navigation, discovery, direct URLs and destinations remain bounded. |
| Restricted content | Explicit Restricted Folder membership and inherited checks. | An additional grant or ordinary administrator status does not waive the restriction. |
| Password locks | File/folder passwords, inherited rules and session-bound unlocking. | Every user, including administrators, must unlock applicable protected content. |
| Modification | Applicable source/destination/current-version checks, conflict handling and root guards. | A stale client action is not accepted merely because its button was visible earlier. |
| PDF isolation | Separate enablement/grants and a resource-limited Windows worker. | Unsupported or unsafe processing fails closed rather than falling back to unrestricted execution. |
| Audit and operations | Structured event context, review filters, retention/cleanup and controlled maintenance. | Recorded activity supports investigation but needs interpretation and independent protection. |

## Important distinctions

### Authentication, administration and document access

Authentication establishes an account. Administrative role determines which management
functions are available. Document access determines which items that account may use.
Restricted Folders and passwords add checks after ordinary scope. These are separate
questions rather than one universal administrator privilege.

The protected Superuser has explicit recovery functions. For file/folder passwords,
recovery is audited and revealing a password does not itself create an unlock.

### Access passwords and encryption

Account passwords are verified from hashes and cannot be recovered from those hashes.
File/folder access locks control use through FileStore2; they do not encrypt ordinary
downloads. Supported PDF/ZIP encryption creates a separately protected file with its
own password behaviour. Recoverable application-managed passwords depend on protected
key material as well as the database.

### Preview access and editing permission

A thumbnail or cached preview is not an authorisation token. Current access is checked
when content is requested. Existing-PDF editing additionally requires runtime setup,
a master switch and a General Administrator-granted user flag. Office eligibility
and provider sharing are separate again.

## Safeguards around sensitive operations

Applicable controls include server-side permission checks, anti-forgery protection on
state-changing forms, bounded inputs, controlled conflict decisions and security audit.
Background operations retain initiating identity/context where recorded and recheck
required permissions rather than treating queued work as permanent authority.

Read-only delegated browsing is restricted to reviewed read routes and retains the
acting administrator and viewed identity in its audit context. It is not a way to
change passwords, launch an external editor or perform arbitrary administrative work.

## Data and privacy boundaries

| Data or access path | Boundary to understand |
| --- | --- |
| Stored original documents | Remain in the configured document provider; provider permissions/retention are separate. |
| Local previews | Derived cache data is encrypted and version-bound, with current access checks before disclosure. |
| Worker scratch | Private processing data has a separate temporary-file lifecycle; abnormal termination may require controlled cleanup. |
| Audit history | Can contain names, document paths, client and runtime context; restrict access and govern retention. |
| Shared feedback | Reports, descriptions and official responses are intentionally visible across signed-in organisations. |
| Downloaded files | Copies leave the application's session and access enforcement. |
| External Office links | Require separate provider identity/sharing checks and considered revocation. |
| Backups and protected keys | Must be secured and tested together; an application restart is not a recovery exercise. |

## Content validation and host protection

Filename, size, format and safe-preview checks serve specific purposes. They do not
establish that an arbitrary uploaded/downloaded file is free of malicious content.
Organisations should apply their approved provider, endpoint and content-handling
controls alongside the application's access and processing safeguards.

## What security assurance requires

A deployment review should confirm actual role/grant assignments, MFA/trusted-state policy,
HTTPS/proxy configuration, provider permissions, protected keys, update practices, audit
availability, backup recovery and monitoring. Application checks do not demonstrate that
all endpoints, administrator devices or independently granted provider paths are secure.

Audit records are ordinary application evidence, not automatically a signed, immutable
or independently retained record. The [audit guide](SECURITY_AUDITING.md) explains
completeness, attribution and retention limitations in detail.

## Detailed security guides

- [Authentication and account security](AUTHENTICATION_AND_ACCOUNT_SECURITY.md)
- [Document access and protection](DOCUMENT_ACCESS_AND_PROTECTION.md)
- [PDF editing and preview security](PDF_EDITING_AND_PREVIEW_SECURITY.md)
- [Security auditing and investigation](SECURITY_AUDITING.md)
- [Administrator security checklist](ADMINISTRATOR_SECURITY_GUIDE.md)

Confidential security concerns should go privately to your deployment administrator,
not to public issues or the cross-organisation feedback audience.
