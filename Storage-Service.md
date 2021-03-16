# RBS Storage Service

## Models
[All storage service models](Storage-Service-Models)


## Actions

**rbs.storage.request.PUT_IMAGE**

Put an image type of jpeg, jpg, png with base64 enconding. 
Action payload is **ImageConfig** model.
Your asset access link will be set to https://{rettermobilecdndomain}/{projectId}/{alias}/{resizeConfig.guid}

response:
```json
[
    {
        "status": 201,
        "serviceId": "rbs.storage",
        "response": {
            "assets": [
                "https://cdn-test.rettermobile.com/images/{projectId}/{alias}/{resizeConfig.guid}",
                "https://cdn-test.rettermobile.com/images/{projectId}/{alias}/{resizeConfig.guid}"
            ]
        }
    }
]
```
***

**rbs.storage.request.SAVE_FILE**

Put a file. 
Action payload is **FileConfig** model.

response:
```json
[
    {
        "status": 201,
        "serviceId": "rbs.storage",
        "response": {
            "fileId": "{guid}"
        }
    }
]
```
***


**rbs.storage.request.SAVE_IMAGE**

Put a image. 
Action payload is **SaveImageConfig** model.

response:
```json
[
    {
        "status": 201,
        "serviceId": "rbs.storage",
        "response": {
            "imageId": "{guid}"
        }
    }
]
```
***


**rbs.storage.request.PERSIST_IMAGE**

Remove expire from specific image.
Action payload is **PersistImage** model.

response:
```json
[
    {
        "status": 201,
        "serviceId": "rbs.storage",
        "response": {
            "imageId": "{guid}"
        }
    }
]
```
***

**rbs.storage.request.PERSIST_FILE**

Remove expire from specific file.
Action payload is **PersistFile** model.

response:
```json
[
    {
        "status": 201,
        "serviceId": "rbs.storage",
        "response": {
            "fileId": "{guid}"
        }
    }
]
```
***

**rbs.storage.get.GET_IMAGE**

Get specific image.

response: Image content
***

**rbs.storage.get.GET_FILE**

Get specific image.

response: File content
***


**rbs.storage.request.DELETE_FILE**

Delete specific file.

response: No content
***

**rbs.storage.request.DELETE_IMAGE**

Delete specific image.

response: No content
***