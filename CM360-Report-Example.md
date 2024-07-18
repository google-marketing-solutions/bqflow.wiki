## Overview

A client needed to evaluate the performance of CM360 campaigns over the past 30 days on a continuous basis using a dashboard. By setting up the following workflow using the Vm method outlined in the README, the client was able to add custom logic in BigQuery, combine the data, and attach it to a dashboard.

## CM360 Report Endpoints

The [reporting API for CM360](https://developers.google.com/doubleclick-advertisers/rest/v4/reports) takes many combinations of parameters.  In this case the workflow first creates the reports.  Then in the las step attempts to download the reports. These can be combined into a single call by moving the __out__ part up to the first task.

  * If the reports already exists, the first two steps are not performed, hence the reference by NAME instead of ID.
  * The client set these up to run twice a day, so if the report did not complete in the first cycle, it will be downloaded later.
  * The identifiers could also been passed in as a BigQuery query.
  * For additional options including timeouts and deletes, see the [dv_api.py](/google/bqflow/blob/main/bqflow/task/dv_report.py) task. 

## Helper Tool

Pull CM360 Report information directly from the API using a __cm.py__ inside BQFlow. We built this to make it easier to pull reports and add them to workflows. Uses include:

1. Use the [CM360 UI](https://campaignmanager.google.com/reporting/) to build the report then pull it in as a task.
1. Pull another persons report and integrate it into your workflow.
1. Pull the schema for a report.
1. Examine the data in the most recent report run.

```
python cm.py -h
usage: cm.py [-h] [--user USER] [--service SERVICE] --account ACCOUNT [--report REPORT] [--schema SCHEMA] [--sample SAMPLE] [--files FILES] [--list] [--task TASK]

Command line to help debug CM reports and build reporting tools.

Examples:
  To get list of reports: python cm.py --account [id] --list -u [user credentials path]
  To get report: python cm.py --account [id] --report [id] -u [user credentials path]
  To get report files: python cm.py --account [id] --files [id] -u [user credentials path]
  To get report sample: python cm.py --account [id] --sample [id] -u [user credentials path]
  To get report schema: python cm.py --account [id] --schema [id] -u [user credentials path]

optional arguments:
  -h, --help            show this help message and exit
  --user USER, -u USER  Path to USER credentials json file.
  --service SERVICE, -s SERVICE
                        Path to SERVICE credentials json file.
  --account ACCOUNT     Account ID to use to pull the report.
  --report REPORT       Report ID to pull JSON definition.
  --schema SCHEMA       Report ID to pull achema definition.
  --sample SAMPLE       Report ID to pull sample data.
  --files FILES         Report ID to pull file list.
  --list                List reports.
  --task TASK           Report ID to pull task definition.
```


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