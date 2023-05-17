# Incremental Load Example

Sometimes you need to load only what's new, this requires merging data.  BQFlow now supports data merging on any columns using [BigQuery MERGE DML](https://cloud.google.com/bigquery/docs/reference/standard-sql/dml-syntax#merge_statement). 

Just add **"merge":[column list]** to any result configuration in the workflows. 

### DV360 Creative Example
For example in DV360 the Creatives API endpoint is very slow at 200 records at a time, loading thousands of creatives takes hours.  The solution is to load ONLY what's been updated since the last load using the **updateTime** field. 

1. Call the [advertisers.creatives.list](https://developers.google.com/display-video/api/reference/rest/v2/advertisers.creatives/list) API.
2. Load the advertiser list from **DV360_Advertisers** table (creates earlier, not shown).
3. Specify a filter of either **3 days old** if table is empty or **largest updateTime** in the current **DV360_Creatives** table.
4. Add **"merge":[creativeId]** to the results configuration to merge the new records with the master table.

```
    { "google_api": {
      "description":"Pull creatives.",
      "api": "displayvideo",
      "version": "v2",
      "auth": "service",
      "function": "advertisers.creatives.list",
      "iterate": true,
      "kwargs_remote": {
        "bigquery": {
          "auth": "service",
          "dataset": "merge_dv360",
          "query":"SELECT DISTINCT CAST(advertiserId AS STRING) AS advertiserId,
             'creatives.updateTime,creatives.advertiserId,creatives.creativeId,creatives.displayName,creatives.creativeType,creatives.reviewStatus,creatives.entityStatus,nextPageToken' AS fields,     
             FORMAT('updateTime>=\"%s\"', REGEXP_REPLACE(COALESCE(C.updateTime, FORMAT_TIMESTAMP('%FT%H:%M:%SZ', TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 2 DAY), 'UTC')), r'\\.\\d+Z', 'Z')) AS filter,
             'creativeId desc' AS orderBy,
             200 AS pageSize
           FROM `merge_dv360.DV360_Advertisers` AS A
           LEFT JOIN (SELECT advertiserId, MAX(updateTime) AS updateTime FROM `merge_dv360.DV360_Creatives` GROUP BY 1) AS C
           USING(advertiserId)"
        } 
      },  
      "results": {
        "bigquery": {
          "auth": "service",
          "dataset": "pub_dv360",
          "table": "DV360_Creatives",
          "merge":["creativeId"]
        } 
      } 
    }},
```

This creates the following tables:

* DV360_Creatives_MERGE (not cleaned up, so just ignore it, or use it).
* DV360_Creatives

The **DV360_Creatives_MERGE** table will contain all the new records called during this run.  It will contain both new records and duplicates of records that have been updated since the last run in **DV360_Creatives** table.  This is where [BigQuery MERGE DML](https://cloud.google.com/bigquery/docs/reference/standard-sql/dml-syntax#merge_statement) comes in, although it does not have a **REPLACE** command (yes, we made a feature request for you), it does have **DELETE** and **INSERT**.  The columns specified in **merge** must be **REQUIRED fields**, aka NON NULL, because NULL=NULL returns False.  Adding **"merge":[creativeId]** to the results configuration causes BQFlow to execute the following commands after the **DV360_Creatives_MERGE** table is created:

```
MERGE merge_dv360.DV360_Creatives AS D USING merge_dv360.DV360_Creatives_MERGE AS S ON D.creativeId=S.creativeId WHEN MATCHED THEN DELETE

MERGE merge_dv360.DV360_Creatives AS D USING merge_dv360.DV360_Creatives_MERGE AS S ON D.creativeId=S.creativeId WHEN NOT MATCHED THEN INSERT ROW
```

That's it, this will incrementally load any data source and ensure the columns you specify are UNIQUE in the master table. The same will work for ANY API or ANY report.

