RBS Basic Auth Service

## Description

Basic Auth Service can be used to authenticate users with their phone numbers (MSISDN's).

## Service Id

**rbs.basicauth**

## Actions

### rbs.basicauth.request.SEND_OTP

Action payload:
`
{
"msisdn": "905305554433"
}
`

Response:
`
{
"success": true
}
`


### rbs.basicauth.request.VALIDATE_OTP

Action payload:
`
{
"msisdn": "905305554433", "otp": "141414"
}
`

Response:
`
{
"success": true,
"customToken": "Some token"
}
`