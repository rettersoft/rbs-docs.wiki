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

This event triggered when new order created or updated

```typescript
{
    "action": "rbs.order.event.CREATED | UPDATED",
    "actionPayload": {
        "orderId": string
        "zoneId": string
        "ip": string
        "status": string
        "profile": {
            "acceptedKvkk": boolean
            "acceptedTerms": boolean
            "birthDate": string
            "channel": string
            "email": string
            "firstName": string
            "lastName": string
            "phoneNumber": string
            "segments": [],
            "userId": string
            "identity": string
            "type": string
        },
        "items": [
            {
                "merchantId": string
                "variantGroupId": string
                "itemId": string
                "price": double
                "name": string
                "id": string
                "storeId": string
                "status": string
            },
            {...

            }
        ],
        "totalPrice": double
    }
}
```

## rbs.address.event.CREATED | UPDATED | REMOVED

This event triggered when address information changes.

### Post Body

Sample Response Body: 

```typescript
{
    "action": "rbs.address.event.CREATED | UPDATED | REMOVED",
    "actionPayload": {
        "addressId": string
        "name": string
        "userId": string 
        "recipient": string
        "note": string
        "country": string
        "city": string
        "district": string
        "neighborhood": string
        "street": string
        "building": string
        "floor": string
        "door": string
        "postalCode": string
        "lat": number
        "lng": number
        "acc": number
        "companyName": string
        "taxNo": string
        "taxOffice": string
    }
}
```

## rbs.shipment.event.CREATED | UPDATED

This event triggered when shipment information changes.

### Post Body

Sample Response Body: 

```typescript

{
        "userId": string,
        "orderId": string,
        "storeId": string,
        "zoneId": string,
        "merchantId": string,
        "address": {
            "city": string,
            "flatNumber": string,
            "addressText": string,
            "lon": float,
            "addressId": string,
            "directions": string,
            "street": string,
            "nameAndSurname": string,
            "district": string,
            "floorNumber": string,
            "buildingNumber": string,
            "neighborhood": string,
            "lat": float,
            "name": string
        },
        "profile": {
            "acceptedKvkk": boolean,
            "acceptedTerms": boolean,
            "birthDate": string,
            "channel": string,
            "email": string,
            "firstName": string,
            "lastName": string,
            "phoneNumber": string,
            "segments": [
                string
            ],
            "userId": string,
            "identity": string,
            "type": string
        },
        "pool": {
            "type": string,
            "provider": string,
            "day": string
        },
        "shipmentId": string,
        "items": [
            {
                "id": string,
                "variantGroupId": string,
                "itemId": string,
                "price": float,
                "name": string,
                "status": string
            },
            {
               ...
            }
        ]
    }

```