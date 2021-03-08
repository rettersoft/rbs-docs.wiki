RBS Business User Auth Service

## Description

Business User Auth Service can be used to authenticate users with email addresses.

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
    "userRoleId": "admin, user e.g",
    "name": "username"
}
```

Response:
```typescript
{
    "message": "Success or smth."
}
```

### rbs.businessuserauth.request.ADMIN_DELETE_USER

Example Request:
```typescript
{
    "email": "email@mail.com"
}
```

Response:
```typescript
{
    "message": "DELETED_ITEM"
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
            "userRoleId": "admin",
            "createDate": 1612202330689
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
    ]
}
```

### rbs.businessuser.request.UPDATE_ROLES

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

Description: Anonymous user signup to the project

Example Request:
```typescript
{ 
    "email": "istegelsin@test.com", 
    "password": "Istegelsin34", 
    "userRoleId": "user",
    "phoneNumber": "08505001122",
    "name": "ISTEGELSIN" 
}
```

### rbs.businessuser.request.ENABLE

Example Request: 
```typescript
{
    "userId": "eaa69f71639f8b1cabb9196004b36db2" // or should be email
}
```

### rbs.businessuser.request.DISABLE

Example Request: 
```typescript
{
    "userId": "eaa69f71639f8b1cabb9196004b36db2" // or should be email
}
```
