# How to request DevOps access with the skill

## One-time setup (about 5 minutes)
1. **Install the skill:** add `devportal-devops-access-request.skill` to Claude.
2. **Connect:** Google Sheets/Drive connector and the Claude in Chrome extension (Slack is only used read-only to detect who you are).
3. **Fill your sheet.** One row per project, headers in row 1:

| Developer Email | Application | Project ID | DevPortal Project URL |
|---|---|---|---|
| you@intuit.com | Your application | 1234567890 | https://devportal.intuit.com/app/dp/project/1234567890/members |

   Environment, Business Justification, Access Requirements and Employee ID are optional extra columns.
4. **(Optional) config.yaml:** copy `config.example.yaml`, set `spreadsheet.url`, `spreadsheet.tab` and `devportal.url`. Otherwise the skill asks you.

## Each time
1. **Sign in to DevPortal in Chrome first** (SSO + MFA). The skill never enters credentials. Your session usually persists.
2. **Tell Claude:** "Request DevOps access using my sheet: <sheet link>".
3. The skill detects you, reads your row and checks the project's Members page. It stops if you already hold the role.
4. **It shows a summary and asks "Submit this DevOps access request?"** Reply **yes** in chat. You don't click anything in the portal.
5. The skill clicks "Join as Devops" and Join once, then reads the portal result.
6. It saves a status note with the status and links, and prints a summary.

## What to expect
- **Awaiting approval:** DevPortal shows "Awaiting approval to join as DevOps." It does not show a request ID or approver, and the skill records those as "Not available". Approval happens in DevPortal.
- **Nothing is ever sent to Slack or anyone else.**
- **Approval pending for a long time:** ask your project's Dev Manager or an Admin (listed on the Members page) to approve it. Don't click Join again.

## If something stops
| Message | What to do |
|---|---|
| SSO/sign-in page | Sign in in Chrome, then say "continue" |
| "No matching row" | Check your email and headers in the sheet |
| "Already a member / pending" | Nothing to do; wait for approval |
| Portal error | Reload the Members page and check status before retrying |
