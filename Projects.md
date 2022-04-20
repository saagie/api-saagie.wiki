# Features implemented
1. [Listing projects](#Listing-projects)
2. [Getting project id from name](#Getting-project-id-from-name)
3. [Getting project information](#Getting-project-information)
4. [Getting project available technologies](#Getting-project-available-technologies)
5. [Creating a project](#Creating-a-project)
6. [Deleting a project](#Deleting-a-project)

## Listing projects

**saagieapi.projects.list**

Example : 

```python
saagieapi.projects.list()

```
Response payload example : 
```json
{
   "projects":[
      {
         "id":"8321e13c-892a-4481-8552-5be4d6cc5df4",
         "name":"Project A",
         "creator":"john.doe",
         "description":"My project A",
         "jobsCount":49,
         "status":"READY"
      },
      {
         "id":"33b70e1b-3111-4376-a839-12d2f93c323b",
         "name":"Project B",
         "creator":"john.doe",
         "description":"My project B",
         "jobsCount":1,
         "status":"READY"
      }
   ]
}

```

## Getting project id from name

**saagieapi.projects.get_id**

## Getting project information

**saagieapi.projects.get_info**

## Getting project available technologies

**saagieapi.projects.get_technologies**

## Creating a project

**saagieapi.projects.create**

## Deleting a project

**saagieapi.projects.delete**