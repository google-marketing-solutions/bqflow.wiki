## Overview

A client needed to evaluate the performance of DV360 campaigns over the past 30 days on a continuous basis using a dashboard. By setting up the following workflow using the Vm method outlined in the README, the client was able to add custom logic in BigQuery, combine the data, and attach it to a dashboard.

## DV360 Report Endpoints

The [reporting API for DV360](https://developers.google.com/bid-manager/release-notes) takes many combinations of parameters.  In this case the workflow first creates the reports.  Then in the last two steps attempts to download the reports.

  * If the reports already exists, the first two steps are not performed, hence the reference by NAME instead of ID.
  * The client set these up to run twice a day, so if the report did not complete in the first cycle, it will be downloaded later.
  * The identifiers could also been passed in as a BigQuery query.
  * For additional options including timeouts and deletes, see the [dv_api.py](/google/bqflow/blob/main/bqflow/task/dv_report.py) task. 
 
## Execution

```
python3 bqflow/bqflow/run.py workflow.json -s $SERVICE_JSON -p $PROJECT_ID
```

## Workflow

```
{
  "tasks": [
    { "dataset": {
      "description":"Create pacing dataset.",
      "auth": "service",
      "dataset": "pacing_dv360"
    }},
    { "dv_report":{
      "description":"Create Pacing Dashboard Report",
      "auth":"service",
      "report":{
        "filters": {
          "FILTER_PARTNER": {
            "single_cell":true,
            "values":["1234"]
          }
        },
        "body":{
          "metadata": {
            "title": "Pacing Dashboard Report",
            "dataRange": { "range":"LAST_90_DAYS" },
            "format": "CSV"
          },
          "params": {
            "type": "STANDARD",
            "filters": [],
            "groupBys": [
              "FILTER_DATE",
              "FILTER_ADVERTISER_CURRENCY",
              "FILTER_ADVERTISER",
              "FILTER_MEDIA_PLAN",
              "FILTER_INSERTION_ORDER",
              "FILTER_LINE_ITEM"
            ],
            "metrics": [
              "METRIC_BILLABLE_IMPRESSIONS",
              "METRIC_TOTAL_MEDIA_COST_ADVERTISER"
            ],
            "options": {
              "includeOnlyTargetedUserLists": false
            }
          }
        }
      }
    }},
    { "dv_report":{
      "description":"Fetch Pacing Dashboard Report",
      "auth":"service",
      "report":{
        "name":"Pacing Dashboard Report"
      },
      "out":{
        "bigquery":{
          "auth":"service",
          "dataset":"pacing_dv360",
          "table":"Report_Pacing_Dashboard",
          "schema":[
            { "name": "Report_Day", "type": "DATE" },
            { "name": "Advertiser_Currency", "type": "STRING" },
            { "name": "Advertiser_Id", "type": "INTEGER" },
            { "name": "Campaign_Id", "type": "INTEGER" },
            { "name": "InsertionOrder_Id", "type": "INTEGER" },
            { "name": "LineItem_Id", "type": "INTEGER" },
            { "name": "Billable_Impressions", "type": "FLOAT" },
            { "name": "Total_Media_Cost_Advertiser_Currency", "type": "FLOAT" }
          ],
          "header":true
        }
      }
    }}
  ]
}
``` 