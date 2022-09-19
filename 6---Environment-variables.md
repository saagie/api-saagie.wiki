
1. [Listing global environment variables](#Listing-global-environment-variables)
2. [Creating global environment variables](#Creating-global-environment-variables)
3. [Updating global environment variables](#Updating-global-environment-variables)
4. [Creating or updating global environment variables](#Creating-or-updating-global-environment-variables)
5. [Deleting global environment variables](#Deleting-global-environment-variables)
6. [Listing project environment variables](#Listing-project-environment-variables)
7. [Creating project environment variables](#Creating-project-environment-variables)
8. [Updating project environment variables](#Updating-project-environment-variables)
9. [Creating or updating project environment variables](#Creating-or-updating-project-environment-variables)
10. [Deleting project environment variables](#Deleting-project-environment-variables)
11. [Exporting project environment variables](#Exporting-project-environment-variables)
12. [Importing global environment variables](#Importing-global-environment-variables)
13. [Importing project environment variables](#Importing-project-environment-variables)


## Listing global environment variables

**saagie.env_vars.list_globals**

Example :

```python
saagieapi.env_vars.list_globals()

```

Response payload example :
```python
{
    "globalEnvironmentVariables": [
        {
            "id": "334c2e0e-e8ea-4639-911e-757bf36bc91b",
            "name": "TEST_PASSWORD",
            "scope": "GLOBAL",
            "value": None,
            "description": "This is a password",
            "isPassword": True
        },
        {
            "id": "eb430066-551a-47f3-97c6-e56a9272fbd0",
            "name": "PORT_WEBHDFS",
            "scope": "GLOBAL",
            "value": "50070",
            "description": "",
            "isPassword": False
        }
    ]
}
```

## Creating global environment variables

**saagie.env_vars.create_global**

Example :

```python
saagieapi.env_vars.create_global(
    name="TEST_PASSWORD",
    value="test",
    description="This is a password",
    is_password=True
)

```
Response payload example :
```python
{
    "saveEnvironmentVariable": {
        "id": "069f3bf2-da1a-4106-acb4-3c7cc37367a3"
    }
}
```

## Updating global environment variables

**saagie.env_vars.update_global**

Example :

```python
saagieapi.env_vars.update_global(
    name="TEST_PASSWORD",
    value="new value",
    description="This is a new password",
    is_password=True
)

```

Response payload example :
```python
{
    "saveEnvironmentVariable": {
        "id": "069f3bf2-da1a-4106-acb4-3c7cc37367a3"
    }
}
```

## Creating or updating global environment variables

**saagie.env_vars.create_or_update_global**

Example :

```python
saagieapi.env_vars.create_or_update_global(
    name="TEST_PASSWORD",
    value="new value",
    description="This is a new password",
    is_password=True
)

```

Response payload example :
```python
{
    "saveEnvironmentVariable": {
        "id": "069f3bf2-da1a-4106-acb4-3c7cc37367a3"
    }
}
```

## Deleting global environment variables

**saagie.env_vars.delete_global**

Example :

```python
saagieapi.env_vars.delete_global(
    name="TEST_PASSWORD"
)

```

Response payload example :
```python
{"deleteEnvironmentVariable": True}
```

## Listing project environment variables

**saagie.env_vars.list_for_project**

Example :

```python
saagieapi.env_vars.list_for_project(project_id="50033e21-83c2-4431-a723-d54c2693b964")

```

Response payload example :
```python
{
    "projectEnvironmentVariables": [
        {
            "id": "334c2e0e-e8ea-4639-911e-757bf36bc91b",
            "name": "TEST_PASSWORD",
            "scope": "GLOBAL",
            "value": None,
            "description": "This is a password",
            "isPassword": True
        },
        {
            "id": "eb430066-551a-47f3-97c6-e56a9272fbd0",
            "name": "RSTUDIO_ADMIN_USER",
            "scope": "PROJECT",
            "value": "rstudio",
            "description": "",
            "isPassword": False
        }
    ]
}
```

## Creating project environment variables

**saagie.env_vars.create_for_project**

Example :

```python
saagieapi.env_vars.create_for_project(
    name="TEST_PASSWORD",
    value="test",
    description="This is a password",
    is_password=True,
    project_id="50033e21-83c2-4431-a723-d54c2693b964"
)

```

Response payload example :
```python
{
    "saveEnvironmentVariable": {
        "id": "8aaee333-a9f4-40f5-807a-44f8efa65a2f"
    }
}
```

## Updating project environment variables

**saagie.env_vars.update_for_project**

Example :

```python
saagieapi.env_vars.update_for_project(
    name="TEST_PASSWORD",
    value="new value",
    description="This is a new password",
    is_password=True,
    project_id="50033e21-83c2-4431-a723-d54c2693b964"
)

```

Response payload example :
```python
{
    "saveEnvironmentVariable": {
        "id": "8aaee333-a9f4-40f5-807a-44f8efa65a2f"
    }
}
```

## Creating or updating project environment variables

**saagie.env_vars.create_or_update_for_project**

Example :

```python
saagieapi.env_vars.create_or_update_for_project(
    name="TEST_PASSWORD",
    value="new value",
    description="This is a new password",
    is_password=True,
    project_id="50033e21-83c2-4431-a723-d54c2693b964"
)

```

Response payload example :
```python
{
    "saveEnvironmentVariable": {
        "id": "8aaee333-a9f4-40f5-807a-44f8efa65a2f"
    }
}
```

## Deleting project environment variables

**saagie.env_vars.delete_for_project**

Example :

```python
saagieapi.env_vars.delete_for_project(
    name="TEST_PASSWORD",
    project_id="50033e21-83c2-4431-a723-d54c2693b964"
)

```

Response payload example :
```python
{"deleteEnvironmentVariable": True}
```

## Exporting project environment variables

**saagieapi.env_vars.export**

Example :

```python
saagieapi.env_vars.export(project_id="50033e21-83c2-4431-a723-d54c2693b964", 
                          output_folder="./output/env_vars/",
                          error_folder="./output/error/",
                          project_only=True)
```

Response payload example :
```python
True
```

## Importing global environment variables

**saagieapi.env_vars.import_from_json**

Example :

```python
saagieapi.env_vars.import_from_json(json_file="/path/to/the/json/file.json")
```

Response payload example :
```python
True
```

## Importing project environment variables

**saagieapi.env_vars.import_from_json**

Example :

```python
saagieapi.env_vars.import_from_json(json_file="/path/to/the/json/file.json", 
                                    project_id="860b8dc8-e634-4c98-b2e7-f9ec32ab4771")
```

Response payload example :
```python
True
```