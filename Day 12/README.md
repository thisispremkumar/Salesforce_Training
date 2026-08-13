## Sprint 12 – From Developer Org to Production (Git, CLI, Metadata & Deployment)

### Source-Driven Development & Version Control
The Placement Management System utilizes Git as its authoritative single source of truth. All Apex code, Triggers, Lightning Web Components, Custom Objects, Custom Fields, Named Credentials, and Flexipages are source-controlled in the repository directory `force-app/main/default`.

### Repository Architecture & Documentation
* **`docs/deployment/deployment-guide.md`**: Complete SOP for CLI authentication, metadata retrieval, dry-run deployment validation, and post-deployment verification.
* **`docs/architecture/branching-strategy.md`**: Git branching standards (`main`, `release/*`, `feature/*`), PR code review checklists, and conflict resolution protocols.
* **`scripts/deploy.ps1`**: PowerShell deployment engine for automated validation (`--dry-run`) and source deployments.
* **`learning-notes/sprint-12.md`**: Detailed explanations covering Git mental model, CLI commands, Sandboxes vs. Scratch Orgs, Changesets, Metadata API, Debug scenarios, and 15 Interview Q&As.

### Deployment Quickstart (Salesforce CLI `sf`)

1. **Authenticate Target Org:**
   ```bash
   sf org login web --alias placement-qa --set-default
   ```

2. **Validate Deployment (Dry Run):**
   ```bash
   sf project deploy start --source-dir force-app --target-org placement-qa --test-level RunLocalTests --dry-run
   ```

3. **Deploy Metadata to Target Environment:**
   ```bash
   sf project deploy start --source-dir force-app --target-org placement-qa --test-level RunLocalTests --wait 30
   ```

4. **Execute Automated Script:**
   ```powershell
   .\scripts\deploy.ps1 -TargetOrg "placement-qa" -CheckOnly $false
   ```


