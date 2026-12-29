# Lead follow-up (n8n)

A webhook checks and saves a new lead and confirms it by email. A daily schedule reminds you about leads still marked `new` after two days.

![flow](flow.png)

## Import

1. In n8n: Workflows, then Import from File, and pick the JSON.
2. Add your own SMTP credential to the email node. None is included.
3. Replace the example addresses and IDs with yours.
4. Test with sample data before you rely on it.

## Data table

Create a data table with these columns: name, email, message, status. Put its ID in every data table node.

## Use

Set a Header Auth credential on the webhook. After you answer a lead, change its status from `new` to anything else.
