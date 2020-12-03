# Address Service

This service provides queries and mutations for address-related data.

## Models

AddressInput has following attributes.

```typescript
{
    userId: string
    addressId: string
    name: string
    recipient?: string
    note?: string
    country?: string
    city?: string
    district?: string
    neighborhood?: string
    street?: string
    building?: string
    floor?: string
    door?: string
    zipCode?: string
    lat?: number
    lng?: number
    acc?: number
    companyName?: string
    taxNo?: string
    taxOffice?: string
}
```

## Get Address Information

**rbs.address.request.GET_COUNTRIES :** returns all countries

***

**rbs.address.request.GET_CITIES :** returns cities by country

GET ?country=TR
***

**rbs.address.request.GET_DISTRICTS :** returns districts by city

GET ?city=TR_ISTANBUL
***

**rbs.address.request.GET_NEIGHBORHOODS :** returns neighborhoods by district

GET ?district=TR_ISTANBUL_ATASEHIR

## Working With Users' Addresses

**rbs.address.request.UPSERT_ADDRESS :** inserts a new address or updates an existing address

POST/PUT {AddressInput}
***

**rbs.address.request.LIST_ADDRESSES :** returns list of user's addresses

GET ?addressId=ADDRESS_ID
***

**rbs.address.request.GET_ADDRESS :** returns an address of a user

GET ?addressId=ADDRESS_ID
***

**rbs.address.request.REMOVE_ADDRESS :** removes an existing address from an existing user

DELETE ?addressId=ADDRESS_ID
