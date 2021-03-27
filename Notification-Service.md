### RBS Notification Service
___

#### Actions: 
- __rbs.notification.request.REGISTER__

Input:
```
{
    "userId": string,
    "token": string, //FCM token 
    "channel": Channel // android, ios or web
}
```
response:
```
Returns bodyless response check statusCode 
```

- __rbs.notification.request.SEND__
```
{
    userId: string,
    notification: {
        title: string,
        message: string?, // Optional
        deeplink: string?
    },
    channel: Channel? // Optional, dont set for all channels
}
```
Response
```
{
    success: number,
    failure: number
}
```
- __rbs.notification.request.GET__

Input: 
```
{
    userId: string,
    notificationId: string
}
```
Response: 
```
Notification
```
- __rbs.notification.request.LIST__

Input:
```
{
    userId: string
}
```
Response:
```
Notification[]
```
