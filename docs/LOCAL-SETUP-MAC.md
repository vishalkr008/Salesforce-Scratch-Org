# Local setup on macOS

This workflow is executed by GitHub-hosted runners in production. A Mac is used to inspect the YAML, validate Salesforce access and run a safe preflight; do not copy company secrets into the repository. The first end-to-end email test should be performed from GitHub using manual dispatch.

## 1. Install prerequisites

Open Terminal and check:

```bash
xcode-select --install   # only if Git asks for command-line tools
brew --version
```

If Homebrew is not installed, install it using the official instructions at https://brew.sh/.

Install Git, Node.js and Python 3:

```bash
brew install git node python
```

Install Salesforce CLI:

```bash
npm install --global @salesforce/cli@2
sf --version
```

## 2. Extract the ZIP and inspect the workflow

In Finder, double-click the ZIP. Open Terminal and move into the extracted folder, for example:

```bash
cd ~/Downloads/scratch-org-monitoring-kit
```

Check the workflow path:

```bash
ls -l .github/workflows/salesforce-scratch-org-expiry-monitor.yml
```

Do not add credentials to this file.

## 3. Authenticate to a non-production Dev Hub

Use a dedicated integration user with the minimum required API and ScratchOrgInfo read permissions. Authenticate interactively:

```bash
sf org login web --alias devhub-test --set-default-dev-hub
```

Complete the browser login. Confirm the target:

```bash
sf org display --target-org devhub-test
```

## 4. Test the Tooling API query locally

Run this read-only query:

```bash
sf data query --target-org devhub-test --use-tooling-api --query "SELECT Id, OrgName, ScratchOrg, SignupUsername, CreatedDate, ExpirationDate, Status, CreatedBy.Name, CreatedBy.Email FROM ScratchOrgInfo WHERE CreatedDate = LAST_N_DAYS:31 ORDER BY CreatedDate DESC"
```

Confirm the output contains the expected org records and that `CreatedBy.Email` is the company email for the person who created each record. Do not use `SignupEmail` as a fallback.

If Salesforce rejects a field or relationship, stop and verify the Tooling API schema and the integration user's field/object permissions in your org before deployment.

## 5. Validate YAML syntax

If you have Ruby (included with many macOS developer setups), run:

```bash
ruby -e 'require "yaml"; YAML.load_file(".github/workflows/salesforce-scratch-org-expiry-monitor.yml"); puts "YAML parsed"'
```

Note: YAML parsers can interpret the GitHub Actions key `on` differently depending on YAML version. A successful parse is a syntax check, not proof that GitHub accepts or the workflow functions correctly.

## 6. What not to do locally

- Do not paste the SFDX auth URL or Gmail App Password into shell history, source files, screenshots or chat.
- Do not send real expiry emails during initial local checks.
- Do not run this against production until the query, recipients, timezone and company security review are approved.

Proceed to `GITHUB-LIVE-DEPLOYMENT.md` for the end-to-end GitHub test. GitHub manual dispatch starts in report-only mode by default.
