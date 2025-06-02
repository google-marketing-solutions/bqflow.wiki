Performing a user audit for CM360.

```json
{
  "script":{
    "license":"Licensed under the Apache License, Version 2.0",
    "copyright":"Copyright 2020 Google LLC",
    "dashboard":"https://datastudio.google.com/open/1gjxHm0jUlQUd0jMuxaOlmrl8gOX1kyKT"
  },
  "tasks":[
    { "dataset":{
      "description":"The dataset will hold multiple tables, make sure it exists.",
      "auth":"user",
      "dataset":"CM360_User_Audit"
    }},
    { "google_api": {
      "description":"Load account user profiles.",
      "documentation":"https://developers.google.com/doubleclick-advertisers/rest/v4/userProfiles/list",
      "auth":"user",
      "api": "dfareporting",
      "version": "v4",
      "iterate":true,
      "function": "userProfiles.list",
      "kwargs":{},
      "results": {
        "bigquery": {
          "auth":"user",
          "dataset":"CM360_User_Audit",
          "table": "CM_UserProfiles"
        }
      }
    }},
    { "google_api": {
      "description":"Load accounts.",
      "documentation":"https://developers.google.com/doubleclick-advertisers/rest/v4/accounts/list",
      "auth":"user",
      "api": "dfareporting",
      "version": "v4",
      "iterate":true,
      "function": "accounts.list",
      "kwargs_remote":{
        "bigquery":{
          "auth": "user",
          "dataset":"CM360_User_Audit",
          "query":"SELECT DISTINCT profileId FROM `CM_UserProfiles`"
        }
      },
      "results": {
        "bigquery": {
          "auth":"user",
          "dataset":"CM360_User_Audit",
          "table": "CM_Accounts"
        }
      }
    }},
    { "google_api": {
      "description":"Load account user profiles.",
      "documentation":"https://developers.google.com/doubleclick-advertisers/rest/v4/accountUserProfiles/list",
      "auth":"user",
      "api": "dfareporting",
      "version": "v4",
      "iterate":true,
      "function": "accountUserProfiles.list",
      "kwargs_remote":{
        "bigquery":{
          "auth": "user",
          "dataset":"CM360_User_Audit",
          "query":"SELECT DISTINCT profileId FROM `CM_UserProfiles`"
        }
      },
      "results": {
        "bigquery": {
          "auth":"user",
          "dataset":"CM360_User_Audit",
          "table": "CM_AccountUserProfiles"
        }
      }
    }},
    { "google_api": {
      "description":"Load user roles.",
      "documentation":"https://developers.google.com/doubleclick-advertisers/rest/v4/userRoles/list",
      "auth":"user",
      "api": "dfareporting",
      "version": "v4",
      "iterate":true,
      "function": "userRoles.list",
      "kwargs_remote":{
        "bigquery":{
          "auth": "user",
          "dataset":"CM360_User_Audit",
          "query":"SELECT DISTINCT profileId FROM `CM_UserProfiles`"
        }
      },
      "results": {
        "bigquery": {
          "auth":"user",
          "dataset":"CM360_User_Audit",
          "table": "CM_UserRoles"
        }
      }
    }},
    { "google_api": {
      "description":"Load subaccounts.",
      "documentation":"https://developers.google.com/doubleclick-advertisers/rest/v4/subaccounts/list",
      "auth":"user",
      "api": "dfareporting",
      "version": "v4",
      "iterate":true,
      "function": "subaccounts.list",
      "kwargs_remote":{
        "bigquery":{
          "auth": "user",
          "dataset":"CM360_User_Audit",
          "query":"SELECT DISTINCT profileId FROM `CM_UserProfiles`"
        }
      },
      "results": {
        "bigquery": {
          "auth":"user",
          "dataset":"CM360_User_Audit",
          "table": "CM_SubAccounts"
        }
      }
    }},
    { "google_api": {
      "description":"Load advertisers.",
      "documentation":"https://developers.google.com/doubleclick-advertisers/rest/v4/advertisers/list",
      "auth":"user",
      "api": "dfareporting",
      "version": "v4",
      "iterate":true,
      "function": "advertisers.list",
      "kwargs_remote":{
        "bigquery":{
          "auth": "user",
          "dataset":"CM360_User_Audit",
          "query":"SELECT DISTINCT profileId FROM `CM_UserProfiles`"
        }
      },
      "results": {
        "bigquery": {
          "auth":"user",
          "dataset":"CM360_User_Audit",
          "table": "CM_Advertisers"
        }
      }
    }},
    { "google_api": {
      "description":"Load campaigns.",
      "documentation":"https://developers.google.com/doubleclick-advertisers/rest/v4/campaigns/list",
      "auth":"user",
      "api": "dfareporting",
      "version": "v4",
      "iterate":true,
      "function": "campaigns.list",
      "kwargs_remote":{
        "bigquery":{
          "auth": "user",
          "dataset":"CM360_User_Audit",
          "query":"SELECT profileId FROM `CM_UserProfiles` WHERE accountId != '2515'"
        }
      },
      "results": {
        "bigquery": {
          "auth":"user",
          "dataset":"CM360_User_Audit",
          "table": "CM_Campaigns"
        }
      }
    }},
    { "google_api": {
      "description":"Load sites.",
      "documentation":"https://developers.google.com/doubleclick-advertisers/rest/v4/sites/list",
      "auth":"user",
      "api": "dfareporting",
      "version": "v4",
      "iterate":true,
      "function": "sites.list",
      "kwargs_remote":{
        "bigquery":{
          "auth": "user",
          "dataset":"CM360_User_Audit",
          "query":"SELECT profileId FROM `CM_UserProfiles`"
        }
      },
      "results": {
        "bigquery": {
          "auth":"user",
          "dataset":"CM360_User_Audit",
          "table": "CM_Sites"
        }
      }
    }},
    { "google_api": {
      "description":"Load reports.",
      "documentation":"https://developers.google.com/doubleclick-advertisers/rest/v4/reports/list",
      "auth":"user",
      "api": "dfareporting",
      "version": "v4",
      "iterate":true,
      "function": "reports.list",
      "kwargs_remote":{
        "bigquery":{
          "auth": "user",
          "dataset":"CM360_User_Audit",
          "query":"SELECT profileId FROM `CM_UserProfiles`"
        }
      },
      "results": {
        "bigquery": {
          "auth":"user",
          "dataset":"CM360_User_Audit",
          "table": "CM_Reports"
        }
      }
    }},
    {"bigquery":{
      "description":"Create Profile_Role_Account_SubAccount_Map view.",
      "auth":"user",
      "from":{
        "query":"
          WITH PERMISSIONS AS (
            SELECT
              R.id AS userRoleId,
              R.name AS Role_role_name,
              R.defaultUserRole AS Role_role_defaultUserRole,
              P.name AS Role_permission_name,
              P.availability AS Role_permission_availability
            FROM `CM360_User_Audit.CM_UserRoles` AS R LEFT JOIN UNNEST(permissions) AS P
          ),
          
          PROFILES AS (
                      SELECT 
              P.id AS profileId,
              P.accountId AS accountId,
              P.subaccountId AS subaccountId,
              P.name AS Profile_Name,
              P.email AS Profile_Email,
              REGEXP_EXTRACT(P.email, r'@(.+)') AS Profile_Domain,
              P.userAccessType AS Profile_userAccessType,
              P.active AS Profie_active,
              P.traffickerType AS Profile_traffickerType,
              P.comments AS Profile_comments,
              P.userRoleId AS Profile_userRoleId,
              P.userRoleFilter.objectIds AS Profile_roles,
              A.name AS Account_name,
              A.active AS Account_active,
              A.description AS Account_description,
              A.locale AS Account_locale,
              S.name AS SubAccount_name
            FROM `CM360_User_Audit.CM_AccountUserProfiles` AS P
            LEFT JOIN `CM360_User_Audit.CM_Accounts` AS A
              ON P.accountId=A.id
            LEFT JOIN `CM360_User_Audit.CM_SubAccounts` AS S
              ON P.accountId=S.accountId AND P.subaccountId=S.id
          )
          
          SELECT 
            PO.*,
            PE.* EXCEPT(userRoleId)
          FROM PROFILES AS PO
          LEFT JOIN PERMISSIONS AS PE
          ON PO.Profile_userRoleId = PE.userRoleId
        "
      },
      "to":{
        "dataset":"CM360_User_Audit",
        "view":"Profile_Role_Account_SubAccount_Map"
      }
    }},
    {"bigquery":{
      "description":"Create Profile_Advertiser_Map view.",
      "auth":"user",
      "from":{
        "query":"
          SELECT
            APRASM.*,
            A.id AS advertiserId,
            A.name AS Advertiser_name,
            A.status AS Advertiser_status,
            A.defaultEmail AS Advertiser_defaultEmail,
            A.suspended AS Advertiser_suspended
          FROM (
            SELECT AUP.id AS profileID, advertiserId
            FROM `CM360_User_Audit.CM_AccountUserProfiles` AS AUP LEFT JOIN UNNEST(advertiserFilter.objectIds) AS advertiserId
          ) AS PA
          INNER JOIN `CM360_User_Audit.Profile_Role_Account_SubAccount_Map` AS APRASM
            ON PA.profileID=APRASM.profileID
          INNER JOIN `CM360_User_Audit.CM_Advertisers` AS A
            ON PA.advertiserId=A.id
        "
      },
      "to":{
        "dataset":"CM360_User_Audit",
        "view":"Profile_Advertiser_Map"
      }
    }},
    {"bigquery":{
      "description":"Create Profile_Campaign_Map view.",
      "auth":"user",
      "from":{
        "query":"
          SELECT
            APRASM.*,
            C.id AS campaignId,
            C.name AS Campaign_name,
            C.archived AS Campaign_archived,
            IF(C.startDate <= CURRENT_DATE() AND C.endDate >= CURRENT_DATE(), True, False) AS Campaign_running,
            TIMESTAMP_MILLIS(CAST(C.lastModifiedInfo.time AS INT64)) AS Campaign_Modified_Time
          FROM (
            SELECT AUP.id AS profileID, campaignId
            FROM `CM360_User_Audit.CM_AccountUserProfiles` AS AUP LEFT JOIN UNNEST(campaignFilter.objectIds) AS campaignId
          ) AS PA
          INNER JOIN `CM360_User_Audit.Profile_Role_Account_SubAccount_Map` AS APRASM
            ON PA.profileID=APRASM.profileID
          INNER JOIN `CM360_User_Audit.CM_Campaigns` AS C
            ON PA.campaignId=C.id
        "
      },
      "to":{
        "dataset":"CM360_User_Audit",
        "view":"Profile_Campaign_Map"
      }
    }},
    {"bigquery":{
      "description":"Create Profile_Site_Map view.",
      "auth":"user",
      "from":{
        "query":"
          SELECT
            APRASM.*,
            S.id AS siteId,
            S.name AS Site_Name,
            S.keyName AS Site_keyName,
            S.approved AS Site_approved
          FROM (
            SELECT AUP.id AS profileID, siteId
            FROM `CM360_User_Audit.CM_AccountUserProfiles` AS AUP LEFT JOIN UNNEST(siteFilter.objectIds) AS siteId
          ) AS PA
          INNER JOIN `CM360_User_Audit.Profile_Role_Account_SubAccount_Map` AS APRASM
            ON PA.profileID=APRASM.profileID
          INNER JOIN `CM360_User_Audit.CM_Sites` AS S
            ON PA.siteId=S.id
        "
      },
      "to":{
        "dataset":"CM360_User_Audit",
        "view":"Profile_Site_Map"
      }
    }},
    {"bigquery":{
      "description":"Create Profile_Report_Map view.",
      "auth":"user",
      "from":{
        "query":"
          SELECT
            APRASM.*,
            R.id AS reportId,
            R.name AS Report_name,
            R.type AS Report_type,
            R.format AS Report_format,
            R.schedule.active AS Report_schedule_active,
            R.schedule.repeats AS Report_schedule_repeats,
            ROUND(TIMESTAMP_DIFF(CURRENT_TIMESTAMP(), TIMESTAMP(R.lastModifiedTime), DAY) / 7) AS Report_Modified_Weeks_Ago,
            DATE_DIFF(R.schedule.expirationDate, CURRENT_DATE(), MONTH) AS Report_Schedule_Weeks_To_Go
          FROM `CM360_User_Audit.CM_Reports` As R
          LEFT JOIN `CM360_User_Audit.Profile_Role_Account_SubAccount_Map` AS APRASM
            ON R.ownerProfileId=APRASM.profileID
        "
      },
      "to":{
        "dataset":"CM360_User_Audit",
        "view":"Profile_Report_Map"
      }
    }},
    {"bigquery":{
      "description":"Create Profiles_Connections view.",
      "auth":"user",
      "from":{
        "query":"
          SELECT
            APRASM.*
          FROM `CM360_User_Audit.Profile_Role_Account_SubAccount_Map` AS APRASM
          LEFT JOIN (
            SELECT AUP.id AS profileID, advertiserId
            FROM `CM360_User_Audit.CM_AccountUserProfiles` AS AUP LEFT JOIN UNNEST(advertiserFilter.objectIds) AS advertiserId
          ) AS PA
            ON APRASM.profileId=PA.profileId
          LEFT JOIN (
            SELECT AUP.id AS profileID, campaignId
            FROM `CM360_User_Audit.CM_AccountUserProfiles` AS AUP LEFT JOIN UNNEST(campaignFilter.objectIds) AS campaignId
          ) AS PC
            ON APRASM.profileId=PC.profileId
          LEFT JOIN (
            SELECT AUP.id AS profileID, siteId
            FROM `CM360_User_Audit.CM_AccountUserProfiles` AS AUP LEFT JOIN UNNEST(siteFilter.objectIds) AS siteId
          ) AS PS
            ON APRASM.profileId=PS.profileId
          WHERE
            PA.advertiserId IS NULL
            AND PC.campaignId IS NULL
            AND PS.siteId IS NULL
        "
      },
      "to":{
        "dataset":"CM360_User_Audit",
        "view":"Profiles_Connections"
      }
    }},
    {"bigquery":{
      "description":"Create Report_Delivery_Profiles view.",
      "auth":"user",
      "from":{
        "query":"
          WITH DELIVERIES AS (
            SELECT
              ownerProfileId,
              accountId,
              subaccountId,
              id AS reportId,
              delivery.emailOwner,
              delivery.emailOwnerDeliveryType,
              delivery.message,
              recipient.email,
              recipient.deliveryType,
            FROM `CM360_User_Audit.CM_Reports` LEFT JOIN UNNEST(delivery.recipients) AS recipient
          )
          
          SELECT
            RD.accountId AS accountId,
            RD.subaccountId AS subaccountId,
            RD.reportId AS reportId,
            A.name AS Account_name,
            A.active AS Account_active,
            SA.name as SubAccount_name,
            R.name as Report_name,
            R.schedule.active AS Report_schedule_active,
            RD.emailOwnerDeliveryType AS Delivery_emailOwnerDeliveryType,
            RD.deliveryType AS Delivery_deliveryType,
            RD.email AS Delivery_email,
            RD.message AS Delivery_message,
            IF(RD.email in (SELECT email from `CM360_User_Audit.CM_AccountUserProfiles`), True, False) AS Profile_Match_Exists
          FROM DELIVERIES AS RD
          LEFT JOIN `CM360_User_Audit.CM_Accounts` AS A
            ON RD.accountId=A.id
          LEFT JOIN `CM360_User_Audit.CM_SubAccounts` AS SA
            ON RD.subaccountId=SA.id
          LEFT JOIN `CM360_User_Audit.CM_Reports` AS R
  ON RD.reportId=R.id
        "
      },
      "to":{
        "dataset":"CM360_User_Audit",
        "view":"Report_Delivery_Profiles"
      }
    }},
    {"bigquery":{
      "description":"Create Roles_Not_Used view.",
      "auth":"user",
      "from":{
        "query":"
          SELECT
            R.accountId AS accountId,
            R.subaccountId AS subaccountId,
            R.id AS roleId,
            A.name AS Account_name,
            A.active AS Account_active,
            SA.name AS SubAccount_name,
            R.name as Role_role_name,
            R.defaultUserRole AS Role_role_defaultUserRole,
            P.name AS Role_permission_name,
            P.availability AS Role_permission_availability
          FROM `CM360_User_Audit.CM_UserRoles` AS R LEFT JOIN UNNEST(permissions) AS P
          LEFT JOIN `CM360_User_Audit.CM_Accounts` AS A on R.accountId=A.id
          LEFT JOIN `CM360_User_Audit.CM_SubAccounts` AS SA on R.subaccountId=SA.id
          WHERE R.id NOT IN (
            SELECT DISTINCT id FROM `CM360_User_Audit.CM_AccountUserProfiles`
          )
        "
      },
      "to":{
        "dataset":"CM360_User_Audit",
        "view":"Roles_Not_Used"
      }
    }},
    {"bigquery":{
      "description":"Create Site_Contacts_Profiles view.",
      "auth":"user",
      "from":{
        "query":"
          SELECT
            S.accountId AS accountId,
            S.subaccountId AS subaccountId,
            S.id AS siteId,
            SC.id AS contactId,
            A.name AS Account_name,
            A.active AS Account_active,
            SA.name as SubAccount_name,
            S.name as Site_name,
            S.approved AS Site_approved,
            SC.email AS Site_Contact_email,
            REGEXP_EXTRACT(SC.email, r'@(.+)') AS Site_Contact_Domain,
            CONCAT(SC.firstName, ' ', sc.lastname) AS Site_Contact_Name,
            SC.phone AS Site_Contact_phone,
            SC.contactType AS Site_Contact_contactType,
            IF(sc.email in (SELECT email from `CM360_User_Audit.CM_AccountUserProfiles`), True, False) AS Profile_Match_Exists
          FROM `CM360_User_Audit.CM_Sites` AS S CROSS JOIN UNNEST(siteContacts) AS SC
          LEFT JOIN `CM360_User_Audit.CM_Accounts` AS A
            ON S.accountId=A.id
          LEFT JOIN `CM360_User_Audit.CM_SubAccounts` AS SA
            ON S.accountId=SA.accountId
            AND S.subaccountId=SA.id
        "
      },
      "to":{
        "dataset":"CM360_User_Audit",
        "view":"Site_Contacts_Profiles"
      }
    }},
    {"bigquery":{
      "description":"Create Roles_Duplicates view.",
      "auth":"user",
      "from":{
        "query":"
          WITH profile_counts AS (
            SELECT userRoleId AS roleId, COUNT(id) as profile_count
            FROM `CM360_User_Audit.CM_AccountUserProfiles`
            GROUP BY 1
          ),

          permission_fingerprints AS (
            SELECT
              accountId,
              subaccountId,
              id AS roleId,
              name AS role_name,
              defaultUserRole AS role_defaultUserRole,
              FARM_FINGERPRINT(
                ARRAY_TO_STRING(
                  ARRAY(SELECT DISTINCT permission.name FROM UNNEST(permissions) as permission ORDER BY permission.name ASC
                  ), ',', '-'
              )
            ) AS permissions_fingerprint
            FROM `CM360_User_Audit.CM_UserRoles` AS R
          )

          SELECT
            PFL.accountId AS accountId,
            A.name AS Account_name,
            A.active AS Account_active,
            PFL.subaccountId AS subaccountId,
            SA.name AS SubAccount_name,
            PFL.roleId AS roleId,
            PFL.role_name AS role_name,
            PFL.role_defaultUserRole AS role_defaultUserRole,
            COALESCE(P.profile_count, 0) AS profile_count,
            PFR.roleId AS duplicate_roleId,
            PFR.role_name AS duplicate_role_name,
            PFR.role_defaultUserRole AS duplicate_role_defaultUserRole,
            COALESCE(P.profile_count, 0) AS duplicate_profile_count
          FROM permission_fingerprints AS PFL
          LEFT JOIN `CM360_User_Audit.CM_Accounts` AS A on PFL.accountId=A.id
          LEFT JOIN `CM360_User_Audit.CM_SubAccounts` AS SA on PFL.subaccountId=SA.id
          LEFT JOIN permission_fingerprints AS PFR
            ON PFL.permissions_fingerprint=PFR.permissions_fingerprint
            AND PFL.accountId=PFR.accountId
            AND COALESCE(PFL.subaccountId, '0')=COALESCE(PFR.subaccountId, '0')
          LEFT JOIN profile_counts AS P
          ON PFR.roleId = P.roleId
          WHERE PFL.roleId != PFR.roleId
        "
      },
      "to":{
        "dataset":"CM360_User_Audit",
        "view":"Roles_Duplicates"
      }
    }}
  ]
}
```