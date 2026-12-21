# Example execution scenarios

Names, IDs and URLs below are illustrative placeholders only.

## 1. Happy path
User: "Request DevOps access for me in DevPortal."
1. Detect user from the profile (read-only) → "Sam Rivera, sam.rivera@example.com". Confirm.
2. Sheet has 1 matching row (app "Billing-Sync", project `proj-1234`, env prd). All fields valid.
3. Portal: already signed in; no existing request; form filled.
4. Confirmation table shown → user says "yes" → submitted. Portal shows ID `REQ-0001`, status "Pending approval", approver "Pat Lee".
5. Note saved to configured destination.
6. Summary table, status: Completed.

## 2. Optional fields absent / missing required data
Row has only email, application, project ID and project URL. Skill proceeds without asking; environment, justification and access requirements stay blank and show as `(not provided)` in the confirmation table. If the portal marks one as mandatory, skill asks only for that field. If instead the application name or project ID is missing, skill asks one question listing what is missing.

## 3. Multiple matching rows
Three rows match the user. Skill lists them (app / project / env) and asks which to submit. User: "all". Skill submits sequentially, each with its own confirmation (or one batch confirmation if the user says so), and creates one note section per request.

## 4. Duplicate
Members page already lists the user with DevOps, or request `REQ-0002` is pending. Skill stops, shows the existing record, no submission.

## 5. SSO / MFA prompt
Portal redirects to sign-in. Skill: "Please complete sign-in in the browser, then tell me to continue." No credentials are typed by the skill.

## 6. No permission / portal error
Portal says the user can't request this role. Skill reports the message verbatim, status Partially completed (stopped at Step 3), saves a note with the blocker (if the user wants) and suggests contacting the project admin.

## 8. Different user, same skill
A second teammate runs the same skill with the same `config.yaml`. They get their own identity, rows, session, note. No edits to SKILL.md.

## 9. Declined confirmation
User says "change the justification". Skill edits the field, re-shows the table, asks again. Nothing is submitted until a clear yes.

## 10. Role granted immediately (Members page "Join as DevOps")
Skill opens the project's Members page, confirms the user isn't in the DevOps list, and shows the confirmation table with the note that Join may grant the role at once. User replies "yes" in chat. Skill clicks "Join as devops", then Join on the dialog. The user now appears in the DevOps list → outcome A: note says "Role granted", no request ID/approver.
