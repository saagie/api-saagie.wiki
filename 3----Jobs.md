
1. [Listing jobs for a project](#Listing-jobs-for-a-project)
2. [Getting job id from name](#Getting-job-id-from-name)
3. [Getting job information](#Getting-job-information)
4. [Getting job instance information](#Getting-job-instance-information)
5. [Creating a job](#Creating-a-job)
5. [Editing a job](#Editing-a-job)
6. [Upgrading a job](#Upgrading-a-job)
7. [Upgrading a job by its name](#Upgrading-a-job-by-name)
8. [Deleting a job](#Deleting-a-job)
9. [Running a job](#Running-a-job)
10. [Running a job with callback](#Running-a-job-with-callback)
11. [Stopping a job](#Stopping-a-job)

## Listing jobs for a project

**saagieapi.jobs.list_for_project**

Example :

```python
saagieapi.jobs.list_for_project(project_id="860b8dc8-e634-4c98-b2e7-f9ec32ab4771")

```
Response payload example :
```json
{
   "jobs": [
      {
         "id": "fc7b6f52-5c3e-45bb-9a5f-a34bcea0fc10",
         "name": "Python test job 1",
         "description": "Amazing python job",
         "alerting": "None",
         "countJobInstance": 0,
         "instances": [

         ],
         "versions": [
            {
               "releaseNote": "",
               "runtimeVersion": "3.7",
               "commandLine": "python {file} arg1 arg2",
               "isMajor": false
            }
         ],
         "category": "Extraction",
         "technology": {
            "id": "0db6d0a7-ad4b-45cd-8082-913a192daa25"
         },
         "isScheduled": false,
         "cronScheduling": "None",
         "scheduleTimezone": "UTC",
         "scheduleStatus": "None",
         "isStreaming": false,
         "creationDate": "2022-04-26T12:08:15.286Z",
         "migrationStatus": "None",
         "migrationProjectId": "None",
         "isDeletable": true,
         "pipelines": [

         ],
         "graphPipelines": [

         ],
         "resources": "None"
      },
      {
         "id": "e92ed170-50d6-4041-bba9-098a8e16f444",
         "name": "Python test job 2",
         "description": "Amazing python job 2",
         "alerting": "None",
         "countJobInstance": 2,
         "instances": [
            {
               "id": "61f6175a-fd38-4fac-9fa9-a7b63554f14e",
               "status": "SUCCEEDED",
               "startTime": "2022-04-19T13:46:40.045Z",
               "endTime": "2022-04-19T13:46:47.708Z"
            },
            {
               "id": "befe73b2-81ab-418f-bc2f-9d012102a895",
               "status": "SUCCEEDED",
               "startTime": "2022-04-19T13:45:49.783Z",
               "endTime": "2022-04-19T13:45:57.388Z"
            }
         ],
         "versions": [
            {
               "releaseNote": "",
               "runtimeVersion": "3.7",
               "commandLine": "python {file} arg1 arg2",
               "isMajor": false
            }
         ],
         "category": "Extraction",
         "technology": {
            "id": "0db6d0a7-ad4b-45cd-8082-913a192daa25"
         },
         "isScheduled": false,
         "cronScheduling": "None",
         "scheduleTimezone": "UTC",
         "scheduleStatus": "None",
         "isStreaming": false,
         "creationDate": "2022-04-19T13:13:09.091Z",
         "migrationStatus": "None",
         "migrationProjectId": "None",
         "isDeletable": true,
         "pipelines": [

         ],
         "graphPipelines": [

         ],
         "resources": "None"
      }
   ]
}
```

## Getting job id from name

**saagieapi.jobs.get_id**

Example :

```python
saagieapi.jobs.get_id(project_name="Test project", job_name="Python test job")

```
Response payload example :
```
f5fce22d-2152-4a01-8c6a-4c2eb4808b6d
```

## Getting job information

**saagieapi.jobs.get_info**

Example :

```python
saagieapi.jobs.get_info(job_id="f5fce22d-2152-4a01-8c6a-4c2eb4808b6d")

```
Response payload example :
```json
{
   "job": {
      "id": "f5fce22d-2152-4a01-8c6a-4c2eb4808b6d",
      "name": "Python test job",
      "description": "Amazing python job",
      "alerting": "None",
      "countJobInstance": 0,
      "versions": [
         {
            "releaseNote": "",
            "runtimeVersion": "3.7",
            "commandLine": "python {file} arg1 arg2",
            "isMajor": false
         }
      ],
      "category": "Extraction",
      "technology": {
         "id": "0db6d0a7-ad4b-45cd-8082-913a192daa25"
      },
      "isScheduled": false,
      "cronScheduling": "None",
      "scheduleStatus": "None",
      "scheduleTimezone": "UTC",
      "isStreaming": false,
      "creationDate": "2022-04-26T08:16:20.681Z",
      "migrationStatus": "None",
      "migrationProjectId": "None",
      "isDeletable": true,
      "graphPipelines": [

      ],
      "resources": "None"
   }
}
```
## Getting job instance information

**saagieapi.jobs.get_instance**

Example :

```python
saagieapi.jobs.get_instance(job_instance_id="befe73b2-81ab-418f-bc2f-9d012102a895")

```
Response payload example :
```json
{
   "jobInstance":{
      "id":"befe73b2-81ab-418f-bc2f-9d012102a895",
      "status":"SUCCEEDED",
      "version":{
         "releaseNote":"",
         "runtimeVersion":"3.7",
         "commandLine":"python {file} arg1 arg2",
         "isMajor":false,
         "doesUseGPU":false
      }
   }
}
```
## Creating a job

**saagieapi.jobs.create**

Example :

```python
saagieapi.jobs.create()
TODO

```
Response payload example :
```json

```
## Editing a job

**saagieapi.jobs.edit**

Example :

```python
saagieapi.jobs.edit()
TODO

```
Response payload example :
```json

```
## Upgrading a job

**saagieapi.jobs.upgrade**

Example :

```python
saagieapi.jobs.upgrade()
TODO

```
Response payload example :
```json

```
## Upgrading a job by its name

**saagieapi.jobs.upgrade_by_name**

Example :

```python
saagieapi.jobs.upgrade_by_name()
TODO

```
Response payload example :
```json

```
## Deleting a job

**saagieapi.jobs.delete**

Example :

```python
saagieapi.jobs.delete(job_id="f5fce22d-2152-4a01-8c6a-4c2eb4808b6d")

```
Response payload example :
```json
{
   "deleteJob":true
}
```
## Running a job

**saagieapi.jobs.run**

Example :

```python
saagieapi.jobs.run(job_id="f5fce22d-2152-4a01-8c6a-4c2eb4808b6d")

```
Response payload example :
```json
{
   "runJob":{
      "id":"5b9fc971-1c4e-4e45-a978-5851caef0162",
      "status":"REQUESTED"
   }
}
```
## Running a job with callback

**saagieapi.jobs.run_with_callback**

Example :

```python
saagieapi.jobs.run_with_callback(job_id="f5fce22d-2152-4a01-8c6a-4c2eb4808b6d", freq=5, timeout=60)

```
Response example :
```
27/04/2022 12:02:45 [INFO] Job id f5fce22d-2152-4a01-8c6a-4c2eb4808b6d with instance 8e9b9f16-4a5d-4188-a967-1a96b88e4358 is currently : QUEUED
27/04/2022 12:02:50 [INFO] Job id f5fce22d-2152-4a01-8c6a-4c2eb4808b6d with instance 8e9b9f16-4a5d-4188-a967-1a96b88e4358 is currently : QUEUED
27/04/2022 12:02:56 [INFO] Job id f5fce22d-2152-4a01-8c6a-4c2eb4808b6d with instance 8e9b9f16-4a5d-4188-a967-1a96b88e4358 is currently : SUCCEEDED
SUCCEEDED
```
## Stopping a job

**saagieapi.jobs.stop**

Example :

```python
saagieapi.jobs.stop(job_instance_id="8e9b9f16-4a5d-4188-a967-1a96b88e4358")

```
Response payload example :
```json
TODO
```