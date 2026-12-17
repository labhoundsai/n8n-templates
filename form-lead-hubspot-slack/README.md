# Form lead to HubSpot and Slack (n8n)

![n8n run of the form lead workflow: the lead is checked, saved to HubSpot and posted to Slack successfully](workflow-run.png)

A form posts a lead to an n8n webhook. The workflow drops obvious spam, validates the fields, creates or updates a HubSpot contact, saves the enquiry as a note and posts it to Slack. A second workflow alerts Slack when a run fails.

Last tested December 8, 2026: n8n 3.4.4 (self-hosted), HubSpot free CRM, Slack free. Test data was sent with curl.
Full write-up with results and screenshots: https://labhounds.com/n8n-form-to-hubspot-slack/

## Files
- `workflow.json`: the main workflow
- `error-alert.json`: posts to Slack when a run fails
- `slack-app-manifest.json`: create your Slack app from this

No keys are stored in any file.

## Setup
1. HubSpot: create a Service Key (Development > Keys > Service keys) with `crm.objects.contacts.read` and `crm.objects.contacts.write`.
2. Slack: create an app from `slack-app-manifest.json`, install it, copy the bot token and Signing Secret.
3. In n8n, add a HubSpot app token credential (paste the Service Key) and a Slack API credential.
4. Import both workflows. Attach the credentials (the HubSpot one on both the contact and note steps) and set your Slack channel (default `#new-leads`).
5. Publish the error alert, then select it in the main workflow under Settings > Error workflow. Publish the main workflow.

## Form fields (JSON POST to `/webhook/form-lead`)
`name`, `email`, `message` (required), `source` (optional), and a hidden field `website` that must stay empty (spam trap).

## Before you use it on a live form
Run n8n on an always-on server and add Cloudflare Turnstile or similar. Neither was part of our test. The failure alert uses Slack, so it cannot arrive if Slack is down.
