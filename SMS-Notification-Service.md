# RBS SMS SERVICE

## ACTIONS

rbs.sms.request.SEND_SMS = return sending sms 

## SMS TYPES
 
OTP , 1-1 , 1-N , N-N sending sms 

### OTP

***

Phone number must start with country code

Message can not be null

Example Request = { "type": "otp", "phoneNumber": "905321111111", "message": "otp test "}


