# RBS Address Service

This service provides queries and mutations for address-related data.

## Models

AddressInput has following attributes.

```typescript
{
    addressId?: string // If you prefer auto-generated ID, please do not send addressId to create a new address
    name: string
    userId?: string // This attribute is for admin access only.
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
    postalCode?: string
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

**Example Response :** { "areaId": "TR", "name": "TÜRKİYE" }
***

**rbs.address.request.GET_CITIES :** returns cities by country

country: CountryId

**Example Request :** { "country": "TR" }

**Example Response :** [{"areaId":"TR_ISTANBUL","name":"İSTANBUL","parentId":"TR","country":"TÜRKİYE"}]
***

**rbs.address.request.GET_DISTRICTS :** returns districts by city

city: CityId

**Example Request :** { "city": "TR_ISTANBUL" }

**Example Response :** [{"areaId":"TR_ISTANBUL_ADALAR","name":"ADALAR","parentId":"TR_ISTANBUL","country":"TÜRKİYE","city":"İSTANBUL"}]
***

**rbs.address.request.GET_NEIGHBORHOODS :** returns neighborhoods by district

district: DistrictId

**Example:** { "district": "TR_ISTANBUL_ATASEHIR" }

**Example Response :** [{"areaId":"TR_ISTANBUL_ATASEHIR_ASIKVEYSEL-MAH","name":"AŞIKVEYSEL MAH","parentId":"TR_ISTANBUL_ATASEHIR","country":"TÜRKİYE","city":"İSTANBUL","district":"ATAŞEHİR"}]

## Working With Users' Addresses

**rbs.address.request.UPSERT_ADDRESS :** inserts a new address or updates an existing address

**Example Response :** { "addressId": "ADDRESS_ID", "created": true }
***

**rbs.address.request.LIST_ADDRESSES :** returns list of user's addresses

**Example Response :** [{"userId":"905305553322","addressId":"01ERVD8Z3A827Z1MGMSEQH0R6Z","name":"Test","country":"Türkiye","city":"İzmir"}]
***

**rbs.address.request.GET_ADDRESS :** returns an address of a user

addressId: ADDRESS_ID

**Example Response :** {"userId":"905305553322","addressId":"01ERVD8Z3A827Z1MGMSEQH0R6Z","name":"Test","country":"Türkiye","city":"İzmir"}
***

**rbs.address.request.REMOVE_ADDRESS :** removes an existing address from an existing user

addressId: ADDRESS_ID

**Example Response :** { "addressId": "ADDRESS_ID" }
