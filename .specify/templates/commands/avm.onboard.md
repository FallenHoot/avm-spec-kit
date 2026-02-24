---
description: "Onboard a new AVM module — GitHub team, CODEOWNERS, issue template, workflow, and registry setup"
tools:
  [
    "run_in_terminal",
    "read_file",
    "grep_search",
    "create_file",
    "replace_string_in_file",
    "fetch_webpage",
    "todos",
  ]
---

# AVM Module Onboarding

You are onboarding a new Azure Verified Module into `Azure/bicep-registry-modules`. This is a multi-step process that involves GitHub team creation, parent team assignment, CODEOWNERS setup, issue template registration, workflow file creation, and registry record tracking.

> **Why this command exists**: Creating a new AVM module requires ~8 coordinated steps across GitHub, Azure, and the repository. Missing any step blocks CI, publishing, or review assignment. This command ensures nothing is missed.

## Input Required

Ask the user for:

- **Module type**: `res` (Resource) or `ptn` (Pattern) or `utl` (Utility)
- **Module path**: e.g., `app/agent`, `finops-toolkit/finops-hub`
- **GitHub org**: Usually `Azure`
- **Module owner GitHub username(s)**: Who should be on the team
- **Parent team**: Usually `avm-technical-reviewers-bicep` (check existing modules to confirm)

## Step 1: Derive Naming Convention

All names follow a strict convention. Derive them from the module path:

```
Module path:      app/agent
Module type:      res

GitHub team:      avm-res-app-agent-module-owners-bicep
CODEOWNERS path:  /avm/res/app/agent/
Workflow file:    .github/workflows/avm.res.app.agent.yml
Telemetry ID:     46d3xbcp.res.app-agent
Issue label:      AVM - avm/res/app/agent
```

For pattern modules:

```
Module path:      finops-toolkit/finops-hub
Module type:      ptn

GitHub team:      avm-ptn-finops-toolkit-finops-hub-module-owners-bicep
CODEOWNERS path:  /avm/ptn/finops-toolkit/finops-hub/
Workflow file:    .github/workflows/avm.ptn.finops-toolkit.finops-hub.yml
Telemetry ID:     46d3xbcp.ptn.finops-toolkit-finops-hub
Issue label:      AVM - avm/ptn/finops-toolkit/finops-hub
```

Report the derived names to the user for confirmation before proceeding.

## Step 2: Create GitHub Team

Create the module owner team in the GitHub org:

```bash
# Create the team (closed visibility, no notification)
gh api --method POST orgs/<org>/teams \
  -f name="<team-name>" \
  -f description="AVM module owners for avm/<type>/<path>" \
  -f privacy="closed"
```

**Verify creation:**

```bash
gh api orgs/<org>/teams/<team-slug> --jq '{name: .name, slug: .slug, id: .id, parent: .parent}'
```

**Add members:**

```bash
# Add each owner to the team
gh api --method PUT orgs/<org>/teams/<team-slug>/memberships/<username> -f role="maintainer"
```

### ⚠️ Common Issues

- **403 on team creation**: You need org member permissions. Ask an org admin.
- **Team already exists**: Verify it has the right members and move to Step 3.

## Step 3: Request Parent Team Assignment (TWO-STEP PROCESS)

> **CRITICAL**: This is a two-step approval process by design. You will NOT have permissions on the parent team — that's expected.

### Step 3a: Initiate the Request

The parent team assignment **must be done via the GitHub web UI** because the API requires maintainer permissions on the parent team:

1. Navigate to: `https://github.com/orgs/<org>/teams/<team-slug>/edit`
2. Under **Parent team**, select the parent team (usually `avm-technical-reviewers-bicep`)
3. Click **Save changes**
4. This creates a **pending request** for parent team maintainers to approve

**Why the API doesn't work:**

```bash
# This WILL fail with 403 — expected behavior
gh api --method PATCH orgs/<org>/teams/<team-slug> -F parent_team_id=<id>
# Error: "You must be a maintainer of the parent team"
```

### Step 3b: Get Approval

- A maintainer of the parent team must approve the request
- Comment on your PR asking for approval
- The AVM core team typically handles this during PR review

**Verify parent assignment after approval:**

```bash
gh api orgs/<org>/teams/<team-slug> --jq '{name: .name, parent: .parent.slug}'
# Expected: parent: "avm-technical-reviewers-bicep"
```

### Finding the Right Parent Team

Check an existing module team for reference:

```bash
# Look at a similar module's team to confirm the parent
gh api orgs/Azure/teams/avm-res-app-container-app-module-owners-bicep --jq '.parent.slug'
# Returns: avm-technical-reviewers-bicep
```

## Step 4: Add CODEOWNERS Entry

Add the team to the repository's CODEOWNERS file:

```bash
# Find the right insertion point (alphabetical order by path)
grep -n "avm/<type>/" CODEOWNERS | head -20
```

Add the entry:

```
/avm/<type>/<path>/    @Azure/<team-name>
```

**Rules:**

- Path must end with `/`
- Team must be prefixed with `@Azure/`
- Entries should be alphabetically ordered within their type section
- Use tabs or spaces consistently with existing entries

## Step 5: Add AVM Module Issue Template Entry

Update `.github/ISSUE_TEMPLATE/avm_module_issue.yml` to include your module:

```yaml
# Find the dropdown options list and add your module alphabetically
- "AVM - avm/<type>/<path>"
```

**Verify:** The label must match the format `AVM - avm/<type>/<path>` exactly.

## Step 6: Create GitHub Workflow File

