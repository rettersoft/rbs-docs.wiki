# RBS Integration Service

## Actions:
 
### rbs.integration.request.POST  

If request body is a json object, this object is convert to the content type.

Example Request:
```typescript
{
    "authType": "none",
    "url": "",
    "contentType" : "application/x-www-form-urlencoded",
    "headers":{
        "Content-Type": "application/x-www-form-urlencoded"
    },
    "body": {
        
    }
}
```

Example Request 2:
```typescript
{
    "authType": "none",
    "url": "",
    "headers":{
        "Content-Type": "application/x-www-form-urlencoded"
    },
    "body": {
        
    }
}
```

### rbs.integration.request.GET

```typescript
{
  "url": "",
  "queryString": ""
}
```




