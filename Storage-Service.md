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

**rbs.storage.request.PUT_FILE**

Put a file. 
Action payload is **FileConfig** model.
Your asset access link will be set to https://{rettermobilecdndomain}/{projectId}/{alias}/{guid}

response:
```json
[
    {
        "status": 201,
        "serviceId": "rbs.storage",
        "response": {
            "asset": "https://{rettermobilecdndomain}/{projectId}/{alias}/{guid}"
        }
    }
]
```
***

