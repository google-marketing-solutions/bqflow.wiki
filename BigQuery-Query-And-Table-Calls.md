# Overview

Usually after loading data for a solution some logic needs to occur in BigQuery for the workflow to connect to a dashboard or produce an API patch.  This is done through a VIEW or a TABLE.   Making this logic part of the workflow eases packaging, versus running a manual query using the BigQuery UI, although the latter would work just as well.

## BQ API Endpoints

Several endpoints exist in the BigQuery [bigquery.py](/google/bqflow/blob/main/bqflow/task/bigquery.py) helper:
  * __bigquery_run__ - Execute a query without expected return results.
  * __bigquery_values__ - Write explicit values to a table.
  * __bigquery_query_to_table__ - Execute a query and write results to table (shown below).
  * __bigquery_query_to_sheet__ - Execute a query and write results to sheet.
  * __bigquery_query_to_view__ - Execute a query and write results to view.
  * __bigquery_storage_to_table__ - Read from storage into a table.
  * __bigquery_table_from_sheet__ - Create a sheet linked table.
  * __bigquery_table_from_drive__ - Download Drive CSV files from file or folder path.

## Execution

```
python3 bqflow/run.py workflow.json -s $SERVICE_JSON -p $PROJECT_ID
```

## Workflow

```
{
  "tasks":[
    { "dataset":{
      "description":"Create a dataset for bigquery tables.",
      "auth":"user",
      "dataset":"my_bq"
    }},
    { "bigquery": {
      "auth": "user",
      "description":"Create simple view.",
      "from": {
        "query": "
          SELECT 'A' AS letter, 1 AS ones, false AS is_prime
          UNION ALL SELECT 'B', 2, true
          UNION ALL SELECT 'B', 3, true
          UNION ALL SELECT 'D', 4, false
          UNION ALL SELECT 'E', 5, true
          UNION ALL SELECT 'E', 6, false
        "
      },
      "to": {
        "dataset": "my_bq",
        "view": "BQ_View"
      }
    }},
    { "bigquery": {
      "auth": "user",
      "description":"Create simple view.",
      "from": {
        "query": "
          SELECT 'A' AS letter, 1 AS ones, false AS is_prime
          UNION ALL SELECT 'B', 2, true
          UNION ALL SELECT 'B', 3, true
          UNION ALL SELECT 'D', 4, false
          UNION ALL SELECT 'E', 5, true
          UNION ALL SELECT 'E', 6, false
        "
      },
      "to": {
        "dataset": "my_bq",
        "table": "BQ_Table"
      }
    }},
    { "bigquery":{
      "description":"Export to storage using SQL statement",
      "auth":"user",
      "run":{
        "query":"EXPORT DATA OPTIONS (
            uri = 'gs://bq_storage_example/*.csv',
            format = 'CSV',
            overwrite = true,
            header = true,
            field_delimiter = '|')
          AS (SELECT 'A' AS letter, 1 AS ones, false AS is_prime);
        "
      }
    }}
  ]
}
```