# CRM & Pipeline by Porter Metrics

See your HubSpot pipeline as it really is. Claude finds stalled deals, checks the forecast and shows which lead sources close, and updates records when you approve.

## What you can ask

- "How much pipeline do we have by stage?"
- "Which deals are stalled?"
- "Which lead sources close the most deals?"
- "Move the Acme deal to negotiation."
- "Compare win rate by owner."
- "Connect my HubSpot account."
- "Send this data to my Google Sheet every Monday."

## What is included

- **Commands:** `connect`, `performance`, `audit`, `report`, `export`, `stalled-deals` and `lead-sources`.
- **Skills:** hubspot reporting, hubspot audit and hubspot crm management, and Porter setup with blends, exports and reports.
- **Agents:** an analyst and a change reviewer. Neither of them changes anything.

## What it can do in your account

The plugin connects to Porter's server, which uses the official HubSpot API with the access you grant when you sign in. Through it, Claude can:

- **Read** contacts, companies, deals, tickets, pipelines and properties.
- **Create** contacts, companies, deals, tickets and notes.
- **Change** any property of those records, including the stage of a deal.
- **Delete** contacts, companies, deals and tickets. Deleting cannot be undone.
- **Create, change and delete** saved blends, scheduled exports and hosted reports in your Porter account.
- **Write** to the Google Sheet or BigQuery table you choose for an export.
- **Share** a report by link or by email with the people you name.
- **Send** to Porter a problem report, when you agree to it.

Claude asks before publishing, spending or deleting. You can keep approval on for every change in your connector settings.

## Data

Your questions go to Porter's server, and Porter queries the platform to answer them. The plugin installs no programs on your computer and has no hooks. To upload a file, Claude runs one short upload step that sends it to Porter or its file storage, and only for a file you choose. See the [privacy policy](https://portermetrics.com/en/privacy-policy/) and the [terms](https://portermetrics.com/en/tos/).

## Get started

```text
/plugin install porter-crm-pipeline --marketplace portermetrics/claude-porter-crm-pipeline-plugin
```

Sign in to Porter, or create your account there, and ask "connect my account". You need access to the HubSpot account you want to use.

Support: support@portermetrics.com
