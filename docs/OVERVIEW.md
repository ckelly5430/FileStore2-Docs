# Product overview

[Documentation home](../README.md)

FileStore2 provides a web interface for managing documents across organisations with
server-side permissions and administrative controls. Its current document storage
integration uses Microsoft SharePoint Online; application account, policy and audit
information are managed separately. Documents remain in the configured document store.

## Document management

Capabilities include:

- folder navigation, permitted Locations, favourites and saved searches;
- file and folder uploads, conflict choices and filename guidance;
- viewing, downloading, moving, copying, renaming and recoverable deletion;
- document details, descriptions and version history;
- image, HEIC/HEIF, PDF and supported Office previews;
- adjustable thumbnail tiles, mobile selection and current-list viewer navigation;
- View Queue assignments to users who already have access;
- archive and PDF tools, with supported-format restrictions;
- optional editing of existing PDF text and image objects when enabled.

Supported operations vary by file type, permissions and deployment settings. Preview or
conversion support does not guarantee support for every structure within a file format.

## Access and administration

Organisation membership and explicit grants determine which document locations a user
can access. Restricted Folders and file/folder passwords add further checks. A user
must satisfy all applicable checks; a password alone does not grant document rights.

General Administrators manage application-wide policy. Organisation Administrators
administer their permitted organisation branch. Sensitive features, including PDF
content-editing grants, have separate administrative requirements.

Administrators can manage email delivery settings, audit records and operational
controls. Problem and feature reports intentionally have a broader signed-in audience
than organisation-scoped documents. See the [security overview](SECURITY_OVERVIEW.md).

## Deployment and availability

FileStore2 runs in an organisation-managed environment. Account provisioning, Microsoft
365 permissions, certificates, email, backups, monitoring and recovery are deployment
responsibilities. Public documentation does not establish a recovery target, service
level or independent compliance certification.

The application source code and detailed private deployment/compliance evidence are
maintained separately from this public documentation repository.
