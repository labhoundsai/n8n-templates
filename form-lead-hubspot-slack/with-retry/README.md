# Form lead to HubSpot and Slack, with a retry queue (n8n)

A newer build of the lead workflow in the folder above, with a queue for failed Slack messages. The form fields are the same, but some steps have different names. If Slack fails, the lead is already in HubSpot, the form still gets "ok", and a second workflow sends the Slack message later.

Last tested December 23, 2026: n8n 3.7.5 (self-hosted), HubSpot free CRM, Slack. Made-up leads sent with curl. Lost Slack replies and an n8n crash were tested in a separate n8n with a fake Slack.
Full write-up: https://labhounds.com/n8n-form-to-hubspot-slack/

## Files
- `workflow.json`: receives the lead, saves it to HubSpot, posts to Slack, and saves the message if Slack fails
- `retry-failed-slack.json`: runs every 15 minutes and sends the saved messages

No keys are stored in either file.

If HubSpot itself is down, the form gets HTTP 503 so the visitor knows to try again.

## What happens when Slack fails
| Slack's answer | What the workflow does |
|---|---|
| A clear no (wrong channel, rate limit, connection refused) | Keeps the message and tries again every 15 minutes. The Slack text starts with "Delayed:" |
| Unclear (dropped connection, timeout, 504, or n8n stopped mid-send) | Sends it once more, starting with "Possible duplicate:". If that is unclear too, it marks the message "check" and emails you |

## Setup
1. Create the HubSpot and Slack credentials as described in the README one folder up. You also need an SMTP credential in n8n for the emails.
2. Import both files.
3. In `retry-failed-slack`: attach your Slack and SMTP credentials, set the channel in **Post in Slack** (default `#new-leads`), and set the From and To addresses in both email steps.
4. Run **Run once: create the table** by hand, once. It creates the data table `slack_retry_queue`.
5. In `workflow`: attach the HubSpot credential (contact and note steps), Slack and SMTP. Set your channel in **Set your values** and the addresses in **Email: message not saved**.
6. Publish both workflows. Unpublish any other workflow that uses the path `form-lead`.

## Limits
- At most 20 saved messages are sent per run.
- We have not tested a real Slack outage, or n8n stopping during the very first Slack message. In that second case nothing is saved for a retry.
- Leads are kept in the table as text until they are sent. Messages marked "check" stay there until you delete them.
- If only the HubSpot note step fails, the contact is still saved and the lead still goes to Slack, but nobody is told the note is missing. Not tested.
- Not tested on a live public form.
