# Validation rules

Apply before opening the portal form and again before submit.

## Identity
- V1: Name and corporate email present. Email must be a valid address on the user's organization domain (as shown by their profile).
- V2: Portal signed-in user == detected user (compare email). Mismatch → stop and ask.

## Spreadsheet row
**Required**

| Field | Rule |
|---|---|
| user email | Non-empty; matches the detected user |
| application_name | Non-empty |
| project_id | Non-empty, no spaces; may be derived from `project_url` (`/project/<id>/`); verify it exists in the portal |

**Optional** (blank is valid; validate only when a value is present)

| Field | Rule if present |
|---|---|
| environment | One of the portal's allowed values (e.g. dev/qa/e2e/prd). Normalize case; ask if unrecognized |
| business_justification | At least ~15 characters and not a placeholder (TBD, N/A, "-"); otherwise treat as invalid and ask whether to blank it or rewrite it |
| access_requirements | Free text |
| employee_id | Free text |

If the portal form makes an optional field mandatory, ask for it at that point.

**Row matching:** exactly one chosen row per request; email match is case-insensitive and trimmed.

## Duplicates
- D1: User already holds the role on the project → do not submit.
- D2: Pending/approved request for same project + role → do not submit without explicit user override.

## Submission
- S1: User gave explicit yes to the displayed summary in this conversation.
- S2: Outcome is read from the portal after submit. Granted (user listed in role) → outcome A, no request ID. Request created → outcome B, ID and URL from the portal. Otherwise `Unverified`, verify on the Members page / request list.
- S3: Join is clicked at most once per run and only after S1.


## Note
- N1: All fields from the template are present; links are clickable (full URLs).
