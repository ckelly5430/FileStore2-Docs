# FileStore2 user guide

[Documentation home](../README.md) · [Feature catalogue](FEATURES.md) ·
[Document protection](DOCUMENT_ACCESS_AND_PROTECTION.md)

This guide explains everyday work in FileStore2 through version **1.7.123**.
Available actions depend on your role, document permissions, administrator settings
and the type of file. The **Help & Guidance** page inside your deployment describes
its available controls.

## Current release checkpoint — 23 December 2026

The deployed baseline is **1.7.156**. The owner confirmed login/MFA, ordinary
access, 80 px/toolbar controls, folder Lock, No Delete badges and blocked mutations.
The enabled mutation controls and misleading move completion require **1.7.157**,
a candidate that disables protected/mixed-selection Delete, Move and Cut and rejects
redirected or unconfirmed mutation results. Copy/Rename and server checks remain intact.
No new migration is required. Candidate deployment/browser acceptance remain pending.
See [item icons and protection](ITEM_ICONS_AND_PROTECTION.md). No broad performance
or recovery acceptance is implied.


## Contents

- [Sign in and secure your account](#sign-in-and-secure-your-account)
- [Choose your personal settings](#choose-your-personal-settings)
- [Navigate folders and Locations](#navigate-folders-and-locations)
- [Use lists, thumbnails and selection](#use-lists-thumbnails-and-selection)
- [Search and save searches](#search-and-save-searches)
- [Open documents in the viewer](#open-documents-in-the-viewer)
- [Work with images and media](#work-with-images-and-media)
- [Edit plain-text documents](#edit-plain-text-documents)
- [Work with Microsoft Office documents](#work-with-microsoft-office-documents)
- [Upload files and folders](#upload-files-and-folders)
- [Create folders and rename items](#create-folders-and-rename-items)
- [Move and copy documents](#move-and-copy-documents)
- [View details, permissions and activity](#view-details-permissions-and-activity)
- [Unlock protected files and folders](#unlock-protected-files-and-folders)
- [Manage file and folder passwords](#manage-file-and-folder-passwords)
- [Convert documents to PDF](#convert-documents-to-pdf)
- [Use PDF page tools](#use-pdf-page-tools)
- [Edit existing PDF text and images](#edit-existing-pdf-text-and-images)
- [Encrypt a PDF](#encrypt-a-pdf)
- [Create and extract archives](#create-and-extract-archives)
- [Use View Queue](#use-view-queue)
- [Request files from someone else](#request-files-from-someone-else)
- [Download, restore and delete](#download-restore-and-delete)
- [Report problems and request features](#report-problems-and-request-features)
- [Resolve common problems](#resolve-common-problems)

## Sign in and secure your account

1. Open your organisation's FileStore2 address and enter your FileStore2 username or
   registered email address and password.
2. Complete any required multi-factor authentication (MFA) challenge.
3. If another active session is reported, follow the displayed admission/takeover
   instructions. Your administrator may permit only one active session.
4. Sign out when finished, especially on shared devices. Closing a browser window
   is not a reliable substitute for signing out.

For a new account, follow your invitation to complete the required setup. An old,
expired or already-used invitation may need administrator attention; repeatedly
opening it does not extend its validity.

Use the password-reset option if you have forgotten your account password. Follow
the acknowledgement and use the latest valid email link received. Repeated reset
requests can be temporarily limited even when the page gives the same acknowledgement.
An administrator-contact request does not create an account or automatically unlock it.

After repeated incorrect passwords, the locking attempt shows the configured lockout
period and automatic unlock time. MFA failures have their own temporary protection.
Wait until the stated time or contact your administrator. There is no universal
lockout duration across deployments.

In **Settings > Account Security**, follow the enrolment instructions for a compatible
TOTP authenticator, verify setup, and keep one-time recovery codes in a secure place
separate from your normal sign-in device. Each recovery code works once; generating a
new set invalidates the old set. Review and revoke trusted devices you no longer use.
Never send passwords, authenticator secrets or recovery codes in feedback or email.

See [account security](AUTHENTICATION_AND_ACCOUNT_SECURITY.md) for more detail.

## Choose your personal settings

Open **Settings** and review the options available to your account:

| Setting | How to use it |
| --- | --- |
| Document Viewing | Choose the current window, modal viewer, new tab or new window. Folders continue to navigate within FileStore2. |
| Default Show option | Choose the system default or All. Prefer paging for large folders; All can take substantially longer to load. |
| When I start FileStore | Choose your last accessible folder or home folder. A remembered location still requires current access. |
| Appearance | Choose Light, Dark or Follow system appearance. Read status text as well as colours. |
| Office apps | Enable the offered Office Online/Desktop Office launch choices. This does not provide a Microsoft licence or document permission. |
| Display name | Change your displayed name without changing your login username, email address or password. |
| Fun fact on the sign-in page | Enable the optional fact. Published News takes priority; your preference is retained. |

If **Microsoft account & licences** is available, connect or revalidate your work/school
account there. Microsoft or your administrator may require approval. Disconnect the
current connection before choosing a different identity. When self-validation is not
available, ask a General Administrator to check your Microsoft connection.

## Navigate folders and Locations

Open **Documents** to browse your permitted document area. Select a folder to open it
and use breadcrumbs to return through the available hierarchy.

**Locations** collects your primary organisation location, additional granted locations,
folder-specific grants and accessible pinned folders. A folder grant starts at that
folder and includes its subtree; it does not give access to its parent or siblings.
An optional alias in Locations is a shortcut label, not a folder rename.

For accounts with multiple document locations, **Home** beside the breadcrumbs opens
the location chooser. Choosing another location does not change your primary
organisation or your startup preference. Additional locations do not bypass
Restricted Folder membership or file/folder passwords.

Use **Recent** to revisit recently opened files and visited folders. Use an item's
star or **Pin current folder** for a personal shortcut. A filled star means pinned;
an outlined star means unpinned. Pinned folders also appear in Locations and the
Move/Copy Favourites list.

In Recent/Pinned, **Review unavailable shortcuts…** lets you review and remove eligible
unavailable entries. This removes your shortcuts only. It does not delete documents;
uncertain availability checks are retained for later review.

A **Linked folder** is a connection to another folder, not a duplicate of its contents.
You need access to both locations to follow it. Where authorised, administrators can
create or rename these links; renaming a link leaves the real folder unchanged.

## Use lists, thumbnails and selection

1. Use the sort control to choose the desired order, such as **Modified — newest first**.
   Folder-first sorting is available across pages.
2. Use **Show** and paging to keep large folders manageable.
3. Select **Thumbnails** to switch between the normal list and preview tiles.
4. Adjust **Thumbnail size**, including the larger 400-pixel option.
5. Use item checkboxes for selection. Checkboxes remain above thumbnail previews,
   including on mobile. Select only the items needed before choosing a bulk action.

Supported image, HEIC/HEIF, PDF and Office previews appear as available; other items
keep their type icons. The browser remembers layout/size preferences. Encrypted
server-side previews can survive later sign-ins, restarts and deployments. Changed
files receive a fresh preview; each disclosure still checks current access and passwords.
A General Administrator can clear the thumbnail cache if regeneration is needed.

Opening a document pauses/cancels pending thumbnail work so it can yield to the viewer.
A missing thumbnail does not by itself mean the document is missing or damaged.

On desktop, right-click an item for its actions. On touch devices, use **…**. Toolbar
bulk actions depend on the selection. `Cmd/Ctrl+A` selects visible items; it does not
mean that every item on every page is selected.

## Search and save searches

1. Open **Global Search**. If opened from a document folder, check the **Here** location.
2. Enter the name or words to find and choose Files & folders, Files only or Folders only.
3. Choose the scope: all available locations, this folder, or this folder and subfolders,
   as offered.
4. Run the search, review the locations and use paging/continuation to see more matches.
5. Use **Open location** to open a folder result itself, or the containing folder of a file.

For ordinary name searches, all search words must appear in the name; spaces and
underscores can separate them. `*Jones*` matches names containing Jones; `?` matches
one filename character. Wildcards apply to names.

**Include metadata and content** broadens eligible all-location indexed searches.
It can return a document whose filename does not contain the query. Folder-scoped
and wildcard searches match names only. Highlighting helps identify name/location
matches; a metadata/content result may have nothing to highlight there.

If a folder/subfolder indexed search misses an expected item, try **Folder tree
(thorough)** where offered. This checks current accessible names rather than relying
on indexing and can take much longer. Empty intermediate scans may continue
before results appear. Use **Cancel** to stop an active search.

To reuse a search, open **Saved searches** after running it, enter a name and choose
**Save displayed search**. Up to 20 personal searches can retain query/scope/type and
other supported options. Running one performs fresh checks; it is not a saved,
privileged result set. Removing a saved search removes the shortcut only.

Search cannot reveal content outside your current access. A saved scope that is no
longer available does not silently expand to other locations.

## Open documents in the viewer

With Modal viewer selected in Settings, open a file to preview it without leaving
the list. Use **Previous/Next** to move through files in the current displayed list
and order. They do not browse every folder or every page of results.

Use fit, zoom and scroll controls appropriate to the file type. On a small screen,
scroll inside the preview to reach lower content and use the viewer's controls to
fit the page. Confirm any prompt about unsaved changes before navigating away.

| Type | Typical behaviour |
| --- | --- |
| PDF | Read-only viewing, with separately available page/editing tools when permitted. |
| Images | Fit/zoom and supported rotation; saving is a separate modification. |
| Word, Excel, PowerPoint and supported other documents | Read-only PDF conversion preview; this is not Office editing inside the modal. Spreadsheet layout may span pages. |
| MSG/EML email | Read-only preview; simply viewing does not save a PDF copy or extract attachments. |
| Plain text | Read-only first, with editing for supported files. |
| Audio/video | Browser-supported playback controls. Codec support depends on the browser. |
| HTML | Isolated read-only content with active/external content restricted. |
| KML | Supported read-only map geometry; external background map tiles are requested. KMZ and complex KML features are unsupported. |

Some fonts, layouts or specialist formats may not preview correctly. Use **Open Normally**
or **Download** when available and an approved suitable application. A preview conversion
can display a PDF filename while downloading the original retains its original format/name.

Viewing/Browsing badges describe recent activity, not exclusive locks. **Opened for
editing by** describes a recent Office launch and does not prove the person still has
Office open. General Administrator activity is excluded from those badges; it is still
subject to applicable auditing.

## Work with images and media

For an image, use **Rotate left/right** in 90-degree steps, then Fit/zoom as needed.
Rotation remains a viewing change until you choose **Save rotation**.

Saving requires modification permission and a supported JPEG, PNG, GIF, BMP or WebP.
It re-encodes the image, so JPEG quality can change. Animated, oversized and unsupported
images cannot be saved this way. Reopen if the source changed before your save.

HEIC/HEIF viewing uses a derived JPEG preview without replacing the original. Download
retains the HEIC/HEIF file. Do not assume that every image preview supports saving rotation.

For audio/video, use the browser's play/pause, seek and volume controls. If playback is
unsupported, download the original for an approved application.

## Edit plain-text documents

1. Open a supported text file, such as TXT, CSV, JSON, XML, LOG or Markdown.
2. Choose **Edit**, make your change and review it.
3. Choose **Save**, or **Cancel Changes** to discard the draft.
4. Reopen after saving if you need to verify the stored result.

Text files open read-only first. Editing is unavailable above the supported 5 MB limit.
Saving checks the source version; a newer change by another user is rejected rather than
overwritten. Reopen the current file and reconcile your intended change.

Use care with structured formats: editing text does not guarantee valid JSON/XML,
correct CSV structure or safe behaviour when another application opens the file.

## Work with Microsoft Office documents

For eligible supported documents, the viewer offers **Open in Office Online** and/or
**Open in Desktop Office**, according to your Settings and licence eligibility.

1. Open the document from FileStore2 and choose the required Office option.
2. Sign in with the Microsoft identity linked to your FileStore2 account.
3. In Desktop Office, use **Open Office app** on the launch page if needed.
4. Edit only when you have modification permission; otherwise use the viewing workflow.
5. Save in Office, return to FileStore2 and refresh/reopen the preview to check it.

Office Online opens separately; Office editing is not performed inside the modal PDF
preview. Each collaborator needs their own authorised FileStore2 account, eligible
Microsoft identity/licence and appropriate document access. A shared Microsoft identity
does not merge FileStore2 permissions.

If access or an owned sharing link changes, reopen from FileStore2. Legacy formats may
have different support; Excel for the web may convert XLS to XLSX. FileStore2 access
passwords prevent external Office launch for protected content. Normal permitted
preview/download remains an alternative when Office launch is unavailable.

## Upload files and folders

1. Open the destination folder and confirm that it is the right location.
2. Choose file/folder upload, or drop local files/folders inside the dashed upload area.
3. Review the selected items, filename notices and any extension questions.
4. Choose **Upload** and resolve applicable conflicts.
5. Wait for **Completed** and review per-item outcomes before refreshing or retrying.

Folder uploads preserve nested structure. Dropping outside the upload boundary does
not start an upload. The normal upload workflow supports files up to 512 MB; deployment
infrastructure and available permissions can still constrain a request. File-request
uploads have their own limits.

| Conflict choice | Meaning |
| --- | --- |
| Ignore duplicates | Preserve existing files and upload the remaining eligible items. |
| Keep Both | Retain separate copies with adjusted names for review. |
| Replace | Replace an eligible existing file when this choice is available. |
| Merge | Combine an uploaded folder with an existing folder, subject to the offered file-conflict choices. |
| Cancel | Stop proceeding; it does not undo items already saved. |

FileStore2 cleans unsupported names when required and reports the saved name. If a
conflict includes a cleaned/sanitised name, Replace is unavailable for the selection;
use Keep Both, Ignore duplicates or Cancel. Rename an empty/overlong cleaned name
before uploading.

For a missing extension, review a suggested type/name, supply the right extension,
explicitly continue without one, or cancel. The suggestion is not a malware check or
proof of correct content. Conflicts use the confirmed saved filename.

**Saving…** after transfer can mean storage is still completing the operation. If an
upload fails or the result is uncertain, refresh and check what exists before retrying.
Cancellation cannot undo a completed upload.

## Create folders and rename items

In an allowed destination, use the new-folder action and enter a meaningful name.
Use an item's rename action for a single file/folder. If a file rename omits its existing
extension, FileStore2 preserves it and shows the final name. Review that name before saving.

For **Bulk Rename…**, select up to 50 files, choose prefix/suffix, find/replace or
numbering options, and generate a preview. Review every proposed name and collision.
Changing options requires another preview. Apply only when the preview is correct.
If processing fails, remaining renames stop while completed changes remain; review
outcomes and refresh before continuing.

## Move and copy documents

1. Select the source items and choose **Move** or **Copy**.
2. In the destination browser, single-click a folder to select it or double-click to enter it.
3. Use breadcrumbs, Recent or Favourites to find the permitted destination.
4. Check the selected destination and conflict choices, then confirm.
5. Review all outcomes and refresh the relevant locations.

Move relocates content; Copy creates another item. Folder merge/replacement choices
can affect existing destination content: inspect them before confirming. Restrictions,
passwords and organisation mappings may prevent an operation.

You can also drag items onto a visible destination folder for a move, or use FileStore2's
internal Cut/Copy/Paste commands. `Cmd/Ctrl+C`, `Cmd/Ctrl+X` and `Cmd/Ctrl+V` use that
workflow; this is separate from uploading files from your device. Favourite destinations
use the same pinned-folder shortcuts as Documents/Locations.

A cancelled or failed multi-item operation can leave completed items at the destination.
Check both locations before retrying; do not assume rollback.

## View details, permissions and activity

Open the item's right-click/**…** menu:

- **Details** shows type, size, timestamps, recorded authors, description and location.
  Use **Edit Details** to change a permitted Description; it does not expose every
  underlying storage metadata field.
- **Permissions** shows Standard/Restricted status and direct/inherited restrictions.
  Administrator access to authorised-user lists is role-controlled.
- **Activity…** shows a bounded recent document-event subset for the item.
  **Folder activity…** covers the current folder's recorded actions.
- **Version History** shows eligible historical versions, with permitted download/restore.

Activity is not a complete security audit. Some earlier or batch actions may not be
recorded against an individual item. Ask an authorised administrator to investigate
security concerns using the [audit guide](SECURITY_AUDITING.md).

## Unlock protected files and folders

A small file key badge identifies direct or inherited password protection. Folder
icons use the lower shield/padlock standards in the current icon guide. It remains visible after unlocking, because the protection still exists.

1. Open the protected item or choose **Unlock…** where offered.
2. Enter its file/folder access password; this is distinct from your login password.
3. Successful unlocking opens the requested folder or views the requested file.
4. If a nested item has another password, unlock that protection too.

Everyone, including administrators, must unlock protected content. Unlocks last for the
current sign-in/session; sign-out, expiry, a new sign-in or a changed password invalidates
the applicable unlock state. Your organisation and Restricted Folder permissions still apply.

Contact an authorised administrator if the password is lost. Do not put it in shared
feedback. FileStore2 access protection does not encrypt ordinary downloaded copies.

## Manage file and folder passwords

This section applies to authorised administrators. Use **Password protection…** in a
file/folder's right-click/**…** menu. General Administrators manage accessible items
across organisations; Organisation Administrators act within their own permitted branch.
Additional document access does not provide administration rights.

Enter and confirm a password meeting the displayed policy. General Administrators
configure minimum length and complexity; the default minimum is 10 characters.
A folder password protects every descendant. Unlock existing protection before changing
or removing it. Only the Superuser administrator can reveal a forgotten access password,
and that recovery is audited.

Existing Office access links must be revoked before adding protection. An item with its
own password requires explicit protection removal before copying or deletion, avoiding
silent loss of protection on a newly identified copy/restored item. Follow the displayed
reason rather than attempting another route around a rejection.

## Convert documents to PDF

1. Choose **Convert to PDF…** for a supported file, or select eligible Global Search
   results for batch conversion.
2. Choose output quality. **Original quality** best preserves fine image detail;
   reduced settings can reduce size but do not guarantee a smaller file.
3. Choose the offered original-retention behaviour. Office documents and emails retain
   originals; **Replace images** recycles eligible image originals only after a verified save.
4. For MSG/EML, optionally select **Save MSG/EML attachments**.
5. Run conversion, review each result and refresh the list/results.

PDFs save in the source folder. Existing PDFs are not overwritten: choose **Keep Both**
for a numbered copy or Cancel. Conversion requires permission to modify that folder.
A batch can be stopped after the current file; completed conversions remain.

Attachment saving creates a new folder beside the email, includes inline images and
adjusts conflicting names without replacing existing files. Attached emails are saved
without recursively unpacking their attachments. Partial outcomes identify what was
confirmed; check before retrying. If attachment extraction fails, PDF-only conversion
may be available with the attachment option unchecked.

After conversion, search filters may still exclude the new PDF. For example, change a
JPG-only filter to a PDF filter when checking the result.

## Use PDF page tools

**PDF Tools…** supports merging selected PDFs and extracting/rotating pages from one
PDF. The PDF viewer also offers **Extract Pages…** and **Rotate Pages…**.

1. Select sources and choose the operation.
2. For merge, arrange documents in the intended order.
3. Enter ranges such as `1-3,5` when selecting pages. Extraction retains source page order;
   leaving pages blank for rotation applies rotation to every page.
4. Enter a new `.pdf` filename in the current folder and save.
5. Refresh and open the output to verify page order/orientation.

Originals remain and existing files are not overwritten. Supported page-tool limits are
20 input PDFs, 64 MB combined and 200 output pages. Password-protected, signed and
interactive-form PDFs are unsupported by this workflow. These limits differ from the
optional content editor below.

## Edit existing PDF text and images

The deployment must have a configured worker, an enabled System Admin master switch
and a General Administrator grant for your account. You cannot opt yourself in.

1. Open a supported PDF and choose **Edit PDF content…**.
2. Select the page and an existing text/image object.
3. Use Fit page, Fit width, zoom and preview scrolling to reach the required area.
4. Change the selected text, or choose an opaque PNG/JPEG replacement image up to 2 MiB.
5. Review the preview, then choose **Save changes to PDF**.
6. Close/reopen and verify the result. For important work, download and independently
   inspect the saved copy as well.

Text does not reflow surrounding paragraphs. **Fit text to original width** can compress
longer text; shorter wording may give a better result. Unsupported fonts, rotated/cropped
pages, forms, certification, encryption and other structures can make a document read-only
or prevent a change. Image transparency is rejected rather than silently flattened.

This save modifies the PDF in FileStore2. Source-version checks prevent silently saving
over a newer document. After conflict or uncertain save, reopen and inspect before
repeating the change. See [PDF editing security and limits](PDF_EDITING_AND_PREVIEW_SECURITY.md).

## Encrypt a PDF

PDF encryption is separate from a FileStore2 file/folder access password.
Use **Password Protect PDF**, enter/confirm the encryption password and choose a
protected copy or replacement of the original where permitted. A protected copy retains
the original; replacement modifies the stored document.

To remove encryption, choose **Remove PDF Password**, provide the current PDF password
and choose the offered copy/replacement option. An incorrect password leaves the PDF
unchanged. General Administrators can use Protected PDF History to recover eligible
passwords previously applied/stored by FileStore2; revelation is audited. FileStore2
cannot recover an external PDF password it never stored.

## Create and extract archives

To create a ZIP, select permitted files/folders, choose **Create ZIP**, enter the archive
name and confirm. Folders are included recursively with their structure. Leave password
fields blank for an ordinary archive or enter/confirm a password for supported AES-256
encryption. Follow organisational rules before distributing the downloaded archive.

For an existing archive, use **Inspect archive** to examine the supported listing and
verification information without creating destination items. Listing headers does not
prove that every entry is intact. Encrypted headers may need a password to list.

Choose **Unzip here** or **Extract archive here**, enter any required password again,
and review the result in the current folder. Existing items are not replaced or merged;
the source archive remains. Split archives must be combined first. Supported formats
include ZIP, RAR, 7z, TAR and supported compressed TAR/GZ/BZ2 variants.

Unsafe paths, links, unsupported structures and limits can prevent extraction. A storage
failure can leave already completed items; check counts and refresh before retrying.
Extraction passwords are not stored. General Administrators can recover eligible passwords
for FileStore2-created encrypted archives through Archive History, with audited revelation.

## Use View Queue

View Queue is a review-assignment list, not a permission grant or file copy.

If you receive an assignment, open **View queue** in Documents and open the pending item.
A successfully loaded preview marks it Viewed. For a download-only format, confirm when
you have opened it. Check that confirmation accurately reflects your action.

Authorised senders can assign eligible documents, including folder contents, to one or
more recipients. Both sender and recipient need appropriate document access. Optional
editable email summaries notify recipients; they are not document attachments and do
not establish delivery, reading or new access.

A previously viewed document can be resent for review, returning the assignment to
Pending. If a queue item becomes inaccessible, ask the sender/administrator to review
the access; its presence in the queue does not bypass protection.

## Request files from someone else

Where available, use **Request files…** in a folder you can modify:

1. Enter the invited email address and an optional message.
2. Choose **Create and email invitation**. Retain the complete link if sharing it manually.
3. The recipient verifies an email code before uploading to the fixed destination.
4. Review the collected files and revoke the link from the request page when appropriate.

The recipient cannot browse or download through this upload-only invitation. Existing
files cannot be replaced. Invitation lifetime, total file count and upload allowance
are administrator-controlled; check the actual limits shown on the page/email. The
verification code has a separate shorter lifetime.

Your account must remain enabled with destination access. An upload already underway
may finish after revocation; an unconfirmed upload can still count towards limits.
Treat invitation links/codes as private and inspect received documents using approved tools.

## Download, restore and delete

### Download a copy

Use **Download** for the original file. In Documents, selecting at least two files and
choosing Download starts separate downloads; selected folders are skipped. The browser
may require permission for multiple downloads and handles local filename conflicts.
Use Create ZIP when you need supported recursive folder packaging.

Downloaded copies leave FileStore2's access controls. Signing out, removing a grant or
changing a folder password does not recall those copies.

### Restore an earlier version

Open **Version History**, review dates/authors and download a historical version if
needed before restoring it. A permitted restore makes that content current while
preserving version history. It is a modification and should be coordinated with anyone
currently editing the document.

### Delete carefully

Review the selected items and destination/context before confirming deletion. Folder
preparation scans contents and checks access; blue progress indicates preparation and
red indicates deletion. You can cancel preparation before confirming. During deletion,
cancellation stops further work where possible; requests already sent can finish.

Normal deletion records recovery information separately, so a full deletion progress
bar does not necessarily mean recovery bookkeeping is finished. Read the final outcome.
Password-protected items may require explicit protection removal before deletion.

### Recover through Recycle Bin

Open **Recycle Bin** and locate an eligible deleted item. Standard users see their own
deleted items within their organisation; Organisation Administrators have permitted branch
scope and General Administrators have broader administrative review.

Restore returns recoverable content to its original location. Folders restore eligible
nested contents, including recorded restriction information. Name conflicts are reported
rather than overwritten. Interrupted restoration can retain progress for resumption.

Recovery depends on retained provider content and captured metadata. Older records may
be Not restorable; partial deletion may have only partial recovery information. Contact
an administrator if the expected item is absent. Permanent deletion is a distinct,
authorised irreversible operation; never use a live document to test it.

## Report problems and request features

Use **Report a Problem** or **Request a Feature** and give a clear description of the
observed behaviour and expected result. Include the relevant time/version when useful,
using non-sensitive examples. Explain whether the issue affects one file or many and
whether it happens in List, Thumbnails or both.

All enabled signed-in users can view reports across organisations, including descriptions
and official administrator responses. General Administrators control status/official
responses; submitter follow-up controls differ from those on someone else's report.

Do not submit confidential documents, passwords, personal records or raw security logs
to that shared audience. Use your organisation's private support route for sensitive
matters. Public documentation issues are also unsuitable for private evidence.

## Resolve common problems

| Symptom | What to do |
| --- | --- |
| A document/location disappeared | Check the selected Location, filters and paging. Ask an administrator to review grants or restrictions; shortcuts are not access grants. |
| Search misses an expected file | Check scope/type/name spelling. Allow indexed changes time to appear, or use the supported thorough folder scan. |
| A key badge remains after unlocking | Expected: the badge identifies protection, not just the current session's lock state. |
| Unlocking still does not open a nested item | Another inherited/direct password or normal document restriction may apply. Follow the next prompt. |
| Thumbnails are missing or outdated | Open the document itself, refresh after a confirmed save, and ask a General Administrator about cache clearing if needed. |
| A preview differs from the original | Preview conversion/fonts/layout can differ. Download/open the original in an approved application before judging the source damaged. |
| Office actions are missing | Check Office apps Settings, Microsoft validation/licence eligibility, file type and access/password restrictions. |
| A save reports conflict | Reopen the current version and reconcile the change. Do not repeatedly submit an old draft. |
| An operation failed, timed out or was cancelled | Inspect the final outcome and refresh source/destination before retrying; completed changes may remain. |
| The application shows maintenance/bulk pause | Read the administrator notice. Avoid starting duplicate work; a pause does not necessarily end interactive document access. |
| The application feels slow | Use paging instead of All, note the time/action and compare the same folder in List/Thumbnails. Report whether opening, searching or saving is affected. |
| An account is locked or MFA unavailable | Follow the displayed retry time or approved recovery procedure; contact an administrator rather than repeatedly guessing. |

For deeper context, read [document access and protection](DOCUMENT_ACCESS_AND_PROTECTION.md),
[account security](AUTHENTICATION_AND_ACCOUNT_SECURITY.md) and
[security auditing](SECURITY_AUDITING.md).
