# Recorded FileStore2 release history

[Documentation home](../README.md) · [Recent release notes](RELEASE_NOTES.md) ·
[Feature catalogue](FEATURES.md)

This public history summarises the recorded product evolution back to the 1.0.0
foundation. It excludes private build hashes, customer information and deployment
records. Dates refer to recorded release/development checkpoints; they do not prove
that every listed feature was accepted in every deployment.

Same-version follow-ups are consolidated. Candidate/preparation records are identified,
and gaps are not filled with invented releases or dates. Early milestones without an
established standalone release date are shown as such. For current behaviour, use the
current guides: later changes can supersede an earlier policy or workflow.

## Current release checkpoint — 23 December 2026

The deployed baseline is **1.7.156**. The owner confirmed login/MFA, ordinary
access, 80 px/toolbar controls, folder Lock, No Delete badges and blocked mutations.
The enabled mutation controls and misleading move completion require **1.7.157**,
a candidate that disables protected/mixed-selection Delete, Move and Cut and rejects
redirected or unconfirmed mutation results. Copy/Rename and server checks remain intact.
No new migration is required. Candidate deployment/browser acceptance remain pending.
See [item icons and protection](ITEM_ICONS_AND_PROTECTION.md). No broad performance
or recovery acceptance is implied.


## December 2026

| Version | Recorded date | Main changes |
| --- | --- | --- |
| 1.7.156 | Candidate, 23 December | 80 px toolbar controls, folder Lock, deletion-scope correction and item-specific No Delete/badge; migration and controlled deployment remain pending. |
| 1.7.154–1.7.155 | 23 December | Folder/root colours and badges; clearer open-green lock and unclipped shields. Scoped runtime icon checks confirmed. |
| 1.7.151–1.7.153 | 23 December | Password-save Office verification, diagnostics and formatted blocked-change messages. |
| 1.7.149–1.7.150 | 22 December | In-page Unlock and protected file/folder open prompts. |
| 1.7.140–1.7.148 | 21–22 December | Preview heartbeat/creator attribution and thumbnail queue, stable images, retry/status/batch/cached-delivery corrections. |
| 1.7.135–1.7.139 | 20–21 December | Search efficiency, clearer dates, application-name resolution/fallbacks, metadata efficiency and administrator throttled-request attribution. |
| 1.7.127–1.7.134 | 17–18 December | Search/delete diagnostics, ancestry/read efficiency, service visibility, telemetry and scheduling. |
| 1.7.124–1.7.126 | 15–17 December | Operational password skips and thumbnail optimisation groundwork; separate performance acceptance limits. |
| 1.7.123 | 14 December | Bounded cached-thumbnail batches with fresh access/password/version checks; performance still requires deployment-specific verification. |
| 1.7.122 | 14 December | Persistent encrypted/version-bound thumbnails and audited clear; successful unlock opens the requested content. |
| 1.7.121 | 14 December | Configurable file/folder password policy, bounded save/navigation corrections, automatic PDF sandbox permission verification, larger/mobile thumbnails and current-list viewer navigation. |
| 1.7.120 | 14 December | Password-save handling for confirmed missing Office sources, key badges and initial thumbnail cache/clear controls. |
| 1.7.119 | 14 December | Inherited file/folder access passwords, session-bound unlocks and audited privileged recovery. Subsequent save fixes followed. |
| 1.7.118 | 11 December | PDF editor scrolling/zoom/fit and accessible lower-page controls; scoped text/image save/reopen/download checks. |
| 1.7.117 | 11 December | General Administrator PDF master switch and separate individual editing grants. |
| 1.7.116 | 11 December | Noninteractive Windows PDF worker isolation/compatibility refinement; runtime commissioning separate from feature enablement. |
| 1.7.115 | 11 December | Image/HEIC/PDF/Office thumbnails, login News precedence, optional PDF capability and compatible runtime/dependency security updates. |
| 1.7.114 | 9 December | Cross-organisation signed-in feedback visibility with General Administrator-only triage; latest-first Users online default. |
| 1.7.113 | 8 December | In-app SMTP/Graph and protected SMTP credential settings; specific password-validation audit reasons. |
| 1.7.112 | 7 December | Original-preserving HEIC/HEIF previews across supported viewing workflows. |
| 1.7.111 | 4 December | Bounded unmatched-account administrator alerts and invitation acceptance following completed sign-in. |
| 1.7.110 | 4 December | Non-overwriting PDF conversion conflicts using numbered copies or cancellation. |
| 1.7.109 | 4 December | Recursive folder/multiple-recipient View Queue assignments and optional editable email summaries. |
| 1.7.108 | 3 December | Explicit missing-extension guidance, extension preservation, sanitised-name audit and no-replace policy. |
| 1.7.107 | 2 December | Upload filename cleaning, visible original/final names and upload-failure auditing; later conflict safeguards refined in 1.7.108. |
| 1.7.106 | 2 December | Per-account MFA enforcement, scoped dashboard/report improvements and disabled Sync metadata foundation. Operational Sync was not enabled. |

