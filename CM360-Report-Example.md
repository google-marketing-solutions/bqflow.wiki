## Overview

A client needed to evaluate the performance of CM360 campaigns over the past 30 days on a continuous basis using a dashboard. By setting up the following workflow using the Vm method outlined in the README, the client was able to add custom logic in BigQuery, combine the data, and attach it to a dashboard.

The CM360 handler __automatically detects the schema__ for the report, you __DO NOT NEED__ to specify a schema. If you supply a schema parameter inside __bigquery__, it will be used instead of the automated detection.

## CM360 Report Endpoints

The [reporting API for CM360](https://developers.google.com/doubleclick-advertisers/rest/v4/reports) takes many combinations of parameters.  In this case the workflow first creates the reports.  Then in the las step attempts to download the reports. These can be combined into a single call by moving the __out__ part up to the first task.

  * If the reports already exists, the first two steps are not performed, hence the reference by NAME instead of ID.
  * The client set these up to run twice a day, so if the report did not complete in the first cycle, it will be downloaded later.
  * The identifiers could also been passed in as a BigQuery query.
  * For additional options including timeouts and deletes, see the [cm_api.py](/google/bqflow/blob/main/bqflow/task/cm_report.py) task. 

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
  "tasks":[
    { "dataset":{
      "description":"Create a dataset for tables.",
      "hour":[4],
      "auth":"user",
      "dataset":"my_cm360"
    }},
    { "cm_report": {
      "description":"Create and pull a CM report.",
      "documentation":"https://developers.google.com/doubleclick-advertisers/rest/v4/reports",
      "auth": "user",
      "report": {
        "name": "BQFlow Test Report",
        "account": "7480",
        "body": {
          "criteria": {
            "dateRange": { "relativeDateRange": "LAST_7_DAYS" },
            "dimensions": [
              { "kind": "dfareporting#sortedDimension", "name": "date" },
              { "kind": "dfareporting#sortedDimension", "name": "advertiserId" },
              { "kind": "dfareporting#sortedDimension", "name": "campaignId" },
              { "kind": "dfareporting#sortedDimension", "name": "platformType" }
            ],
            "metricNames": [
              "impressions",
              "mediaCost"
            ]
          },
          "delivery": {
            "emailOwner": false
          },
          "format": "CSV",
          "schedule": {
            "active": true,
            "every": 10,
            "expirationDate": "2024-05-24",
            "repeats": "WEEKLY",
            "repeatsOnWeekDays": [ "MONDAY" ],
            "startDate": "2023-05-25",
            "timezone": "America/New_York"
          },
          "type": "STANDARD"
        }
      },
      "out": {
        "bigquery": {
          "auth": "user",
          "dataset": "my_cm360",
          "table": "CM360_Report"
        }
      }
    }}
  ]
}
``` 