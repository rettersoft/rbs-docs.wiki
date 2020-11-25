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

