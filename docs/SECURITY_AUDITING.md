# Security auditing, investigation and retention

[Documentation home](../README.md) · [Security overview](SECURITY_OVERVIEW.md) ·
[Administrator guide](ADMINISTRATOR_SECURITY_GUIDE.md)

FileStore2 records structured application events so authorised administrators can review
access, account activity, document operations and sensitive changes. The audit is useful
for accountability, support and investigation because it combines an event/outcome with
identity, target, request and runtime context where available.

This guide describes the delivered audit model and user interface through 1.7.155.
It does not publish private audit data, deployment details or live incident evidence.

## Provider throttling and candidate protection events

Provider counters and the General Administrator-only request breakdown identify requests
that received HTTP 429, their attributed account/action and recovery outcome. They do
not prove who caused a shared provider limit. Other-application telemetry is delayed,
can stop at an ingestion cap, and may use cached verified application-name fallbacks.
Normal users do not receive the detailed account/action/correlation breakdown. These
panels do not require debug logging. Retry success is not proof the whole user action completed.

Candidate 1.7.156 adds audited folder relocking and No Delete setting/removal/denials.
A denial may refer to a parent guard, rather than the user's selected deletion target.
Correlate request/operation context before attributing intent or scope.

## Current release checkpoint — 23 December 2026

The deployed baseline is **1.7.156**. The owner confirmed login/MFA, ordinary
access, 80 px/toolbar controls, folder Lock, No Delete badges and blocked mutations.
The enabled mutation controls and misleading move completion require **1.7.157**,
a candidate that disables protected/mixed-selection Delete, Move and Cut and rejects
redirected or unconfirmed mutation results. Copy/Rename and server checks remain intact.
No new migration is required. Candidate deployment/browser acceptance remain pending.
See [item icons and protection](ITEM_ICONS_AND_PROTECTION.md). No broad performance
or recovery acceptance is implied.


## Who can review the full audit

The full Security Audit interface is restricted to General Administrators. Having
organisation administration rights or ordinary document access does not grant access
to the application-wide security history. Other role-scoped activity views are distinct
from this cross-organisation audit.

An accessible item's Activity view is a different facility: it returns a bounded
recent subset of exact-target Document events, with current item access checks. It does
not grant access to the full audit, raw security payloads or network/client context.

Audit pages are no-store responses, but that does not prevent an authorised viewer from
copying information. Protect access to the administrator account, browser, device,
database and any approved evidence copy.

## Event views

| View | What it helps review | Interpretation |
| --- | --- | --- |
| All Security Events | Standard recorded activity across categories. | Start here when the event family is uncertain. Debug records are separate. |
| Login History | Recorded successful and failed login events. | A submitted identifier is not necessarily an authenticated actor. |
| Password Reset History | Password-reset request/completion/failure events. | Request, delivery, validation and successful password change are different stages. |
| MFA & Authentication | Relevant authenticator, recovery, trusted-state and account-authentication events. | An MFA/trust decision must be read with the account policy and event result. |
| Document Audit | Document-category operations and related outcomes. | Preview, thumbnail, download and modification are different events. |
| Restore History | Recorded file/folder restore successes and failures. | A failed or partial restore does not prove every nested item is absent or restored. |
| Document Security | Access denials and security-policy activity. | A denial may be expected enforcement, not evidence of a successful breach. |
| User Administration | Relevant account-management and invitation activity. | Separate the administrator acting from the user account being changed. |
| Email Delivery | Recorded email/notification outcomes. | Provider acceptance does not prove inbox receipt, reading or action. |

Event families and available fields depend on the operation and deployed version. This
is not an exhaustive promise that every request produces every category of event.

## What a detailed record can contain

| Field | What it means | Important qualification |
| --- | --- | --- |
| Event reference | Identifies the recorded audit entry. | Useful for an internal case; do not post private event details publicly. |
| Occurred time | Application-recorded event time, stored in UTC. | Check the UI's presentation/timezone and clock synchronisation before correlating systems. |
| Event and category | The operation/event name and its functional grouping. | A similarly named event is not necessarily the same processing stage. |
| Level | Information, Warning, Error or the level supplied by the event. | Severity is separate from the result classification. |
| Result | Success, Failed or Information where no success/failure is assigned. | Information is not an unrecorded success, and Warning is not automatically a failed intrusion. |
| Actor | The acting account ID/name when known or explicitly supplied. | May be absent for anonymous, background or historical activity; it is not always the target account. |
| Organisation | Context associated with the recorded actor. | It is not automatically the document owner's organisation or every organisation affected. |
| Target | Applicable type, identifier, name and recorded document/folder context. | Names/paths can be unavailable or historical; use identifiers and operation details together. |
| Client context | IP address and browser/user-agent information where captured. | Proxies, shared networks and client-supplied browser text limit attribution. |
| Request context | Method, path and request reference where captured. | It may be absent for background work. The captured request path is not a full request payload. |
| Application/runtime | Version/build, environment and host/runtime context where recorded. | Useful for correlating a release or host; treat the details as private operational information. |
| Event details | Operation-specific structured fields, such as reasons, counts or changed settings. | Coverage differs by event/version; details are not a copy of the complete document or database state. |

