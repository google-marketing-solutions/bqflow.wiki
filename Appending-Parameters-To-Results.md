Sometimes a key is missing in an API response that is passed in as a parameter in the request.  For example when [loading Accounts in CM360](https://developers.google.com/doubleclick-advertisers/rest/v4/accounts/get), the profileId used to load that account is not present in the [response](https://developers.google.com/doubleclick-advertisers/rest/v4/accounts#Account).  BQFlow added a quick __append__ parameter that takes request values and inserts them into the response schema.

```
"append": [
  { "name": "profileId", "type": "STRING", "mode": "REQUIRED" }
],
```

The above snippet is used as follows:
  * The schema is specified using BigQuery schema notation.
  * The __name__ must match a kwargs request parameter.
  * The __profileId__ column will be appended to the response schema.
  * For every row, the request __profileId__ value will be added.
  * Yes you can append multiple request parameters.

The example below illustrates a full CM360 API workflow using the __append__ method.

```{
  "tasks":[
    { "dataset":{
      "description":"Create a dataset for tables.",
      "hour":[4],
      "auth":"user",
      "dataset":"my_cm360"
    }},
    { "google_api": {
      "description":"Load user profiles.",
      "auth":"user",
      "api": "dfareporting",
      "version": "v4",
      "function": "userProfiles.list",
      "kwargs":{},
      "iterate":true,
      "results": {
        "bigquery": {
          "auth":"user",
          "dataset":"my_cm360",
          "table": "CM360_UserProfiles"
        }
      }
    }},
    { "google_api": {
      "description":"Load accounts.",
      "auth":"user",
      "api": "dfareporting",
      "version": "v4",
      "function": "accounts.get",
      "iterate":false,
      "kwargs_remote":{
        "bigquery":{
          "auth": "user",
          "dataset":"my_cm360",
          "query":"SELECT DISTINCT profileId, accountId AS id FROM `CM360_UserProfiles` WHERE (ARRAY_LENGTH({accounts}) = 0 OR accountId IN UNNEST({accounts}))",
          "parameters":{
            "accounts":["7480"]
          }
        }
      },
     "append": [
        { "name": "profileId", "type": "STRING", "mode": "REQUIRED" }
      ],
      "results": {
        "bigquery": {
          "auth":"user",
          "dataset":"my_cm360",
          "table": "CM360_Accounts"
        }
      }
    }}
  ]
}
```

This produces the following schema, note the extra __profileId__ column not present in the [API response](https://developers.google.com/doubleclick-advertisers/rest/v4/accounts#Account).

```
[         
  { "name": "accountPermissionIds", "type": "STRING", "mode": "REPEATED" },
  { "name": "accountProfile", "type": "STRING", "mode": "NULLABLE" },
  { "name": "active", "type": "BOOLEAN", "mode": "NULLABLE" },
  { "name": "activeAdsLimitTier", "type": "STRING", "mode": "NULLABLE" },
  { "name": "activeViewOptOut", "type": "BOOLEAN", "mode": "NULLABLE" },
  { "name": "availablePermissionIds", "type": "STRING", "mode": "REPEATED" },
  { "name": "countryId", "type": "STRING", "mode": "NULLABLE" },
  { "name": "currencyId", "type": "STRING", "mode": "NULLABLE" },
  { "name": "defaultCreativeSizeId", "type": "STRING", "mode": "NULLABLE" },
  { "type": "STRING", "mode": "NULLABLE" },
  { "name": "id", "type": "STRING", "mode": "NULLABLE" },
  { "name": "kind", "type": "STRING", "mode": "NULLABLE" },
  { "name": "locale", "type": "STRING", "mode": "NULLABLE" },
  { "name": "maximumImageSize", "type": "STRING", "mode": "NULLABLE" },
  { "name": "name", "type": "STRING", "mode": "NULLABLE" },
  { "name": "nielsenOcrEnabled", "type": "BOOLEAN", "mode": "NULLABLE" },
  { "name": "reportsConfiguration", "type": "RECORD", "mode": "NULLABLE", "fields": [
    { "name": "exposureToConversionEnabled", "type": "BOOLEAN", "mode": "NULLABLE" },
    { "name": "lookbackConfiguration", "type": "RECORD", "mode": "NULLABLE", "fields": [
      { "name": "clickDuration", "type": "INTEGER", "mode": "NULLABLE" },
      { "name": "postImpressionActivitiesDuration", "type": "INTEGER", "mode": "NULLABLE" }
    ]},
    { "name": "reportGenerationTimeZoneId", "type": "STRING", "mode": "NULLABLE" }
  ]},
  { "name": "shareReportsWithTwitter", "type": "BOOLEAN", "mode": "NULLABLE" },
  { "name": "teaserSizeLimit", "type": "STRING", "mode": "NULLABLE" },
  { "name": "profileId", "type": "STRING", "mode": "REQUIRED" }
]
```