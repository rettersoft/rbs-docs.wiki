## RBS SMS SERVICE

### Description

This service provides sending sms to users phone numbers.

## ACTIONS

rbs.sms.request.SEND_SMS

## SERVICE ID

rbs.sms

## SMS TYPES
 
OTP , 1-1 , 1-N , N-N 

## OTP

### Description

This is provide sending Otp messages 

Phone number must start with country code

Message can not be null

Example Request = `{ "type": "otp", "phoneNumber": "905321111111", "message": "otp test "}`


