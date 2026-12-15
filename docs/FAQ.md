# Frequently asked questions

[Documentation home](../README.md)

## Is the FileStore2 application source code public?

This repository contains public documentation only. Application source code and private
compliance/operational records are maintained separately. Reading or contributing here
provides no access to those repositories.

## Can I download or run FileStore2 from this repository?

No application packages or executable code are distributed here. Contact your deployment
owner about software availability and authorised access. This repository is not the
FileStore2 application or a login page.

## Do readers need a GitHub account?

Public repository pages can be read without being granted private repository access.
GitHub may require sign-in for contribution features. FileStore2 application accounts
and GitHub accounts are separate.

## Why do some documented options not appear in my deployment?

Available options depend on your deployed version, user role, document permissions,
organisation policy and feature enablement. Ask your administrator to check the relevant
requirements rather than assuming a missing button means access should be granted.

## Does knowing a folder password grant document access?

No. You must have ordinary document access and satisfy all applicable restrictions and
passwords. Unlocks last for the current sign-in/session and are not transferable access grants.

## Are downloaded files protected by a FileStore2 folder password?

File/folder access passwords apply inside FileStore2. Ordinary downloads remain ordinary
files. PDF/ZIP encryption, where used, is a different operation with its own password and
recovery controls.

## Can any user enable PDF content editing?

No. A configured deployment, an administrator master switch and an individual General
Administrator-granted permission are required. Document access checks still apply, and
not every PDF is editable.

## Does a thumbnail mean I can open the file?

Access is checked again when content is requested. Permissions, passwords or the document
itself may have changed. A cached preview is not an authorisation token.

## Who can read my in-app feedback?

Enabled signed-in users across organisations can read reports, descriptions and official
administrator responses. Do not post confidential information there. Contact your own
administrator privately for sensitive account or security concerns.

## Does this documentation certify compliance or a recovery target?

No. Organisational requirements, provider access, deployment security, backups, monitoring
and recovery need their own assessment and evidence. Public product guidance is not an
independent certification or service-level commitment.

## What makes FileStore2 a document-management application?

It combines document organisation/search, uploads and conflict handling, move/copy and
bulk tools, viewing/conversion, metadata/version history, recoverable operations,
permission-aware collaboration, account/organisation administration and audit. The
[feature catalogue](FEATURES.md) explains availability and safeguards for each area.

## Does General Administrator status allow every document to be read?

Ordinary status does not automatically grant Restricted Folder content access or a
file/folder password unlock. Protected Superuser recovery has separate rules and audit;
it does not make every administrator unrestricted. See [access controls](DOCUMENT_ACCESS_AND_PROTECTION.md).

## Is Security Audit a complete immutable forensic archive?

No. It is structured application evidence in the database, with authorised review and
explicit retention/cleanup. Missing context, failed writes, activity outside the app and
later cleanup affect completeness. Independent preservation and correlation may be
needed. See [security auditing](SECURITY_AUDITING.md).

## Are audit retention settings automatic deletion schedules?

They determine which standard/debug records are eligible for manual cleanup. The preview
is read-only; confirmed cleanup is a separate destructive action. Log files, documents,
provider history, feedback and backups have different retention lifecycles.

## Is a failed access event proof that data was stolen?

It records a denied operation. Read the reason, target, actor/request context and sequence,
then correlate appropriate evidence. Expected policy blocks and background activity can
also produce denied events; neither missing fields nor one result proves an incident.

## Does encryption mean nobody operating the application can see documents?

No. FileStore2 must process permitted plaintext content for its supported workflows.
Encrypted recoverable values, encrypted preview cache, transport security, provider
storage protection and PDF/ZIP file encryption have different boundaries. These controls
are not a claim of universal end-to-end client-only encryption.

## Where are older release notes?

The [recorded release history](RELEASE_HISTORY.md) extends through earlier 1.7 and 1.6
releases to the 1.0.0 foundation. Dates and deployment claims are limited to the available
record; candidate-only and undated milestones are labelled rather than invented.