Create `.github/workflows/avm.<type>.<path-with-dots>.yml`:

```yaml
name: "avm.<type>.<path-with-dots>"

on:
  workflow_dispatch:
    inputs:
      staticValidation:
        type: boolean
        description: "Execute static validation"
        required: false
        default: true
      deploymentValidation:
        type: boolean
        description: "Execute deployment validation"
        required: false
        default: true
      removeDeployment:
        type: boolean
        description: "Remove deployed module"
        required: false
        default: true
      customLocation:
        type: string
        description: "Default location overwrite (e.g., eastus)"
        required: false
  push:
    branches:
      - main
    paths:
      - ".github/actions/templates/avm-**"
      - ".github/workflows/avm.template.module.yml"
      - ".github/workflows/avm.<type>.<path-with-dots>.yml"
      - "avm/<type>/<path>/**"
      - "utilities/pipelines/**"
      - "!utilities/pipelines/platform/**"
      - "!*/**/child-module-publish-allowed-list.json"
      - "!*/**/README.md"
  pull_request:
    branches:
      - main
    paths:
      - ".github/actions/templates/avm-**"
      - ".github/workflows/avm.template.module.yml"
      - ".github/workflows/avm.<type>.<path-with-dots>.yml"
      - "avm/<type>/<path>/**"
      - "utilities/pipelines/**"
      - "!utilities/pipelines/platform/**"
      - "!*/**/child-module-publish-allowed-list.json"
      - "!*/**/README.md"

jobs:
  job_module_test:
    uses: ./.github/workflows/avm.template.module.yml
    name: "Test"
    permissions:
      id-token: write
      contents: read
    secrets: inherit
    with:
      workflowInput: "${{ toJSON(inputs) }}"
      moduleTestFilePath: "avm/<type>/<path>/tests/e2e"
      modulePath: "avm/<type>/<path>"
```

**CRITICAL workflow rules:**

- Include `customLocation` input (often forgotten!)
- Use EXACTLY the standard path filters — do NOT add custom exclusions
- Path uses `utilities/pipelines/**` (not `avm/utilities/pipelines/**`)

## Step 7: Microsoft Artifact Registry (MAR) Record

> **You cannot create this yourself.** The AVM core team must create the MAR record. The module **cannot be published to MCR** until this is done.

**What to do:**

1. Note this requirement in your PR description
2. The AVM core team will create the MAR record during the PR review process
3. They will notify you when it's available
4. The record maps your module path to the MCR publishing pipeline

**MCR path pattern:**

```
mcr.microsoft.com/bicep/avm/<type>/<path>:<version>
```

## Step 8: Azure Identity for CI (Fork Testing)

For running CI in your fork, you need:

1. **Create managed identity:**

   ```bash
   az identity create --name id-avm-ci-<module-name> --resource-group rg-avm-ci
   ```

2. **Create OIDC federated credential:**

   ```json
   {
     "name": "federatedIdentity",
     "issuer": "https://token.actions.githubusercontent.com",
     "subject": "repo:<your-username>/bicep-registry-modules:ref:refs/heads/<branch>",
     "audiences": ["api://AzureADTokenExchange"]
   }
   ```

3. **Permissions:**
   - Managed identity needs Contributor on test subscription
   - Add identity to your fork's `AZURE_CREDENTIALS` repository secret

## Step 9: Onboarding Checklist

Track all steps with `#todos`:

```
## New AVM Module Onboarding Checklist

| Step | Task | Status | Notes |
|------|------|--------|-------|
| 1 | Derive naming convention | ⬜ | Team, CODEOWNERS, workflow, telemetry |
| 2 | Create GitHub team | ⬜ | `gh api --method POST orgs/.../teams` |
| 3a | Request parent team assignment | ⬜ | Via GitHub web UI |
| 3b | Parent team approval received | ⬜ | Requires AVM core team action |
| 4 | CODEOWNERS entry added | ⬜ | Alphabetical order |
| 5 | Issue template entry added | ⬜ | `.github/ISSUE_TEMPLATE/avm_module_issue.yml` |
| 6 | Workflow file created | ⬜ | `.github/workflows/avm.<type>.<path>.yml` |
| 7 | MAR record created | ⬜ | Requires AVM core team action |
| 8 | Azure identity for fork CI | ⬜ | Managed identity + OIDC |
| 9 | Module code passes Pester tests | ⬜ | `Test-ModuleLocally -PesterTest` |
| 10 | CI green in fork | ⬜ | Workflow runs clean |
| 11 | PR created and reviewed | ⬜ | All checks pass |
```

### Items YOU Do vs Items the AVM CORE TEAM Does

| Owner             | Steps                                    |
| ----------------- | ---------------------------------------- |
| **You**           | 1, 2, 3a, 4, 5, 6, 8, 9, 10, 11          |
| **AVM Core Team** | 3b (approve parent team), 7 (MAR record) |

---

## Troubleshooting

### Team Creation Fails (403)

You need to be a member of the GitHub org with team creation permissions. Ask an org admin.

### Parent Team Assignment Fails (403)

This is **expected**. You must use the GitHub web UI, and a parent team maintainer must approve. See Step 3.

### Workflow Fails with "excess push trigger path filters"

You added custom path exclusions. Remove them — only the standard AVM path filters are allowed.

### Pester Test Fails on "Module should be in AVM CSV"

This is expected for new modules that haven't been added to the AVM module index yet. This clears after the module is accepted.

### Module Won't Publish After Merge

The MAR record hasn't been created yet. Contact the AVM core team (Step 7).
