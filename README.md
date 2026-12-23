# Customer Health Alert Automation (Make.com + HubSpot)

An automated early-warning workflow: when a customer's health score drops below 60, the CSM gets an alert email and a follow-up task in the CRM, and the customer is marked so the same alert is never sent twice.

> **Self-initiated project on fictional sample data.** All company names, people and figures are made up. This is not client or employer work.

## The business question

A Customer Success team at a fictional insurance-software company manages 28 active customers. It wants to know:

1. How can at-risk customers be spotted automatically, instead of by checking a spreadsheet?
2. How can each warning turn into an action with an owner and a due date?
3. How can the team see which renewals are coming up, and how much revenue is realistically at stake?

## The data

A Google Sheet with one row per active customer, built from the same fictional portfolio as my [Power BI dashboard](https://github.com/tansaras08/cs-health-dashboard-powerbi) and [SQL analysis](https://github.com/tansaras08/cs-sql-analysis) projects: segment, CSM, renewal date, ARR, December adoption, NPS and open support tickets.

Each customer gets a **health score out of 100**:

| Ingredient | Weight | Why it matters |
|---|---|---|
| Adoption % in December | 50% | Are people actually using the product? |
| NPS × 10 | 30% | Is the customer happy? |
| Support: 100, minus 25 for each open ticket | 20% | Is something broken for them? |

In Google Sheets: `=ROUND(0.5*Adoption + 0.3*NPS*10 + 0.2*MAX(0, 100-25*OpenTickets))`

The sheet is in the [data](data) folder as a CSV file.

## What I built

**1. An alert workflow in Make.com (four modules)**

| Step | Module | What it does |
|---|---|---|
| 1 | Google Sheets: Search Rows | Finds customers with a health score below 60 whose **Alert Sent** column is still empty |
| 2 | Gmail: Send an email | Sends the CSM an alert with the customer's score, adoption, NPS, open tickets, renewal date and ARR |
| 3 | HubSpot CRM: Create a Task | Creates a high-priority follow-up task, due two days later |
| 4 | Google Sheets: Update a Row | Writes **Yes** in Alert Sent, so the customer is not alerted again |

A filter stops the workflow when no customer needs an alert, so nothing empty is sent.

**2. A renewal pipeline in HubSpot CRM**

Five stages with win probabilities: Renewal due (20%), Health check done (40%), Proposal sent (60%), Renewed and Churned. The nine customers renewing soonest are tracked as deals, so HubSpot shows a weighted forecast for each stage.

**Tools:** Make.com, Google Sheets, Gmail, HubSpot CRM (free)

## Screenshots

**The workflow in Make.com.** Search Rows, the alert email, the HubSpot task and the sheet update.

![Make.com scenario](images/01_make_scenario.png)

**An alert email** as the CSM receives it.

![Alert email](images/02_alert_email.png)

**The sheet after a run.** At-risk customers are marked Yes, so they are not alerted twice.

![Health scores after the run](images/03_health_scores_after.png)

**The follow-up tasks** created in HubSpot, one for each at-risk customer.

![HubSpot tasks](images/05_hubspot_tasks.png)

**The renewal pipeline** in HubSpot, with total and weighted amounts for each stage.

![HubSpot renewal pipeline](images/04_hubspot_renewal_pipeline.png)

## Key findings

| Finding | What it means for the CS team |
|---|---|
| **6 of 28 active customers score below 60** (scores 41 to 59): Brightshield, Crescent, Lotus Health Cover, Coastal Shield, Orchid and Pebble Creek. | The same six customers whose adoption fell sharply in my dashboard project, so the score agrees with the earlier analysis. |
| **One run sent 6 alerts and created 6 tasks; customers already marked Yes were not alerted again.** | Every at-risk customer gets exactly one alert and one owner, without repeat emails. |
| **$1.22M of renewals are in the pipeline, but the weighted forecast is $517K.** Most of the gap sits in the earliest stage, where all six at-risk customers are. | Moving those six forward is where the CS team's time matters most. |

## What I learned

- How to design a simple health score and choose weights that reflect what matters to a CSM.
- How to connect several SaaS tools into one workflow, map data between them, and test it step by step.
- Why a workflow needs a "no repeat" check and a stop for empty results before it can run on a schedule.
- How a CRM pipeline with win probabilities turns a list of renewals into a forecast.

## Files in this repository

| Folder | Contents |
|---|---|
| [data](data) | The customer health score sheet (CSV) |
| [images](images) | Screenshots of the workflow, an alert email, the sheet after a run, and HubSpot |
