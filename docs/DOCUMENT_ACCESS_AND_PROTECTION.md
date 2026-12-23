# Document access and protection

[Documentation home](../README.md) · [Security overview](SECURITY_OVERVIEW.md)

FileStore2 applies document access controls on the server. A link, button, browser
preference, saved search or cached image does not create authority to use content.

## Current release checkpoint — 23 December 2026

The deployed baseline is **1.7.156**. The owner confirmed login/MFA, ordinary
access, 80 px/toolbar controls, folder Lock, No Delete badges and blocked mutations.
The enabled mutation controls and misleading move completion require **1.7.157**,
a candidate that disables protected/mixed-selection Delete, Move and Cut and rejects
redirected or unconfirmed mutation results. Copy/Rename and server checks remain intact.
No new migration is required. Candidate deployment/browser acceptance remain pending.
See [item icons and protection](ITEM_ICONS_AND_PROTECTION.md). No broad performance
or recovery acceptance is implied.


## Roles and document scope

| Identity or role | Typical responsibility | Important boundary |
| --- | --- | --- |
| Organisation User | Work with authorised documents and personal navigation/settings. | No application-wide administration; restrictions and passwords still apply. |
| Organisation Administrator | Manage permitted users/organisations and applicable folders within an assigned branch. | Additional document access outside that branch does not become administrative authority. |
| General Administrator | Manage application-wide accounts, policy and administration. | Ordinary status does not automatically grant Restricted Folder content access or password unlocks. |
| Protected Superuser | Explicit protected recovery and permitted exceptional administration. | Recovery is a distinct governed action; everyone still unlocks file/folder passwords. |

The precise operation also matters: authority to see a document, edit its metadata,
restore a version, change security or perform permanent deletion is not one universal
permission.

## Primary, additional and folder-level access

A user's primary organisation establishes their normal context. Explicit additional
organisation grants can make other configured organisation document roots available.
Separate folder grants can make a selected subtree available without granting access
to a common ancestor or the whole organisation.

These grants do not replace Restricted Folder membership. Their saved root/ownership
context and current provider ancestry matter when resolving navigation and direct
requests. Aliases shown in Locations change presentation, not the granted scope.

Searches, saved results and remembered destinations must remain inside currently
permitted roots. An item remembered from an earlier visit can become unavailable when
account status, a grant, an ancestor or the document itself changes.

## Restricted Folders

Restricted Folders add an explicit authorised-user boundary. Restrictions are inherited
by descendant content, including when the user follows a direct link instead of browsing
through the parent folder.

The controls apply to discovery and relevant operations such as preview, download,
upload, move/copy, version access and destination selection. A General Administrator
may manage security without automatically receiving ordinary content access.

Administrative inventory reports describe recorded restrictions and memberships. They
do not grant content access or establish a complete independent Microsoft permissions
audit. Protected Superuser recovery is separately governed, not a general exemption
for all administrators.

## File and folder access passwords

A password can protect one file or a folder and its descendants. It adds a requirement
on top of ordinary permissions and Restricted Folders. The user must pass every layer;
knowing the password does not grant access to an otherwise forbidden organisation.

General Administrators manage accessible items under the applicable guards. Organisation
Administrators manage permitted items in their organisation branch. The Documents menu
and right-click actions expose the available management/unlock workflows.

### Inheritance and unlocking

- A folder password applies to all files/subfolders beneath it.
- A descendant may have an additional password; nested requirements are separate.
- Every user, including administrators and the Superuser, must unlock protected content.
- Setting a password does not automatically unlock the item.
- Unlocks are tied to the account, current sign-in/session and password-policy version.
- Sign-out, expiry, a new sign-in or a changed password invalidates applicable unlocks.
- A successful unlock opens the requested item once remaining requirements are satisfied.

A file key badge identifies direct or inherited password protection. Folder protection
uses the shield/padlock icon standards in the current icon guide. The protected item can remain discoverable so a user can unlock it;
that is different from disclosing the locked folder's descendants or contents.

### Verification, recovery and changes

Verification uses a salted password hash. A separate protected recovery value supports
the permitted Superuser General Administrator recovery action. Recovery is an explicit,
audited, anti-forgery-protected operation; revealing a password does not unlock content.
Plaintext is not intended for URLs, retained page messages or audit details.

New/changed access passwords use administrator-configured length/complexity rules,
separate from account sign-in policy. Existing passwords are not rewritten when policy
changes. Current/inherited protection must be unlocked before changing or removing it.
Failed guesses are throttled and their outcomes can be audited.

### Transfers, deletion and external editing

Operations must not silently remove a protection boundary. Directly protected items
have additional copy/delete restrictions, and protected content cannot simply be moved
to a different owning organisation to escape its rule. A queued job without the needed
interactive unlock session cannot use the background worker as a bypass.

External Office launch links do not share FileStore2's session lifetime. New launches
for password-protected content are refused, and tracked links must be dealt with before
protection is applied. Unverifiable provider/link state must not be treated as a safe
permission change.

## Three different password concepts

| Control | What it protects | What it does not do |
| --- | --- | --- |
| Account sign-in password | Authentication to the FileStore2 account. | It does not automatically grant document rights; its hash cannot reveal the password. |
| File/folder access password | Access through FileStore2 for an item/subtree during an unlocked session. | It does not encrypt an ordinary downloaded copy or remove other access checks. |
| Supported PDF/ZIP encryption | A file protected using the relevant encryption workflow. | It does not establish a FileStore2 session or grant access to unrelated content. |

Application-managed recoverable passwords need the appropriate protected keys for
recovery. A password created outside the application is not recoverable merely because
the file was uploaded into FileStore2.

## Source versions and safe modification

Supported modification workflows check relevant source state and use appropriate
conflict handling. A source that changed after a preview or preparation can require
refreshing/reconfirming instead of overwriting newer content.

Some operations can have an uncertain provider outcome. Do not treat a network error
as proof that nothing changed, or automatically retry a potentially completed write.
Check current content, version history and audit context first.

## Deletion and restoration

Recoverable deletion and explicit permanent deletion are different decisions. Recovery
requires retained provider content and adequate captured metadata. Name conflicts,
changed access and partial folder outcomes can prevent automatic restoration.

Protection must be reviewed before rolling back to an older application build that
cannot enforce current policies. Restoring a database or document without its related
security metadata and protected keys can produce an incomplete recovery.

## Scope of the application boundary

FileStore2 access checks govern requests through FileStore2. Independently granted
SharePoint/Microsoft 365 permissions, external links and previously downloaded files
have separate security lifecycles. Administrators must review those paths alongside
application grants rather than assume one automatically changes the other.

See [auditing](SECURITY_AUDITING.md) for reviewing grants, denial, unlock, modification
and recovery events, and [administrator guidance](ADMINISTRATOR_SECURITY_GUIDE.md)
for access reviews and offboarding.
