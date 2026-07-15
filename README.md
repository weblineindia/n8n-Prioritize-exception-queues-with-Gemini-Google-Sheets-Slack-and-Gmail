## Quick Overview

This workflow receives a webhook trigger, reads exception records from Google Sheets, uses Google Gemini (Generative Language API) to rank and summarize them, posts a prioritized report to Slack, writes summary metrics back to Google Sheets, and emails a critical alert via Gmail when needed.

## How it works

1. Receives a webhook request to start an exception-queue analysis run.
2. Reads the current exception list from a Google Sheets worksheet and stops with a **"No open exceptions found"** webhook response if there are no rows.
3. Formats the sheet rows into a structured text list and sends it to the Google Gemini API to generate a ranked, scored priority list plus summary counts.
4. Parses the Gemini response and builds Slack Block Kit content, an HTML email body for critical items, and fields for saving analysis metadata.
5. Appends or updates a summary row in a second Google Sheets worksheet with the AI summary and severity counts.
6. Posts the ranked exception report to a Slack channel.
7. If any critical exceptions are detected, sends an alert email via Gmail, then returns a JSON **"Done"** response to the original webhook caller with processing statistics.

## Requirements

- [**n8n account** (Cloud or Self-hosted)](https://n8n.partnerlinks.io/om1efg2qgvwi)
- **Google Sheets** account with:
  - Exception records worksheet
  - Summary worksheet
- **Google Gemini API** credentials
- **Slack** workspace for prioritized exception notifications
- **Gmail OAuth2** account for critical alert emails
- A system capable of sending webhook requests to trigger the workflow

## Setup

1. Add credentials for Google Sheets OAuth2, Slack OAuth2, and Gmail OAuth2 in n8n.
2. Provide a Google Gemini API key and update the HTTP Request node to use it (preferably through an n8n credential or environment variable instead of hard-coding).
3. Update the Google Sheets document ID and ensure:
   - **Sheet1** contains columns such as **ExceptionID**, **Title**, **Severity**, **System**, and **ReportedAt**.
   - **Sheet2** contains the summary and severity count columns used by the workflow.
4. Select the target Slack channel in the Slack node and verify it is the destination for the prioritized exception report.
5. Configure the Gmail node with the recipient(s) and ensure the webhook URL (path: **/exception-trigger**) is configured in the system that will initiate the workflow.

## Need Help?

If you need assistance implementing this workflow, customizing the AI prioritization logic, or building enterprise-grade exception management automation, our n8n specialists are here to help.

We can assist you with:

- Workflow setup and configuration
- Google Sheets, Gemini, Gmail, and Slack integrations
- AI-powered exception prioritization and reporting
- Webhook-based automation workflows
- Custom operational dashboards and reporting
- Enterprise-grade n8n automation solutions

### Useful Resources

- **Contact Us:** https://www.weblineindia.com/contact-us.html
- **n8n Automation Services:** https://www.weblineindia.com/n8n-automation/
- **Process Automation Solutions:** https://www.weblineindia.com/process-automation-solutions.html
- **Hire n8n Developers:** https://www.weblineindia.com/hire-n8n-developers/
