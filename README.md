# Dashboard - Instantly Campaign Analytics

## Overview

This automation **pulls email campaign performance data from Instantly and logs it to a Google Sheet every 12 hours**. It tracks key metrics like total leads, contacts made, emails read, replies received, bounces, and unsubscribes for a specific campaign. This gives you a running dashboard of your outreach performance without manually checking Instantly.

## How It Works

```
Schedule (every 12h) -> Instantly API (campaign summary) -> Clean Data -> Google Sheets (append)
```

### Workflow Diagram

```mermaid
flowchart TD
    A["Schedule Trigger\nEvery 12 hours"] --> B["Instantly API\nGet campaign summary"]
    B --> C["Clean Data\nRemove campaign_id"]
    C --> D["Google Sheets\nAppend metrics"]

    style A fill:#1B3A4B,color:#fff
    style B fill:#2C5F7C,color:#fff
    style C fill:#3D5A80,color:#fff
    style D fill:#274C36,color:#fff
```

### Workflow Steps

1. **Schedule Trigger** - Runs automatically every 12 hours.
2. **Instantly API** - Calls the Instantly analytics endpoint to get the campaign summary including total leads, in progress, contacted, read, replied, bounced, unsubscribed, and completed counts.
3. **Clean Data** - Removes the campaign_id field from the output to keep the sheet clean.
4. **Google Sheets** - Appends the metrics as a new row in the Dashboard spreadsheet, building a historical record of campaign performance over time.

## Tracked Metrics

- Campaign name
- Total leads
- In progress
- Skipped
- Contacted
- Not yet contacted
- Leads who read
- Leads who replied
- Bounced
- Unsubscribed
- Completed

## Nodes

| Node | Type |
|------|------|
| Schedule Trigger | Schedule (every 12 hours) |
| HTTP Request | HTTP Request (Instantly API) |
| Code | JavaScript (clean data) |
| Append or update row in sheet | Google Sheets (append) |

## Integrations

- **Instantly** - Email campaign analytics source
- **Google Sheets** - Dashboard data storage

## Setup

1. Import `Dashboard.json` into your n8n instance.
2. Update the Instantly API key and campaign ID in the HTTP Request node.
3. Update the Google Sheets document ID to point to your dashboard spreadsheet.
4. Update Google Sheets credentials.
5. Activate the workflow to start collecting data every 12 hours.
