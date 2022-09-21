1. [Listing repositories](#Listing-repositories)
2. [Getting repository information](#Getting-repository-information)
3. [Creating a repository from uploaded file](#Creating-a-repository-from-uploaded-file)
4. [Creating a repository fetch from url](#Creating-a-repository-fetch-from-url)
5. [Editing a repository fetch from url](#Editing-a-repository-fetch-from-url)
6. [Synchronizing a repository](#Synchronizing-a-repository)
7. [Reverting to last synchronization](#Reverting-to-last-synchronization)
8. [Deleting a repository](#Deleting-a-repository)

## Listing repositories

**saagie.repositories.list**

Example :

```python
saagieapi.repositories.list()

```
Response payload example :
```python
{'repositories': [{'id': '9fcbddfe-a7b7-4d25-807c-ad030782c923',
   'name': 'Saagie',
   'synchronizationReports': {'lastReversibleId': 'a17c73ed-fca1-4f25-a343-914c7ac23bae',
    'count': 1,
    'list': [{'endedAt': '2022-09-12T10:27:44.549Z',
      'issues': [],
      'revert': None}]},
   'technologies': [
    {'available': True,
     'id': '9f188511-d49f-4129-9d6d-f4d451f42acd',
     'label': 'Java/Scala'},
    {'available': True,
     'id': '46cede50-c22a-4b95-9088-3251d0466458',
     'label': 'SQOOP'},
    {'available': True,
     'id': '0db6d0a7-ad4b-45cd-8082-913a192daa25',
     'label': 'Python'},
    {'available': True,
     'id': 'db34c9b9-47c7-4dc6-8c3c-2d8ccf5afa11',
     'label': 'AWS Lambda'}],
   'source': {'url': 'https://github.com/saagie/technologies/releases/latest/download/technologies.zip'}}
]}
```

## Getting repository information

**saagieapi.repositories.get_info**

Example :

```python
saagieapi.repositories.get_info(repository_id="9fcbddfe-a7b7-4d25-807c-ad030782c923")

```
Response payload example :
```python
{'repository': {'creationDate': '2020-07-28T08:14:03.134Z',
  'creator': 'Saagie',
  'editor': 'Saagie',
  'id': '9fcbddfe-a7b7-4d25-807c-ad030782c923',
  'modificationDate': '2020-07-28T08:14:03.134Z',
  'name': 'Saagie',
  'readOnly': True,
  'source': {'url': 'https://github.com/saagie/technologies/releases/latest/download/technologies.zip'},
  'synchronizationReports': {'count': 6,
   'list': [{'source': {'url': 'https://github.com/saagie/technologies/releases/latest/download/technologies.zip'},
     'endedAt': '2022-09-12T10:27:44.549Z',
     'startedAt': '2022-09-12T10:27:44.549Z',
     'trigger': {'author': 'hello.world', 'type': 'MANUAL'},
     'technologyReports': [
      {'status': 'UNCHANGED', 'technologyId': 'java-scala', 'message': None},
      {'status': 'UNCHANGED', 'technologyId': 'python', 'message': None},
      {'status': 'UNCHANGED', 'technologyId': 'r', 'message': None},
      {'status': 'UNCHANGED', 'technologyId': 'spark', 'message': None},
      {'status': 'UNCHANGED', 'technologyId': 'sqoop', 'message': None},
      {'status': 'UNCHANGED', 'technologyId': 'talend', 'message': None}],
     'issues': [],
     'revert': None}],
   'lastReversibleId': 'a17c73ed-fca1-4f25-a343-914c7ac23bae'},
  'connectionTypes': [{'id': '5b4b8ffb-9228-4f7a-9d39-67fd3c2862d3',
    'label': 'AWS Connection',
    'actions': {'checkConnection': {'scriptId': '9359e392-58a0-42db-9ce9-b68679aa9131'}}}],
  'technologies': [
   {'id': '1bf79f1d-7e2d-4daf-976d-8702114ab507',
    'technologyId': 'generic',
    'label': 'Generic',
    'icon': 'docker',
    'repositoryId': '9fcbddfe-a7b7-4d25-807c-ad030782c923',
    'available': True,
    'missingFacets': [],
    'description': 'A generic Docker image that can be used to execute code in a Docker container.',
    'contexts': [{'id': 'docker',
      'label': 'Docker',
      'available': True,
      'missingFacets': [],
      'description': None,
      'recommended': False,
      'dockerInfo': None,
      'trustLevel': 'Stable',
      'deprecationDate': None,
      'lastUpdate': '2022-02-21T14:35:41.692Z'}]},
   {'id': 'db34c9b9-47c7-4dc6-8c3c-2d8ccf5afa11',
    'technologyId': 'aws-lambda',
    'label': 'AWS Lambda',
    'icon': 'aws-lambda',
    'repositoryId': '9fcbddfe-a7b7-4d25-807c-ad030782c923',
    'available': True,
    'missingFacets': [],
    'description': 'Run code without thinking about servers. Pay only for the compute time you consume',
    'iconUrl': None,
    'contexts': [{'id': 'functions',
      'label': 'Functions',
      'available': True,
      'missingFacets': [],
      'description': 'AWS Lambda Functions',
      'recommended': False,
      'trustLevel': 'Experimental',
      'deprecationDate': None,
      'lastUpdate': '2022-08-31T13:05:32.031Z',
      'connectionTypeUUID': '5b4b8ffb-9228-4f7a-9d39-67fd3c2862d3',
      'actions': {'getStatus': {'scriptId': '50794533-091b-4d66-9463-96f0ce255785'},
       'start': {'scriptId': '50794533-091b-4d66-9463-96f0ce255785'},
       'stop': None,
       'getLogs': {'scriptId': '50794533-091b-4d66-9463-96f0ce255785'}}}]}]}}
```


## Creating a repository from uploaded file

**saagieapi.repositories.create**

Example :

```python
saagie.repositories.create(name="hello world repo", file="./test_input/technologies.zip")
```

Response payload example :
```python
{'addRepository': {'count': 1,
  'objects': [{'id': 'd04e578f-546a-41bf-bb8c-790e99a4f6c8',
    'name': 'hello world repo'}]}}
```


## Creating a repository fetch from url

**saagieapi.repositories.create**

Example :

```python
saagie.repositories.create(name="hello world2 repo", url= "https://github.com/saagie/technologies-community/releases/download/0.64.0/technologies.zip")
```

Response payload example :
```python
{'addRepository': {'count': 1,
  'objects': [{'id': '163360ba-3254-490e-9eec-ccd1dc096fd7',
    'name': 'hello world2 repo'}]}}
```


## Editing a repository fetch from url

**saagieapi.repositories.edit**

Example :

```python
saagieapi.repositories.edit(repository_id="163360ba-3254-490e-9eec-ccd1dc096fd7", 
                            name="new name repo", 
                            url="https://github.com/saagie/technologies-community/releases/download/0.62.0/technologies.zip", 
                            trigger_synchronization=True)
```

Response payload example :
```python
{'editRepository': {'count': 1,
  'objects': [{'name': 'new name repo',
    'source': {'url': 'https://github.com/saagie/technologies-community/releases/download/0.62.0/technologies.zip'},
    'id': '163360ba-3254-490e-9eec-ccd1dc096fd7'}]}}
```


## Synchronizing a repository
If you want synchronize manually a repository or if you want change the uploaded zip file for a specific repository, please use this function.

**saagieapi.repositories.synchronize**
Example :

```python
saagie.repositories.synchronize(repository_id="d04e578f-546a-41bf-bb8c-790e99a4f6c8", file="./test_input/new_technologies.zip")
```

Response payload example :
```python
{'synchronizeRepository': {'count': 5,
  'report': {'id': '47589bad-729d-4afe-99e8-05824dd66858',
   'endedAt': '2022-09-21T12:15:50.513Z',
   'startedAt': '2022-09-21T12:15:50.513Z',
   'trigger': {'author': 'hello.world', 'type': 'MANUAL'},
   'technologyReports': [{'status': 'DELETED', 'technologyId': 'aws-batch'},
    {'status': 'DELETED', 'technologyId': 'aws-emr'},
    {'status': 'DELETED', 'technologyId': 'aws-glue'},
    {'status': 'DELETED', 'technologyId': 'aws-lambda'},
    {'status': 'UNCHANGED', 'technologyId': 'cloudbeaver'},
    {'status': 'UNCHANGED', 'technologyId': 'dash'},
   'issues': []},
  'repositoryId': '0e09c160-7f68-402e-9156-0d414e53318b',
  'repositoryName': 'hello world repo'}}
```


## Reverting to last synchronization

**saagieapi.repositories.revert_last_synchronization**

Example :

```python
saagieapi.repositories.revert_last_synchronization(repository_id="163360ba-3254-490e-9eec-ccd1dc096fd7")
```

Response payload example :
```python
{'revertLastSynchronization': {'report': {'id': 'f40650aa-73c0-4388-9742-331f8147b1a9',
   'trigger': {'author': 'hello.world', 'type': 'URL_UPDATE'},
   'endedAt': '2022-09-21T12:04:41.551Z',
   'startedAt': '2022-09-21T12:04:41.551Z'},
  'repositoryName': 'new name repo',
  'repositoryId': '163360ba-3254-490e-9eec-ccd1dc096fd7'}}
```


## Deleting a repository

**saagieapi.repositories.delete**

Example :

```python
saagieapi.repositories.delete(repository_id="163360ba-3254-490e-9eec-ccd1dc096fd7")
```

Response payload example :
```python
{'removeRepository': {'id': '163360ba-3254-490e-9eec-ccd1dc096fd7',
  'name': 'new name repo'}}
```