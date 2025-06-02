```json
{
  "tasks":[
    {"dataset": {
      "auth": "service",
      "dataset": "CTV_Partner_Volume"
    }},
    { "google_api": {
      "description":"Pull my partners.",
      "api": "displayvideo",
      "version": "v3",
      "auth": "service",
      "function": "partners.list",
      "iterate": true,
      "kwargs": {},
      "results": {
        "bigquery": {
          "dataset": "CTV_Partner_Volume",
          "table": "DV360_Partners"
        }
      }
    }},
    { "dv_report": {
      "auth": "service",
      "delete":true,
      "timeout":60,
      "report": {
        "filters": {
          "FILTER_PARTNER": {
            "bigquery":{ 
              "query":"SELECT partnerId FROM `CTV_Partner_Volume.DV360_Partners`",
              "dataset": "CTV_Partner_Volume"
            }
          }
        },
        "body": {
          "metadata": {
            "title": "DV360 CTV Report",
            "format": "CSV",
            "dataRange": { "range": "LAST_90_DAYS" }
          },
          "params": {
            "filters": [
              { "type": "FILTER_COUNTRY", "value": "US" },
              { "type": "FILTER_COUNTRY", "value": "UM" },
              { "type": "FILTER_MEDIA_TYPE", "value": "1" }
            ],
            "groupBys": [
              "FILTER_MONTH",
              "FILTER_PARTNER_NAME",
              "FILTER_PARTNER",
              "FILTER_ADVERTISER_CURRENCY",
              "FILTER_EXCHANGE",
              "FILTER_EXCHANGE_ID",
              "FILTER_INVENTORY_SOURCE_NAME",
              "FILTER_INVENTORY_SOURCE_ID",
              "FILTER_PUBLISHER_PROPERTY",
              "FILTER_APP_URL",
              "FILTER_DEVICE_TYPE",
              "FILTER_DEVICE_MAKE",
              "FILTER_DEVICE_MODEL"
            ],
            "metrics": [
              "METRIC_BILLABLE_IMPRESSIONS",
              "METRIC_MEDIA_COST_ADVERTISER"
            ],
            "type": "STANDARD"
          },
          "schedule": {
            "frequency": "ONE_TIME"
          }
        }
      },
      "out": {
        "bigquery": {
          "dataset": "CTV_Partner_Volume",
          "table": "DV360_CTV_Report",
          "header": true,
          "schema":[
            { "name": "Month", "type": "STRING", "mode": "NULLABLE" },
            { "name": "Partner", "type": "STRING", "mode": "NULLABLE" },
            { "name": "Partner_Id", "type": "STRING", "mode": "NULLABLE" },
            { "name": "Advertiser_Currency", "type": "STRING", "mode": "NULLABLE" },
            { "name": "Exchange", "type": "STRING", "mode": "NULLABLE" },
            { "name": "Exchange_Id", "type": "STRING", "mode": "NULLABLE" },
            { "name": "Inventory_Source", "type": "STRING", "mode": "NULLABLE" },
            { "name": "Inventory_Source_Id", "type": "STRING", "mode": "NULLABLE" },
            { "name": "Publisher_Property", "type": "STRING", "mode": "NULLABLE" },
            { "name": "App_Url", "type": "STRING", "mode": "NULLABLE" },
            { "name": "Device_Type", "type": "STRING", "mode": "NULLABLE" },
            { "name": "Device_Make", "type": "STRING", "mode": "NULLABLE" },
            { "name": "Device_Model", "type": "STRING", "mode": "NULLABLE" },
            { "name": "Billable_Impressions", "type": "FLOAT", "mode": "NULLABLE" },
            { "name": "Media_Cost_Advertiser_Currency", "type": "FLOAT", "mode": "NULLABLE" }
          ]
        }
      }
    }},
    { "bigquery": {
      "auth": "service",
      "from": {
        "query": "
          SELECT
            *,
            ARRAY(
              SELECT Keyword 
              FROM UNNEST(SPLIT(LOWER(REGEXP_REPLACE(App_URL, r'[^a-zA-Z0-9]+', ' ')), ' ')) AS Keyword 
              WHERE LENGTH(Keyword) > 1 AND Keyword != ' '
            ) AS App_Keywords,
            ARRAY(
              SELECT Keyword
              FROM UNNEST(SPLIT(LOWER(REGEXP_REPLACE(Inventory_Source, r'[^a-zA-Z0-9]+', ' ')), ' ')) AS Keyword 
              WHERE LENGTH(Keyword) > 1 AND Keyword != ' '
            ) AS Inventory_Keywords,
          FROM (
            SELECT 
              Partner_Id AS Partner, 
              CONCAT(Exchange, ' - ', Exchange_Id) AS Exchange,
              CONCAT(Inventory_Source, ' - ', Inventory_Source_Id) AS Inventory_Source,
              App_URL,
              SUM(IF(Device_Type IN ('Tablet', 'Desktop', 'Smart Phone'), Media_Cost_Advertiser_Currency, 0)) AS NON_CTV_Cost,
              SUM(IF(Device_Type IN ('Connected TV', 'Set Top Box'), Media_Cost_Advertiser_Currency, 0)) AS CTV_Cost,
              SUM(Media_Cost_Advertiser_Currency) AS Total_Cost
            FROM `CTV_Breakdown.DV360_CTV_Report`
            GROUP BY 1,2,3,4
          )
        "
      },
      "to": {
        "dataset": "CTV_Partner_Volume",
        "view": "Dashboard"
      }
    }}
  ]
}
```