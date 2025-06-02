```json
{
  "tasks": [
    { "dataset": {
      "description":"Create dataset.",
      "auth": "user",
      "dataset": "DV360_Auto_Target"
    }},
    { "bigquery":{
      "description":"Create the exchange mapping table.",
      "auth":"user",
      "run":{
        "query":"
          CREATE TABLE IF NOT EXISTS `DV360_Auto_Target.DV360_Exchange_Mapping` (
            ExchangeId INTEGER NOT NULL,
            TargetingId STRING NOT NULL,
            Exchange STRING NOT NULL
          )
          OPTIONS (
            description = 'Lookup table for DV360 exchange IDs, targeting IDs, and enum names'
          );

          INSERT INTO `DV360_Auto_Target.DV360_Exchange_Mapping` (ExchangeId, TargetingId, Exchange) VALUES
            (1, '6000', 'EXCHANGE_GOOGLE_AD_MANAGER'),
            (2, '6001', 'EXCHANGE_RIGHT_MEDIA'),
            (3, '0', 'EXCHANGE_ADECN'),
            (4, '6002', 'EXCHANGE_ADBRITE'),
            (5, '6003', 'EXCHANGE_ADMELD'),
            (6, '6004', 'EXCHANGE_PUBMATIC'),
            (7, '6005', 'EXCHANGE_MOCK_EXCHANGE'),
            (8, '6006', 'EXCHANGE_RUBICON'),
            (9, '6007', 'EXCHANGE_OPENX'),
            (10, '6008', 'EXCHANGE_APPNEXUS'),
            (11, '6009', 'EXCHANGE_IMPROVE_DIGITAL'),
            (12, '6010', 'EXCHANGE_CONTEXTWEB'),
            (13, '6011', 'EXCHANGE_CASALE_MEDIA'),
            (14, '6012', 'EXCHANGE_ADJUG'),
            (15, '0', 'EXCHANGE_ADIFY'),
            (16, '6013', 'EXCHANGE_ADMETA'),
            (17, '6014', 'EXCHANGE_ADAPTV'),
            (18, '0', 'EXCHANGE_LIFTDNA'),
            (19, '6015', 'EXCHANGE_BRIGHTROLL'),
            (20, '6016', 'EXCHANGE_MOPUB'),
            (21, '6017', 'EXCHANGE_SPOTXCHANGE'),
            (22, '6018', 'EXCHANGE_HULU'),
            (23, '6019', 'EXCHANGE_ADSCALE'),
            (24, '0', 'EXCHANGE_RIGHT_MEDIA_NON_RTB'),
            (25, '6020', 'EXCHANGE_LIVERAIL'),
            (26, '6021', 'EXCHANGE_TANX'),
            (27, '6022', 'EXCHANGE_NEXAGE'),
            (28, '6023', 'EXCHANGE_REVENUEMAX'),
            (29, '6024', 'EXCHANGE_YIELD_ONE'),
            (30, '6025', 'EXCHANGE_LIJIT'),
            (31, '6026', 'EXCHANGE_MICROAD'),
            (32, '6027', 'EXCHANGE_YANDEX'),
            (33, '6028', 'EXCHANGE_FBX'),
            (34, '6029', 'EXCHANGE_YIELDLAB'),
            (35, '6030', 'EXCHANGE_PLATFORMID'),
            (36, '6031', 'EXCHANGE_ADTECH'),
            (37, '6032', 'EXCHANGE_SMARTCLIP'),
            (38, '6033', 'EXCHANGE_BIDSWITCH'),
            (39, '6034', 'EXCHANGE_XBID_PUBLISHER'),
            (40, '6035', 'EXCHANGE_BEANSTOCK'),
            (41, '6036', 'EXCHANGE_TREMOR_VIDEO'),
            (42, '6037', 'EXCHANGE_STICKYXCHANGE'),
            (43, '6038', 'EXCHANGE_GENIEE'),
            (44, '6039', 'EXCHANGE_ADFOX'),
            (46, '6040', 'EXCHANGE_IBILLBOARD'),
            (48, '6041', 'EXCHANGE_SMARTSTREAMTV'),
            (50, '6042', 'EXCHANGE_TEADSTV'),
            (51, '6043', 'EXCHANGE_ADINGO'),
            (52, '6044', 'EXCHANGE_DAILYMOTION'),
            (53, '6045', 'EXCHANGE_TENCENT'),
            (54, '6046', 'EXCHANGE_BAIDU'),
            (55, '6047', 'EXCHANGE_YOUKU'),
            (56, '6048', 'EXCHANGE_UNITED'),
            (57, '6049', 'EXCHANGE_IQIYI'),
            (58, '6050', 'EXCHANGE_LIVEINTENT'),
            (59, '6052', 'EXCHANGE_SMARTRTB'),
            (60, '0', 'EXCHANGE_ADFORM'),
            (62, '6054', 'EXCHANGE_TVN'),
            (63, '6055', 'EXCHANGE_ADFORM'),
            (64, '6056', 'EXCHANGE_MIAOZHEN'),
            (65, '6057', 'EXCHANGE_ADSMOGO'),
            (67, '6061', 'EXCHANGE_YIELDMO'),
            (68, '6058', 'EXCHANGE_ADMIXER'),
            (69, '6059', 'EXCHANGE_CADREON'),
            (70, '6062', 'EXCHANGE_IMOBILE'),
            (71, '6063', 'EXCHANGE_QIHOO'),
            (73, '6065', 'EXCHANGE_WIDEORBITTV'),
            (74, '6066', 'EXCHANGE_NEND'),
            (75, '6067', 'EXCHANGE_OOYALA'),
            (76, '6068', 'EXCHANGE_TABOOLA'),
            (77, '6069', 'EXCHANGE_PERMODO'),
            (78, '6070', 'EXCHANGE_FIVE'),
            (79, '6071', 'EXCHANGE_FYBER'),
            (81, '6073', 'EXCHANGE_DEMAND_PRODUCT'),
            (82, '6074', 'EXCHANGE_WAZE'),
            (84, '6076', 'EXCHANGE_LKQD'),
            (85, '6077', 'EXCHANGE_ADSWIZZ'),
            (86, '6078', 'EXCHANGE_CLYPDTV'),
            (89, '6081', 'EXCHANGE_OOH'),
            (90, '6082', 'EXCHANGE_GUMGUM'),
            (91, '6083', 'EXCHANGE_KARGO'),
            (92, '6084', 'EXCHANGE_OPEN8'),
            (93, '6085', 'EXCHANGE_UNRULYX'),
            (94, '6086', 'EXCHANGE_GFIBER'),
            (95, '6087', 'EXCHANGE_TRITON'),
            (96, '6088', 'EXCHANGE_TRIPLELIFT'),
            (97, '6089', 'EXCHANGE_INMOBI'),
            (98, '6090', 'EXCHANGE_SMAATO'),
            (99, '6091', 'EXCHANGE_SUPERSHIP'),
            (100, '6092', 'EXCHANGE_AJA'),
            (101, '6093', 'EXCHANGE_SHARETHROUGH'),
            (102, '6094', 'EXCHANGE_SOUNDCAST'),
            (103, '6095', 'EXCHANGE_RED_FOR_PUBLISHERS'),
            (104, '6096', 'EXCHANGE_MEDIANET'),
            (106, '6098', 'EXCHANGE_TAPJOY'),
            (107, '6099', 'EXCHANGE_VISTAR'),
            (108, '6100', 'EXCHANGE_DAX'),
            (109, '6101', 'EXCHANGE_JCD'),
            (111, '6103', 'EXCHANGE_PLACE_EXCHANGE'),
            (113, '6097', 'EXCHANGE_APPLOVIN'),
            (116, '6104', 'EXCHANGE_CONNATIX'),
            (117, '6117', 'EXCHANGE_RESET_DIGITAL'),
            (118, '6118', 'EXCHANGE_HIVESTACK'),
            (119, '6119', 'EXCHANGE_DRAX'),
            (105, '6105', 'EXCHANGE_APPLOVIN_GBID'),
            (112, '6112', 'EXCHANGE_FYBER_GBID'),
            (110, '6112', 'EXCHANGE_UNITY_GBID'),
            (114, '6114', 'EXCHANGE_CHARTBOOST_GBID'),
            (120, '6120', 'EXCHANGE_ADMOST_GBID'),
            (121, '6121', 'EXCHANGE_GRAVITE_GBID'),
            (122, '6122', 'EXCHANGE_TOPON_GBID'),
            (123, '6123', 'EXCHANGE_TRADPLUS_GBID'),
            (127, '6127', 'EXCHANGE_NIMBUS_GBID'),
            (124, '6124', 'EXCHANGE_KODDI'),
            (125, '6125', 'EXCHANGE_NETFLIX'),
            (126, '6126', 'EXCHANGE_CORE'),
            (128, '6128', 'EXCHANGE_COMMERCE_GRID'),
            (129, '6129', 'EXCHANGE_SPOTIFY'),
            (130, '6130', 'EXCHANGE_TUBI'),
            (1000, '6106', 'EXCHANGE_GBID_DIRECT');
        "
      }     
    }},
    { "bigquery": {
      "description":"Create DV360 report definition.",
      "auth": "user",
      "from": {
        "dataset": "DV360_Auto_Target",
        "query": "
          SELECT
            STRUCT(
              STRUCT(
                'LAST_90_DAYS' AS `range`
              ) AS `dataRange`,
              'CSV' AS `format`,
              false AS `sendNotification`,
              'Auto Targeting' AS `title`
            ) AS `metadata`,
            STRUCT (
              ARRAY_AGG(
                STRUCT('FILTER_PARTNER' AS `type`, partnerId AS `value`)
              ) AS `filters`,
              [ 'FILTER_PARTNER_NAME',
                'FILTER_PARTNER',
                'FILTER_ADVERTISER_NAME',
                'FILTER_ADVERTISER',
                'FILTER_INSERTION_ORDER_NAME',
                'FILTER_INSERTION_ORDER',
                'FILTER_INSERTION_ORDER_GOAL_TYPE',
                'FILTER_LINE_ITEM',
                'FILTER_EXCHANGE',
                'FILTER_EXCHANGE_ID',
                'FILTER_LINE_ITEM_DAILY_FREQUENCY'
              ] AS `groupBys`,
              [ 'METRIC_MEDIA_COST_USD',
                'METRIC_BILLABLE_IMPRESSIONS',
                'METRIC_CLICKS',
                'METRIC_TOTAL_CONVERSIONS'
              ] AS `metrics`,
              'STANDARD' AS `type`
            ) AS `params`,
            STRUCT(
              'ONE_TIME' AS `frequency`
            ) AS `schedule`
          FROM ( 
            SELECT
              partnerId
            FROM UNNEST([
              '191'
            ]) AS partnerId
          )   
        "     
      },      
      "to": { 
        "dataset": "DV360_Auto_Target",
        "view": "DV360_Report_Spec",
        "replace":true
      }   
    }}, 
    { "dv_reports": {
      "description":"Download DV360 reports.",
      "auth": "user",
      "delete":true,
      "create":true,
      "run":false,
      "reports":{
        "bigquery":{
          "query":"SELECT * FROM `DV360_Report_Spec`",
          "dataset": "DV360_Auto_Target"
        }   
      },    
      "results": { 
        "bigquery": {
          "auth": "user",
          "dataset": "DV360_Auto_Target",
          "table": "DV360_Report_Data",
          "schema":[
            { "name": "Partner", "type": "STRING" },
            { "name": "PartnerId", "type": "STRING" },
            { "name": "Advertiser", "type": "STRING" },
            { "name": "AdvertiserId", "type": "STRING" },
            { "name": "IndertionOrder", "type": "STRING" },
            { "name": "IndertionOrderId", "type": "STRING" },
            { "name": "GoalType", "type": "STRING" },
            { "name": "LineItemId", "type": "STRING" },
            { "name": "Exchange", "type": "STRING" },
            { "name": "ExchangeId", "type": "INTEGER" },
            { "name": "Frequency", "type": "STRING" },
            { "name": "MediaCost", "type": "FLOAT" },
            { "name": "Impressions", "type": "FLOAT" },
            { "name": "Clicks", "type": "FLOAT" },
            { "name": "Conversions", "type": "FLOAT" }
          ]
        }
      }
    }},
    { "google_api": {
      "description":"Pull lineitem targeting.",
      "api": "displayvideo",
      "version": "v3",
      "auth": "user",
      "function": "advertisers.lineItems.bulkListAssignedTargetingOptions",
      "iterate": true,
      "kwargs_remote": {
        "bigquery": {
          "auth": "user",
          "dataset": "DV360_Auto_Target",
          "query": "
            SELECT
              advertiserId,
              ARRAY_AGG(lineItemId) OVER(PARTITION BY advertiserId ORDER BY num ASC RANGE BETWEEN CURRENT ROW AND 49 FOLLOWING) AS lineItemIds,
              'targetingType=TARGETING_TYPE_EXCHANGE' AS filter,
              5000 AS pageSize
            FROM (
              SELECT DISTINCT
                advertiserId,
                lineItemId,
                ROW_NUMBER() OVER(PARTITION BY advertiserId ORDER BY lineItemId ASC) AS num,
              FROM (
                SELECT DISTINCT AdvertiserId AS advertiserId, LineItemId AS lineItemId FROM `DV360_Auto_Target.DV360_Report_Data`
              )
            ) 
            QUALIFY MOD(num, 50) = 1
          "
        }
      },
      "append":[
        { "name": "advertiserId", "type": "STRING", "mode": "REQUIRED" }
      ],
      "results": {
        "bigquery": {
          "auth": "user",
          "dataset": "DV360_Auto_Target",
          "table": "DV360_LineItems_Targeting"
        }
      }
    }},
    { "bigquery":{
      "description":"Create the rotation history table.",
      "auth":"user",
      "run":{
        "query":"
          CREATE TABLE IF NOT EXISTS `DV360_Auto_Target.Auto_Rotation` (
            RotateDate TIMESTAMP DEFAULT CURRENT_TIMESTAMP(),
            PartnerName STRING NOT NULL,
            PartnerId STRING NOT NULL,
            AdvertiserName STRING NOT NULL,
            AdvertiserId STRING NOT NULL,
            LineItemId STRING NOT NULL,
            TargetingId STRING NOT NULL,
            ExchangeId INTEGER NOT NULL,
            ExchangeName STRING NOT NULL,
            Exchange STRING NOT NULL,
            GoalType STRING,
            Impressions INT64 NOT NULL,
            Clicks INT64 NOT NULL,
            Conversions INT64 NOT NULL,
            MediaCost INT64 NOT NULL,
            Rate FLOAT64,
            Score FLOAT64,
            Average FLOAT64,
            Deviation FLOAT64
          ) 
          OPTIONS (
            description = 'Table excluded targeting so we can rotate it back in peridically.'
          );
        "
      }     
    }},
    { "bigquery":{
      "description":"Create the targeting filter logic from the reports.",
      "auth":"user",
      "from":{
        "query":"
          WITH TARGETING AS (
            SELECT
              advertiserId AS AdvertiserId,
              lineItemId AS LineItemId,
              assignedTargetingOption.assignedTargetingOptionId AS TargetingId
            FROM `DV360_Auto_Target.DV360_LineItems_Targeting`
          ),
          
          LOGIC AS (
            SELECT
              *,
              PERCENT_RANK() OVER (PARTITION BY lineItemId, GoalType ORDER BY Rate DESC) AS Score,
              AVG(Rate) OVER (PARTITION BY lineItemId, GoalType) AS Average,
              STDDEV_POP(Rate) OVER (PARTITION BY lineItemId, GoalType) AS Deviation
            FROM (
              SELECT
                Partner,
                PartnerId,
                Advertiser,
                AdvertiserId,
                LineItemId,
                TargetingId,
                ExchangeId,
                R.Exchange AS ExchangeName,
                M.Exchange,
                R.GoalType,
                CAST(R.Impressions AS INTEGER) AS Impressions,
                CAST(R.Clicks AS INTEGER) AS Clicks,
                CAST(R.Conversions AS INTEGER) AS Conversions,     
                CAST(R.MediaCost AS DECIMAL) AS MediaCost,
                CASE 
                  WHEN GoalType IN ('CPM', 'VCPM', 'CPV', 'CPIAVC', 'Video Completion Rate', 'YouTube View Rate')
                    THEN SAFE_DIVIDE(R.MediaCost, (R.Impressions / 1e3))
                  WHEN GoalType IN ('CPC', 'CPCV')
                    THEN SAFE_DIVIDE(R.MediaCost, R.Clicks)
                  WHEN GoalType IN ('CPA')
                    THEN SAFE_DIVIDE(R.MediaCost, R.Conversions)
                  ELSE
                    SAFE_DIVIDE(R.MediaCost, (R.Impressions / 1e3))
                END AS Rate
              FROM `DV360_Auto_Target.DV360_Report_Data` AS R
              INNER JOIN `DV360_Auto_Target.DV360_Exchange_Mapping` AS M USING(ExchangeId)
              FULL JOIN TARGETING AS T USING (AdvertiserId, LineItemId, TargetingId)
            )
          ),
          
          REFRESH AS (
            SELECT
              R.* EXCEPT(RotateDate),
              'EXPERIMENT' AS Action,
              ROW_NUMBER() OVER(ORDER BY R.RotateDate ASC, R.Score ASC) AS Priority
            FROM `DV360_Auto_Target.Auto_Rotation` AS R
            LEFT JOIN LOGIC USING(AdvertiserId, LineItemId,TargetingId)
            WHERE LOGIC IS NULL
            QUALIFY Priority < GREATEST(10, (SELECT COUNT(TargetingId) FROM LOGIC WHERE Action = 'DROP'))
          )
          
          SELECT
            *,
            CASE
              WHEN Impressions < 100 THEN 'EVALUATING'
              WHEN Score < 0.1 AND Rate > Average + Deviation THEN 'DROP'
              ELSE 'KEEP'
            END AS Action
          FROM LOGIC
          UNION ALL 
          SELECT * EXCEPT(Priority) FROM REFRESH
        "
      },     
      "to":{
        "dataset":"DV360_Auto_Target",
        "view":"Auto_Filter",
        "replace":true
      }     
    }},
    { "bigquery":{
      "description":"Update the rotation history table.",
      "auth":"user",
      "run":{
        "query":"
          INSERT `DV360_Auto_Target.Auto_Rotation`
            SELECT
              CURRENT_TIMESTAMP(),
              Partner,
              PartnerId,
              Advertiser,
              AdvertiserId,
              LineItemId,
              TargetingId,
              ExchangeId,
              ExchangeName,
              Exchange,
              GoalType,
              Impressions,
              Clicks,
              Conversions,
              MediaCost,
              CPM,
              CPC,
              CPA,
              Score
            FROM `DV360_Auto_Target.Auto_Filter`
            WHERE action ='DROP'
        "
      }     
    }},
    { "bigquery":{
      "description":"Create (not call) API DV360 advertisers.lineItems.bulkEditAssignedTargetingOptions calls.",
      "auth":"user",
      "from":{
        "query":"
          WITH MINUS AS (
            SELECT
            advertiserId,
            ARRAY_AGG(DISTINCT LineItemId) AS lineItemIds,
            STRUCT(
              'TARGETING_TYPE_EXCHANGE' AS targetingType,
              [TargetingId] AS assignedTargetingOptionIds
            ) AS deleteRequests
            FROM `DV360_Auto_Target.Auto_Filter`
            WHERE action = 'DROP'
            GROUP BY advertiserId, TargetingId
          ),
          
          PLUS AS (
            SELECT
              advertiserId,
              ARRAY_AGG(DISTINCT LineItemId) AS lineItemIds,
              STRUCT(
                'TARGETING_TYPE_EXCHANGE' AS targetingType,
                [TargetingId] AS assignedTargetingOptionIds
              ) AS createRequests,
            FROM `DV360_Auto_Target.Auto_Filter`
            WHERE action = 'EXPERIMENT'
            GROUP BY advertiserId, TargetingId
          )
          
          SELECT * FROM MINUS
          UNION ALL 
          SELECT * FROM PLUS
        "
      },     
      "to":{
        "dataset":"DV360_Auto_Target",
        "view":"Auto_API",
        "replace":true
      }     
    }}
  ]     
}         
```