
1. [Listing projects](#Listing-projects)
2. [Getting project id from name](#Getting-project-id-from-name)
3. [Getting project information](#Getting-project-information)
4. [Getting project available jobs technologies](#Getting-project-available-jobs-technologies)
5. [Getting project available apps technologies](#Getting-project-available-apps-technologies)
6. [Getting project rights](#Getting-project-rights)
7. [Creating a project](#Creating-a-project)
8. [Editing a project](#editing-a-project)
9. [Deleting a project](#Deleting-a-project)
10. [Exporting a project](#Exporting-a-project)

## Listing projects

**saagieapi.projects.list**

Example : 

```python
saagieapi.projects.list()

```
Response payload example : 
```python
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

Example : 

```python
saagieapi.projects.get_id("Project A")

```
Response payload example : 
```
8321e13c-892a-4481-8552-5be4d6cc5df4
```

## Getting project information

**saagieapi.projects.get_info**

Example : 

```python
saagieapi.projects.get_info("8321e13c-892a-4481-8552-5be4d6cc5df4")

```
Response payload example : 
```python
{
   "project":{
      "name":"Project A",
      "creator":"john.doe",
      "description":"My project A",
      "jobsCount":49,
      "status":"READY"
   }
}
```

## Getting project available jobs technologies

**saagieapi.projects.get_jobs_technologies**

Example : 

```python
saagieapi.projects.get_jobs_technologies("8321e13c-892a-4481-8552-5be4d6cc5df4")

```
Response payload example : 
```python
{
   "technologiesByCategory":[
      {
         "jobCategory":"Extraction",
         "technologies":[
            {
               "id":"0db6d0a7-ad4b-45cd-8082-913a192daa25"
            },
            {
               "id":"2efec57d-b03c-4b37-9e36-c2588585501f"
            }
         ]
      },
      {
         "jobCategory":"Processing",
         "technologies":[
            {
               "id":"23a2c94c-f785-4d5e-99ed-b9d49489b766"
            }
         ]
      },
      {
         "jobCategory":"Smart App",
         "technologies":[
            {
               "id":"528bfa9c-6a26-434a-a7bb-0cd0222ba469"
            },
            {
               "id":"14ab12ec-2001-4bd6-86e6-33717d9c6cfb"
            }
         ]
      }
   ]
}
```

## Getting project available apps technologies

**saagieapi.projects.get_apps_technologies**

Example : 

```python
saagieapi.projects.get_apps_technologies("8321e13c-892a-4481-8552-5be4d6cc5df4")

```
Response payload example : 
```python
{
   "appTechnologies":[
      {
         "id":"7d3f247c-b5a9-4a34-a0a2-f6b209bc2b63"
      },
      {
         "id":"5dbc03b5-c947-4c8e-874a-1c580687a9a8"
      }
   ]
}
```

## Getting project rights

**saagieapi.projects.get_rights**

Example : 

```python
saagieapi.projects.get_rights("8321e13c-892a-4481-8552-5be4d6cc5df4")


```
Response payload example : 
```python
{
    "rights": [
      {
        "name": "my_group_1",
        "role": "ROLE_PROJECT_MANAGER",
        "isAllProjects": true
      },
      {
        "name": "my_group_2",
        "role": "ROLE_PROJECT_VIEWER",
        "isAllProjects": true
      }]
}
```


## Creating a project

Creates a project with all the job technologies and the app technologies of the official Saagie catalog if no technologies are specified.

**saagieapi.projects.create**

Example : 

```python
saagieapi.projects.create(name="Project A",
                          groups_and_roles=[{"group1": "Editor"}, {"group2": "Manager"}],
                          description="Project A",
                          jobs_technologies_allowed={"saagie": ["python", "java/scala"],
                                                     "saagie community": ["spark for aws"]},
                          apps_technologies_allowed={"saagie": ["grafana"],
                                                     "saagie community": ["superset"]}
                          )

```
Response payload example : 
```python
{
   "createProject":{
      "id":"8321e13c-892a-4481-8552-5be4d6cc5df4",
      "name":"Project A",
      "creator":"john.doe"
   }
}
```

## Editing a project

**saagieapi.projects.edit**

Example : 

```python
saagieapi.projects.edit(project_id="8321e13c-892a-4481-8552-5be4d6cc5df4",
                        name="new Project A",  # new name of the project
                        group="my-group-2",  # name of the group to add the given role to
                        role="Editor",  # role to give to the given group on the project(Manager, Editor, Viewer)
                        description="new Project A",
                        jobs_technologies_allowed={"saagie": ["python", "r"]},
                        apps_technologies_allowed={"saagie": ["kibana"]}
                       )

```
Response payload example : 
```python
{
   "editProject":{
      "id":"8321e13c-892a-4481-8552-5be4d6cc5df4",
      "name":"new Project A",
      "creator":"john.doe"
   }
}
```

## Deleting a project

**saagieapi.projects.delete**

Example : 

```python
saagieapi.projects.delete("8321e13c-892a-4481-8552-5be4d6cc5df4")

```

Response payload example : 
```python
{
   "deleteProject":True
}
```

## Exporting a project
**saagieapi.projects.export**

Example : 

```python
saagieapi.projects.export(project_id="8321e13c-892a-4481-8552-5be4d6cc5df4",
                          output_folder="./output/",
                          error_folder= "./error/",
                          versions_only_current = True,
                          project_only_env_vars = True)

```

Response payload example : 
```python
True
```