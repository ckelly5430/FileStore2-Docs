# Release notes

[Documentation home](../README.md)

Documentation snapshot: **15 December 2026**. These notes summarise delivered product
capabilities through **1.7.123**, without exposing internal deployment records. Availability
and administrator enablement vary by deployment. Release notes do not constitute complete
live acceptance, a performance guarantee or a software distribution.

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

## Earlier capabilities

Earlier releases introduced organisation and folder grants, Restricted Folders, MFA,
version/recovery workflows, View Queue, filename guidance and original-preserving HEIC
previews. See the [overview](OVERVIEW.md) and [user guide](USER_GUIDE.md).

Planned, experimental and locally prepared changes are not listed here as delivered.
