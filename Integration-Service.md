# RBS Integration Service

Integration service is handling some specific events. The events that are handled help transfer the necessary information flow with kinesis upon the customer's request.

### Requirements for service usage

* Endpoint must be created to use this service. Data stream will be sent to this endpoint.

* This endpoint request requires verification with a JWT token. JWT token encrypt with `sha256` algorithm and secret key `ProjectSecretKey`.

* Request header authorization token must verify.

### JWT token payload :

```typescript
{
"projectId": `{$RBS_PROJECT_ID}` // Project created in RBS the id
}

```

### JWT secret key: 

* `ProjectSecretKey` is determined when install service the project.

## Events

**rbs.profile.event.UPDATED:** This event is triggered on the change of profile information

### Response Body

* Data structure sent to endpoint

* Streamed data sample request body

```typescript
{
    "action": "rbs.profile.event.UPDATED",
    "actionPayload": {
        "firstName": string
        "lastName": string
        "uid": string
        "phoneNumber": string
        "emailConfirmed": boolean
        "acceptedTerms": boolean
        "emailConfirmedAt": number
        "birthDate": string
        "acceptedKvkk": boolean
        "email": string
        "receivePromotionalContent": string
    }
}
```
