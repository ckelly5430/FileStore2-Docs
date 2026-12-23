# FileStore2 — document management with layered access control

FileStore2 brings document organisation, controlled sharing, viewing, editing tools,
recoverable operations and security administration into one web application. It uses
Microsoft SharePoint Online for documents while adding its own organisation, user,
permission, password and audit controls around access through FileStore2.

The result is a feature-rich document-management workspace for organisations that need
both convenient document handling and clear control over who can do what.

## What FileStore2 offers

| Area | Capabilities |
| --- | --- |
| Document organisation | Folder navigation, permitted Locations, favourites, saved searches, descriptions and document details. |
| Everyday document work | Multi-file/folder upload, conflict handling, move/copy, drag-and-drop, cut/copy/paste, rename and version history. |
| Viewing and document tools | Modal previews, image/HEIC/PDF/Office thumbnails, current-list Previous/Next, PDF tools, archives and optional existing-PDF text/image editing. |
| Controlled collaboration | Explicit organisation/folder access, View Queue assignments, eligible Microsoft Office launch workflows and optional notification summaries. |
| Protection | Local sign-in, configurable MFA/session policy, Restricted Folders, inherited file/folder passwords and separately controlled PDF/ZIP encryption. |
| Security auditing | Authentication, access denial, policy, administration, document, recovery and email events; searchable history and detailed context for authorised administrators. |
| Administration | Scoped user/organisation management, invitation and account controls, email settings, integrity checks, operational controls and reporting. |

[Explore the full feature catalogue](docs/FEATURES.md) or read the
[product overview](docs/OVERVIEW.md).

## Security is applied in layers

Signing in is only the first step. Document requests must satisfy the applicable role,
organisation/folder scope, Restricted Folder and password checks. Sensitive actions
have additional administrative, anti-forgery, current-state and audit controls.
Cached previews, direct links and saved searches do not grant permission by themselves.

Optional PDF editing uses a separately configured native worker with Windows isolation
and resource limits, plus a master switch and individual administrator-granted access.
Security-sensitive activity is recorded for review; the audit guide explains the fields,
filters, investigations and evidence limits rather than treating every log as proof of
human intent or a complete independent audit.

## Documentation by audience

### Understand the product

- [Product overview and typical workflows](docs/OVERVIEW.md)
- [Detailed feature catalogue](docs/FEATURES.md)
- [User guide](docs/USER_GUIDE.md)
- [Item icons and protection, including the 1.7.156 candidate](docs/ITEM_ICONS_AND_PROTECTION.md)
- [Recent release notes](docs/RELEASE_NOTES.md)
- [Recorded release history back to 1.0.0](docs/RELEASE_HISTORY.md)

### Understand the security controls

- [Security overview and control map](docs/SECURITY_OVERVIEW.md)
- [Authentication and account security](docs/AUTHENTICATION_AND_ACCOUNT_SECURITY.md)
- [Document access and password protection](docs/DOCUMENT_ACCESS_AND_PROTECTION.md)
- [PDF editing and preview security](docs/PDF_EDITING_AND_PREVIEW_SECURITY.md)
- [Security auditing, investigation and retention](docs/SECURITY_AUDITING.md)
- [Administrator security and operating guide](docs/ADMINISTRATOR_SECURITY_GUIDE.md)

## Using this documentation

Reviewed **23 December 2026**, describing delivered capabilities through **1.7.156**.
**1.7.157 is not deployed**: it corrects protected-selection actions and false move
completion. The deployed server already blocks No Delete mutations; acceptance remains scoped.
Features depend on the deployed version, account permissions, provider support and
administrator configuration. Optional capabilities are not enabled simply because
they appear in the documentation. Deployment-specific security and recovery evidence
must be assessed separately; these pages are not an independent certification or SLA.

## Public documentation, private application

This repository contains documentation only. It does not distribute application source,
software packages, credentials, customer documents, configuration or private compliance
records. It has its own history and access settings; access here grants no access to
private repositories. See [contribution guidance](CONTRIBUTING.md).

## Getting help safely

Use the Help and guidance in your deployment or contact your organisation's administrator.
In-app problem/feature reports are shared across signed-in organisations, including report
descriptions and official responses. Keep them suitable for that audience.

Send confidential account or security matters privately to your deployment administrator.
Public issues are for documentation corrections, not credentials, documents, logs,
configuration or unredacted security evidence.