## November 2026

| Version | Recorded date | Main changes |
| --- | --- | --- |
| 1.7.105 | 25 November | Organisation deletion audit/notifications and bounded anonymous administrator-contact workflow; delivery acceptance remains separately scoped. |
| 1.7.104 | 24 November | Role-filtered Help navigation/search and recorded Folder Access aliases in audit details. |
| 1.7.103 | 24 November | Searchable eligible-user picker and folder-access actions in the document context menu. |
| 1.7.102 | 24 November | Explicit per-user folder/subtree access, Locations aliases and improved folder audit/report context. |
| 1.7.101 | 23 November | Verified multi-user owned Office sharing links and General Administrator Restricted Folder metadata report; separate same-version follow-ups. |
| 1.7.100 | 20 November | Image viewer rotation/save with permission, source-version and uncertain-save safeguards. |
| 1.7.99 | 19–20 November | Drop-zone/drag clarity, duplicate handling, account-state notification context, Microsoft validation filtering, online-user sorting, audit/admin layout and lockout timing display. |
| 1.7.98 | 19 November | Protected renewal credentials for Microsoft self-validation, clearer upload drop zone and Ignore duplicates. Commissioning/renewal checks remained separately scoped. |
| 1.7.97 | 19 November | Optional Microsoft work/school self-validation and account details/display-name controls. |
| 1.7.96 | 19 November | Documents jump-to-top/bottom controls; a same-version date-presentation cleanup was prepared separately. |
| 1.7.95 | 18 November | Package-preparation record for excluding General Administrator activity from document badges; not proof of a separate accepted deployment. |
| 1.7.94 | 18 November | Clearer Users online address/timestamp presentation. |
| 1.7.93 | 18 November | Optional encoded personal notes on user invitations. |
| 1.7.92 | 17 November | Application-startup audit, scoped online client context and Daily Usage PDF reporting. |
| 1.7.91 | 16 November | Historical Daily Usage values explicitly labelled as audit-based estimates. |
| 1.7.90 | 16 November | Daily Usage dashboard, verified existing Office link reuse and bounded retry of confirmed provider throttling. |
| 1.7.89 | 16 November | Optional excluded-name visibility for General Administrators and richer move/copy/group-removal audit paths. |
| 1.7.88 | 16 November | Recorded linked-folder paths in Security Audit Details. |
| 1.7.87 | 16 November | Move/Copy breadcrumbs bounded to the authorised organisation root. |
| 1.7.86 | 16 November | Brief verified recipient readback retry for an owned Office link. |
| 1.7.85 | 16 November | Clearer distinction between missing and mismatched Office recipients in audit. |
| 1.7.84 | 16 November | Office-launch reason codes and owner/admin submitter reactions/comments on feedback. |
| 1.7.83 | 16 November | Recorded document-open method and permission-checked fallback location display in Users online. |
| 1.7.82 | 15 November | Correct Global Search Open location behaviour for folders versus files. |
| 1.7.78 | 15 November | Per-user document display preference, separate multi-file downloads and permission-scoped Office edit activity badges. |
| 1.7.70 | 13 November | Email attachment-save confirmation and extraction/conversion stage reporting refinements. |
| 1.7.69 | 13 November | Linked actor/target username fallback in audit when recorded names are missing. |
| 1.7.68 | 12 November | Permission-checked, audited Show path on Users online. |
| 1.7.67 | 12 November | Document/folder context alongside request paths in audit details. |
| 1.7.66 | 12 November | Recorded folder path context for new document view events. |
| 1.7.65 | 12 November | Permission-scoped folder Browsing badges. |
| 1.7.64 | 11–12 November | Pinned-folder Locations, live navigation updates, counts and document Viewing badges. |
| 1.7.63 | 11 November | Invitation history/expiry messaging, preview focus restoration, search download shortcuts and delivery/file-count feedback. |
| 1.7.62 | 10 November | Historical invitation acceptance after successful access and disabled-user Microsoft validation guidance; later acceptance rules refined in 1.7.111. |
| 1.7.61 | 10 November | Optional expandable sign-in fun fact and personal preference. |
| 1.7.60 | 10 November | Administrator filename exclusions and compact footer. |
| 1.7.59 | 10 November | Preserve original document names in opening/downloading and converted-preview naming. |
| 1.7.58 | 9 November | Resending viewed queue files returns assignments to Pending; clearer pending counts. |
| 1.7.57 | 9 November | Shared-modal View Queue previews, first-view recording and sender context. |
| 1.7.56 | 9 November | View Queue usability after preview/download and eligible Global Search assignments. |
| 1.7.55 | 9 November | Eligible recipient filtering and submission-time access rechecks for View Queue. |
| 1.7.54 | 9 November | General Administrator cross-branch View Queue assignment while retaining both parties' file-access requirements. |
| 1.7.53 | 9 November | View Queue/delegated-menu version correction and presentation follow-up. |
| 1.7.52 | 4 November | Separate monitoring/guarded-recovery foundation and lifecycle coordination. Installation/activation remained separate; not an automatically commissioned recovery service. |
| 1.7.51 | 4 November | Controlled user cloning/default role and explicit unconfirmed PDF save outcomes. |
| 1.7.50 | 3 November | Safe read-only maintenance-status polling during delegated browsing. |
| 1.7.49 | 2 November | Reuse fresh verified paths in prepared deletion without removing independent checks. |
| 1.7.48 | 2 November | Empty-folder preparation verification and attributed failure audit refinements. |
| 1.7.47 | 2 November | Prepared empty-folder deletion invalidation/recheck improvements. |

