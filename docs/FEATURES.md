# FileStore2 feature catalogue

[Documentation home](../README.md) · [Product overview](OVERVIEW.md)

This catalogue describes delivered capabilities through 1.7.155. An operation may require
specific permissions, administrator enablement, Microsoft eligibility or a supported file
structure. The in-app Help describes the controls available in the deployed version.

## Changes since the previous public snapshot

- Readable folder icons: orange roots, orange/red protected roots, lower-left shield,
  closed-gold/open-green password padlocks; creator/restriction actors are separate
  where recorded, with an explicit historical fallback instead of inferred identities.
- Search auditing and diagnostics, request scheduling, restricted account visibility
  for throttled-request details and delayed other-application telemetry/name resolution.
- Server-managed thumbnail preparation, stable completed images, cached-delivery
  improvements and in-page file/folder password prompts. Performance remains deployment-specific.
- Candidate 1.7.156 adds the 80 px toolbar control, folder Lock, deletion-scope correction
  and scoped item-specific No Delete/badge. See the icon/protection guide; these are not yet deployed.

## Current release checkpoint — 23 December 2026

The deployed baseline is **1.7.156**. The owner confirmed login/MFA, ordinary
access, 80 px/toolbar controls, folder Lock, No Delete badges and blocked mutations.
The enabled mutation controls and misleading move completion require **1.7.157**,
a candidate that disables protected/mixed-selection Delete, Move and Cut and rejects
redirected or unconfirmed mutation results. Copy/Rename and server checks remain intact.
No new migration is required. Candidate deployment/browser acceptance remain pending.
See [item icons and protection](ITEM_ICONS_AND_PROTECTION.md). No broad performance
or recovery acceptance is implied.


## Navigation, discovery and organisation

| Capability | What it provides | Control or qualification |
| --- | --- | --- |
| Folder browsing | Hierarchical document navigation and breadcrumbs. | Navigation remains within permitted roots; direct links are checked too. |
| Locations | Primary and explicitly granted organisation/folder locations. | A label or saved alias does not extend the grant. |
| Recent/Pinned items and favourites | Quicker access to permitted files/folders and operation destinations; review unavailable personal shortcuts. | Current access is re-evaluated. |
| Global and folder search | Name-based discovery, supported optional metadata/content matching and scoped search. | Search modes/indexing vary; thorough supported scans take longer. |
| Saved searches | Reuse search options rather than repeat setup. | Saves options, not privileged results or access tokens. |
| Sorting and paging | Folder-first, modification-related and other available list controls. | Page ordering and displayed-item navigation do not imply wider discovery. |
| Descriptions and details | Approved description metadata, item type, timestamps and location context. | Metadata editing is constrained; arbitrary provider fields are not exposed. |
| Item activity | Recent exact-target document events for an accessible item. | A bounded subset without full authentication/security events, network context or raw audit payloads. |
| Permission Viewer | Standard/restricted and direct/inherited access information. | Visibility of authorised-user identities is role-controlled. |

## Upload, move and copy

| Capability | What it provides | Control or qualification |
| --- | --- | --- |
| Multi-file upload | Upload multiple files with progress and per-item outcomes. | Existing size, session, permission and destination checks apply. |
| Recursive folder upload | Preserve nested local folder structure. | Required folder creation stays inside the authorised destination. |
| Filename guidance | Visible sanitisation and missing-extension decisions. | A guessed extension does not prove safe content; changed-name conflicts cannot replace the existing item. |
| Conflict handling | Applicable Merge, Keep Both, Replace, Ignore or Cancel choices. | Choices depend on operation and item type; server checks remain authoritative. |
| Move/copy and destination picker | Select permitted target folders with conflict handling. | Source, destination, root protection and restriction/password rules are checked. |
| Drag-and-drop and cut/copy/paste | Convenient alternatives to menu-driven document operations. | They reuse the normal server-side operation controls. |
| Bulk rename | Preview supported prefix/suffix, find/replace and numbering changes. | Preserve extensions, validate source state, avoid collisions and audit outcomes. |
| Progress and cancellation | Preparation/execution feedback for supported long operations. | Cancellation cannot undo a completed provider write. |

## Viewing and document tools

| Capability | What it provides | Control or qualification |
| --- | --- | --- |
| Modal viewer | Supported previews without leaving the document list. | File structure and provider support determine available controls. |
| Current-list Previous/Next | Move between files on the current displayed list. | Access and unsaved changes are checked; it is not all-library navigation. |
| Image and HEIC/HEIF previews | View supported photos without changing the original simply to preview. | Save/rotation capabilities vary by format and mode. |
| Thumbnail tiles | Supported image, PDF and Office previews, larger sizing and mobile selection. | Current permissions/passwords apply; icons remain a fallback. |
| Persistent encrypted preview cache | Reuse derived version-bound previews across sign-ins/restarts/deployments. | Cache storage and capacity are bounded; it does not grant access. |
| PDF conversion and page tools | Supported conversion, merge, extraction and rotation workflows. | Source checks, format limits and safe destination conflicts apply. |
| PDF output quality choices | Balance supported embedded-image size and legibility. | Not every PDF image can be optimised; results need visual checking. |
| Existing PDF text/image editing | Select supported objects and conditionally save changes to the PDF. | Optional master/user grant and configured native worker; not general paragraph reflow. |
| Archive tools | Create, inspect and extract supported archives. | Path, size, source and destination safeguards apply. |
| Email/HTML preview | Read supported messages/content within controlled previews. | Active content and external resources are restricted; extraction/saving has separate checks. |
| KML map preview | Read supported map geometry with background tiles and map controls. | External tile requests occur; not every KML/KMZ capability is supported. |
| Additional read-only formats | Supported Office/OpenDocument and other conversion-based previews. | Specialist formats and font coverage require representative deployment testing. |

