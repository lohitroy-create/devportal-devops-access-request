# Configuration guide

## Setup (once per user or team)
1. Copy `config.example.yaml` to `config.yaml` next to `SKILL.md`.
2. Fill the values. Share a team-wide `config.yaml` freely: it holds only URLs and column names, never identity or secrets.
3. Anything blank is requested interactively at run time; the skill offers to save answers back.

## Parameters
| Key | Purpose | Notes |
|---|---|---|
| `devportal.url` | Portal entry URL | Opened in the user's own browser session |
| `devportal.role_name` | Role to select | Must match portal label exactly |
| `devportal.members_url_template` | Duplicate check | `{project_id}` placeholder |
| `spreadsheet.url` / `tab` | Source data | Google Sheets or Smartsheet |
| `spreadsheet.column_map` | Field → header | Case-insensitive header match |
| `spreadsheet.user_match_by` / `user_match_column` | How to find "my" rows | Email recommended |
| `status_note.destination` / `location` | Where the note is saved | Falls back to local file |

## Never put in config
Passwords, tokens, API keys, cookies, employee IDs, or personal emails.

## Different users, same skill
Identity is detected per run (Step 1). Two users running the same config get their own rows, their own portal session, their own note and their own note.
