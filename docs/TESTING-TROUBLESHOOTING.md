# Testing and troubleshooting

## Recommended test sequence

| Stage | Test | Expected result |
|---|---|---|
| Local | `sf --version` | Salesforce CLI installed |
| Local | `sf org display --target-org devhub-test` | Correct non-production Dev Hub |
| Local | Run the Tooling API query | ScratchOrgInfo records returned |
| GitHub | Manual run, `send_notifications=false` | Summary populated; no email sent |
| GitHub | Approved manual run, `send_notifications=true` with eligible test record | Developer + Admin receive alert |
| Live | Scheduled run | Daily monitoring at the configured UTC cron time |

## Common failures

### Missing Environment secret

Check the exact spelling of all four secret names and confirm they are in **Settings → Environments → salesforce-monitoring**, not only repository secrets. Confirm the environment name in the YAML matches exactly.

### Salesforce authentication failed

Revoke and recreate the integration user's credential if expired or compromised. Confirm the SFDX auth URL belongs to the intended Dev Hub and the user has API access. Do not print the auth URL in logs.

### Tooling API query fails

Check that the target is the Dev Hub, the query uses `--use-tooling-api`, and the integration user can read `ScratchOrgInfo` and the referenced creator fields. Validate the exact field/relationship support in the target org's Tooling API schema.

### `CreatedBy.Email` is blank or is a shared account

The workflow intentionally uses the creator of the `ScratchOrgInfo` record. If a shared automation user created the record, Salesforce may identify that shared user rather than the human developer. Fix the org creation process/ownership model or define an approved mapping strategy; do not silently substitute `SignupEmail`.

### Gmail SMTP authentication failed

Confirm SMTP is allowed by Workspace policy, the username is the full mailbox address, the App Password is current, and STARTTLS on port 587 is permitted. If App Passwords are disabled, ask the Workspace admin for an approved SMTP relay.

### No emails were sent

The workflow sends only when a record is `Active` and remaining days are exactly 7, 3 or 1 in the `Asia/Kolkata` date. A report-only manual run also never sends email. Inspect the Summary and run logs.

### Duplicate alerts

The current single-file workflow has no persistent sent-alert ledger. Re-running manually with sending enabled can resend an alert. Avoid repeated send-enabled manual runs; consider adding durable deduplication before broad production rollout if duplicates are unacceptable.

## Data and security

The Actions run summary contains developer names, company email addresses, usernames and org IDs. Keep the repository private or otherwise access-controlled and confirm run-summary retention/access comply with company policy. Secrets are masked by GitHub but should still never be echoed or written to artifacts.