The available consolidated record does not provide a distinct row for every intervening
patch number. Missing rows are not treated as proof of deployment or invented as features.

## October 2026

| Version | Recorded date | Main changes |
| --- | --- | --- |
| 1.7.46 | 29 October | Encoded search highlighting, bounded login/reset request throttling and lifecycle/security regression coverage. |
| 1.7.45 | 29 October | Read-only delegated browsing extended to eligible Organisation Administrators; isolated HTML preview acceptance scoped separately. |
| 1.7.44 | 29 October | Isolated HTML message preview and read-only Superuser delegation with retained target permissions/dual-identity audit. |
| 1.7.43 | 29 October | Indexed scoped search plus thorough traversal option, current-ancestry enforcement and provider cooldown refinement. |
| 1.7.42 | 29 October | Automatic continuation of incomplete Global Search scans and a compatible database-connector security update. |
| 1.7.41 | 28 October | Feedback notifications to eligible General Administrators without copying report bodies into email. |
| 1.7.40 | 28 October | Problem/feature reports, references/status, administrator responses and revision checks. Initial visibility was later broadened in 1.7.114. |
| 1.7.39 | 28 October | Configurable menu highlight and expanded Help/presentation. |
| 1.7.38 | 28 October | Protected KML modal map preview with bounded geometry/plain-text popups and external background tiles. |
| 1.7.37 | 28 October | Candidate record for remembered user-list filters and branding colour controls. |
| 1.7.36 | 28 October | User Administration table/header layout corrections. |
| 1.7.35 | 28 October | Candidate layout refinement for wrapping and table scrolling. |
| 1.7.34 | 28 October | Candidate refinement for sorting/filter layout and compact account presentation. |
| 1.7.33 | 28 October | Additional user-list sort modes with scope/filter preservation. |
| 1.7.32 | 28 October | Invitation audit clarity, folder-first browsing, licence audit attribution and gated user-activity navigation. |
| 1.7.31 | 28 October | Scoped assigned-user navigation from Organisation Details. |
| 1.7.30 | 27 October | Readable authentication/reset reasons, target/actor distinction and historical audit fallback. |
| 1.7.29 | 26 October | Explicit General Administrator permanent deletion from Global Search. |
| 1.7.28 | 26 October | Bounded General Administrator debug diagnostics, additional document locations during account creation and Help-view audit. |
| 1.7.27 | 26 October | Invitation audit visibility, operational diagnostic summaries and branch-scoped additional-location administration. |
| 1.7.26 | 23 October | Theme contrast, distinct scan/delete progress presentation and Help/documentation refinement. |
| 1.7.25 | 21 October | Home/Locations navigation for multi-location users without changing startup preference. |
| 1.7.24 | 16 October | Controlled application-restart confirmation/countdown and protected drain-probe routing correction. |
| 1.7.23 | October candidate | Restart prerequisite verification repair; not a separate accepted release claim. |
| 1.7.22 | 16 October | Bounded/concurrent deletion admission, target exclusion, bulk pause/resume, observed activity and configured application-restart foundation. |
| 1.7.21 | 16 October | Reuse owned verified deletion plans with fresh security/state checks. |
| 1.7.20 | 16 October | Visible bounded post-confirmation folder checking and cancellation. |
| 1.7.19 | 16 October | Faster bounded final deletion-preparation rechecks. |
| 1.7.18 | 15 October preparation | Background deletion preparation, progress/cancellation and owned bounded plans; later releases carry forward the workflow. |
| 1.7.17 | 15 October | Bulk-delete confirmation/progress and scoped normal/permanent-delete verification. |
| 1.7.16 | 15 October | Separate recovery progress and explicit General Administrator permanent-delete option. |
| 1.7.15 | 15 October | Shared provider-resolution, extraction response and targeted operation-lookup improvements. |
| 1.7.14 | 14–15 October | Name-word matching and explicit supported metadata/content search; compatible bundle security dependency correction. |
| 1.7.13 | 14 October | Scoped search reliability, separators and bounded continuation. |
| 1.7.12 | 14 October | Folder sorting modes and clearer rejected Restricted Folder membership changes. |
| 1.7.11 | 14 October | Archive blocker display, organisation picker and additional-access restriction eligibility. |
| 1.7.10 | 13–14 October | Archive extraction/inspection safeguards, conflict/content checks and source-version validation; a published version-label error was corrected subsequently. |
| 1.7.9 | 12–13 October | Saved searches/item tools, bounded search/provider work, storage snapshots and operational-health refinements across same-version follow-ups. |
| 1.7.8 | 9–12 October | PDF page-tool entry points, sticky tools, configurable file-request limits and decimal storage reporting across candidate/deployment follow-ups. |
| 1.7.7 | 8–9 October | Large uploads, Office/email previews, batch conversion, dashboards/growth, recent/pinned items, bulk rename and PDF page tools. |
| 1.7.6 | 7 October | Microsoft validation/renewal refinements, controlled shared identity links and user-interface/help improvements. |
| 1.7.5 | 2 October | Broader read-only Office/RTF/TIFF PDF previews and protected Global Search path-resolution improvements. |

