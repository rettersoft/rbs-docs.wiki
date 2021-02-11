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

There should be two handlers in your manifest. 

* API Handler: will handle actions having an actionType 'request'
* Event Handler: will handle actions having an actionType 'event'

### Actions

Actions are formatted like:

**{COMPANY_ID}.{MODEL_NAME}.{ACTION_TYPE}.{ACTION_NAME}**

* COMPANY_ID: A company which created this action. Any company or any developer can handle any action as long as it is installed by project owner. For instance if a company wants to receive `rbs.order.event.ORDER_CREATED` then they list this permission in their manifest file. If installed by project owner these events will be sent to service api handler.
* MODEL_NAME: A model name for which the action is related to. For instance it could be: order, shipment, payment etc.
* ACTION_TYPE: request | event | get
* ACTION_NAME: Name of action. SEND_EMAIL, ORDER_CREATED etc.


Examples: 
* rbs.notification.request.SEND_EMAIL
* rbs.notification.event.EMAIL_SENT


### Action Headers

Every action sent from RBS to a service has the following header values:

* X-Rbs-Action : Action identifier in 4 part format like: rbs.notification.request.SEND_EMAIL
* X-Rbs-ActionType : Event | Request
* X-Rbs-Identity: The identity type of whoever has sent this action.
* X-Rbs-ProjectId : The ID of the project this action belongs to.
* X-Rbs-ServiceId : If X-Rbs-Identity belongs to a service, this is the id of that service.
* X-Rbs-UserId : If X-Rbs-Identity belongs to a user role (will be described later) this is the id of that user.
* Authorization : JWT token which is signed by RBS with the secretKey in manifest file. Every service has a different secret stored in RBS.

### Action Payload

Data sent for this action is sent in body of this request.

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

This manifest states that anonymous users can send `rbs.basicauth.request.LOGIN` action to this service.


### A typical flow for creating users

1. A service receives an action from an anonymous user. For example: `rbs.basicauth.request.LOGIN`
2. Service validates some kind of credentials sent in action payload. This could be a SMS authentication or a users email and password. Some kind of authentication mechanism only this service is familiar with. 
3. If the service is satisfied with credentials, it uses RBS SDK to send an ACTION to rbs.core service. This action is: `rbs.core.request.GENERATE_CUSTOM_TOKEN`. 

**userId and userRole should be sent.**

```
rbs.send({
    action: 'rbs.core.request.GENERATE_CUSTOM_TOKEN',
    data: {
        userId,
        userRoleId: 'enduser'
    },
    onSuccess: (resp:any) => {

    },
    onError: (e:any) => {

    }
})
```

**userId** is an arbitrary user id created by this service.

**userRoleId** is the ID of the role in service manifest userRoles list. It cannot be anonymous. That is reserved.

4. `rbs.core.request.GENERATE_CUSTOM_TOKEN` action returns a custom token with a 30 seconds expiration date. Service returns this token to the anonymous user who sent the action: `rbs.basicauth.request.LOGIN` in this example.
5. Upon receiving this customToken this anonymous user uses RBS SDK authenticateWithCustomToken method. At that point this user is not an anonymous user anymore but is authenticated as the user with **userId**.


