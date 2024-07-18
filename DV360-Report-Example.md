## Overview

A client needed to evaluate the performance of DV360 campaigns over the past 30 days on a continuous basis using a dashboard. By setting up the following workflow using the Vm method outlined in the README, the client was able to add custom logic in BigQuery, combine the data, and attach it to a dashboard.

We __strongly recommend adding a schema definition__ to ensure a consistent schema between report pulls.  If a schema is not provided, BigQuery will attempt to guess the schema, sometimes this causes field types to change.  Use the __Helper Tool__ described below to get the report schema.

## DV360 Report Endpoints

The [reporting API for DV360](https://developers.google.com/bid-manager/release-notes) takes many combinations of parameters.  In this case the workflow first creates the reports.  Then in the last two steps attempts to download the reports.

  * If the reports already exists, the first two steps are not performed, hence the reference by NAME instead of ID.
  * The client set these up to run twice a day, so if the report did not complete in the first cycle, it will be downloaded later.
  * The identifiers could also been passed in as a BigQuery query.
  * For additional options including timeouts and deletes, see the [dv_api.py](/google/bqflow/blob/main/bqflow/task/dv_report.py) task. 

## Helper Tool

Pull DV360 Report information directly from the API using a __dv.py__ inside BQFlow. We built this to make it easier to pull reports and add them to workflows. Uses include:

1. Use the [DV360 UI](https://displayvideo.google.com/ng_nav/reporting) to build the report then pull it in as a task.
1. Pull another persons report and integrate it into your workflow.
1. Pull the schema for a report.
1. Examine the data in the most recent report run.

```
python dv.py -h
usage: dv.py [-h] [--user USER] [--service SERVICE] [--report REPORT] [--schema SCHEMA] [--sample SAMPLE] [--list] [--task TASK]

Command line to help debug DV360 reports and build reporting tools.

Examples:
  To get list of reports: python dv.py --list -u [user credentials path]
  To get report json: python dv.py --report [id] -u [user credentials path]
  To get report schema: python dv.py --schema [id] -u [user credentials path]
  To get report sample: python dv.py --sample [id] -u [user credentials path]

optional arguments:
  -h, --help            show this help message and exit
  --user USER, -u USER  Path to USER credentials json file.
  --service SERVICE, -s SERVICE
                        Path to SERVICE credentials json file.
  --report REPORT       report ID to pull json definition
  --schema SCHEMA       report ID to pull schema format
  --sample SAMPLE       report ID to pull sample data
  --list                list reports
  --task TASK           report ID to pull json task
```


## Execution

```
python3 bqflow/run.py workflow.json -s $SERVICE_JSON -p $PROJECT_ID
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
      "documentation":"https://developers.google.com/bid-manager/release-notes",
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