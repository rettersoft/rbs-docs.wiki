## What is a RBS Service?

RBS consists of many different services. Some services are developed and maintained by RBS it self and some by third party developers and published via RBS Service Store. A RBS service is a web service designed to handle requests and events coming from other services or users. By responding to requests and events it should be solving a specific business need like Order Handling, Order Shipping, Notification Sending etc. There can be many different types of RBS services.

## Manifest File

Every RBS service declares a manifest file to list events and requests it receives and sends.

```
{
    "handler": "https://example.com/apiHandler",
    "eventHandler": "https://example.com/eventHandler",
    "id": "examplecompany.exampleservice",
    "name": "Example Service",
    "permissions": {
        "receives": [
            "examplecompany.exampleservice.request.DO_SOMETHING_INTERESTING"
        ],
        "sends": [
            "rbs.notification.request.SEND_EMAIL"
        ]
    },
    "secretKey": "awesomesecretkey"
}
```

### Handlers

There should be two types of handlers in your manifest. 

* API Handlers: will handle actions having an actionType 'request'
* Event Handlers: will handle actions having an actionType 'event'

Actions are formatted like:

**{COMPANY_ID}.{SERVICE_ID}.{ACTION_TYPE}.{ACTION_NAME}**


rbs.notification.request.SEND_EMAIL

rbs.notification.event.EMAIL_SENT


### Action Headers

Every action sent from RBS to a service has the following header values:

* X-Rbs-Action : Action identifier in 4 part format like: rbs.notification.request.SEND_EMAIL
* X-Rbs-ActionType : Event | Request
* X-Rbs-Identity: The identity type of whoever has sent this action.
* X-Rbs-ProjectId : The ID of the project this action belongs to.
* X-Rbs-ServiceId : If X-Rbs-Identity belongs to a service, this is the id of that service.
* X-Rbs-UserId : If X-Rbs-Identity belongs to a user role (will be described later) this is the id of that user.
* Authorization : JWT token which is signed by RBS with the secretKey in manifest file. Every service has a different secret stored in RBS.

### X-Rbs-Identity

Actions can be called by services or users. Users can be created by child services. In order to create a user a child service should declare its userRoles in its manifest file:

```
{
    "handler": "https://basicauth-beta.rettermobile.com/handle",
    "id": "rbs.basicauth",
    "name": "Basic Auth Service",
    "permissions": {
        "receives": [
            "rbs.basicauth.request.*"
        ],
        "sends": [
            "rbs.basicauth.event.BASIC_END_USER_CREATED",
            "rbs.core.request.GENERATE_CUSTOM_TOKEN"
        ]
    },
    "secretKey": "awesomesecretkey",
    "userRoles": [
        {
            "id": "enduser",
            "permissions": {
                "sends": [
                    "rbs.oms.request.SEARCH_ORDER",
                    "rbs.oms.request.GET_ORDER_DETAIL"
                ]
            }
        }
    ]
}
```

In this manifest file there are two important things for user creation:

1. This service can send rbs.core.request.GENERATE_CUSTOM_TOKEN . Without this permission service cannot request a custom token from core service.
2. This service declares a userRoles section. The roles defined in userRoles section are the only roles this service can create the users with. Users created in this role can only send actions listed in roles permission list.

When a user sends an action to a service, X-Rbs-Identity header will be {COMPANY_ID}.{SERVICE_ID}.{ROLE_ID}. 

For instance: `rbs.basicauth.enduser` for the manifest file above.

### Anonymous Users

A special user role should be defined in userRoles section if this service needs to respond to anonymous user actions.

```
{
    "handler": "https://basicauth-beta.rettermobile.com/handle",
    "id": "rbs.basicauth",
    "name": "Basic Auth Service",
    "permissions": {
        "receives": [
            "rbs.basicauth.request.*"
        ],
        "sends": [
            "rbs.basicauth.event.BASIC_END_USER_CREATED",
            "rbs.core.request.GENERATE_CUSTOM_TOKEN"
        ]
    },
    "secretKey": "awesomesecretkey",
    "userRoles": [
        {
            "id": "anonymous",
            "permissions": {
                "sends": [
                    "rbs.basicauth.request.LOGIN"
                ]
            }
        },
        {
            "id": "enduser",
            "permissions": {
                "sends": [
                    "rbs.oms.request.SEARCH_ORDER",
                    "rbs.oms.request.GET_ORDER_DETAIL"
                ]
            }
        }
    ]
}
```

This manifest states that anonymous users can send **rbs.basicauth.request.LOGIN** action to this service.


### A typical flow for creating users

1. A service receives an action from an anonymous user.