Some records retain names captured when the event occurred; displays can also resolve
missing linked identities from available account information. Do not treat a displayed
name alone as a complete immutable history of that person's account identity.

## Actor, target and effective identity

### Acting administrator versus changed account

For an account-management event, the actor is the administrator performing the action.
The target is the account affected. Searching for the target's username is not the same
as proving that person initiated the change. Use target identifiers and the details view.

### Known account before authentication completes

An authentication workflow can know which account was targeted before a full sign-in
has completed. That context does not prove that the request was made by the legitimate
account owner. Check event type, result and the completed sign-in/MFA/session sequence.

### Delegated read-only browsing

Permitted Superuser delegated browsing retains the real acting identity and the viewed
identity in its delegation context. Review both rather than assuming the viewed account
personally performed every request. Delegated route restrictions and blocked attempts
have their own evidence; ordinary and delegated activity are not interchangeable.

### Background activity

Background jobs can retain their initiating identity/request snapshot when the workflow
provides it. They may have no current browser request, client IP or request path. Older
or differently initiated events can show Unknown or Not recorded.

Missing identity/request fields alone do not prove an anonymous attacker, broken access
control or absent activity. Conversely, do not invent a person or IP to fill the gap.
Identify the operation, target, timing pattern and available job/provider context.

## Filters and navigation

The main audit list supports combinations of:

- user;
- From and To dates;
- event;
- result;
- organisation;
- target name;
- page size and paging.

The date controls use the deployment's local-day boundaries converted to UTC; the To
date includes that day. Record the relevant timezone when correlating other systems.

The interface offers standard category views and an event Details action. Filters are
applied before counts/paging. A filtered list is not the whole event history. The user
filter can match recorded actor/related identity information, including relevant
historical/delegated cases; do not treat a substring match as an exact account ledger.

Use a focused time window and target/event filters before requesting a very large list.
Keep the selected filters when interpreting a count or sharing an internal case reference.
The Details view's return link preserves an appropriate local audit context.

## A practical investigation workflow

1. **Record the reported symptom.** Note what was expected, what was observed, approximate
   time/timezone and the permitted document/account context. Do not request a password.
2. **Start with a bounded period.** Use All Security Events if the event family is unclear;
   widen the period only when evidence justifies it.
3. **Separate actors from targets.** Confirm the stable account/item identifiers where
   available rather than relying solely on a displayed name.
4. **Open Details.** Read the result, reason, source/destination context, request reference
   and application version together.
5. **Review the sequence.** A request, throttling decision, failed attempt and later success
   may all be legitimate parts of one workflow. A retry can create several events.
6. **Correlate privately.** Use applicable document version history, provider audit,
   reverse-proxy/host logs, email-provider evidence and approved backup/change records.
7. **Check current policy separately.** Today's role, restriction, password or location may
   differ from the recorded state. Do not rewrite history based on current settings.
8. **Preserve relevant evidence before cleanup.** Use your approved private case/evidence
   process and document who collected it, when and which filters/timezone were used.
9. **Take a proportionate action.** Correct a confirmed grant/policy issue or use the agreed
   account/recovery process. Do not weaken document checks just to stop denial events.
10. **Verify and document the result.** Confirm subsequent behaviour and retain the original
    records. A quiet filtered screen is not proof that the underlying issue is resolved.

These are review steps, not a claim that the product supplies a forensic export system
or that one event alone establishes a security incident.

## Reading common event patterns

### Repeated failed login or password-reset activity

Check the event's reason, actor/target distinction, client context, times and any
throttling/suppression information. An unverified submitted address can be a typo or
malicious input; it is not necessarily an existing account. A reset request or email
handoff is not proof a password changed. Review completion events separately.

### DocumentAccessDenied

This records a denied application operation. Look for the policy reason, target and
request context. Organisation scope, Restricted Folders, password locks, changed account
state and unavailable metadata can lead to denial.

A regular schedule with no current HTTP/client fields may be background work encountering
policy. Do not assume the deny means content was read, or disable a legitimate restriction
to remove the warning. Confirm the responsible workflow and preserve enforcement.

### Password unlock, change or recovery

Distinguish an unsuccessful guess, throttling, successful unlock, policy change and
privileged recovery. Revealing a file/folder password does not itself unlock content.
The protected password value should not appear in the structured event. An access lock
also does not govern a previously downloaded ordinary file.

