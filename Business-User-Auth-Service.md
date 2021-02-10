RBS Business User Auth Service

## Description

Business User Auth Service can be used to authenticate users with email addresses.

## Service Id

**rbs.businessuserauth**

## Actions

### rbs.businessuserauth.request.LOGIN

Action payload:
`
{
"email": "email@mail.com",
"password": "YourComplicatedPassword"
}
`

Response:
`
{
"success": true,
"customToken": "Some token"
}
`

### rbs.businessuserauth.request.ADMIN_UPSERT_USER

Action payload:
`
{
"email": "email@mail.com",
"password": "password",
"userRoleId": "admin, user e.g",
"name": "username"
}
`

Response:
`
{
"message": "Success or smth."
}
`

### rbs.businessuserauth.request.ADMIN_DELETE_USER

Action payload:
`
{
"email": "email@mail.com"
}
`

Response:
`
{
"message": "DELETED_ITEM"
}
`

### rbs.businessuserauth.request.ADMIN_LIST_USERS

Response:
`
{
"userList":[
{
"name": "nuri", 
"email": "nuriefeoglu09@gmail.com",
"userRoleId": "user",
"createDate": 1612202330689}
]
}
`



