```json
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
            "values":["1487333"]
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
    }},
    { "google_api": {
      "description":"Pull Pacing Dashboard partners.",
      "api": "displayvideo",
      "version": "v2",
      "auth": "service",
      "function": "partners.get",
      "iterate": false,
      "kwargs_remote": {
        "bigquery": {
          "auth": "service",
          "dataset": "pacing_dv360",
          "parameters": {
            "partners": "[1487333]"
          },
          "query": "SELECT CAST(partnerId AS STRING) partnerId FROM (SELECT DISTINCT * FROM UNNEST({partners}) AS partnerId)"
        }
      },
      "results": {
        "bigquery": {
          "auth": "service",
          "dataset": "pacing_dv360",
          "table": "DV360_Partners"
        }
      }
    }},
    { "google_api": {
      "description":"Pull Pacing Dashboard advertiser.",
      "api": "displayvideo",
      "version": "v2",
      "auth": "service",
      "function": "advertisers.list",
      "iterate": true,
      "kwargs_remote": {
        "bigquery": {
          "auth": "service",
          "dataset": "pacing_dv360",
          "query": "SELECT DISTINCT CAST(partnerId  AS STRING) partnerId FROM `DV360_Partners`"
        }
      },
      "results": {
        "bigquery": {
          "auth": "service",
          "dataset": "pacing_dv360",
          "table": "DV360_Advertisers"
        }
      }
    }},
    { "google_api": {
      "description":"Pull Pacing Dashboard campaigns.",
      "api": "displayvideo",
      "auth": "service",
      "function": "advertisers.campaigns.list",
      "version": "v2",
      "iterate": true,
      "kwargs_remote": {
        "bigquery": {
          "auth": "service",
          "dataset": "pacing_dv360",
          "query": "SELECT DISTINCT CAST(advertiserId AS STRING) AS advertiserId FROM `DV360_Advertisers`"
        }
      },
      "results": {
        "bigquery": {
          "auth": "service",
          "dataset": "pacing_dv360",
          "table": "DV360_Campaigns"
        }
      } 
    }},
    { "google_api": {
      "description":"Pull Pacing Dashboard insertion orders.",
      "skip":true,
      "api": "displayvideo",
      "version": "v2",
      "auth": "service",
      "function": "advertisers.insertionOrders.list",
      "iterate": true,
      "kwargs_remote": {
        "bigquery": {
          "auth": "service",
          "dataset": "pacing_dv360",
          "query": "SELECT DISTINCT CAST(advertiserId AS STRING) AS advertiserId FROM `DV360_Advertisers`"
        }
      },
      "results": {
        "bigquery": {
          "auth": "service",
          "dataset": "pacing_dv360",
          "table": "DV360_InsertionOrders"
        }
      }
    }},
    { "google_api": {
      "description":"Pull Pacing Dashboard line items.",
      "api": "displayvideo",
      "version": "v2",
      "auth": "service",
      "function": "advertisers.lineItems.list",
      "iterate": true,
      "kwargs_remote": {
        "bigquery": {
          "auth": "service",
          "dataset": "pacing_dv360",
          "query": "SELECT DISTINCT CAST(advertiserId AS STRING) AS advertiserId FROM `DV360_Advertisers`"
        }
      },
      "results": {
        "bigquery": {
          "auth": "service",
          "dataset": "pacing_dv360",
          "table": "DV360_LineItems"
        }
      }
    }},
    { "google_api": {
      "description":"Pull Pacing Dashboard inventory sources.",
      "api": "displayvideo",
      "version": "v2",
      "auth": "service",
      "function": "inventorySources.list",
      "iterate": true,
      "kwargs_remote": {
        "bigquery": {
          "auth": "service",
          "dataset": "pacing_dv360",
          "query": "SELECT DISTINCT CAST(advertiserId AS STRING) AS advertiserId FROM `DV360_Advertisers`"
        }
      },
      "results": {
        "bigquery": {
          "auth": "service",
          "dataset": "pacing_dv360",
          "table": "DV360_Inventory_Sources"
        }
      }
    }},
    { "bigquery": {
      "auth": "user",
      "from": {
        "query": "WITH 

CAMPAIGN_SETTINGS AS (
  SELECT
    C.advertiserId,
    C.campaignId,
    C.campaignFlight.plannedSpendAmountMicros / 1e6 AS Budget,
    DATE(C.campaignFlight.plannedDates.startDate.year,C.campaignFlight.plannedDates.startDate.month,C.campaignFlight.plannedDates.startDate.day) AS Start_Date,
    IFNULL(DATE(C.campaignFlight.plannedDates.endDate.year,C.campaignFlight.plannedDates.endDate.month,C.campaignFlight.plannedDates.endDate.day), CURRENT_DATE()) AS End_Date,    
  FROM `{dataset}.DV360_Campaigns` AS C
),

CAMPAIGN_PACING AS (
  SELECT
    'CAMPAIGN' AS Layer,
    C.*,
    'BUDGET_UNIT_CURRENCY' AS Units,
    ( SELECT AS STRUCT
        SUM(IF(RPD.Report_Day BETWEEN C.Start_Date AND C.End_Date, RPD.Total_Media_Cost_Advertiser_Currency, 0)) AS Inside,
        SUM(IF(RPD.Report_Day BETWEEN C.Start_Date AND C.End_Date, 0, RPD.Total_Media_Cost_Advertiser_Currency)) AS OutSide
      FROM `{dataset}.Report_Pacing_Dashboard` AS RPD
      WHERE C.campaignId=RPD.Campaign_Id
    ) AS Spend
  FROM CAMPAIGN_SETTINGS AS C
),

CAMPAIGN_SEGMENT_SETTINGS AS (
  SELECT
    C.advertiserId,
    C.campaignId,
    B.budgetUnit AS Units,
    B.externalBudgetSource AS Inheritance,
    CONCAT(B.displayName, ' - ', B.budgetId) AS Segment,
    B.budgetAmountMicros / 1e6 AS Budget,
    DATE(B.dateRange.startDate.year,B.dateRange.startDate.month,B.dateRange.startDate.day) AS Start_Date,
    IFNULL(DATE(B.dateRange.endDate.year,B.dateRange.endDate.month,B.dateRange.endDate.day), CURRENT_DATE()) AS End_Date,
  FROM `{dataset}.DV360_Campaigns` AS C, UNNEST(campaignBudgets) AS B
),

CAMPAIGN_SEGMENT_PACING AS (
  SELECT
    'CAMPAIGN SEGMENT' AS Layer,
    C.*,
    ( SELECT AS STRUCT
        SUM(IF(
          RPD.Report_Day BETWEEN C.Start_Date AND C.End_Date, 
          CASE 
            WHEN C.Units = 'BUDGET_UNIT_CURRENCY' THEN RPD.Total_Media_Cost_Advertiser_Currency
            WHEN C.Units = 'BUDGET_UNIT_IMPRESSIONS' THEN RPD.Billable_Impressions
            ELSE NULL
          END,
          0
        )) AS Inside,
        SUM(IF(
          RPD.Report_Day BETWEEN C.Start_Date AND C.End_Date,
          0,
          CASE 
            WHEN C.Units = 'BUDGET_UNIT_CURRENCY' THEN RPD.Total_Media_Cost_Advertiser_Currency
            WHEN C.Units = 'BUDGET_UNIT_IMPRESSIONS' THEN RPD.Billable_Impressions
            ELSE NULL
          END
        )) AS Outside
      FROM `{dataset}.Report_Pacing_Dashboard` AS RPD
      WHERE C.campaignId=RPD.campaign_Id # ADD JOIN ON Segment Name?
    ) AS Spend
  FROM CAMPAIGN_SEGMENT_SETTINGS AS C
),

INSERTIONORDER_SETTINGS AS (
  SELECT
    I.advertiserId,
    I.campaignId,
    I.insertionOrderId,
    I.budget.budgetUnit AS Units,
    I.budget.automationType AS Inheritance,
    B.description AS Segment,
    B.budgetAmountMicros / 1e6 AS Budget,
    DATE(B.dateRange.startDate.year,B.dateRange.startDate.month,B.dateRange.startDate.day) AS Start_Date,
    IFNULL(DATE(B.dateRange.endDate.year,B.dateRange.endDate.month,B.dateRange.endDate.day), CURRENT_DATE()) AS End_Date,
  FROM `{dataset}.DV360_InsertionOrders` AS I, UNNEST(budget.budgetSegments) AS B
),

INSERTIONORDER_PACING AS (
  SELECT
    'INSERTION ORDER' AS Layer,
    I.*,
    ( SELECT AS STRUCT
        SUM(IF(
          RPD.Report_Day BETWEEN I.Start_Date AND I.End_Date, 
          CASE 
            WHEN I.Units = 'BUDGET_UNIT_CURRENCY' THEN RPD.Total_Media_Cost_Advertiser_Currency
            WHEN I.Units = 'BUDGET_UNIT_IMPRESSIONS' THEN RPD.Billable_Impressions
            ELSE NULL
          END,
          0
        )) AS Inside,
        SUM(IF(
          RPD.Report_Day BETWEEN I.Start_Date AND I.End_Date,
          0,
          CASE 
            WHEN I.Units = 'BUDGET_UNIT_CURRENCY' THEN RPD.Total_Media_Cost_Advertiser_Currency
            WHEN I.Units = 'BUDGET_UNIT_IMPRESSIONS' THEN RPD.Billable_Impressions
            ELSE NULL
          END
        )) AS Outside
      FROM `{dataset}.Report_Pacing_Dashboard` AS RPD
      WHERE I.insertionOrderId=RPD.insertionOrder_Id
    ) AS Spend
  FROM INSERTIONORDER_SETTINGS AS I
),

LINEITEM_SETTINGS AS (
  SELECT
    L.advertiserId,
    L.campaignId,
    L.insertionOrderId,
    L.lineItemId,
    CONCAT(L.displayName, ' - ', L.lineItemId) AS Line_Item,
    NULL AS Segment,
    L.budget.budgetUnit AS Units,
    L.budget.budgetAllocationType AS Budgeting,
    L.budget.maxAmount / 1e6 AS Budget,
    L.flight.flightDateType AS Inheritance,
    DATE(L.flight.dateRange.startDate.year,L.flight.dateRange.startDate.month,L.flight.dateRange.startDate.day) AS start_date,
    IFNULL(DATE(L.flight.dateRange.endDate.year,L.flight.dateRange.endDate.month,L.flight.dateRange.endDate.day), CURRENT_DATE()) AS end_date,
  FROM `{dataset}.DV360_LineItems` AS L
),

LINEITEM_PACING AS (
  SELECT
    'LINE ITEM' AS Layer,
    L.*,
    ( SELECT AS STRUCT
        SUM(IF(
          RPD.Report_Day BETWEEN L.Start_Date AND L.End_Date, 
          CASE 
            WHEN L.Units = 'BUDGET_UNIT_CURRENCY' THEN RPD.Total_Media_Cost_Advertiser_Currency
            WHEN L.Units = 'BUDGET_UNIT_IMPRESSIONS' THEN RPD.Billable_Impressions
            ELSE NULL
          END,
          0
        )) AS Inside,
        SUM(IF(
          RPD.Report_Day BETWEEN L.Start_Date AND L.End_Date,
          0,
          CASE 
            WHEN L.Units = 'BUDGET_UNIT_CURRENCY' THEN RPD.Total_Media_Cost_Advertiser_Currency
            WHEN L.Units = 'BUDGET_UNIT_IMPRESSIONS' THEN RPD.Billable_Impressions
            ELSE NULL
          END
        )) AS Outside
      FROM `{dataset}.Report_Pacing_Dashboard` AS RPD
      WHERE L.lineItemId=RPD.lineItem_Id
    ) AS Spend
  FROM LINEITEM_SETTINGS AS L
),

LAYERS AS (
  SELECT 
    'CAMPAIGN' AS Layer,
    advertiserId,
    campaignId,
    CAST(NULL AS INT64) AS insertionOrderId,
    CAST(NULL AS STRING) AS Line_Item,
    CAST(NULL AS STRING) AS Segment,
    CAST(NULL AS STRING) AS Inheritance,
    CAST(NULL AS STRING) AS Budgeting,
    'BUDGET_UNIT_CURRENCY' AS Units,
    Start_Date,
    End_Date,
    Budget,
    Spend  
  FROM CAMPAIGN_PACING
  UNION ALL
  SELECT
    'CAMPAIGN SEGMENT' AS Layer,
    advertiserId,
    campaignId,
    CAST(NULL AS INT64) insertionOrderId,
    CAST(NULL AS STRING) AS Line_Item,
    Segment,
    Inheritance,
    CAST(NULL AS STRING) AS Budgeting,
    Units,
    Start_Date,
    End_Date,
    Budget,
    Spend
  FROM CAMPAIGN_SEGMENT_PACING
  UNION ALL 
  SELECT
    'INSERTION ORDER' AS Layer,
    advertiserId,
    campaignId,
    insertionOrderId,
    CAST(NULL AS STRING) AS Line_Item,
    Segment,
    Inheritance,
    CAST(NULL AS STRING) AS Budgeting,
    Units,
    Start_Date,
    End_Date,
    Budget,
    Spend
  FROM INSERTIONORDER_PACING
  UNION ALL
  SELECT
    'LINE ITEM' AS Layer,
    advertiserId,
    campaignId,
    insertionOrderId,
    Line_Item,
    CAST(NULL AS STRING) AS Segment,
    Inheritance,
    Budgeting,
    Units,
    Start_Date,
    End_Date,
    Budget,
    Spend
  FROM LINEITEM_PACING
)

SELECT
  Layer,
  CONCAT(A.displayName, ' - ', A.advertiserId) AS Advertiser,
  CONCAT(C.displayName, ' - ', C.campaignId) AS Campaign,
  CONCAT(I.displayName, ' - ', I.insertionOrderId) AS Insertion_Order,
  L.Line_Item,
  L.Segment,
  L.Inheritance,
  L.Budgeting,
  L.Start_Date,
  L.End_Date,
  L.Budget,
  L.Spend,
  DATE_DIFF(End_Date, Start_Date, DAY) AS Days,
  CASE
    WHEN Start_Date > CURRENT_DATE(A.generalConfig.timeZone) THEN 0
    WHEN End_Date < CURRENT_DATE(A.generalConfig.timeZone) THEN 1
    ELSE SAFE_DIVIDE(DATE_DIFF(CURRENT_DATE(), Start_Date, DAY), DATE_DIFF(End_Date, Start_Date, DAY))
  END AS Date_Percent,
  SAFE_DIVIDE(L.Spend.Inside, L.Budget) AS Spend_Inside_Percent,
  SAFE_DIVIDE(L.Spend.Outside, L.Budget) AS Spend_Outside_Percent,
FROM LAYERS AS L
LEFT JOIN `{dataset}.DV360_Advertisers` AS A
USING(advertiserId)
LEFT JOIN `{dataset}.DV360_Campaigns` AS C
USING(campaignId)
LEFT JOIN `{dataset}.DV360_InsertionOrders` AS I
USING(insertionOrderId)
;",
        "parameters": {
          "dataset": "pacing_dv360"
        }
      },
      "to": {
        "dataset": "pacing_dv360",
        "view": "Dashboard"
      }
    }}
  ]
}

```