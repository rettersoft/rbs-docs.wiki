# Email Service

## Models

[Email Service Models](Email-Service-Models)

## Actions

**rbs.email.request.SEND_EMAIL**

`(to:[string],body:string,subject:string)`

Example:
```
{
    to: ['joe@example.com'],
    subject: 'Some Subject',
    body: 'Some Body'
}
```

***

**rbs.email.request.ADMIN_UPDATE_CONFIG**

`(fromAddress:string,updateToken:string)`