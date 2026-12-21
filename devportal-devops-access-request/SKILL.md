---
name: devportal-devops-access-request
description: DevPortal DevOps Access Request Automation. Requests the DevOps role in DevPortal for the currently logged-in user. Reads their rows from a configured spreadsheet, fills and (after confirmation) submits the DevPortal request, and saves a status note. It sends no messages. Use whenever the user wants to request, raise, file, or submit DevOps role access or DevPortal access for themselves or their projects, or says "request DevOps access", "get me the DevOps role", "raise a DevPortal access request", even if they don't name the skill.
---

# DevPortal DevOps Access Request Automation

Automates: spreadsheet → DevPortal request → status note. No Slack or other messages are sent or drafted.
It always acts as **the person running it**, never as the skill author.

## Ground rules (read first)

1. **Identity comes from the session, never from this file.** No names, emails, employee IDs, tokens or passwords are stored here.
2. **Never bypass SSO, MFA, CAPTCHA or approval steps.** If the portal asks for sign-in or MFA, stop and ask the user to complete it in the browser, then continue.
3. **Hard gate:** show the populated request and get an explicit "yes" in chat before clicking Submit/Join.
4. **No communication:** never send, schedule or draft Slack, email or chat messages as part of this skill.
5. **Never fabricate** request IDs, statuses, approvers, links or timestamps. Anything not read from the portal/tools is reported as `Not available`.
6. Never write personal data into URLs or query strings.

## Configuration

Load `config.yaml` from the skill folder if present; otherwise use `config.example.yaml` as the schema and ask the user for each missing value once (see `references/configuration.md`). Parameters:

`devportal.url`, `devportal.role_name` (default `DevOps`), `spreadsheet.url`, `spreadsheet.tab`, `spreadsheet.column_map`, `spreadsheet.user_match_column` and `user_match_by`, `status_note.destination` (`google_doc` | `claude_doc` | `confluence` | `local_file`) and `status_note.location`.

Command-line style overrides in the user's message win over the config file.

## Workflow

Track progress with a checklist; report partial completion honestly at any failure (see Error handling).

### Step 1. Identify the logged-in user
Try in order, stopping when you have name + corporate email:
- Slack profile, read-only: `slack_read_user_profile` for the authenticated user (identity lookup only; nothing is posted).
- Atlassian: `atlassianUserInfo`. GitHub: `get_me`. Google Drive file owner/`me` metadata.
- DevPortal itself: the profile/avatar menu once signed in (Step 3).

Employee ID: take it from a source that exposes it (portal profile, sheet). If unavailable, mark `Not available`; only ask if the portal form requires it.
Show the detected identity to the user in one line and ask them to correct it if wrong. If the identity cannot be established from any source, ask the user. Never fall back to the skill creator or to any name in these docs.

### Step 2. Extract spreadsheet data
1. Open `spreadsheet.url` with the Google Sheets connector (`get_spreadsheet_info`, then `get_spreadsheet_content` for the configured tab). For Smartsheet URLs use the Smartsheet connector instead.
2. Map columns via `column_map`. If headers don't match, show the headers found and ask the user to map them once; offer to save the mapping to `config.yaml`.
3. Select rows where `user_match_column` matches the user (email exact, case-insensitive, preferred; else employee ID; else name with confirmation).
4. **Required fields:** user email, application name, project ID (or the DevPortal project URL, from which the ID is taken). **Optional fields:** environment, business justification, access requirements, employee ID. Use optional values when present; when absent leave them blank and do not ask. Ask only if (a) a required field is missing/invalid, or (b) the DevPortal form marks an optional field as mandatory when you reach it (Step 3). Run `references/validation-rules.md`; list all questions in one message.
5. If several rows match, list them and ask which to request (one request per project/environment unless the user says "all").
6. If zero rows match, report this with the sheet link and ask whether to enter details manually; do not guess a row.

