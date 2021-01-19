## RBS SMS SERVICE

### Description

This service provides sending sms to users phone numbers.

## ACTIONS

rbs.sms.request.SEND

## SERVICE ID

rbs.sms

## SMS TYPES
 
OTP , 1-1 , 1-N , N-N 

## OTP

### Description

This type is provide sending Otp messages 

Phone number must start with country code

Message can not be null

Example Request = `{ "type": "otp", "phoneNumber": "905321111111", "message": "otp test"}`

## 1-1

### Description

Can be used to send notification message a phone number

Example Request = `{ "phoneNumber": "905321111111", "message": "sms test"}`

## 1-N

### Description

This type used to sending a message many users

Example Request = `{ "phoneNumber": ["905321111111","905323224455"], "message": "sms test"}`

## N-N

### Description

This type is used to send different messages to different users at the same time.

Example Request = `{ "phoneNumber": ["905321111111","905323224455"], "message": ["sms test","test sms"]}`



