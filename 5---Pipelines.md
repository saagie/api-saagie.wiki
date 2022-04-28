
1. [Listing pipelines for a project](#Listing-pipelines-project)
2. [Getting pipeline id from project name and pipeline name](#Getting-pipeline-id-from-name)
3. [Getting pipeline information](#Getting-pipeline-info)
4. [Getting pipeline instance information](#Getting-pipeline-instance-info)
5. [Creating a pipeline](#Creating-a-pipeline)
6. [Edit a pipeline](#Edit-a-pipeline)
7. [Upgrade a pipeline](#Upgrade-a-pipeline)
8. [Run a pipeline](#Run-a-pipeline)
9. [Run with callback a pipeline](#Run-with-callback-a-pipeline)
10. [Stop a pipeline](#Stop-a-pipeline)
11. [Delete a pipeline](#Delete-a-pipeline)


## Listing pipelines for a project

**saagieapi.pipelines.list_for_project**

Example : 

```python
saagieapi.pipelines.list_for_project(project_id="860b8dc8-e634-4c98-b2e7-f9ec32ab4771")

```
Response payload example : 
```json
{
  "project": {
    "pipelines": [
      {
        "id": "5d1999f5-fa70-47d9-9f41-55ad48333629",
        "name": "Pipeline A",
        "description": "My Pipeline A",
        "alerting": null,
        "pipelineInstanceCount": 0,
        "instances": [],
        "creationDate": "2022-01-31T10:36:42.327Z",
        "creator": "john.doe",
        "isScheduled": false,
        "cronScheduling": null,
        "scheduleStatus": null,
        "scheduleTimezone": "UTC",
        "isLegacyPipeline": false
      },
      {
        "id": "9a2642df-550c-4c69-814f-1008f177b0e1",
        "name": "Pipeline B",
        "description": null,
        "alerting": null,
        "pipelineInstanceCount": 2,
        "instances": [
          {
            "id": "cc11c32a-66c5-43ad-b176-444cee7079ff",
            "status": "SUCCEEDED",
            "startTime": "2022-03-15T11:42:07.559Z",
            "endTime": "2022-03-15T11:43:17.716Z"
          },
          {
            "id": "d7aba110-3bd9-4505-b70c-84c4d212345",
            "status": "SUCCEEDED",
            "startTime": "2022-02-04T00:00:00.062Z",
            "endTime": "2022-02-04T00:00:27.249Z"
          }
        ],
        "creationDate": "2022-02-03T14:41:39.422Z",
        "creator": "john.doe",
        "isScheduled": false,
        "cronScheduling": null,
        "scheduleStatus": null,
        "scheduleTimezone": "UTC",
        "isLegacyPipeline": false
      }
    ]
  }
}

```


## Getting pipeline id from project name and pipeline name

**saagieapi.pipelines.get_id**

Example : 

```python
saagieapi.pipelines.get_id(project_name="Project A", pipeline_name="Pipeline A")

```
Response payload example : 
```
5d1999f5-fa70-47d9-9f41-55ad48333629
```

## Getting pipeline information

**saagieapi.pipelines.get_info**

Example : 

```python
saagieapi.pipelines.get_info(pipeline_id="5d1999f5-fa70-47d9-9f41-55ad48333629")

```
Response payload example : 
```json
{
  "graphPipeline": {
    "id": "5d1999f5-fa70-47d9-9f41-55ad48333629",
    "name": "Pipeline A",
    "description": "My Pipeline A",
    "alerting": null,
    "pipelineInstanceCount": 0,
    "instances": [],
    "creationDate": "2022-01-31T10:36:42.327Z",
    "creator": "john.doe",
    "isScheduled": false,
    "cronScheduling": null,
    "scheduleStatus": null,
    "scheduleTimezone": "UTC",
    "isLegacyPipeline": false
  }
}
```

## Getting pipeline instance information

**saagieapi.pipelines.get_instance**

Example : 

```python
saagieapi.pipelines.get_instance(pipeline_instance_id="cc11c32a-66c5-43ad-b176-444cee7079ff")

```
Response payload example : 
```json
{
  "pipelineInstance": {
    "id": "cc11c32a-66c5-43ad-b176-444cee7079ff",
    "status": "SUCCEEDED",
    "startTime": "2022-03-15T11:42:07.559Z",
    "endTime": "2022-03-15T11:43:17.716Z"
  }
}
```

## Creating a pipeline

**saagie.pipelines.create_graph**

Example : 

```python
# Jobs to add in a pipeline
job1_id = "7a706539-69dd-4f5d-bba3-4eac6be74d8d"
job2_id = "3dbbb785-a7f4-4840-9f98-814b105a1a31"

# Create a GraphPipeline instance
job_node1 = JobNode(job1_id)
job_node2 = JobNode(job2_id)
condition_node_1 = ConditionNode()
job_node1.add_next_node(condition_node_1)
condition_node_1.add_success_node(job_node2)
graph_pipeline = GraphPipeline()
graph_pipeline.add_root_node(job_node1)

saagie.pipelines.create_graph(project_id="860b8dc8-e634-4c98-b2e7-f9ec32ab4771",
                              graph_pipeline=graph_pipeline,
                              name="Amazing Pipeline",
                              description="new pipeline",
                              cron_scheduling="0 0 * * *",
                              schedule_timezone="Pacific/Fakaofo",
                              emails=["hello.world@gmail.com"],
                              status_list=["FAILED"])

```
Response payload example : 
```json
{
  "createGraphPipeline": {
    "id": "ca79c5c8-2e57-4a35-bcfc-5065f0ee901c"
  }
}
```

## Edit a pipeline

**saagieapi.pipelines.edit**

Example : 

```python
saagieapi.pipelines.edit(pipeline_id="ca79c5c8-2e57-4a35-bcfc-5065f0ee901c", name = "Amazing Pipeline 2")

```
Response payload example : 
```json
{
   "editPipeline":{
      "id":"ca79c5c8-2e57-4a35-bcfc-5065f0ee901c",
      "name":"Amazing Pipeline 2",
      "description":"",
      "alerting":"None",
      "isScheduled":true,
      "cronScheduling":"0 0 1 * *",
      "scheduleTimezone":"UTC"
   }
}
```

## Upgrade a pipeline

**saagieapi.pipelines.upgrade**

Example : 

```python
# Get new job_id 
job3_id = "7a706539-69dd-4f5d-bba3-4eac6be74d34"

# Modify the GraphPipeline instance
job_node3 = JobNode(job3_id)
job_node2.add_next_node(job_node3)
graph_pipeline.add_root_node(job_node3)

saagieapi.pipelines.upgrade(pipeline_id="ca79c5c8-2e57-4a35-bcfc-5065f0ee901c", graph_pipeline=graph_pipeline)

```
Response payload example : 
```json

```

## Run a pipeline

**saagieapi.pipelines.run**

Example : 

```python
saagieapi.pipelines.run(pipeline_id="ca79c5c8-2e57-4a35-bcfc-5065f0ee901c")

```
Response payload example : 
```json
{
   "runPipeline":{
      "id":"975253ea-1b91-4633-acdf-dd9b09d53b18",
      "status":"REQUESTED"
   }
}
```

## Run with callback a pipeline

**saagieapi.pipelines.run_with_callback**

Example : 

```python
saagieapi.pipelines.run_with_callback(pipeline_id="ca79c5c8-2e57-4a35-bcfc-5065f0ee901c")

```

Response payload example : 
```json
"28/04/2022 16:27:21 [INFO] Current state : RUNNING"
"28/04/2022 16:27:32 [INFO] Current state : RUNNING"
"28/04/2022 16:27:42 [INFO] Current state : RUNNING"
"28/04/2022 16:27:52 [INFO] Current state : RUNNING"
"28/04/2022 16:28:03 [INFO] Current state : SUCCEEDED"
"SUCCEEDED"
```

## Stop a pipeline

**saagieapi.pipelines.stop**

Example : 
```python
pipeline_instance_id = saagieapi.pipelines.run(pipeline_id="ca79c5c8-2e57-4a35-bcfc-5065f0ee901c")
saagie.pipelines.stop(pipeline_instance_id )

```
Response payload example : 
```json
{
   "stopPipelineInstance":{
      "id":"0a83faaa-c4e9-4141-82d0-c434fcfb0f10",
      "number":1,
      "status":"KILLING",
      "startTime":"2022-04-28T14:30:17.734Z",
      "endTime":"None",
      "pipelineId":"ca79c5c8-2e57-4a35-bcfc-5065f0ee901c"
   }
}
```

## Delete a pipeline

**saagieapi.pipelines.delete**

Example : 
```python
pipeline_instance_id = saagieapi.pipelines.delete(pipeline_id="ca79c5c8-2e57-4a35-bcfc-5065f0ee901c")
```
Response payload example : 
```json
{
   "deletePipeline":true
}
```

