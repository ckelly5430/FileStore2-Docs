# Administrator security and operating guide

[Documentation home](../README.md) · [Security overview](SECURITY_OVERVIEW.md) ·
[Audit guide](SECURITY_AUDITING.md)

FileStore2 provides controls that an organisation must configure, review and operate.
This guide describes responsibilities and practical checks; it is not a script to run
against a live deployment or evidence that a particular environment is commissioned.

## Candidate No Delete administration

Manage No Delete only within the role and current access scope described in the
[item protection guide](ITEM_ICONS_AND_PROTECTION.md). It is not inherited to children,
not an encryption feature and not a substitute for provider permissions. There is no
silent administrator bypass; removal is explicit and audited. Retain normal editing
and same-identity saves. Review any concurrent-change message before submitting again.

## Current release checkpoint — 23 December 2026

The deployed baseline is **1.7.156**. The owner confirmed login/MFA, ordinary
access, 80 px/toolbar controls, folder Lock, No Delete badges and blocked mutations.
The enabled mutation controls and misleading move completion require **1.7.157**,
a candidate that disables protected/mixed-selection Delete, Move and Cut and rejects
redirected or unconfirmed mutation results. Copy/Rename and server checks remain intact.
No new migration is required. Candidate deployment/browser acceptance remain pending.
See [item icons and protection](ITEM_ICONS_AND_PROTECTION.md). No broad performance
or recovery acceptance is implied.


## Shared responsibilities

| Area | Application controls | Deployment/organisation responsibilities |
| --- | --- | --- |
| Identity | Account workflows, password/MFA/session policy and administrative scope. | Approve identities, protect administrator devices/mailboxes and review exceptions. |
| Document access | Organisation/folder grants, Restricted Folders, password checks and operation guards. | Maintain correct membership/ownership and review independent provider access. |
| Transport and hosting | Support for HTTPS/proxy-aware operation and configured runtime. | Commission certificates, trusted proxy/client context, network access and supported hosts. |
| Protected data | Hashes, purpose-bound protected credentials/password recovery and encrypted derived previews. | Protect service identities, databases, key rings, backups and recovery material. |
| Audit | Structured application records, review views, retention settings and explicit cleanup. | Restrict review/write access, investigate failures, preserve evidence and manage independent retention. |
| Continuity | Controlled deployment/restart safeguards and operation status. | Prove backup restore, monitoring, recovery, single-active operation and agreed objectives. |

A control being available does not prove it is enabled, correctly configured or tested
in the current environment.

## Commissioning and configuration review

Before users rely on a deployment, verify:

1. The expected supported application/runtime and the normal approved startup mechanism.
2. HTTPS through the actual user route, not just a local backend response.
3. Trusted proxy/client-address handling and intended network exposure.
4. Production-owned database, provider credentials, certificates and persistent protected keys.
5. Initial administrator credential change and appropriate MFA/trusted-state policy.
6. Organisation roots, explicit grants, Restricted Folder membership and direct-request denial.
7. Configured email delivery and permitted recovery/contact workflows.
8. Representative upload, preview, download, change, delete and restore behaviour.
9. Audit availability, diagnostic/error handling, retention and operational review ownership.
10. Backup restoration and recovery procedures for the actual data/key/service-identity state.

Development and Production secrets, keys and data are separate security boundaries.
Do not make a deployment work by copying another environment's credentials/key ring or
broadening provider/network permissions without an agreed purpose and verification.

## Account lifecycle and access reviews

### Joiners and role changes

Confirm the person's identity and required organisation/branch. Grant only the needed
organisation/folder access, review Restricted Folders independently, and avoid copying
another person's credentials, sessions, authenticator state or exceptional recovery rights.

Invitation completion, account enablement, MFA requirements and current document grants
are separate states. Account templates help administration but are not a reason to assume
every security permission should be duplicated.

### Leavers and suspected compromise

Use the authorised account disable/recovery process promptly. Review active/session and
trusted-device state, explicit grants, group/organisation placement, external Office grants
and independent Microsoft/provider access. A FileStore2 change is not proof that every
external link, downloaded copy or in-flight request has been revoked or undone.

Preserve relevant audit evidence privately. Investigate the actor/target and action sequence
before making broad changes. Do not test recovery by disabling the only usable recovery
administrator or deleting real documents without an agreed test plan.

### Periodic review

Review administrative and Superuser assignments, MFA exemptions/enforcement, trusted
locations/devices, additional roots/folder grants, Restricted Folder memberships and
PDF-editing grants. Review who can access the full Security Audit and its backing stores.
Record the scope/date of the review rather than assuming a dashboard is a complete
provider permission or session inventory.