## September 2026

| Version | Recorded date | Main changes |
| --- | --- | --- |
| 1.7.4 | 25–30 September | Optional one-active-session control, history deletion/paging, public login News and further protected viewing/admin workflows. |
| 1.7.3 | 25 September | Folder merge/move handling, copy/deletion security/progress, item request optimisation and responsive Recycle Bin refinements. |
| 1.7.2 | 22 September | Prevent changes that invalidate Restricted Folder ownership/boundaries; stronger controlled release/package verification and receipts. |
| 1.7.1 | 17 September | Explicit additional organisation document roots, Locations and permission-scoped multi-root navigation/search. |
| 1.7.0 | 9 September | Global Search bulk ZIP/delete, background deletion progress/cancellation and recovery-outcome distinctions. |
| 1.6.5 | 8–9 September | Destination browsing, drag/drop, internal clipboard/shortcuts, version history/restore, document details, Permission Viewer and description metadata. |
| 1.6.4 | 7 September | Branding, Recycle Bin/permanent-history controls, onboarding/security notifications and MFA/recovery refinements. |

## Earlier capability milestones

Some early notes were originally headed pending/unreleased and do not establish a
standalone deployment date. They describe the product foundations carried into later
recorded releases, not a new announcement of those versions today.

| Version/milestone | Date in the available summary | Principal capabilities |
| --- | --- | --- |
| 1.6.3 | Not established here | Storage-neutral document interface, folder item counts, browsing/paging and mobile refinements. |
| 1.6.2 | Not established here | Global Search scope, wildcard/type filters and security-preserving result paging. |
| 1.6.1 | Not established here | Recursive uploads, drag/drop, folder/file conflict handling and progress/cancellation. |
| 1.6.0 | Not established here | Structured authentication/security audit, event views/filtering, account/email outcomes and security notifications. |
| 1.5.0 | Not established here | MFA policy, verified TOTP enrolment, replay/rate-limit controls, trusted state, recovery codes and branch-scoped administration. |
| 1.4.5 | Not established here | Protected PDF history/recovery, audited revelation and broader security/recovery hardening. |
| 1.4.3 | Not established here | Database maintenance, read-only integrity checks and controlled historical cleanup. |
| 1.4.2 | Early milestone | Supported PDF encryption/removal, protected recovery and operation audit. |
| 1.4.1 | Early milestone | Recursive ZIP creation, optional encryption, protected password storage and archive audit. |
| 1.4 | Early milestone | Central document authorisation and explicit Restricted Folder relationships. |
| 1.3 | Early milestone | System Admin policy/diagnostics, account lockout, controlled invitations and scoped administration. |
| 1.2.1 | 2 August 2026 | Username/email sign-in, neutral password-reset request, hashed expiring single-use tokens and account identifier validation. |
| 1.2.0 | 31 July 2026 | Multi-selection, right-click actions, progress/conflicts, destination browsing and mobile document controls. |
| 1.0.0 | Not established here | Multi-organisation document access, role navigation, core document operations and direct/cross-organisation access protection. |

## Reading this history safely

Earlier policy is historical. For example, initial feedback owner-only visibility was
later changed to a shared signed-in audience; optional editing and operational features
still require appropriate enablement. A record of a deployment, package or passing test
is not a blanket acceptance of every feature, capacity or recovery objective.

Use the current [security guides](SECURITY_OVERVIEW.md),
[audit guide](SECURITY_AUDITING.md) and [recent notes](RELEASE_NOTES.md) to understand
present controls and relevant limitations. This documentation update does not deploy
an application version or publish private source/history.
