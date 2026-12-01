# Triage legal conflict checks from Slack with GPT-4o-mini and Google Sheets

An n8n workflow that automates legal conflict checks by processing Slack messages with GPT-4o-mini, querying Google Sheets, replying in Slack threads, and logging audit records in Google Sheets.

**Import this workflow:** [n8n.io template](https://n8n.io/workflows/19608-triage-legal-conflict-checks-from-slack-with-gpt-4o-mini-and-google-sheets/) · [workflow.json](workflow.json)  
**Built by [Intuz](https://www.intuz.com/n8n-workflow-automation-templates/)**, n8n Creator. Need it customized? [Talk to us](https://www.intuz.com/get-started/).

![Triage legal conflict checks from Slack with GPT-4o-mini and Google Sheets workflow in the n8n editor](workflow-canvas.png)

## Quick overview

This workflow listens for new Slack messages, runs an OpenAI-powered conflict-intake agent that queries a Google Sheets–backed MCP tools endpoint, replies in the original Slack thread with a preliminary conflict summary, and appends an audit record to a Google Sheets log.

## How it works

1. Triggers when a new message is posted in the configured Slack channel.
2. Ignores bot or empty messages, then extracts the message text and key Slack metadata (user, channel, timestamp).
3. Builds a unique event key from the Slack channel and timestamp and checks a Google Sheets “ConflictAuditLog” tab to prevent processing the same message twice.
4. Sends the message text to an OpenAI agent, which extracts the prospective client and opposing party and calls a conflict-search MCP endpoint that queries Google Sheets records.
5. Parses the agent’s structured output to determine whether it indicates a potential conflict and routes the message accordingly.
6. Posts a “potential conflict” or “no potential conflict found in searched records” reply back to the original Slack thread.
7. Appends the request and key fields from the Slack reply to the Google Sheets ConflictAuditLog for auditing.

## Setup

1. Connect Slack credentials, add the Slack app/bot to your target channel, and select the channel in the Slack trigger and thread-reply steps.
2. Connect Google Sheets credentials and ensure the spreadsheet contains the required tabs (ConflictAuditLog, Clients, Matters, Parties, RelatedEntities) with the expected lookup columns (for example, event_key and name/entity_name).
3. Create or update the ConflictAuditLog sheet columns used for deduplication and logging (at minimum event_key, created_at, channel_id, message_ts, request_text, and status).
4. Connect an OpenAI credential and confirm the chat model selection used by the agent.
5. Activate the MCP server workflow (the MCP trigger path is /conflict-tools) and set the MCP Client endpoint URL to your own n8n MCP endpoint.

## FAQ

**What triggers this workflow?**  
The workflow triggers when a new message is posted in the configured Slack channel.

**How does the workflow prevent duplicate processing?**  
It builds a unique event key from the Slack channel and timestamp and checks the Google Sheets ConflictAuditLog tab to avoid processing the same message twice.

**What services does this workflow integrate with?**  
It integrates with Slack, OpenAI (GPT-4o-mini), and Google Sheets.

## Related n8n templates from Intuz

- [Review contract risks and route approvals with Google Drive, OpenAI, and Gmail](https://github.com/Intuz-production/Legal-document-review-automation)
- [Answer internal policy questions from Google Drive with OpenAI and Qdrant](https://github.com/Intuz-production/Policy-Q-A-with-AI)
- [Approve Slack expense receipts and post invoices to Xero with Textract and OpenAI](https://github.com/Intuz-production/Automate-Expense-Approvals)

[See all of Intuz's free n8n templates](https://www.intuz.com/n8n-workflow-automation-templates/)

## About Intuz

<p align="center">
  <img alt="Intuz: your automation partner, one workflow at a time" src="https://github.com/user-attachments/assets/210f97fc-0fce-404a-b647-7dfe1302cd37" />
</p>

Intuz is a USA-based AI & workflow automation company with 16+ years of experience building custom AI-enabled workflow automations for SMBs and Enterprises, specializing in agentic AI, LLM integrations, and CRM/ERP sync across Healthcare, FinTech, eCommerce, Manufacturing, and Real Estate.

- [Free n8n workflow templates from Intuz](https://www.intuz.com/n8n-workflow-automation-templates/)
- [Intuz on n8n.io](https://n8n.io/creators/intuz/)
- [Workflow automation services](https://www.intuz.com/workflow-automation-services/)
- [AI consulting company](https://www.intuz.com/ai-transformation-services/)
- [Try n8n Cloud](https://n8n.partnerlinks.io/intuz)
- Email: [getstarted@intuz.com](mailto:getstarted@intuz.com)
- LinkedIn: [linkedin.com/company/intuz](https://www.linkedin.com/company/intuz/)

## Need a custom workflow?

[Talk to Intuz about a custom n8n or AI workflow](https://www.intuz.com/get-started/)
