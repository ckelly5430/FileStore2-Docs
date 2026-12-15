# User guide

[Documentation home](../README.md)

Names and available controls may vary with your deployed version and permissions.
The Help page inside FileStore2 contains the guidance applicable to your account.

## Sign in and account help

Sign in with your FileStore2 username or registered email address and complete any
required MFA challenge. Password policy, lockout duration and session timeout are
controlled by your administrator; there is no single lockout duration for every deployment.

Use the available password-reset or administrator-contact workflow if you cannot sign
in. An administrator-contact request does not create an account or unlock it automatically.
Never send your password, MFA secret or recovery codes in a message.

## Find documents

Open Documents and navigate within the Locations available to you. Favourites, saved
searches and direct links do not grant access beyond your current permissions.
Additional locations must be granted through the relevant administration workflow.

Switch between List and Thumbnails where available. Thumbnail size is adjustable,
including a larger 400-pixel option in recent versions. Selection checkboxes support
bulk actions on both desktop and mobile. A preview may fall back to the original file
icon when the format is unsupported or a preview is unavailable.

Cached thumbnails can survive later sign-ins and server restarts. Changed document
versions refresh the preview, and current access checks still apply. Administrators
can clear the cache. A cached image is not a document-access permission or unlock.

## Open and move between files

Select a supported document or image to open its modal viewer. Previous/Next follows
the files in the current displayed list; it does not search the entire document store.
Save or discard unsaved changes before changing documents or leaving an editing view.
Zoom, fit and rotation controls depend on the file type and viewer mode.

Downloading a file creates a copy outside FileStore2's access controls. Follow your
organisation's rules for handling downloaded documents.

## Upload and conflicts

Review any filename corrections or missing-extension prompts. An explicitly confirmed
extensionless upload may still be difficult to preview or open in another application.
Do not assume that a suggested extension proves the file's content is safe.

Conflict choices depend on the operation. Keep Both retains separate files for review.
Sanitised-name conflicts do not offer replacement of the existing item. PDF conversion
name conflicts offer a non-overwriting numbered copy or cancellation.

## Unlock password-protected content

A key badge identifies direct or inherited file/folder password protection. Choose
Unlock or follow the unlock prompt, enter the password, and open the requested content.
Nested protected items may require more than one password.

Unlocking lasts for the current sign-in/session and is invalidated by sign-out, expiry,
a new sign-in or a changed password. Administrators must also unlock protected content.
Other permissions still apply. Contact an authorised administrator if you lose access.

This protection controls access inside FileStore2; it does not encrypt ordinary downloads
or replace independently configured document-store permissions.

## Edit existing PDF text or images

PDF content editing appears only when your deployment is configured, the administrator
has enabled the master switch, and a General Administrator has granted your account
access. It is not an option users can enable for themselves.

Open a supported PDF, choose Edit PDF content, select an existing text or image object,
make one change and save it. Use preview scrolling and fit/zoom controls to reach lower
objects. Reopen the file to check the saved result. Saves are checked against the current
source version; reopen after a conflict rather than assuming an uncertain save succeeded.

The editor is limited to supported PDF structures and is not a general word processor.
Encrypted, certified, form-based or complex documents may be read-only or rejected.
Image replacement and text/font capabilities have additional limits.

## View Queue and recovery

View Queue assignments refer to existing files and do not grant new document access.
Optional email notifications are summaries, not document attachments or access grants.

Recoverable deletion and restoration depend on permissions, recovery metadata and the
underlying provider's retention. Explicit permanent deletion is different and must not
be treated as recoverable. Do not use a real document merely to test deletion.

## Report a problem or request a feature

All enabled signed-in users can read reports across organisations, including descriptions
and official administrator responses. General Administrators control status and official
responses. Your own follow-up controls may differ from those available on another user's
report.

Keep reports suitable for that shared audience. Send confidential documents, credentials,
personal data and sensitive security concerns privately to your administrator instead.

## Search, saved options and item history

Use the location/type/matching options appropriate to your search. Indexed results and
thorough supported folder traversal can differ; use the available continuation/thorough
controls rather than assuming a missing result means the item never existed. Access
checks still filter every permitted result.

Saved searches retain options, not a privileged result set. Recent/Pinned items and
Locations are shortcuts; changed access can make them unavailable. A permitted cleanup
review removes only your eligible shortcuts and does not delete original documents.

Version History and Item activity answer different questions. Version History concerns
provider document versions and permitted restore/download; Item activity shows a bounded
application document-event subset. The full Security Audit is an administrative facility.

## Office collaboration and safe changes

Supported Microsoft Office launch requires current FileStore2 document access plus an
eligible linked Microsoft identity/licence and provider sharing setup. Sharing a Microsoft
identity does not merge FileStore2 accounts or permissions. A queued review or a thumbnail
is not editing permission.

Use the available move/copy destination picker, drag/drop or internal clipboard only for
permitted destinations. Bulk Rename offers a preview and supported transformation options;
review the complete names/extensions and conflicts before applying changes.

For a comprehensive description, see the [feature catalogue](FEATURES.md). For security
questions see [document protection](DOCUMENT_ACCESS_AND_PROTECTION.md) and the
[auditing guide](SECURITY_AUDITING.md).
