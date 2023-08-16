# Welcome To The BQFlow Wiki

The [README](/google/bqflow#readme) file covers:

   1. Installing.
   1. Running.
   1. Scheduling.
   1. Credentials.


# Example Workflows
Use these as a reference to learn about workflows and time saving patterns.

   1. [[DV360 API Example|DV360 API Example]]
   1. [[DV360 Report Example|DV360 Report Example]]
   1. [[SA360 Report Example|SA360 Report Example]] (With Agency Level Pulls)
   1. [[Incremental Load Example|Incremental Load Example]]
   1. [[Calling An API Filter In Segments|Calling An API Filter In Segments]]

# Simple Architecture
   1. [auth.py](/google/bqflow/blob/main/bqflow/auth.py) - Helper to generate optional user credentials.
   1. [config.py](/google/bqflow/blob/main/bqflow/config.py) - Authentication scopes.
   1. [run.py](/google/bqflow/blob/main/bqflow/run.py) - The main script for executing workflows.
   1. [schedule_local.py](/google/bqflow/blob/main/bqflow/schedule_local.py) - A script that reads workflows from VM local drive, see [VM Runner](https://github.com/google/bqflow#vm-runner-script). Run on a schedule.
   1. [schedule_drive.py](/google/bqflow/blob/main/bqflow/schedule_drive.py) - A script that reads workflows from drive, see [Drive Runner](https://github.com/google/bqflow#drive-runner-script). Run on a schedule.
   1. [task](/google/bqflow/blob/main/bqflow/task/) - Folder containing all workflow task functions. __Add new task code here.__
   1. [util](/google/bqflow/blob/main/bqflow/util/) - Folder containing common functions used by tasks. __Add new generic code here.__ 

# Solutions Built By Google
The following are solutions published by the Google gTech team, **you will have to request access to each asset**:

   1. [DV360 Line Item To Creative Append](https://drive.google.com/corp/drive/folders/1ADvDcPTlJtyGpcua2vifYOzIKzkkO3qa)
      - A robot that assigns trafficked creatives to line items based on a naming convention (PRISMA compatible).
   1. [DV360 Line Item And Creative Audit](https://drive.google.com/corp/drive/folders/1ADvDcPTlJtyGpcua2vifYOzIKzkkO3qa)
      - A dashboard that monitors the status and assignment of creatives and line items (PRISMA compatible).