### Document rename, upload, move or delete

Compare the target and recorded original/final names or source/destination details where
available. Sanitisation and Keep Both can explain a final name different from the request.
A cancelled/partial job can still have completed changes. Check per-operation outcomes
and provider/version/recovery evidence before retrying or asserting that nothing changed.

### Preview, thumbnail or download activity

A preview or thumbnail request is different from a confirmed modification. Some preview
work occurs automatically when a page renders. A successful application response does
not prove that a human read every page, received all bytes or retained the file safely.
Cached preview hits still require access checks; they are not evidence of new permission.

### Email delivery

Read the notification purpose and recorded stage. Submission to SMTP/Graph, a delivery
failure, suppression and a user's later action are different observations. The email
provider and recipient mailbox may need separate examination. Do not repeatedly resend
security messages simply because the audit is not a read receipt.

### Application startup or restart

Startup records can include version/process context and a known launch source or previous
stop reason. Unknown means the application did not establish that cause; it does not prove
a crash, device reboot or watchdog recovery. A planned restart request does not by itself
prove the replacement process, public HTTPS route or browser sign-in succeeded.

## Retention and cleanup

System Admin provides separate retention settings for standard and debug audit events.
The delivered defaults are 365 days for standard events and 30 days for debug events;
permitted configuration ranges are 30–3,650 and 1–365 days respectively. These are product
defaults, not a statement of your deployment's current values or legal retention policy.

**Retention settings define eligibility for manual cleanup; they are not an automatic
scheduled deletion promise.** Changing a retention value does not prove records were
removed. The cleanup preview counts eligible standard/debug records separately without
deleting them.

An authorised, anti-forgery-protected confirmation performs cleanup and records the
outcome/counts and applicable cutoffs where the audit write succeeds. Cleanup permanently
removes eligible history from the application audit store; normal audit navigation cannot
undo it. Protect required evidence and apply your organisation's preservation policy before
confirming. Database backup recovery is a separate controlled operation.

Application log-file rotation/retention, feedback records, provider history and document
retention are separate. Do not assume the audit setting controls all of them.

## Standard audit, diagnostic logs and debugging

Standard audit activity and application error logging are independent of the optional
debug toggle. Debug mode adds bounded operational timing/status summaries for supported
folder/search/deletion/provider work; it is intended for temporary troubleshooting.

The Debug diagnostics view is General Administrator-only and available while enabled.
It reads bounded approved diagnostic summaries from configured recent log files, not an
arbitrary filesystem path or unrestricted raw log download. Disabling debug blocks later
access to that view; it does not imply every prior log line was erased.

Enable debugging for an agreed observation window, reproduce a permitted case, capture
only the needed private summary, then turn it off. A folder/provider timing is not the
same as an end-to-end user request or a capacity benchmark.

Online/activity badges are separate from the security audit. They may use recent-activity
windows and presentation exclusions and do not prove that no event occurred. Automatic
polling is not intended to extend idle sessions or demonstrate human attention.

## Privacy and secret handling

Audit can contain personal and commercially sensitive metadata: usernames, account/item
IDs, organisation names, document names/paths, client addresses, browser text and runtime
context. Access and retention must reflect that sensitivity.

Secret-bearing workflows are designed to exclude entered passwords, reset/invitation token
values, authenticator material and protected credential ciphertext from their audit details.
Safe fixed reason codes are preferable to recording arbitrary submitted validation text.
That is not a claim that every operational log is harmless to publish: review any evidence
before sharing it outside its approved audience.

Keep raw audit/details screenshots, database extracts and logs out of public repository
issues and shared product feedback. Use fictional examples in documentation. When sharing
with an authorised reviewer, preserve needed context while limiting unrelated personal data.

## Integrity, completeness and evidence limits

FileStore2's audit is application data in its database. It is not automatically a signed,
append-only, tamper-evident or write-once external archive. Appropriate database/backup
permissions, independent retention and monitoring are deployment responsibilities.

Audit capture can fail: ordinary audit-write errors are logged and do not generally roll
back an already completed business operation. Some security-sensitive workflows have
stricter requirements, such as recording a delegated read before allowing it. Do not assume
all document changes and audit inserts are one atomic transaction.

Missing rows can reflect retention, a write failure, a request blocked before the relevant
application action, missing instrumentation or activity outside FileStore2. A database
integrity check is not proof of complete or unmodified historical audit data.

Do not assume built-in immutable evidence storage, full provider/SIEM coverage, a forensic
export, universal real-time alerting or a complete record of direct provider activity.
Where required, plan and test those capabilities separately. Preserving the application
record, confirming its scope and correlating independent evidence gives a stronger basis
for conclusions than treating one screen or result count as definitive.
