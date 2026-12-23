# FileStore2 product overview

[Documentation home](../README.md) · [Feature catalogue](FEATURES.md) ·
[Security overview](SECURITY_OVERVIEW.md)

## Current release checkpoint — 23 December 2026

The deployed baseline is **1.7.156**. The owner confirmed login/MFA, ordinary
access, 80 px/toolbar controls, folder Lock, No Delete badges and blocked mutations.
The enabled mutation controls and misleading move completion require **1.7.157**,
a candidate that disables protected/mixed-selection Delete, Move and Cut and rejects
redirected or unconfirmed mutation results. Copy/Rename and server checks remain intact.
No new migration is required. Candidate deployment/browser acceptance remain pending.
See [item icons and protection](ITEM_ICONS_AND_PROTECTION.md). No broad performance
or recovery acceptance is implied.


## A document-management workspace

FileStore2 combines day-to-day document handling with organisation-aware access control,
account security and administrative oversight. Users work through a web interface for day-to-day documents, while provider
administration remains a separate responsibility.

It supports the practical lifecycle of a business document: finding it, viewing it,
sharing permitted access, updating it, reviewing its history, recovering an eligible
deletion and investigating the related application activity.

Its current storage integration uses Microsoft SharePoint Online as the system of record
for files and folders. FileStore2 separately manages users, organisations, application
permissions, policy, audit information and workflow metadata in its application database.
A document permission in FileStore2 is not a substitute for a separate review of direct
Microsoft 365 access.

## Organise work across teams and organisations

A primary organisation provides each user's normal administrative and document context.
Organisation hierarchies support branch-scoped administration. Explicit additional
organisation or folder grants allow selected cross-team work without changing a user's
primary organisation identity.

Locations, favourites, recent destinations and saved searches reduce repeated navigation.
Descriptions and document details provide useful context, while provider version history
supports review of earlier versions and authorised restoration.

A saved location, alias or search remains a navigation aid: the user still needs current
permission when it is opened or run.

## Handle documents without losing control of the workflow

Multi-file and recursive folder uploads preserve useful folder structure. Filename
cleaning and missing-extension guidance make changes visible before users rely on the
saved name. Conflict choices depend on the operation; Keep Both preserves separate
items for review, and sanitised-name conflicts do not silently replace the existing file.

Move, copy, drag-and-drop and cut/copy/paste reuse the application's destination and
permission controls. Operations provide progress and cancellation where supported.
Cancellation prevents further work where possible; requests already sent may complete,
and completed changes are not automatically rolled back.

Recoverable deletion records eligible recovery information and can support recursive
folder restoration. Provider retention, permissions, name conflicts and the quality of
the original recovery metadata determine what can actually be restored.

## Preview and work with content

The modal viewer brings supported document and image previews into the browsing workflow.
Adjustable thumbnails include a larger tile option, and mobile selection supports bulk
actions. Previous/Next follows the current displayed file list rather than granting a
wider search across the document store.

Supported tools include image viewing/rotation workflows, PDF conversion and page tools,
archive creation/inspection/extraction, and supported email/HTML/map previews. Format
support depends on the document's structure and the deployed processing components.
Original downloads remain available where authorised.

Optional existing-PDF editing lets permitted users select supported text or image objects,
make a change and save back to the stored PDF. It is deliberately gated by deployment
configuration, worker readiness, a General Administrator master switch and an individual
grant. It is not a general PDF word processor or paragraph-layout engine.

## Collaborate through explicit access

FileStore2 supports several distinct collaboration patterns:

| Pattern | Intended use | Permission boundary |
| --- | --- | --- |
| Organisation or folder grant | Make a permitted area available to an account. | Explicit grants, ownership/administration scope and Restricted Folder checks. |
| View Queue | Ask an existing user to review accessible files, including recursive folder selections. | Both sender and recipient need current file access; assignments do not grant it. |
| Office launch | Open eligible Office documents through a supported Microsoft workflow. | Current FileStore access, validated Microsoft identity/licence and provider sharing controls. |
| Upload-only file request | Collect files from a specified recipient into a fixed folder. | Bounded invitation/verification, current owner access and configured limits; no browsing/download rights. |
| Problem/feature feedback | Share product issues or suggestions with the signed-in community. | Reports and official responses are visible across organisations; General Administrators triage. |