## Password and recovery policy

Account sign-in policy and file/folder access-password policy serve different purposes.
Set each deliberately. Existing hashes/passwords do not automatically change when a policy
changes. Test required reset/invitation and unlock workflows using permitted test content.

Superuser password recovery is exceptional, explicit and audited. Recovered plaintext
must be handled through a private approved channel; it must not become a ticket comment,
public issue, screenshot or routine email. Recovery reveals a value but does not grant
an unlock or unrelated content permission.

Protect database backups and the associated protected key material together. A database
restore alone is not proof that recoverable passwords, Microsoft renewal credentials or
SMTP credentials can be decrypted in the restored service context.

## Email and Microsoft integration

General Administrators can manage SMTP/Graph selection, sender and SMTP connection/security
settings through System Admin. Stored SMTP credentials are protected and not redisplayed;
a blank password entry retains the saved credential. A configuration save is not a
successful test email, and provider handoff is not inbox or read confirmation.

Review transport-security choices, certificate checking, permitted senders and current
Microsoft consent separately. SMTP does not require Graph Mail.Send merely for mail delivery;
choosing Graph in the UI does not grant tenant permission. Application document credentials,
certificates and independent monitoring email configuration have separate lifecycles.

Review actual Graph and SharePoint REST permissions for the operations used. A site-specific
grant for one API path does not mean every other application's permission is site-limited.
Do not leave broad temporary troubleshooting permissions without a documented purpose.

## PDF worker and preview cache

Only enable existing-PDF editing after supported runtime/architecture, private code access,
service-account/noninteractive execution, worker isolation and representative save/reopen
checks pass. Retain required third-party notices. Keep the master and individual grants
separate from runtime configuration and do not infer wider rollout from one successful test.

After a deployment, review its sandbox permission verification and failure evidence.
Do not broaden filesystem or network access to bypass a failed worker check. Consider
normal and abandoned temporary-file cleanup in the operational procedure.

Persistent thumbnails require the intended service identity, private storage and protected
keys. They have bounded capacity and no time-based expiry. Clearing previews is an audited
operation that removes derived data, not documents or ordinary access rules. Treat cache
retention separately from audit, document and backup retention.

## Audit review and diagnostics

Use a regular review process with named responsibilities, a time window and escalation
criteria. Review failed and informational records as well as successes. Correlate the
application audit with appropriate independent sources before reaching conclusions.

Keep optional debug diagnostics to a defined observation window. Record enough context
to reproduce a permitted case, then turn debugging off. Do not publish raw operational
logs. A basic connectivity result or one timing summary is not whole-system availability
or a capacity assessment.

Before audit cleanup, check the preview, required preservation and current cutoffs.
Retention configuration only defines manual cleanup eligibility. A successful cleanup
removes history and must not be used simply to make warnings disappear.

## Changes, maintenance and rollback

Controlled releases separate build/tests, package integrity, target migration comparison,
operator deployment and feature-specific browser/provider acceptance. Use matching
migration artifacts only for genuinely pending changes. Preserve production-owned secrets,
startup controls and keys during promotion.

Application restart, bulk pause, maintenance mode and device restart have different effects.
Active-browser warnings are useful but are not guaranteed delivery to disconnected or
suspended users. Interrupted jobs do not automatically become safe to resume.

Review policy/data compatibility before rollback. An older application that cannot enforce
new file/folder passwords or other metadata may be unsafe to expose to users. A rollback
backup is not a substitute for testing full current-data/key recovery.

## Backup, monitoring and recovery

Define the required data-loss/recovery objectives and prove them using the deployed
application, actual service identities, provider access and current protected records.
Include database, application configuration, required certificates and key material under
appropriate private access and approved transfer/storage protection.

Test unattended scheduling, freshness/retention, interruption recovery, alert delivery,
restore/decryption, application/provider/browser behaviour and the return to normal backup
protection. Multi-host recovery also needs deliberate single-active control and failback.
A manual copy, startup, old decryption sample or test alert is not the complete exercise.

These public documents do not claim a commissioned recovery target or automatically active
watchdog/SIEM service. Keep detailed recovery evidence and sensitive procedures private.

## Related reading

- [Security auditing and investigation](SECURITY_AUDITING.md)
- [Authentication and account security](AUTHENTICATION_AND_ACCOUNT_SECURITY.md)
- [Document access and protection](DOCUMENT_ACCESS_AND_PROTECTION.md)
- [PDF editing and previews](PDF_EDITING_AND_PREVIEW_SECURITY.md)
