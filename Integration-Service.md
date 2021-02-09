# RBS Integration Service

Integration service is handling some specific events. The events that are handled help transfer the necessary information flow with kinesis upon the customer's request.

## Requirements

Endpoint must be created to use this service.

Sent token must be verify with secret key.

## Token Structure

token.payload: projectId

token.secretKey: secretKey

Project Id = RBS Project Id

Secret Key = RBS Project Secret Key

## Events

rbs.profile.event.UPDATED

### Response Action Payload

```typescript
{
    firstName?: string
    lastName?: string
    uid?: string
    phoneNumber?: string
    emailConfirmed?: boolean
    acceptedTerms?: boolean
    emailConfirmedAt?: number
    birthDate?: string
    acceptedKvkk?: boolean
    email?: string
    receivePromotionalContent?: string
}
```
