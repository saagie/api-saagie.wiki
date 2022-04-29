
1. [Listing credentials](#Listing-credentials)
2. [Getting credentials information](#Getting-credentials-information)
3. [Getting credentials information for username](#Getting-credentials-information-for-username)
4. [Upgrading credentials](#Upgrading-credentials)
5. [Upgrading credentials for username](#Upgrading-credentials-for-username)
6. [Creating docker credentials](#Creating-docker-credentials)
7. [Deleting docker credentials](#Deleting-docker-credentials)
8. [Deleting docker credentials for username](#Deleting-docker-credentials-for-username)

## Listing credentials

**saagieapi.docker_credentials.list_for_project**

Example : 

```python
saagieapi.docker_credentials.list_for_project(project_id="860b8dc8-e734-4c98-b2e7-f9ec32ab4771")

```
Response payload example : 
```python
{
   "allDockerCredentials":[
      {
         "id":"0cb2662f-84eb-4a7d-93cb-2340f7773bce",
         "registry":None,
         "username":"myuser",
         "lastUpdate":"2022-04-26T14:20:17.118Z",
         "jobs":[
            
         ]
      }
   ]
}
```

## Getting credentials information

**saagieapi.docker_credentials.get_info**

Example : 

```python
saagieapi.docker_credentials.get_info(project_id="860b8dc8-e734-4c98-b2e7-f9ec32ab4771", credential_id="0cb2662f-84eb-4a7d-93cb-2340f7773bce")

```
Response payload example : 
```python
{
   "dockerCredentials":{
      "id":"0cb2662f-84eb-4a7d-93cb-2340f7773bce",
      "registry":None,
      "username":"myuser",
      "lastUpdate":"2022-04-27T08:15:41.023Z",
      "jobs":[
         
      ]
   }
}
```

## Getting credentials information for username

**saagieapi.docker_credentials.get_info_for_username**

Example : 

```python
saagieapi.docker_credentials.get_info_for_username(project_id="860b8dc8-e734-4c98-b2e7-f9ec32ab4771", username="myuser")

```
Response payload example : 
```python
{
         "id":"0cb2662f-84eb-4a7d-93cb-2340f7773bce",
         "registry":None,
         "username":"myuser",
         "lastUpdate":"2022-04-26T14:20:17.118Z",
         "jobs":[
            
         ]
      }
```

## Upgrading credentials

**saagieapi.docker_credentials.upgrade**

Example : 

```python
saagieapi.docker_credentials.upgrade(project_id="860b8dc8-e734-4c98-b2e7-f9ec32ab4771", credential_id="0cb2662f-84eb-4a7d-93cb-2340f7773bce", username="myuser", password="mypassword")

```
Response payload example : 
```python
{
   "updateDockerCredentials":{
      "id":"0cb2662f-84eb-4a7d-93cb-2340f7773bce",
      "registry":None,
      "username":"myuser",
      "lastUpdate":"2022-04-26T14:20:17.138482Z[UTC]"
   }
}
```

## Upgrading credentials for username

**saagieapi.docker_credentials.upgrade_for_username**

Example : 

```python
saagieapi.docker_credentials.upgrade_for_username(project_id="860b8dc8-e734-4c98-b2e7-f9ec32ab4771", username="myuser", password="mypassword")

```
Response payload example : 
```python
{
   "updateDockerCredentials":{
      "id":"0cb2662f-84eb-4a7d-93cb-2340f7773bce",
      "registry":None,
      "username":"myuser",
      "lastUpdate":"2022-04-26T14:20:17.138482Z[UTC]"
   }
}
```

## Creating docker credentials

**saagieapi.docker_credentials.create**

Example : 

```python
saagieapi.docker_credentials.create(project_id="860b8dc8-e734-4c98-b2e7-f9ec32ab4771", username="myuser", password="mypassword")

```
Response payload example : 
```python
{
   "createDockerCredentials":{
      "id":"0cb2662f-84eb-4a7d-93cb-2340f7773bce",
      "registry":None,
      "username":"myuser",
      "lastUpdate":"2022-04-26T14:20:17.138482Z[UTC]"
   }
}
```

## Deleting docker credentials

**saagieapi.docker_credentials.delete**

Example : 

```python
saagieapi.docker_credentials.delete(project_id="860b8dc8-e734-4c98-b2e7-f9ec32ab4771", credential_id="0cb2662f-84eb-4a7d-93cb-2340f7773bce")

```
Response payload example : 
```python
{'deleteDockerCredentials': True}
```

## Deleting docker credentials for username

**saagieapi.docker_credentials.delete_for_username**

Example : 

```python
saagieapi.docker_credentials.delete_for_username(project_id="860b8dc8-e734-4c98-b2e7-f9ec32ab4771", username="myuser")

```
Response payload example : 
```
{'deleteDockerCredentials': True}
```
