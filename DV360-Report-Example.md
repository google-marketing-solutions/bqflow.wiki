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
      "description":"Create my dataset.",
      "auth": "service",
      "dataset": "my_dv360"
    }},
    { "dbm":{
      "description":"Create DV Report: My - Invalid",
      "auth":"service",
      "report":{
        "filters": {
          "FILTER_PARTNER": {
            "single_cell":true,
            "values":["12345"]
          }
        },
        "body":{
          "metadata": {
            "title": "My - Invalid",
            "dataRange": { "range":"LAST_30_DAYS" },
            "format": "CSV"
          },
          "params": {
            "type": "STANDARD",
            "filters": [],
            "groupBys": [
              "FILTER_ADVERTISER_CURRENCY",
              "FILTER_ADVERTISER",
              "FILTER_MEDIA_PLAN"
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
    { "dbm":{
      "description":"Create DV Report: My - Inventory",
      "auth":"service",
      "report":{
        "filters": {
          "FILTER_PARTNER": {
            "single_cell":true,
            "values":["12345"]
          }
        },
        "body":{
          "metadata": {
            "title": "My - Inventory",
            "dataRange": { "range":"LAST_30_DAYS" },
            "format": "CSV"
          },
          "params": {
            "type": "STANDARD",
            "filters": [],
            "groupBys": [
              "FILTER_ADVERTISER_CURRENCY",
              "FILTER_ADVERTISER",
              "FILTER_INVENTORY_SOURCE_ID",
              "FILTER_INVENTORY_COMMITMENT_TYPE",
              "FILTER_INVENTORY_DELIVERY_METHOD",
              "FILTER_INVENTORY_SOURCE_TYPE",
              "FILTER_PUBLIC_INVENTORY"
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
    { "dbm":{
      "description":"Fetch DV Report: My - Invalid",
      "auth":"service",
      "report":{
        "name":"My - Invalid"
      },
      "out":{
        "bigquery":{
          "auth":"service",
          "dataset":"my_dv360",
          "table":"Report_My_Invalid",
          "schema":[
            { "name": "Advertiser_Currency", "type": "STRING" },
            { "name": "Advertiser_Id", "type": "INTEGER" },
            { "name": "Campaign_Id", "type": "INTEGER" },
            { "name": "Billable_Impressions", "type": "FLOAT" },
            { "name": "Invalid_Impressions", "type": "FLOAT" }
          ],
          "header":true
        }
      }
    }},
    { "dbm":{
      "description":"Fetch DV Report: My - Inventory",
      "auth":"service",
      "report":{
        "name":"My - Inventory"
      },
      "out":{
        "bigquery":{
          "auth":"service",
          "dataset":"my_dv360",
          "table":"Report_My_Inventory",
          "schema":[
            { "name": "Advertiser_Currency", "type": "STRING" },
            { "name": "Advertiser_Id", "type": "INTEGER" },
            { "name": "Inventory_Source_Id", "type": "INTEGER", "mode": "NULLABLE" },
            { "name": "Inventory_Commitment", "type": "STRING" },
            { "name": "Inventory_Delivery_Method", "type": "STRING" },
            { "name": "Inventory_Source_Type", "type": "STRING" },
            { "name": "Public_Inventory", "type": "STRING" },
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