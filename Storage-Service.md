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
                "https://cdn-test.rettermobile.com/images/7b7ecec721d54629bed1d3b1aec210e8/laskdlaksdlaklsd/91283091283",
                "https://cdn-test.rettermobile.com/images/7b7ecec721d54629bed1d3b1aec210e8/laskdlaksdlaklsd/lkalsdjlkad"
            ]
        }
    }
]
```
***