### Step 3. Navigate to DevPortal
Use the browser (Claude in Chrome is preferred for an existing SSO session; otherwise the built-in browser).
1. Open `devportal.url`. If a sign-in/SSO/MFA page appears, stop and ask the user to complete it; resume afterwards.
2. Confirm the signed-in user matches Step 1; if not, warn and ask.
3. Go to the project's **Members** page (use `project_url` from the sheet, or `devportal.members_url_template`). Find the section for role `devportal.role_name`; its **"Join as <role>"** button is the entry point. Only locate it here; do not click yet.
4. **Duplicate check before filling:** look at the project's Members page (is the user already a DevOps member?) and the user's pending/previous requests for the same project + role. If an equivalent request or the role already exists, stop, report its ID/status/link, and ask whether to skip or proceed.
5. If the flow shows a form, populate it from the extracted data. Leave fields blank when the sheet has no value. If the portal blocks submission because a field is mandatory, ask the user for that value only. Never invent values. On the DevPortal Members page, the flow is just a confirmation dialog, with no form fields.

### Step 4. Submit (user approves in chat; the agent does the clicking)
The user never needs to click in the portal. Their approval is a chat reply.
1. Present a confirmation table (user, role, application, project ID, target URL, plus environment, justification and access requirements only if provided; show omitted ones as `(not provided)`). State plainly that **Join may grant the role immediately** if the portal gives no approval step. Ask: "Submit this DevOps access request?" and wait for a clear yes in chat. Approval is per run; never infer it from config or earlier runs.
2. On yes, click **"Join as <role>"**, then read the dialog. If it is the final confirmation (e.g. "Are you sure to join as devops?"), click **Join** once. Do not retry on an ambiguous outcome; reload the Members page and the user's request list first.
3. **Read the outcome from the portal and branch:**
   - **A. Role granted immediately:** the user now appears in the role's member list and there is no request ID/approval. Record `Outcome: Role granted`, status `Granted`, request ID/approver `Not applicable`, timestamp (portal time, else local time marked as local).
   - **B. Approval request created:** capture request ID, request URL, submission timestamp, approval status and assigned approver(s) from the portal page only.
   - **C. Error/denied/unclear:** record the portal message verbatim; set outcome `Failed` or `Unverified`; go to Error handling.
   Missing fields = `Not available`. Never fabricate IDs, statuses or approvers.

### Step 5. Status note
Create the note from `references/status-note-template.md` at `status_note.destination`. Include: requester name/email, application/project details, role, justification (if any), outcome (granted / approval pending / failed), request ID + clickable URL (outcome B only), current approval status, submission date/time, pending actions/blockers. Record the saved note's URL/path.

### Step 6. Links and summary
Append to the status note: spreadsheet link, DevPortal request link (if any), approval/tracking links. Then output the summary:

| Field | Result |
|---|---|
| Logged-in user | detected user |
| Requested role | DevOps (configured role) |
| Application | extracted application |
| Request ID | from portal |
| Request status | actual portal status |
| DevPortal link | request URL |
| Status note | saved note URL |
| Blockers | unresolved issues + next action |

Follow with the list of all links and the overall workflow status: `Completed`, `Completed with follow-ups`, or `Partially completed (stopped at Step N)`.

## Error handling

| Situation | Action |
|---|---|
| Sheet inaccessible / no permission | Report the link; suggest requesting access (Drive `request_access`); stop at Step 2 |
| Missing required fields | Ask once for all of them; never default silently |
| Missing optional fields | Leave blank; ask only if the portal makes one mandatory |
| No matching rows | Report; offer manual entry |
| SSO/MFA/auth failure | Ask the user to sign in in the browser; never enter credentials; resume |
| No permission to request role | Report portal message verbatim; suggest the manager/admin path |
| Duplicate request / role exists | Show existing record; ask skip/proceed |
| Portal error or timeout on submit | Check the Members page and request list before any retry; report observed state |
| Join clicked but outcome unclear | Reload Members page; if user is listed → outcome A, else `Unverified`; never click Join twice |
| Note destination unavailable | Fall back to a local `devops-access-request-<project>-<date>.md`, say so |

On any stop, report which steps completed, which didn't, and exact recovery instructions.

## Tool dependencies

Google Sheets/Drive (or Smartsheet) connector; browser (Claude in Chrome or built-in); Slack connector, read-only, for identity (`slack_read_user_profile`); a note destination (Google Docs/Drive, Claude Docs, Atlassian Confluence, or local file). Optional: Atlassian/GitHub connectors for identity.

See also: `references/configuration.md`, `references/validation-rules.md`, `references/examples.md`.
