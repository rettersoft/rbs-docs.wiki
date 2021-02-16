# RBS Integration Service

Integration service is responsible of delivering RBS events to outside endpoints and receive actions from outside parties.

An endpoint should be created and given as a parameter to integration service. Integration service will call this endpoint with events in RBS project.

# Authorization

Authorization is made with http header 'authorization'. Integration service sends a JWT token formatted like below:

```typescript
{
"projectId": `{$RBS_PROJECT_ID}` // Project created in RBS the id
}

```

This JWT token is signed with project secret key. This key is unique to each project and created when integration service is first installed to the project.

# Events

## rbs.profile.event.UPDATED

This event is triggered when profile information changes.

### Post Body

Sample request body: 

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

## rbs.order.event.UPDATED | CREATED

Not yet added.