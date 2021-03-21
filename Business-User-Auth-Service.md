RBS Business User Auth Service

## Description

Business User Auth Service can be used to authenticate users with email addresses.

Important: `Password must be have 1 lowercase 1 uppercase and at least 2 digit numbers`

## Service Id

**rbs.businessuserauth**

## Actions

### rbs.businessuserauth.request.LOGIN

Example Request:
```typescript
{
    "email": "email@mail.com",
    "password": "YourComplicatedPassword"
}
```

Response:
```typescript
{
    "success": true,
    "customToken": "Some token"
}
```

### rbs.businessuserauth.request.ADMIN_UPSERT_USER

Example Request:
```typescript
{
    "email": "email@mail.com",
    "password": "password",
    "role": ["admin","call_center"],
    "name": "username",
    "phoneNumber": "905321112233",
    "claims": {
        "merchantId": "12345" 
    }
}
```

### rbs.businessuserauth.request.ADMIN_DELETE_USER

Example Request:
```typescript
{
    "email": "email@mail.com"
}
```

### rbs.businessuserauth.request.ADMIN_LIST_USERS

Response:
```typescript
{
    "userList":[
        {
            "name": "test", 
            "email": "test@test.com",
            "userRoleId": ["admin"],
            "createDate": 1612202330689,
            "isEnabled": true
        },
        {
         ...
        }
    ]
}
```

### rbs.businessuser.request.SIGNUP 

Example Request:
```typescript
{
    "email": "test@test.com",
    "password": "12345678Test",
    "name": "test",
    "phoneNumber": "905553210000",
    "role": [
        "call_center",
        "merchant"
    ],
    "claims": {
        "merchantId": "12345" 
    }
}
```

### rbs.businessuser.request.UPDATE_ROLES

Description: Set the user roles

Example Request:
```typescript
{
    "email": "test@test.com",
    "role": [
        "call_center",
        "merchant"
    ]
}
```

### rbs.businessuserroles.request.GET

Description: Shows the roles allowed for anonymous user registration

Example Response: 

```typescript
"response": [
            {
                "signupEnabled": true,
                "id": "merchant"
            },
            {
                "signupEnabled": false,
                "id": "call_center"
            },
            {
                "signupEnabled": true,
                "id": "user"
            }
        ]
```

### rbs.businessuserroles.request.SET

Description: Set allowed roles for anonymous user registration

Example Request:

```typescript
{
    "roles": [ 
        {
            "id": "merchant",
            "signupEnabled": false    
        },
        {
            "id": "call_center",
            "signupEnabled": false
        }

    ]
}
```

### rbs.businessuserauth.request.CREATE_USER

Description: The anonymous user can be included in the project with permitted roles.

Example Request:
```typescript
{ 
    "email": "istegelsin@test.com", 
    "password": "Istegelsin34", 
    "role": ["user"],
    "phoneNumber": "08505001122",
    "name": "ISTEGELSIN",
    "claims": {
        "merchantId": "12345" 
    } 
}
```

### rbs.businessuser.request.ENABLE

Description: User can be login

Example Request: 
```typescript
{
    "email": "test@test.com"
}
```

### rbs.businessuser.request.DISABLE

Description: User can not be login

Example Request: 
```typescript
{
    "email": "test@test.com"
}
```

### rbs.businessuser.request.GET_USER

Description: Fetch user's informations

Example Request: 
```typescript
{
    "userId": "userid"
}
```
```typescript
Response: {
    "name": "test_123",
    "email": "test@test.com",
    "userRoleId": "roles",
    "createDate": 123124124,
    "isEnabled": true,
    "userId": "userid",
    "claims": {"key": "value",...} //sth object
    }
```