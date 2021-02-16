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

## rbs.address.event.CREATED | UPDATED | REMOVED

This event triggered when address information changes.

### Post Body

Sample Request Body: 

```typescript
{
    "action": "rbs.address.event.CREATED|UPDATED|REMOVED",
    "actionPayload": {
        "addressId": string
        "name": string
        "userId": string 
        "recipient"?: string
        "note"?: string
        "country"?: string
        "city"?: string
        "district"?: string
        "neighborhood"?: string
        "street"?: string
        "building"?: string
        "floor"?: string
        "door"?: string
        "postalCode"?: string
        "lat"?: number
        "lng"?: number
        "acc"?: number
        "companyName"?: string
        "taxNo"?: string
        "taxOffice"?: string
    }
}
```