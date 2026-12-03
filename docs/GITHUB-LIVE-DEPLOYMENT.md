# GitHub live deployment guide

## 1. Prepare the repository

Use a company-approved repository. Prefer **Private** visibility because workflow reports can contain developer names, usernames, org IDs and email addresses.

The workflow must be committed on the repository's default branch at exactly:

```text
.github/workflows/salesforce-scratch-org-expiry-monitor.yml
```

If the repository already contains Salesforce source code, adding this workflow does not require changing any existing Salesforce source files.

## 2. Add the workflow

Option A — from your Mac:

```bash
# From the extracted package folder, copy only the .github folder
cp -R .github /path/to/company-salesforce-repo/
cd /path/to/company-salesforce-repo
git status
git add .github/workflows/salesforce-scratch-org-expiry-monitor.yml
git commit -m "Add Salesforce scratch org expiry monitoring"
git push origin main
```

Replace `main` with your actual default branch if different. Review `git status` before committing to ensure no unrelated Salesforce files are staged.

Option B — GitHub website:

1. Open the company repository.
2. Choose **Add file → Create new file**.
3. Enter `.github/workflows/salesforce-scratch-org-expiry-monitor.yml` as the filename.
4. Paste the complete YAML from this package and commit it to the default branch.

## 3. Create the GitHub Environment

1. Repository → **Settings → Environments**.
2. Select **New environment**.
3. Name it exactly `salesforce-monitoring`.
4. Save the Environment.
5. If your company requires approvals, configure required reviewers and deployment branch restrictions. Ensure the workflow's default branch is allowed.

## 4. Add Environment secrets

Open `Settings → Environments → salesforce-monitoring → Environment secrets` and add:

| Name | Value |
|---|---|
| `SF_DEV_HUB_AUTH_URL` | SFDX auth URL for the dedicated Dev Hub integration user |
| `GMAIL_USERNAME` | Approved company sender mailbox |
| `GMAIL_APP_PASSWORD` | Sender mailbox App Password |
| `SALESFORCE_ADMIN_EMAIL` | Salesforce Admin mailbox/distribution list |

Save each secret. Do not create plain repository variables for these credentials.

## 5. Enable Actions and check permissions

1. Repository → **Actions**; enable GitHub Actions if disabled.
2. Ensure organization policy permits the required runner and actions.
3. The workflow requests only `contents: read`; it does not need a GitHub write token.
4. Confirm scheduled workflows are allowed by organization policy.

## 6. First run — report only

1. Open **Actions**.
2. Select **Salesforce Scratch Org Expiry Monitor**.
3. Select **Run workflow**.
4. Keep `send_notifications` set to `false`.
5. Start the run and inspect the logs and **Summary** tab.
6. Verify org IDs, usernames, creator names/emails, creation/expiration dates, remaining days and status.
7. Check that no email was sent.

## 7. Controlled email test

After the report-only run is verified and the Salesforce/Gmail admins approve:

1. Create or identify a non-production test scratch org that is exactly 7, 3 or 1 calendar day from expiry (or wait for a naturally eligible test record).
2. Run the workflow manually with `send_notifications=true`.
3. Confirm the developer receives the email and the Admin is CC'd; if creator email is blank, the Admin is the recipient.
4. Verify subject, expiry date, timezone and recipient routing.
5. Do not manufacture or edit Salesforce system records to force a test.

## 8. Scheduled operation

The cron expression `30 3 * * *` means 03:30 UTC, which is 09:00 Asia/Kolkata. GitHub scheduled runs can be delayed under load. Monitor the Actions page and configure repository/organization notifications for workflow failures.

## 9. Production go-live checklist

- [ ] Non-production Dev Hub query validated.
- [ ] `CreatedBy.Email` verified against actual developer ownership.
- [ ] Gmail SMTP test delivered to the intended developer and Admin.
- [ ] Environment secrets stored and access restricted.
- [ ] Repository visibility and Actions run-summary data approved by company security.
- [ ] Admin approves schedule and operational owner.
- [ ] Credential rotation/revocation owner documented.
- [ ] Known duplicate-send limitation accepted or addressed before production.
