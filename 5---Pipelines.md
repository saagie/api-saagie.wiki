
1. [Listing pipelines for a project](#Listing-pipelines-for-a-project)
2. [Getting pipeline id from project name and pipeline name](#Getting-pipeline-id-from-project-name-and-pipeline-name)
3. [Getting pipeline information](#Getting-pipeline-information)
4. [Getting pipeline instance information](#Getting-pipeline-instance-information)
5. [Creating a pipeline](#Creating-a-pipeline)
6. [Editing a pipeline](#Editing-a-pipeline)
7. [Upgrading a pipeline](#Upgrading-a-pipeline)
8. [Running a pipeline](#Running-a-pipeline)
9. [Running with callback a pipeline](#Running-with-callback-a-pipeline)
10. [Stopping a pipeline](#Stopping-a-pipeline)
11. [Deleting a pipeline](#Deleting-a-pipeline)
12. [Exporting a pipeline](#Exporting-a-pipeline)
13. [Importing a pipeline](#Importing-a-pipeline)


## Listing pipelines for a project

**saagieapi.pipelines.list_for_project**

Example : 

```python
saagieapi.pipelines.list_for_project(project_id="860b8dc8-e634-4c98-b2e7-f9ec32ab4771")

```
Response payload example : 
```python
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
        "versions": [{"number": 1,
                      "releaseNote": None,
                      "graph": {"jobNodes": [{"id": "00000000-0000-0000-0000-000000000000",
                                              "job": {"id": "6f56e714-37e4-4596-ae20-7016a1d954e9", "name": "Spark 2.4 java"}, 
                                              "position": None,
                                              "nextNodes": ["00000000-0000-0000-0000-000000000001"]},
                                             {"id": "00000000-0000-0000-0000-000000000001",
                                              "job": {"id": "6ea1b022-db8b-4af7-885b-56ddc9ba764a", "name": "bash"},
                                              "position": None,
                                              "nextNodes": []}],
                               "conditionNodes": []},
                      "creationDate": "2022-01-31T10:36:42.327Z",
                      "creator": "john.doe",
                      "isCurrent": True,
                      "isMajor": False
                    }],
        "creationDate": "2022-01-31T10:36:42.327Z",
        "creator": "john.doe",
        "isScheduled": False,
        "cronScheduling": null,
        "scheduleStatus": null,
        "scheduleTimezone": "UTC",
        "isLegacyPipeline": False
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
        "versions": [{"number": 1,
                      "releaseNote": None,
                      "graph": {"jobNodes": [{"id": "00000000-0000-0000-0000-000000000002",
                                              "job": {"id": "6f56e714-37e4-4596-ae20-7016a1d459e9", "name": "Job test 1"}, 
                                              "position": None,
                                              "nextNodes": ["00000000-0000-0000-0000-000000000001"]},
                                             {"id": "00000000-0000-0000-0000-000000000003",
                                              "job": {"id": "6ea1b022-db8b-4af7-885b-56ddc9ba647a", "name": "Job test 2"},
                                              "position": None,
                                              "nextNodes": []}],
                               "conditionNodes": []},
                      "creationDate": "2022-02-03T14:41:39.422Z",
                      "creator": "john.doe",
                      "isCurrent": True,
                      "isMajor": False
                    }],
        "creationDate": "2022-02-03T14:41:39.422Z",
        "creator": "john.doe",
        "isScheduled": False,
        "cronScheduling": null,
        "scheduleStatus": null,
        "scheduleTimezone": "UTC",
        "isLegacyPipeline": False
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
```python
{
  "graphPipeline": {
    "id": "5d1999f5-fa70-47d9-9f41-55ad48333629",
    "name": "Pipeline A",
    "description": "My Pipeline A",
    "alerting": null,
    "pipelineInstanceCount": 0,
    "instances": [],
     "versions": [{"number": 1,
                      "releaseNote": None,
                      "graph": {"jobNodes": [{"id": "00000000-0000-0000-0000-000000000000",
                                              "job": {"id": "6f56e714-37e4-4596-ae20-7016a1d954e9", "name": "Spark 2.4 java"}, 
                                              "position": None,
                                              "nextNodes": ["00000000-0000-0000-0000-000000000001"]},
                                             {"id": "00000000-0000-0000-0000-000000000001",
                                              "job": {"id": "6ea1b022-db8b-4af7-885b-56ddc9ba764a", "name": "bash"},
                                              "position": None,
                                              "nextNodes": []}],
                               "conditionNodes": []},
                      "creationDate": "2022-01-31T10:36:42.327Z",
                      "creator": "john.doe",
                      "isCurrent": True,
                      "isMajor": False
                    }],
    "creationDate": "2022-01-31T10:36:42.327Z",
    "creator": "john.doe",
    "isScheduled": False,
    "cronScheduling": null,
    "scheduleStatus": null,
    "scheduleTimezone": "UTC",
    "isLegacyPipeline": False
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
```python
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
```python
{
  "createGraphPipeline": {
    "id": "ca79c5c8-2e57-4a35-bcfc-5065f0ee901c"
  }
}
```

## Editing a pipeline

**saagieapi.pipelines.edit**

Example : 

```python
saagieapi.pipelines.edit(pipeline_id="ca79c5c8-2e57-4a35-bcfc-5065f0ee901c", name = "Amazing Pipeline 2")

```
Response payload example : 
```python
{
   "editPipeline":{
      "id":"ca79c5c8-2e57-4a35-bcfc-5065f0ee901c",
      "name":"Amazing Pipeline 2",
      "description":"",
      "alerting":None,
      "isScheduled":True,
      "cronScheduling":"0 0 1 * *",
      "scheduleTimezone":"UTC"
   }
}
```

## Upgrading a pipeline

**saagieapi.pipelines.upgrade**

Example : 

```python
#Add new Job to pipeline
job3_id = "e5e9fa38-1af8-42e7-95df-8d983eb78387"

#Recreate a new GraphPipeline instance 
job_node1 = JobNode(job1_id)
job_node2 = JobNode(job2_id)
job_node3 = JobNode(job3_id)
condition_node_1 = ConditionNode()
job_node1.add_next_node(condition_node_1)
condition_node_1.add_success_node(job_node2)
condition_node_1.add_failure_node(job_node3)
graph_pipeline = GraphPipeline()
graph_pipeline.add_root_node(job_node1)

saagie.pipelines.upgrade(pipeline_id="ca79c5c8-2e57-4a35-bcfc-5065f0ee901c", graph_pipeline=graph_pipeline)

```
Response payload example : 
```python
{
   "addGraphPipelineVersion":{
      "number":4,
      "releaseNote":"",
      "graph":{
         "jobNodes":[
            {
               "id":"82383907-bdd9-4d66-bc00-a84ff3a9caee",
               "job":{
                  "id":"7a706539-69dd-4f5d-bba3-4eac6be74d8d"
               }
            },
            {
               "id":"5501eea2-e7af-4b44-a784-387f133b28c6",
               "job":{
                  "id":"3dbbb785-a7f4-4840-9f98-814b105a1a31"
               }
            },
            {
               "id":"560d99bb-4e7b-4ab4-a5df-d879d31b4c0a",
               "job":{
                  "id":"e5e9fa38-1af8-42e7-95df-8d983eb78387"
               }
            }
         ],
         "conditionNodes":[
            {
               "id":"9d0e886c-7771-4aa7-8321-cbccfaf4d3bb"
            }
         ]
      },
      "creationDate":"2022-04-28T15:35:32.381215Z[UTC]",
      "creator":"john.doe",
      "isCurrent":True,
      "isMajor":False
   }
}
```

## Running a pipeline

**saagieapi.pipelines.run**

Example : 

```python
saagieapi.pipelines.run(pipeline_id="ca79c5c8-2e57-4a35-bcfc-5065f0ee901c")

```
Response payload example : 
```python
{
   "runPipeline":{
      "id":"975253ea-1b91-4633-acdf-dd9b09d53b18",
      "status":"REQUESTED"
   }
}
```

## Running with callback a pipeline

**saagieapi.pipelines.run_with_callback**

Example : 

```python
saagieapi.pipelines.run_with_callback(pipeline_id="ca79c5c8-2e57-4a35-bcfc-5065f0ee901c")

```

Response payload example : 
```python
"SUCCEEDED"
```

## Stopping a pipeline

**saagieapi.pipelines.stop**

Example : 
```python
pipeline_instance_id = saagieapi.pipelines.run(pipeline_id="ca79c5c8-2e57-4a35-bcfc-5065f0ee901c")
saagie.pipelines.stop(pipeline_instance_id )

```
Response payload example : 
```python
{
   "stopPipelineInstance":{
      "id":"0a83faaa-c4e9-4141-82d0-c434fcfb0f10",
      "number":1,
      "status":"KILLING",
      "startTime":"2022-04-28T14:30:17.734Z",
      "endTime":None,
      "pipelineId":"ca79c5c8-2e57-4a35-bcfc-5065f0ee901c"
   }
}
```

## Deleting a pipeline

**saagieapi.pipelines.delete**

Example : 
```python
pipeline_instance_id = saagieapi.pipelines.delete(pipeline_id="ca79c5c8-2e57-4a35-bcfc-5065f0ee901c")
```
Response payload example : 
```python
{
   "deletePipeline":True
}
```

## Exporting a pipeline

**saagieapi.pipelines.export**

Example : 
```python
saagieapi.pipelines.export(pipeline_id="ca79c5c8-2e57-4a35-bcfc-5065f0ee901c", 
                           output_folder="./output/pipeline/",
                           error_folder="./output/error/pipeline/",
                           versions_only_current=True)
```
Response payload example : 
```python
True
```

## Importing a pipeline

**saagieapi.pipelines.import_from_json**

Example : 
```python
saagieapi.pipelines.import_from_json(json_file="/path/to/the/json/file.json", 
                                     project_id="860b8dc8-e634-4c98-b2e7-f9ec32ab4771")
```
Response payload example : 
```python
True
```