### RBS Notification Service
___

#### Actions: 
- __rbs.notification.request.REGISTER__

``` javascript
input: {
    token: string, //FCM token 
    channel: Channel // android, ios or web
}
```
``` javascript
response: null // Returns bodyless response check statusCode 
```

- __rbs.notification.request.SEND__

``` javascript
input: {
    userId: string,
    notification: {
        title: string,
        message: string?, // Optional
        deeplink: string?
    },
    channel: Channel? // Optional, dont set for all channels
}
```
``` javascript
response: {
    success: number,
    failure: number
}
```
- __rbs.notification.request.GET__

``` javascript
input: {
    notificationId: string
}
```
``` javascript
response:  Notification
```

- __rbs.notification.request.REMOVE__
 
``` javascript
input: {
    notificationId: string
}
```
``` javascript
response: {
    isDeleted: boolean
}
```

- __rbs.notification.request.LIST__

``` javascript
response: Notification[]
```

___

#### Models

[Channel](#channel)
```
'android' | 'ios' | 'web'
```

[Notification](#notification)
``` javascript
{
    id: string,
    title: string,
    message: string?,
    deeplink: string?,
    isRead: boolean,
    createdAt: number // timestamp
}
```
