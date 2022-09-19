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

## Listing apps in project

**saagieapi.apps.list_for_project**

Example : 

```python
saagieapi.apps.list_for_project(project_id = your_project_id)

```
Response payload example : 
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
saagieapi.apps.get_info(your_app_id)

```

Response payload example : 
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

Example : 

```python
saagieapi.apps.create_from_scratch(project_id=your_project_id, app_name="App Example Scratch", image="xxxx/xxxx")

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
saagieapi.apps.edit(app_id="befeacff-8b3b-4269-bf6d-73b5f369313a",app_name= "App_Example_Scratch_modify")
```

Response payload example : 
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
saagieapi.apps.delete(app_id=your_app_id)
```

Response payload example : 
```python


```
For the moment, the function returns an error even if it works


## Running an app

**saagieapi.apps.run**

Example : 

```python
saagie.apps.run("befeacff-8b3b-4269-bf6d-73b5f369313a")
```

Response payload example : 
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

Example : 

```python
saagieapi.apps.stop(app_instance_id=your_app_instance_id)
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