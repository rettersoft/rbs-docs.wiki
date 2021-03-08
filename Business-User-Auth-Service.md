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
"name": "test", 
"email": "test@test.com",
"userRoleId": "admin",
"createDate": 1612202330689}
]
}
`

### rbs.businessuser.request.SIGNUP 

Action payload:
`
{
"email": "test@test.com",
"password": "12345678Test",
"name": "test",
"phoneNumber": "905553210000",
"role": ["call_center","merchant"]
}
`

### rbs.businessuser.request.UPDATE_ROLES

Action payload:
`
{
"email": "test@test.com",
"role": ["call_center","merchant"]
}
`



