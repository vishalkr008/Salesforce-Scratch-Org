# Salesforce Dev Hub and Gmail preparation

## Salesforce Dev Hub

1. Choose a dedicated Salesforce integration user. Avoid using a developer's personal account.
2. Confirm Dev Hub is enabled in the Salesforce org that owns the scratch orgs.
3. Grant only the permissions required for API login and read access to `ScratchOrgInfo` and the creator's User name/email fields. Have your Salesforce Admin verify the exact permission set in your org.
4. Authenticate Salesforce CLI as that integration user on a trusted workstation.
5. Obtain the SFDX auth URL:

```bash
sf org auth show-sfdx-auth-url --target-org devhub-test
```

Use the alias you authenticated, not necessarily `devhub-test`. Treat the output as a password-equivalent secret. Do not paste it into a terminal command argument, commit it, or share it. Copy it directly into the GitHub Environment secret `SF_DEV_HUB_AUTH_URL` using an approved secure process.

**Security note:** An SFDX auth URL is a long-lived credential unless revoked/rotated. Prefer an approved short-lived or certificate-based authentication method if required by company policy. Restrict who can manage the GitHub Environment and rotate/revoke credentials under your security policy.

## Gmail / Google Workspace

1. Ask the Workspace administrator to approve a dedicated sender mailbox, for example `sf-org-monitor@company.example`.
2. Confirm SMTP access is allowed by company policy.
3. If permitted, enable 2-Step Verification and generate an App Password for the sender account. Some Workspace policies do not allow App Passwords; if blocked, ask the administrator for an approved SMTP relay or alternative mail service and update the workflow accordingly.
4. Add the mailbox address as `GMAIL_USERNAME` and the App Password as `GMAIL_APP_PASSWORD` in the GitHub Environment. Do not use the mailbox's normal password.
5. Set `SALESFORCE_ADMIN_EMAIL` to the approved admin distribution list or admin mailbox.

## Expected GitHub Environment secrets

- `SF_DEV_HUB_AUTH_URL`
- `GMAIL_USERNAME`
- `GMAIL_APP_PASSWORD`
- `SALESFORCE_ADMIN_EMAIL`

All four belong in the `salesforce-monitoring` GitHub Environment, not in repository files.
