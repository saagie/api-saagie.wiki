1. [Listing apps in project](#Listing-apps-in-project)
2. [Getting apps information](#Getting-apps-information)
3. [Creating app from Docker image](#Creating-app-from-Docker-image)
4. [Creating app from catalog](#Creating-app-from-catalog)
5. [Editing an app](#Edit-an-app)
6. [Deleting an app](#Deleting-an-app)
7. [Running an app](#Running-an-app)
8. [Stopping an app](#Stopping-an-app)
9. [Exporting an app](#Exporting-an-app)
10. [Importing an app](#Importing-an-app)
11. [Getting app id from name](#Getting-app-id-from-name)

## Listing apps in project

**saagieapi.apps.list_for_project**

Example : 

```python
saagieapi.apps.list_for_project(project_id = your_project_id)
```

**Since version 2.0.0**: 

Response payload example : 
```python
{'project': {'apps': [{'id': 'd0d6a466-10d9-4120-8101-56e46563e05a',
    'name': 'Jupyter Notebook',
    'description': '',
    'creationDate': '2022-02-23T08:50:24.326Z',
    'creator': 'user.test',
    'versions': [{'number': 1,
      'creationDate': '2022-02-23T08:50:24.327Z',
      'releaseNote': '',
      'dockerInfo': None,
      'runtimeContextId': 'jupyter-notebook-v2',
      'creator': 'user.test',
      'ports': [{'name': 'Notebook',
        'number': 8888,
        'isRewriteUrl': False,
        'basePathVariableName': 'SAAGIE_BASE_PATH',
        'scope': 'PROJECT',
        'internalUrl': 'http://app-d0d6a466-10d9-4120-8101-56e46563e05a:8888'}],
      'isMajor': False,
      'volumesWithPath': [{'path': '/notebooks-dir',
        'volume': {'id': '68a50c6b-3737-4b68-b033-464eedd02eb1',
         'name': 'storage jupyter notebook',
         'creator': 'user.test',
         'description': 'Automatically created by migration from app 68a50c6b-3737-4b68-b033-464eedd02eb1',
         'size': '128 MB',
         'projectId': '96a12345-303d-43cf-adb2-a7300d5bb9df',
         'creationDate': '2022-02-23T08:50:24.327Z',
         'linkedApp': {'id': 'd0d6a466-10d9-4120-8101-56e46563e05a',
          'name': 'jupyter notebook'}}}]}],
    'currentVersion': {'number': 1,
     'creationDate': '2022-02-23T08:50:24.327Z',
     'releaseNote': '',
     'dockerInfo': None,
     'runtimeContextId': 'jupyter-notebook-v2',
     'creator': 'user.test',
     'ports': [{'name': 'Notebook',
       'number': 8888,
       'isRewriteUrl': False,
       'basePathVariableName': 'SAAGIE_BASE_PATH',
       'scope': 'PROJECT',
       'internalUrl': 'http://app-d0d6a466-10d9-4120-8101-56e46563e05a:8888'}],
     'isMajor': False,
     'volumesWithPath': [{'path': '/notebooks-dir',
       'volume': {'id': '68a50c6b-3737-4b68-b033-464eedd02eb1',
        'name': 'storage jupyter notebook',
        'creator': 'user.test',
        'description': 'Automatically created by migration from app 68a50c6b-3737-4b68-b033-464eedd02eb1',
        'size': '128 MB',
        'projectId': '96a12345-303d-43cf-adb2-a7300d5bb9df',
        'creationDate': '2022-02-23T08:50:24.327Z',
        'linkedApp': {'id': 'd0d6a466-10d9-4120-8101-56e46563e05a',
         'name': 'jupyter notebook'}}}]},
    'technology': {'id': '7d3f247c-b5a9-4a34-a0a2-f6b209bc2b63'},
    'linkedVolumes': [{'id': '68a50c6b-3737-4b68-b033-464eedd02eb1',
      'name': 'storage jupyter notebook',
      'creator': 'qiwei.he',
      'description': 'Automatically created by migration from app 68a50c6b-3737-4b68-b033-464eedd02eb1',
      'size': '128 MB',
      'creationDate': '2022-02-23T08:50:24.327Z'}],
    'isGenericApp': False,
    'history': {'id': 'affea4dd-d894-4742-bbd2-dd3a09c92020',
     'events': [{'event': {'recordAt': '2022-06-29T07:40:19.754Z',
        'executionId': '5980d8cf-7cb6-4340-bd84-d3d17bdb5ab6'},
       'transitionTime': '2022-06-29T07:40:19.754Z'},
      {'event': {'recordAt': '2022-06-29T07:40:19.974Z',
        'executionId': '5980d8cf-7cb6-4340-bd84-d3d17bdb5ab6'},
       'transitionTime': '2022-06-29T07:40:19.974Z'}],
     'runningVersionNumber': 1,
     'currentDockerInfo': {'image': 'saagie/jupyter-python-nbk:v2-1.95.0',
      'dockerCredentialsId': None},
     'currentStatus': 'STOPPED',
     'currentExecutionId': 'f29c940f-4622-4263-8cec-41ae68513885',
     'startTime': '2022-06-29T08:14:49.205Z',
     'stopTime': '2022-06-29T08:19:59.946Z'},
    'alerting': None,
    'resources': None}
   ]}}


```

**Until version 1.1.4:**

```python
{
    "labWebApps": [
        {
            "id": "7bf350fc-xxxx-xxxx-xxxx-3bf9298b27fa",
            "name": "test apps",
            "description": "",
            "countJobInstance": 0,
            'instances': [{'id': '56c6b19f-9890-4762-b682-e9c569b3d631',
                           'status': 'KILLED',
                           'statusDetails': None,
                           'startTime': '2022-03-21T11:10:01.497Z',
                           'endTime': '2022-03-25T13:30:14.615Z'},
                          {'id': 'be94118b-7aa9-4aae-8652-93bdc2c5a24f',
                           'status': 'KILLED',
                           'statusDetails': None,
                           'startTime': '2022-03-21T11:09:11.293Z',
                           'endTime': '2022-03-21T11:09:55.46Z'}],
            "versions": [
                {
                    "number": 1,
                    "creationDate": "2022-04-27T09:48:46.867Z",
                    "releaseNote": "",
                    "runtimeVersion": None,
                    "commandLine": None,
                    "isMajor": False,
                    "isCurrent": True,
                    "dockerInfo": {
                        "image": "saagie/",
                        "dockerCredentialsId": None
                    },
                    "exposedPorts": [],
                    "storagePaths": []
                }
            ],
            "category": "",
            "technology": {"id": "36912c68-xxxx-xxxx-xxxx-b5ded8eb7b13"},
            "alerting": None,
            "creationDate": "2022-04-27T09:48:46.867Z",
            "isDeletable": True,
            "graphPipelines": [],
            "storageSizeInMB": 128,
            "doesUseGPU": False,
            "resources": None
        },
        {
            "id": "7bf350fc-xxxx-xxxx-xxxx-3bf9298b27fa",
            "name": "test apps2",
            "description": "",
            "countJobInstance": 0,
            ..........
                ..........
        }
    ]
}

```



## Getting apps information

**saagieapi.apps.get_info**

Example : 

```python
saagieapi.apps.get_info(app_id = your_app_id)

```

**Since version 2.0.0**: 

Response payload example : 
```python
{'app': {'id': 'b6e846d7-d871-46db-b858-7d39d6b60123',
  'name': 'Jupyter lab',
  'creationDate': '2022-05-09T14:12:31.819Z',
  'technology': {'id': '7d3f247c-b5a9-4a34-a0a2-f6b209bc2b63'},
  'project': {'id': '96a74193-303d-43cf-adb2-a7300d5bb9df',
   'name': 'Saagie testing tool '},
  'description': '',
  'currentVersion': {'number': 1,
   'creator': 'qiwei.he',
   'creationDate': '2022-05-09T14:12:31.819Z',
   'releaseNote': 'First version of Jupyter Notebook with Spark 3.1 into Saagie.',
   'dockerInfo': None,
   'runtimeContextId': 'jupyter-spark-3.1',
   'ports': [{'name': 'Notebook',
     'number': 8888,
     'isRewriteUrl': False,
     'basePathVariableName': 'SAAGIE_BASE_PATH',
     'scope': 'PROJECT',
     'internalUrl': 'http://app-b6e846d7-d871-46db-b858-7d39d6b60146:8888'},
    {'name': 'SparkUI',
     'number': 8080,
     'isRewriteUrl': False,
     'basePathVariableName': 'SPARK_UI_PATH',
     'scope': 'PROJECT',
     'internalUrl': 'http://app-b6e846d7-d871-46db-b858-7d39d6b60146:8080'}],
   'volumesWithPath': [{'path': '/notebooks-dir',
     'volume': {'id': 'c163216a-b024-4cb1-8aae-0664bf2f58b4',
      'name': 'storage Jupyter lab',
      'creator': 'qiwei.he',
      'description': 'Automatically created by migration from app c163216a-b024-4cb1-8aae-0664bf2f58b4',
      'size': '128 MB',
      'projectId': '96a74193-303d-43cf-adb2-a7300d5bb9df',
      'creationDate': '2022-05-09T14:12:31.819Z',
      'linkedApp': {'id': 'b6e846d7-d871-46db-b858-7d39d6b60146',
       'name': 'Jupyter lab'}}}],
   'isMajor': False},
  'history': {'id': '4f60dd23-4ec2-4996-b4da-d95376d72387',
   'currentStatus': 'STARTED',
   'currentExecutionId': 'f2d81d93-e1ae-4b09-a77e-4e50c13971ce',
   'currentDockerInfo': {'image': 'saagie/jupyter-python-nbk:pyspark-3.1.1-1.111.0',
    'dockerCredentialsId': None},
   'startTime': '2022-09-21T09:47:27.342Z',
   'events': [{'event': {'recordAt': '2022-06-21T12:57:22.734Z',
      'executionId': '7eb4649c-2bcf-4062-a7d2-528a9d950e6d',
      'versionNumber': 1,
      'author': 'user.test'}},
    {'event': {'recordAt': '2022-06-21T12:57:22.9Z',
      'executionId': '7eb4649c-2bcf-4062-a7d2-528a9d950e6d',
      'status': 'STARTING'}},
    {'event': {'recordAt': '2022-06-21T12:57:35.443Z',
      'executionId': '7eb4649c-2bcf-4062-a7d2-528a9d950e6d',
      'status': 'STARTED'}},
    {'event': {'recordAt': '2022-06-24T14:28:01.647Z',
      'executionId': '7eb4649c-2bcf-4062-a7d2-528a9d950e6d',
      'author': 'user.test'}},
    {'event': {'recordAt': '2022-06-24T14:28:01.726Z',
      'executionId': '7eb4649c-2bcf-4062-a7d2-528a9d950e6d',
      'status': 'STOPPING'}},
    {'event': {'recordAt': '2022-06-24T14:28:01.81Z',
      'executionId': '7eb4649c-2bcf-4062-a7d2-528a9d950e6d',
      'status': 'STOPPED'}},
    {'event': {'recordAt': '2022-06-29T07:41:41.713Z',
      'executionId': '9e525435-684f-470e-9818-fb865776da09',
      'versionNumber': 1,
      'author': 'user.test'}},
    {'event': {'recordAt': '2022-06-29T07:41:41.912Z',
      'executionId': '9e525435-684f-470e-9818-fb865776da09',
      'status': 'STARTING'}},
    {'event': {'recordAt': '2022-06-29T07:48:22.359Z',
      'executionId': '9e525435-684f-470e-9818-fb865776da09',
      'status': 'STARTED'}}
    ]},
  'isGenericApp': False,
  'alerting': None,
  'resources': None,
  'linkedVolumes': [{'size': '128 MB'}]}}
```

**Until version 1.1.4**:

```python
{
    "labWebApp":
        {
            "id": "your_app_id",
            "name": "test apps",
            "description": "",
            "countJobInstance": 2,
            'instances': [{'id': '56c6b19f-9890-4762-b682-e9c569b3d631',
                           'status': 'KILLED',
                           'statusDetails': None,
                           'startTime': '2022-03-21T11:10:01.497Z',
                           'endTime': '2022-03-25T13:30:14.615Z'},
                          {'id': 'be94118b-7aa9-4aae-8652-93bdc2c5a24f',
                           'status': 'KILLED',
                           'statusDetails': None,
                           'startTime': '2022-03-21T11:09:11.293Z',
                           'endTime': '2022-03-21T11:09:55.46Z'}],
            "versions": [
                {
                    "number": 1,
                    "creationDate": "2022-04-27T09:48:46.867Z",
                    "releaseNote": "",
                    "runtimeVersion": None,
                    "commandLine": None,
                    "isMajor": False,
                    "isCurrent": True,
                    "dockerInfo": {
                        "image": "saagie/xxxx",
                        "dockerCredentialsId": None
                    },
                    "exposedPorts": [],
                    "storagePaths": []
                }
            ],
            "category": "",
            "technology": {"id": "36912c68-xxxx-xxxx-xxxx-b5ded8eb7b13"},
            "alerting": None,
            "creationDate": "2022-04-27T09:48:46.867Z",
            "isDeletable": True,
            "graphPipelines": [],
            "storageSizeInMB": 128,
            "doesUseGPU": False,
            "resources": None
        }
}
```


## Creating app from Docker image

**saagieapi.apps.create_from_scratch**

**Since version 2.0.0**: 

Example : 

```python
saagieapi.apps.create_from_scratch(project_id=project_id, app_name="App Example Scratch", image="saagie/ttyd-saagie:1.0", 
                                   exposed_ports=[{"basePathVariableName":"SAAGIE_BASE_PATH",
                                                   "isRewriteUrl":True,
                                                   "scope":"PROJECT",
                                                   "number":7681,
                                                   "name":"ttyd"}])

```

Response payload example : 
```python
{'createApp': {'id': '1221f83e-52de-4beb-89a0-1505de4e875f'}}

```

**Until version 1.1.4**: 

Example:

```python
saagieapi.apps.create_from_scratch(project_id=project_id, app_name="App Example Scratch", image="saagie/ttyd-saagie:1.0", 
                                   exposed_ports=[{"basePathVariableName":"SAAGIE_BASE_PATH",
                                                   "isRewriteUrl":True,
                                                   "isAuthenticationRequired":True,
                                                   "port":7681,
                                                   "name":"ttyd"}])
```

Response payload example : 
```python
{
     "createJob": 
     {
	"id": "befeacff-8b3b-4269-bf6d-73b5f369313a",
  	"versions": [
             {
                 "number": 1, 
                 "__typename": "JobVersion"
              }
         ],
  	"__typename": "Job"
     }
 }

```



## Creating app from catalog

**saagieapi.apps.create_from_catalog**

**Since version 2.0.0**: 

Example : 

```python
saagieapi.apps.create_from_catalog(project_id=your_project_id, context="7.15.1", technology_name="kibana")
```

Response payload example : 
```python
{'installApp': {'id': 'a6de6956-4038-493e-bbd3-f7b3616df39e',
  'name': 'Kibana'}}
```

**Until version 1.1.4**: 

Example : 

```python
saagieapi.apps.create_from_catalog(project_id=your_project_id, app_name="App_Example_Scratch",
				   technology="Kibana", technology_catalog="Saagie",
				   context="7.6.2" )
```

Response payload example : 
```python
{
   "createJob": 
     {
	"id": "2606b940-3537-40ac-8f3c-9f3f383b6bfe",
  	"versions":[
             {
                "number": 1, 
                "__typename": "JobVersion"
             }
        ],
  	"__typename": "Job"
     }
 }
```


## Editing an app

**saagieapi.apps.edit**

Example : 

```python
saagieapi.apps.edit(app_id="a6de6956-4038-493e-bbd3-f7b3616df39e",app_name= "App_Example_Catalog_modify", emails=["hello.world@gmail.com"], status_list=["FAILED"])
```
**Since version 2.0.0**:

Response payload example : 
```python
{'editApp': {'id': 'a6de6956-4038-493e-bbd3-f7b3616df39e'}}
```

**Until version 1.1.4**:

```python
{
   "editJob": 
   {
	"id": "befeacff-8b3b-4269-bf6d-73b5f369313a",
  	"name": "App_Example_Scratch_modify",
  	"description": "",
  	"creationDate": "2022-04-28T10:33:22.329Z",
  	"technology": {"id": "36912c68-d084-43b9-9fda-b5ded8eb7b13"},
  	"alerting": None
  	}
 }
```

## Deleting an app

**saagieapi.apps.delete**

Example : 

```python
saagieapi.apps.delete(app_id="a6de6956-4038-493e-bbd3-f7b3616df39e")
```

Response payload example : 
```python
{'deleteApp': {'id': 'a6de6956-4038-493e-bbd3-f7b3616df39e'}}

```


## Running an app

**saagieapi.apps.run**

Example : 

```python
saagieapi.apps.run(app_id="a6de6956-4038-493e-bbd3-f7b3616df39e")
```

**Since version 2.0.0**:

Response payload example : 
```python
{'runApp': {'id': 'a6de6956-4038-493e-bbd3-f7b3616df39e',
  'versions': [{'number': 1}],
  'history': {'id': 'ba494615-88b7-4c54-ad57-34a90461c407',
   'currentDockerInfo': {'image': 'saagie/kibana:7.15.1-1.108.0',
    'dockerCredentialsId': None},
   'runningVersionNumber': 1,
   'currentStatus': 'STOPPED'}}}
```

**Until version 1.1.4**:

```python
{
    "runJob":
    {
        "id": "6bd314a7-f929-4e55-ab1e-0ade7d91a607",
        "status": "REQUESTED"
    }
}
```


## Stopping an app

**saagieapi.apps.stop**

**Since version 2.0.0**:

Example : 

```python
saagie_api.apps.stop(app_id = "a6de6956-4038-493e-bbd3-f7b3616df39e")
```

Response payload example : 
```python
{'stopApp': {'id': 'a6de6956-4038-493e-bbd3-f7b3616df39e',
  'history': {'id': 'ba494615-88b7-4c54-ad57-34a90461c407',
   'runningVersionNumber': 1,
   'currentStatus': 'STARTED'}}}
```

**Until version 1.1.4**:

Example : 

```python
saagie_api.apps.stop(app_instance_id=your_app_instance_id)
```

Response payload example : 
```python
{
    "stopJobInstance": 
       {
	"id": "9a9b5ff1-b97d-4a81-adc2-a3e392647a8f",
  	"number": 1,
  	"status": "KILLING",
  	"startTime": "2022-04-28T10:48:35.331Z",
  	"endTime": None,
  	"jobId": "2606b940-3537-40ac-8f3c-9f3f383b6bfe"
  	}
}
```

## Exporting an app

**saagieapi.apps.export**

Example : 

```python
saagieapi.apps.export(app_id="befeacff-8b3b-4269-bf6d-73b5f369313a", 
                      output_folder="./output/app/",
                      error_folder="./output/error/",
                      versions_only_current=True)
```
Response payload example :
```
True
```

## Importing an app

**saagieapi.apps.import_from_json**

Example : 

```python
saagieapi.apps.import_from_json(json_file="/path/to/the/json/file.json", 
                      project_id="860b8dc8-e634-4c98-b2e7-f9ec32ab4771")
```
Response payload example :
```
True
```

## Getting app id from name

**saagieapi.apps.get_id**

Example : 

```python
saagieapi.apps.get_id(project_name="Test project", app_name="Grafana")
```
Response payload example :
```
f5fce22d-2152-4a01-8c6a-4c2eb4808b6d
```