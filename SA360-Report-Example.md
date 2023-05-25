## Overview

Need to pull [SA360 Reports](https://developers.google.com/search-ads/v2/reference/reports) in bulk, this is the workflow that does it.  It even lets you specify multiple agencies in a single pull.
 
## DV360 Report Endpoints

This workflow uses the [requests API for SA360](https://developers.google.com/search-ads/v2/reference/reports/request), it provides the following interface:

  * They **body** tag is exactly the same as the [API Request Body](https://developers.google.com/search-ads/v2/reference/reports/request#request-body) definition.
  * For convenience, you can also specify [look back windows](https://github.com/google/bqflow/blob/main/bqflow/util/sa_api.py#L123) instead of absolute dates.
  * For convenience, you can specify multiple **reportScopes** instead of the single [Report Scope](https://developers.google.com/search-ads/v2/reference/reports/request#request-body) provided by the API, all fields are compatible so you can scope each **reportScopes** entry report to different levels or all the same. Multiple report data in one task is aggregated into a single table.
  * Agency level pulls are supported.
  * The BigQuery schema is automatically generated.
 
## Execution

```
python3 bqflow/bqflow/run.py workflow.json -s $SERVICE_JSON -p $PROJECT_ID
```


## Execution

```
{
  "tasks": [
    { "dataset": {
       "description":"Create Test dataset.",
       "auth": "user",
       "dataset": "test_sa360"
    }},
    { "sa_report":{
      "description":"Test.",
      "auth":"user",
      "body":{
        "reportType": "campaign",
        "reportScopes": [
          {
            "agencyId": "20100000000000001"
          },
          {
            "agencyId": "20200000000000002"
          }
        ],
        "columns": [
          { "columnName": "agency" },
          { "columnName": "agencyId" },
          { "columnName": "advertiser" },
          { "columnName": "advertiserId" }
        ],
        "relativeTimeRange" : "LAST_30_DAYS",
        "downloadFormat": "csv",
        "maxRowsPerFile": 6000000,
        "statisticsCurrency": "agency",
        "verifySingleTimeZone": "false",
        "includeRemovedEntities": "false"
      },
      "out":{
        "bigquery":{
          "auth":"user",
          "dataset":"test_sa360",
          "table":"Report_Test_SA360",
          "header":true
        }
      }
    }}
  ]
}

```