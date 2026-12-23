# Item icons and document protection

[Documentation home](../README.md) · [User guide](USER_GUIDE.md) · [Security overview](SECURITY_OVERVIEW.md)

Folder colours and lower badges below are delivered in 1.7.155. No Delete, its
upper-right badge, the 80 px minimum, toolbar move and folder Lock shipped in 1.7.156.
Candidate 1.7.157 disables Delete/Move/Cut for protected or mixed selections, prevents
protected drag/drop, and fixes false move completion. Server enforcement is unchanged.

## Icon standards

| Item state | Colour | Badge |
| --- | --- | --- |
| Ordinary folder | Yellow | None |
| Restricted Folder | Red | Green shield/white tick, lower-left |
| Password-locked folder | Red | Closed gold padlock, lower-right |
| Password-unlocked folder | Red | Clearly open green padlock, lower-right |
| Unprotected organisation root | Orange | None |
| Restricted/password-protected root | Left orange/right red | Applicable shield and padlock |
| No Delete file/folder (candidate) | Existing icon colour | Red circle/white bar, upper-right |

The badges coexist. No Delete alone does not change a folder's colour. File password
key badges remain separate; they indicate protection even after unlocking. A No Delete
badge remains visible on a loaded thumbnail. Icons never replace server access checks.

## Passwords and folder Lock

Folder passwords protect their contents. Applicable passwords must be unlocked by
everyone, including administrators. File/folder opens use an in-page prompt where
supported; cancellation or an incorrect password leaves the folder and other thumbnails
in place. Successful file opening continues to the requested file.

From 1.7.156, an unlocked password-protected folder offers **Lock** in its item menu.
It ends this sign-in's applicable unlocks without changing passwords or other sign-ins.
For an own folder password, unrelated thumbnails remain visible. An inherited password
belongs to an ancestor: relocking it also covers the other content using that password,
so the affected listing clears previews and reloads through normal access checks.

## No Delete — delivered in 1.7.156

Use an item's **…** or right-click menu and choose **No Delete protection…**.
General Administrators may manage accessible items across organisations; Organisation
Administrators may manage accessible items within their own organisation branch.
Additional document access alone does not grant management rights. Existing root-folder
administration limits, restrictions, passwords and anti-forgery checks still apply.

No Delete applies only to the selected file or folder. It blocks deleting or moving
that item, including by administrators. An authorised administrator must explicitly
remove it first. Protecting a folder does not protect every child: separately unprotected
children may still be edited, renamed, moved or deleted. Deleting or moving an ancestor
is blocked when it would also remove or move a protected item.

Normal editing, saving over the same file, renaming and copying a protected source
remain allowed. Replacing a protected destination by deleting/recreating it is blocked.
Changes and denials are audited; concurrent changes require reviewing the current
setting before saving again. No Delete is a FileStore2 policy, not a change to direct
provider access, downloaded files, or actions outside FileStore2.

## Thumbnail controls

From 1.7.156, **Thumbnails** and **Thumbnail size** are beside Recent / Pinned / Folder
activity, outside the upload drop-zone. The range is 80–400 px in 16 px steps, with
192 px default and browser-remembered preferences. Completed images remain visible
through tab switches while fresh checks run; a denial still removes protected content.
Server-managed preparation and the encrypted/version-bound cache do not grant access.
This is not a fixed provider-latency or throughput guarantee.

## Understanding deletion audit paths

A deletion request has both a selected item and a parent-container access check.
A denied parent path does not prove that the whole parent folder was selected for
deletion. The 1.7.156 correction keeps parent access checks separate from the selected
item/subtree's destructive checks. Password-protected targets remain subject to the
existing remove-protection-before-delete rule. No Delete is an additional, separate policy.