## Versioning, deletion and recovery

| Capability | What it provides | Control or qualification |
| --- | --- | --- |
| Version history | Inspect eligible document versions and download a permitted historical version. | Current document access remains required. |
| Version restore | Restore a permitted historical version. | Treated as an audited modification, not an access bypass. |
| Recoverable deletion | Retain eligible deletion/recovery metadata and provider references. | Depends on underlying retention and successful capture. |
| Recycle Bin | Role/organisation-scoped review and recovery workflows. | It is not a view of every item the provider can restore. |
| Recursive folder restoration | Restore eligible nested content and recorded restriction information. | Partial outcomes and name conflicts need review; provider retention still matters. |
| Explicit permanent deletion | An authorised irreversible-action workflow. | Different from ordinary recovery and subject to provider locks/retention. |

## Collaboration and collection

| Capability | What it provides | Control or qualification |
| --- | --- | --- |
| Additional organisation access | Explicit access to configured organisation document roots. | Granted separately from primary organisation membership. |
| Per-user folder grants | Access to an explicitly selected folder/subtree. | Existing administration and Restricted Folder boundaries remain. |
| View Queue | Individual file review assignments, including recursive folder/multiple-recipient selections. | Sender and recipient need access; a queue entry is not a grant. |
| Optional email summaries | Notify recipients about relevant assignments or operations. | Delivery acceptance does not prove inbox receipt or reading. |
| Upload-only file requests | Collect files into a fixed permitted destination from a specified recipient. | Expiry, verification, revocation, current owner access and configured totals are checked. |
| Microsoft Office launch | Supported browser/desktop Office workflows for eligible users/documents. | Suitable Microsoft identity/licence, FileStore access and provider sharing checks are separate. |
| Problem and feature feedback | Shared reporting, administrator responses, status and submitter follow-up. | Reports/descriptions/official responses are shared across signed-in organisations; private follow-up visibility differs. |

## Account, security and administration

| Capability | What it provides | Control or qualification |
| --- | --- | --- |
| Local authentication | Username/email sign-in, invitation onboarding and password reset. | Hashed account passwords and purpose-specific expiring tokens. |
| MFA | Configurable policy, per-account enforcement, verified enrolment and recovery/trusted-state controls. | Exemptions and trusted state require deliberate administration. |
| Session policy | Configurable idle expiry and optional one-active-session admission/takeover. | Background status polling does not intentionally renew idle sessions. |
| Restricted Folders | Explicit membership and inherited content restrictions. | Additional access and ordinary administrator status do not waive checks. |
| File/folder access passwords | Inherited locks, session-bound unlocks and explicit privileged recovery. | Not downloaded-file encryption or a replacement for ordinary permissions. |
| PDF/ZIP encryption | Supported file-level password protection workflows. | Separate from application access locks and dependent on supported formats. |
| Auditing | Structured authentication, document, security, administration, recovery and email records. | Authorised review, configurable retention and explicit cleanup; not a guaranteed immutable archive. |
| User/organisation management | Scoped administration, account status, invitations, cloning controls and MFA/access settings. | Clone workflows do not copy credentials, sessions or every security grant. |
| Email administration | SMTP/Graph choice, SMTP transport/sender and protected credential management. | Provider consent, infrastructure and independent monitoring settings remain separate. |
| Reports and diagnostics | Storage/growth, user/organisation analysis, restrictions inventory and supported PDF reports. | Snapshot/provider totals and observed activity have defined limits. |
| Controlled operations | Bulk pause/resume, active-browser warnings and configured application restart. | Destructive work is not automatically resumed; device reboot is a different operation. |
| Maintenance and integrity | Maintenance controls, relationship checks and controlled audit/token maintenance. | Confirmation and audit do not replace a backup or recovery plan. |

## Related guides

- [Authentication and account security](AUTHENTICATION_AND_ACCOUNT_SECURITY.md)
- [Document access and protection](DOCUMENT_ACCESS_AND_PROTECTION.md)
- [PDF editing and preview security](PDF_EDITING_AND_PREVIEW_SECURITY.md)
- [Security auditing](SECURITY_AUDITING.md)
- [Administrator security guide](ADMINISTRATOR_SECURITY_GUIDE.md)
