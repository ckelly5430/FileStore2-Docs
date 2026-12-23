# PDF editing and preview security

[Documentation home](../README.md) · [Security overview](SECURITY_OVERVIEW.md)

Previews are useful because users can inspect supported content without downloading or
launching every original. They also create processing, privacy and permission boundaries
that must remain explicit. Preview support is not permission to edit or share a document.

## Current thumbnail delivery and overlays

Server-managed preparation, bounded retries and persistent encrypted/version-bound
cached previews retain fresh permission/password/source checks. Switching tabs retains
completed images; in-page unlock does not reload unrelated previews. Loading can still
be affected by provider cooldowns and access verification. The candidate No Delete badge
is a separate overlay which remains visible after preview loading and does not grant access.

## Current release checkpoint — 23 December 2026

The deployed baseline is **1.7.156**. The owner confirmed login/MFA, ordinary
access, 80 px/toolbar controls, folder Lock, No Delete badges and blocked mutations.
The enabled mutation controls and misleading move completion require **1.7.157**,
a candidate that disables protected/mixed-selection Delete, Move and Cut and rejects
redirected or unconfirmed mutation results. Copy/Rename and server checks remain intact.
No new migration is required. Candidate deployment/browser acceptance remain pending.
See [item icons and protection](ITEM_ICONS_AND_PROTECTION.md). No broad performance
or recovery acceptance is implied.


## Optional existing-PDF editing

FileStore2 can edit supported existing top-level text and image objects in a PDF and save
the result back to the stored file. The editor supports selected-object changes, not
arbitrary paragraph reflow or guaranteed editing of every font/PDF structure.

Four prerequisites are independent:

| Prerequisite | Purpose |
| --- | --- |
| Deployment runtime opt-in | The operator supplies the supported native runtime and enables the deployment capability. |
| Commissioned worker/sandbox | Native processing and actual service-account execution must work within the required isolation. |
| System Admin master switch | General Administrators decide whether the feature is available application-wide. |
| Individual user grant | A General Administrator explicitly permits the account to use editing. |

The database master and user grants default off. Users cannot self-enable the grant,
Organisation Administrators cannot grant it, and cloning an account does not copy it.
Turning off the master retains individual grants but blocks subsequent permitted editing
requests. Ordinary document, organisation, Restricted Folder and password requirements
still apply.

## Source and save protection

The workflow checks current account/policy/access, inventories supported objects and
validates the source version. After worker processing, relevant policy/grant/access and
source-state checks occur before disclosure or saving.

Conditional replacement protects against silently saving over a changed source. A stale
source requires reopening. An uncertain provider write is not automatically retried as
though it definitely failed. Users should verify the result by reopening and, where the
workflow warrants it, inspecting a downloaded copy in another reader.

Unsaved drafts are guarded during page/object/document changes. Scrolling and fit/zoom
controls preserve object coordinate alignment; zoom is a viewing control, not a content
resize or removal of validation.

## Windows processing isolation

The supported Windows worker runs separately from the web application's request handling.
The application does not pass provider credentials to it. Each job uses private fixed
input/output scratch files and a short-lived isolated-mode process.

Controls include:

- a unique AppContainer with no network capabilities;
- access only to the job's required private input/output area;
- read/execute-only access to worker code and its supported runtime;
- a Windows Job Object restricting process count, memory and CPU;
- termination of the worker when the host job closes;
- bounded deadlines, cancellation and cleanup;
- a private low-integrity invisible window station/desktop for supported noninteractive
  execution, rather than expanding access to shared interactive UI objects.

Required launch, profile or limit setup failures fail closed. There is no ordinary,
unrestricted-process fallback that silently removes the isolation requirement.
Deployment verifies/restores the configured worker's code permissions before startup;
that check does not turn on the editing master or grant users access.

## Representative processing limits

The delivered implementation has bounded resource and format limits. Examples include:

| Input or resource | Bound |
| --- | --- |
| Source PDF | Up to 20 MiB and 100 pages for this editing workflow. |
| Saved PDF output | Up to 64 MiB. |
| Replacement image | Supported single-frame opaque PNG/JPEG, up to 2 MiB; pixel/dimension limits also apply. |
| Worker process | Memory and user-CPU limits, one active process and no child-process expansion. |
| Admission/processing | Bounded concurrent slots and job/admission deadlines. |

These are editing-workflow limits, not a promise that every smaller document is editable
or a specification for every other upload/conversion feature. Encrypted, certified,
form-based, rotated/cropped or otherwise complex structures may be rejected or read-only.
Transparent replacements are rejected rather than silently flattened where unsupported.
Missing glyphs, nested objects and unverified outcomes have their own conservative checks.

Runtime architecture/version and required third-party notices must match commissioning.
The application does not download/install a runtime or native package on demand.

## Temporary files and failures

Normal completion and handled failures clean up private scratch. An abrupt application
or operating-system termination can leave private input behind. Restricted ACLs still
matter, and controlled abandoned-job cleanup is a separate operational responsibility.
Do not publish scratch files or copy them into support/public documentation.

Sandbox tests establish the tested controls on the tested host/identity. They are not a
guarantee against every parser vulnerability or proof that a different deployment was
commissioned correctly. Patch management, host security and representative document tests
remain necessary.

## Persistent thumbnail cache

Supported image/HEIC/HEIF, PDF and Office previews are derived data. The persistent cache:

- stores encrypted preview bytes rather than a second original-document repository;
- ties reuse to document/provider identity and version;
- uses a private service-identity directory outside the deployment promotion tree;
- has bounded persistent/memory capacity and no time-based expiry;
- can survive sign-ins, restarts and deployments when identity, directory and keys persist;
- is disposable through an audited General Administrator clear action.

Every disclosure still checks the current account, permitted roots, Restricted Folder
policy, password unlock and relevant provider/version/parent state. Cached bytes do not
cache a permission decision. Batch hits reuse ancestry only within the current validation
phase, not as a permanent cross-session authorisation shortcut.

Changed versions invalidate old previews. Capacity, corrupt entries or storage failure
can result in regeneration or fallback rather than guaranteed instant display. Clearing
invalidates old in-flight cache generations; it removes derived previews, not originals.
HTTP responses remain no-store even when the server retains encrypted cache bytes.

## Other preview boundaries

Supported HTML/email preview sanitises content and isolates it in a read-only viewer;
active content and external resources are restricted. Original download has a separate
permission check and leaves the application boundary.

KML map previews use external background tile requests. The protected document route and
the tile provider have different data flows; a local preview interface does not mean
all browser traffic stays on the FileStore2 host.

Image conversion, specialist formats, font coverage and PDF output optimisation have
format-specific limits. Verify representative files and retain original-byte/download
semantics rather than assuming preview support guarantees safe arbitrary editing.

For evidence interpretation see [security auditing](SECURITY_AUDITING.md). For commissioning,
keys, cleanup and update practices see [administrator guidance](ADMINISTRATOR_SECURITY_GUIDE.md).
