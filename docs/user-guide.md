# User guide

> **Pre-launch placeholder.** Full user guide will be published with the v1.0 Marketplace release.

## How linking works (preview)

The app needs to know which ADO work item is linked to which Jira issue. This is done via a Jira custom field on the issue — typically a numeric or short-text field where the team records the ADO work item ID.

When a Jira issue has a value in that field, the app:

1. Polls Azure DevOps every ~10 minutes for changes to that work item
2. Detects new comments and field changes since the last check
3. Posts a single summary comment on the Jira issue describing what changed

If the field is empty or removed, the issue is ignored.

## Comment format (preview)

Each comment includes:

- The type of change (status update, new comment, field edits)
- The author on the Azure DevOps side
- A timestamp
- A link back to the work item in ADO

Detailed examples, FAQs, and configuration tips will land here before launch.