Optional email summaries notify users about relevant actions; they are not proof that
someone read the message or the document. Report bodies and confidential material should
not be placed in messages intended for a wider audience.

## Layered security across document workflows

FileStore2 distinguishes authentication, administrative role, document scope, Restricted
Folder membership and password unlocks. A user can satisfy one layer and still be denied
by another. Direct URLs, previews, downloads, search results and destination choices are
subject to server-side checks.

Account security includes configurable password/lockout/session policies and MFA with
verified authenticator enrolment, recovery codes and managed trusted state. Optional
one-active-session control has its own admission and takeover rules.

File/folder passwords protect access inside FileStore2 and are inherited through folders.
They apply to administrators too. Protected recovery is explicit and audited. PDF and
ZIP file encryption are separate operations; an application access lock does not encrypt
an ordinary downloaded copy.

[Document access and protection](DOCUMENT_ACCESS_AND_PROTECTION.md) explains how these
layers combine, including the distinction between ordinary administration and privileged
recovery.

## Auditing and investigation

Security Audit gives General Administrators a structured history of recorded application
activity. Its views cover login, password resets, MFA/authentication, document activity,
restoration, document security, user administration and email delivery.

Events can carry the actor, organisation, target, time, outcome, request context and
application/runtime information. Details help distinguish a denied request from an
actual modification, an acting administrator from the account being changed, and
background work from a person's interactive action.

Filters and a detailed event view support investigation. Retention settings, cleanup
preview and audited cleanup support controlled lifecycle management. Debug diagnostics
are a separate, temporary troubleshooting facility.

The [security auditing guide](SECURITY_AUDITING.md) covers review procedures, interpretation,
privacy and evidence limits. Application audit is valuable evidence, but it is not an
immutable external archive or proof of every event outside FileStore2.

## Administration and reporting

General Administrators manage application-wide configuration and security policy.
Organisation Administrators manage permitted users and descendant organisations within
their branch. The available controls include account status/invitations, MFA policy,
trusted state, explicit access grants, email settings and operational diagnostics.

Administrative reporting includes user/organisation analysis, storage and growth views,
Restricted Folder metadata inventory, audit history and supported PDF report outputs.
Provider-reported totals, saved snapshots and observed activity have different meanings;
none alone proves billing accuracy, complete session presence or whole-system capacity.

Operational controls can pause tracked bulk work, display an active-browser countdown
and perform a separately configured application restart. Destructive or sensitive
operations require appropriate authorisation and confirmation. Bulk pause and application
restart are different from a device reboot.

## Examples of how the capabilities fit together

### Give a colleague access to a project area

An authorised administrator grants the colleague access to the required folder/subtree.
Restricted Folder membership is reviewed separately. If a folder password also applies,
the colleague must unlock it for the current session. The colleague can then use normal
navigation or a View Queue assignment without receiving unrelated organisation access.

### Review and update a document

A user finds an accessible document, previews it and checks its details or version history.
They use an eligible Office workflow, an available document tool or an explicitly enabled
PDF editor. The application checks permissions and relevant source state; the user verifies
the saved result. Editing rights are not inferred from seeing a thumbnail.

### Investigate an unexpected change

A General Administrator narrows the audit period, actor, event, organisation and target,
opens event details, and correlates the recorded operation with document version history
and any necessary provider/host evidence. Unknown fields and failed operations are kept
in context rather than treated as proof that a person read or changed a file.

## Deployment responsibilities

The surrounding environment remains part of the security design: HTTPS/reverse-proxy
configuration, Microsoft 365 permissions, service identities, databases, certificates,
protected keys, backups, retention and monitoring require deployment-specific management.
Independent provider access and downloaded copies require their own controls.

[Administrator security guidance](ADMINISTRATOR_SECURITY_GUIDE.md) provides a practical
review checklist. Public documentation does not commission a deployment or establish
a recovery target, regulatory certification or service-level commitment.
