`{
  "tasks":[
    { "dataset":{
      "description":"Create a dataset for bigquery tables.",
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
      "iterate":false,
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
`