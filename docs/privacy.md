# Privacy & data handling

> **Pre-launch placeholder.** The formal privacy policy and Data Processing Addendum (DPA) will be published here before the app is submitted to the Atlassian Marketplace. Atlassian requires both as part of the security review.

## What this page will cover (preview)

- **Data we receive:** Azure DevOps work item fields, history, comments; Jira issue keys; the linked-ID custom field value
- **Data we store:** configuration only — your Jira tenant, project key, the field name. Credentials (PATs) are stored encrypted in AWS Secrets Manager
- **Data we don't store:** work item content, comment bodies, history entries (passed through SQS message queues with short retention only; not persisted)
- **Where data lives:** AWS region `eu-central-1` (Frankfurt)
- **Retention:** configuration kept while installed; SQS messages cleared after processing (typically minutes)
- **Sub-processors:** AWS (infrastructure), Atlassian (the Forge platform)
- **Your rights:** access, deletion (uninstall the app), data export on request

## Contact

Privacy questions: [support@gamait.eu](mailto:support@gamait.eu).

A full GDPR-compliant privacy policy + DPA will replace this placeholder before v1.0 launch.
