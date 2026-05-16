# Installation guide

> **Pre-launch placeholder.** The app is not yet on the Atlassian Marketplace. Installation instructions will be filled in here once the listing is live.

## What you'll need (preview)

- A Jira Cloud site (admin access to the projects you want to enable)
- An Azure DevOps organization and project (work item read access)
- An Azure DevOps Personal Access Token with `Work Items (Read)` scope
- A Jira Personal Access Token (or, post-v1.0, OAuth)

## High-level steps (preview)

1. Install the app from the Atlassian Marketplace.
2. Open **Project settings → Apps → ADO Updates for Jira**.
3. Enter your Azure DevOps organization, project, and PAT.
4. Enter your Jira PAT and the field name that holds the linked ADO work item ID.
5. Save and test the connection.
6. Wait up to 10 minutes for the first poll cycle to pick up linked issues.

Detailed step-by-step screenshots and troubleshooting will live here before launch.
