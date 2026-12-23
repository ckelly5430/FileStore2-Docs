# Release notes

[Documentation home](../README.md) · [Full recorded history back to 1.0.0](RELEASE_HISTORY.md)

Documentation snapshot: **23 December 2026**. These notes summarise delivered product
capabilities through **1.7.155**, without exposing internal deployment records. Availability
and administrator enablement vary by deployment. Release notes do not constitute complete
live acceptance, a performance guarantee or a software distribution.

## 1.7.157 — candidate, not deployed

Disable Delete, Move and Cut for protected/mixed selections, including menus and drag/drop.
Only confirmed non-redirected HTTP 204 move/copy responses count as success. Preserve
Copy, Rename and fresh server security checks; no migration changes. Windows Release
passed all 2,908 C# tests on an unchanged rerun after a concurrency-test failure;
310 JavaScript tests and light/dark review also passed. Deployment is still pending.

## 1.7.156 — deployed, scoped runtime checks

80 px sizing and productivity-toolbar controls; audited folder Lock for this sign-in;
selected-item deletion scope correction; item-specific No Delete management, move/delete
and destructive-replacement enforcement, top-right icon/preview badge and a new policy migration.
Windows Release build, all 2,908 C# tests and dependency/artifact checks passed.
The operator confirmed deployment and the matching 65-migration history. Runtime
checks confirmed controls and server denials; the interaction defect is corrected by
the pending 1.7.157 candidate.

## 1.7.149–1.7.155 — password workflows and icon clarity

In-page Unlock and file/folder open prompts preserve the current page on cancellation
or wrong passwords. Password-save diagnostics and friendly blocked-change messages
avoid raw JSON and do not replay writes. Folder icon standards distinguish restrictions,
locked/unlocked passwords and orange organisation roots. The 1.7.155 icon fixes were
runtime-checked with sign-in/MFA and ordinary folder/file access.

## 1.7.140–1.7.148 — preview and thumbnail delivery

Reduced repeated heartbeat/metadata reads, creator attribution from retained application
audit evidence, stable decoded images across tab switches, server-managed generation,
retry/hover status handling, supported provider batch dependencies and cached delivery.
No general throughput target is asserted by these release notes.

## 1.7.124–1.7.139 — operational diagnostics and bounded provider work

Operational password skips, search/audit diagnostics, provider request scheduling and
metadata-read improvements; immediate provider health versus delayed other-application
telemetry; cached names/verified Microsoft fallbacks and a General Administrator-only
breakdown of requests receiving throttling. These identify recipients, not causal blame.

## Current release checkpoint — 23 December 2026

The deployed baseline is **1.7.156**. The owner confirmed login/MFA, ordinary
access, 80 px/toolbar controls, folder Lock, No Delete badges and blocked mutations.
The enabled mutation controls and misleading move completion require **1.7.157**,
a candidate that disables protected/mixed-selection Delete, Move and Cut and rejects
redirected or unconfirmed mutation results. Copy/Rename and server checks remain intact.
No new migration is required. Candidate deployment/browser acceptance remain pending.
See [item icons and protection](ITEM_ICONS_AND_PROTECTION.md). No broad performance
or recovery acceptance is implied.


## 1.7.123 — 14 December 2026

- Bounded requests for multiple cached thumbnail previews, retaining current access,
  password and version checks and the normal fallback for uncached previews.
- Background preview loading remains limited and yields to document opening.
- Overall thumbnail and provider performance requires deployment-specific verification.

## 1.7.122 — 14 December 2026

- Encrypted, version-bound thumbnail previews can survive sign-ins, restarts and deployments.
- General Administrators can clear previews without deleting original documents.
- Successful password unlocking opens the requested folder or file after nested checks.

## 1.7.119–1.7.121 — 14 December 2026

- File/folder access passwords with inherited protection, session-bound unlocks and audited
  privileged recovery, followed by save/navigation improvements and configurable policy.
- Key badges preserve the original file/folder icons.
- Larger thumbnail sizing, mobile selection and Previous/Next in the current modal file list.
- Improved mobile viewer controls and automatic deployment verification of PDF sandbox
  code permissions. Deployment verification does not enable editing grants.

## 1.7.117–1.7.118 — 11 December 2026

- A General Administrator PDF-editing master switch and separate per-user grants.
- Scrollable/zoomable editing previews and accessible controls for lower-page objects.
- Editing remains optional, permission-controlled and limited to supported PDF structures.

## 1.7.115–1.7.116 — 11 December 2026

- Thumbnail previews for supported images, HEIC/HEIF, PDFs and Office files.
- Login News takes precedence over an enabled optional random fact.
- Native PDF worker isolation and compatibility improvements; runtime setup remains
  separate from administrator enablement and user permission.

## 1.7.114 — 9 December 2026

- Signed-in users can view problem and feature reports across organisations, including
  descriptions and official responses. Only General Administrators can change status
  or issue official responses.
- Users online defaults to Last seen, latest first, while retaining explicit sort choices.

## 1.7.113 — 8 December 2026

- General Administrators can select SMTP/Graph email delivery and manage SMTP connection,
  security, sender and protected credential settings in System Admin.
- More specific password-validation audit categories without storing password values.

## 1.7.112 — 7 December 2026

- Original-preserving HEIC/HEIF previews in supported modal/open/View Queue workflows.

## 1.7.111 — 4 December 2026

- Bounded administrator alerts for unmatched authentication/reset requests.
- Invitation acceptance after completed sign-in, without reviving expired tokens.

## 1.7.110 — 4 December 2026

- Safe PDF conversion conflicts using numbered copies or cancellation.

## 1.7.109 — 4 December 2026

- Recursive folder and multiple-recipient View Queue assignment with optional email summaries.

## 1.7.108 — 3 December 2026

- Missing-extension guidance, extension preservation and sanitisation/no-replace audit safeguards.

## 1.7.107–1.7.106 — 2 December 2026

- Upload filename cleaning/failure audit, scoped dashboard/report improvements and per-account
  MFA enforcement. Sync metadata foundation remains non-operational and disabled.

## 1.7.105–1.7.102 — 24–25 November 2026

- Anonymous administrator contact, organisation change notifications, role-filtered Help
  search, explicit folder/subtree grants and searchable user selection/Locations aliases.

## Earlier capabilities

The [full recorded release history](RELEASE_HISTORY.md) covers earlier 1.7 releases,
September document-management releases and the earlier security/account foundations
back to 1.0.0. It distinguishes deployed changes, candidate records and undated milestones.
See also the [overview](OVERVIEW.md) and [feature catalogue](FEATURES.md).

Planned, experimental and locally prepared changes are not listed here as delivered.
